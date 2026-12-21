# PostgreSQL - Logging

Created by: Mr Dk.

Co-authored by: Gemini Neon

2026 / 12 / 20 17:36

---

## 背景

线上排查 PostgreSQL 问题时，服务端日志往往是最直接、覆盖面最广的证据来源。慢查询、锁阻塞、临时文件打满磁盘、建连风暴，几乎都能在日志里找到线索。

但要把日志真正用好并不容易。线上排障最常面临的矛盾在于：日志信息太少，看不到慢 SQL、绑定参数、锁源头和后台细节；全量打日志，则可能直接打爆磁盘 I/O 甚至拖垮业务（别问...我干过这种事...）。为了在可观测性与运行时开销之间做精细权衡，PostgreSQL 提供了大量控制日志行为的 GUC 参数。相比日志写到哪里、文件如何轮转这类运维配置，真正复杂的是决定 **记录什么** 与 **按什么阈值和频率记录** 的能力——同一类事件往往涉及多个相互叠加、覆盖甚至彼此制约的控制维度。

本文基于 PostgreSQL 19 内核源码，跳过日志落盘目标与文件轮转等配置，聚焦于问题排查相关的日志能力：梳理 SQL 采样、绑定参数、报错现场与专项事件等核心日志参数在内核中的实现方式。

## SQL 语句的采样对象与采样频率

### 按语句类型全量记录

`log_statement` 在语句被正式执行 **之前** 触发，按参数取值决定被记录的 SQL 文本类型：

- `none`：不记录。
- `ddl`：仅记录 DDL 语句。
- `mod`：记录所有 DDL 语句以及修改数据的 DML 语句。
- `all`：记录所有语句。

内核通过 `check_log_statement()` 判定语句列表是否命中：

```c
/* src/backend/tcop/postgres.c: check_log_statement() */
static bool
check_log_statement(List *stmt_list)
{
    ListCell *stmt_item;

    if (log_statement == LOGSTMT_NONE)
        return false;
    if (log_statement == LOGSTMT_ALL)
        return true;

    foreach(stmt_item, stmt_list)
    {
        Node *stmt = (Node *) lfirst(stmt_item);

        if (GetCommandLogLevel(stmt) <= log_statement)
            return true;
    }

    return false;
}
```

不同查询协议下触发该检查的时机有所不同：

- 简单查询协议（Simple Query）：在 `exec_simple_query()` 解析出语法树后立刻触发。
- 扩展查询协议（Extended Query）：客户端将一条 SQL 拆成 Parse、Bind、Execute、Sync 四个消息发送，Parse 与 Bind 阶段都不触发，只有到 Execute 阶段进入 `exec_execute_message()`、准备调用执行器执行之前才会触发。

因此，在触发点之前就已报错的语句（简单查询协议下的语法错误，或扩展查询协议下 Parse / Bind 阶段的解析、绑定与规划错误），都不会因为该参数而被记录。

### 无条件记录语句耗时

`log_duration` 开启后，每条正常执行完成的语句都会记录耗时，但只打印耗时本身、不打印 SQL 文本，通常用于统计全量延迟分布或配合 `log_statement` 补齐耗时。

### 按耗时硬阈值全量记录

`log_min_duration_statement` 在语句正常执行完成后按耗时硬阈值决定是否记录：设为 `-1` 禁用，设为 `0` 记录全部语句，大于 `0` 时将耗时达到或超过该毫秒数的语句连同耗时一并记录。

### 语句级耗时抽样

上面三个开关只要命中就会每一条都记。高 QPS 场景下，想观察中低延迟 SQL 的画像，全量记录容易打爆 I/O。为此 PostgreSQL 提供了一对彼此绑定的语句级抽样参数：

- `log_min_duration_sample`：耗时软阈值，决定多慢的语句才有资格进入抽样，`-1` 禁用，`0` 对所有语句抽样。
- `log_statement_sample_rate`：抽样比例，取值 `0.0` 到 `1.0`。语句耗时达到 `log_min_duration_sample` 时，按该比例随机决定是否记录其耗时与 SQL 文本。

### 事务级抽样

按单条语句抽样只能看到零散语句，遇到“单句不慢，但一个事务连续发了几百条 SQL，或前后语句互相影响”的问题时，很难拼出完整事务上下文。

`log_transaction_sample_rate` 将采样提升到事务维度，取值 `0.0` 到 `1.0`。它在每次开启顶层事务时随机判定并设置进程全局变量 `xact_is_sampled`：

```c
/* src/backend/access/transam/xact.c: StartTransaction() */
/* Determine if statements are logged in this transaction */
xact_is_sampled = log_xact_sample_rate != 0 &&
    (log_xact_sample_rate == 1 ||
     pg_prng_double(&pg_global_prng_state) <= log_xact_sample_rate);
```

一旦当前事务被抽中，该事务内每一条正常完成的语句都会被记录。

### 多参数协作关系与内核实现

综上，除 `log_statement` 在执行前单独记录外，其余参数控制的日志都在语句正常执行完成后进入 `check_log_duration()` 统一计算，只要满足其中任意一个条件就只输出一次，不会重复打印：

```c
/* src/backend/tcop/postgres.c: check_log_duration() */
int
check_log_duration(char *msec_str, bool was_logged)
{
    if (log_duration || log_min_duration_sample >= 0 ||
        log_min_duration_statement >= 0 || xact_is_sampled)
    {
        long        secs;
        int         usecs;
        int         msecs;
        bool        exceeded_duration;
        bool        exceeded_sample_duration;
        bool        in_sample = false;

        TimestampDifference(GetCurrentStatementStartTimestamp(),
                            GetCurrentTimestamp(),
                            &secs, &usecs);
        msecs = usecs / 1000;

        exceeded_duration = (log_min_duration_statement == 0 ||
                             (log_min_duration_statement > 0 &&
                              (secs > log_min_duration_statement / 1000 ||
                               secs * 1000 + msecs >= log_min_duration_statement)));

        exceeded_sample_duration = (log_min_duration_sample == 0 ||
                                    (log_min_duration_sample > 0 &&
                                     (secs > log_min_duration_sample / 1000 ||
                                      secs * 1000 + msecs >= log_min_duration_sample)));

        if (exceeded_sample_duration)
            in_sample = log_statement_sample_rate != 0 &&
                (log_statement_sample_rate == 1 ||
                 pg_prng_double(&pg_global_prng_state) <= log_statement_sample_rate);

        if (exceeded_duration || in_sample || log_duration || xact_is_sampled)
        {
            snprintf(msec_str, 32, "%ld.%03d",
                     secs * 1000 + msecs, usecs % 1000);
            if ((exceeded_duration || in_sample || xact_is_sampled) && !was_logged)
                return 2;
            else
                return 1;
        }
    }

    return 0;
}

/* src/backend/tcop/postgres.c: exec_simple_query() */
switch (check_log_duration(msec_str, was_logged))
{
    case 1:
        ereport(LOG,
                (errmsg("duration: %s ms", msec_str),
                 errhidestmt(true)));
        break;
    case 2:
        ereport(LOG,
                (errmsg("duration: %s ms  statement: %s",
                        msec_str, query_string),
                 errhidestmt(true),
                 errdetail_execute(parsetree_list)));
        break;
}
```

### 扩展查询协议的分阶段计时

扩展查询协议下，Parse、Bind、Execute 每种消息都有各自的计时器：进入分支前重置起点，结束时独立调用 `check_log_duration()`；Sync 消息不计耗时：

```c
/* src/backend/tcop/postgres.c: PostgresMain() */
case PqMsg_Parse:
    SetCurrentStatementStartTimestamp();
    exec_parse_message(query_string, stmt_name, paramTypes, numParams);
    break;

case PqMsg_Bind:
    SetCurrentStatementStartTimestamp();
    exec_bind_message(&input_message);
    break;

case PqMsg_Execute:
    SetCurrentStatementStartTimestamp();
    exec_execute_message(portal_name, max_rows);
    break;

/* ... */

case PqMsg_Sync:
    EndImplicitTransactionBlock();
    finish_xact_command();
    break;
```

除了各阶段独立计时、任一阶段未超阈值就不会触发慢日志外，两种协议在隐式事务提交与计时的先后顺序上也不同：

- 简单查询协议：隐式提交在调用 `check_log_duration()` 之前完成，提交阶段的 WAL 刷盘与同步复制等待会计入语句耗时。
- 扩展查询协议：普通 DML 在 Execute 结束时只推进命令计数便直接计时，隐式提交推迟到不计耗时的 Sync 消息中执行，提交阶段的 WAL 刷盘与同步复制等待不会被计入语句耗时。

## 绑定参数记录

使用扩展查询协议发送参数化 SQL（如 `SELECT * FROM orders WHERE id = $1`）时，日志里的 SQL 文本只包含 `$1`、`$2` 占位符。如果想把实际传入的参数值（如 `$1 = '42'`）一并打印出来，PostgreSQL 按正常日志与报错日志拆成了两个参数（均按字节截断，`-1` 完整打印，`0` 不打印）：

- `log_parameter_max_length`：控制正常语句日志和慢查询日志中是否打印绑定参数。
- `log_parameter_max_length_on_error`：控制查询报错日志中是否打印绑定参数，允许普通用户会话级设置。

之所以要拆成两个参数，是因为把内存里的参数值转成可读文本的时机在两条路径上截然不同：

- 正常日志路径是按需转换。只有当一条 SQL 确定命中日志条件、准备写日志时，才由 `errdetail_params()` 现场把参数转成字符串，未记日志的查询不会有开销。
- 报错日志路径必须提前转换。查询中途抛错后，事务可能已处于异常中止态，此时再调用数据类型的输出函数（可能访问系统表或解压 TOAST）并不安全。因此只要开启了 `log_parameter_max_length_on_error`，内核就必须在每次 Bind 时提前把参数拼装成字符串存下来，等后续真发生报错时再由 `ParamsErrorCallback()` 直接输出；开启后每次 Bind 无论最终是否报错都要承担预先转换和内存分配开销，线上建议设为有界字节数（如 `128` 或 `256`）而非 `-1`：

```c
/* 正常路径 - src/backend/tcop/postgres.c: errdetail_params() */
static int
errdetail_params(ParamListInfo params)
{
    if (params && params->numParams > 0 && log_parameter_max_length != 0)
    {
        char *str = BuildParamLogString(params, NULL, log_parameter_max_length);
        if (str && str[0] != '\0')
            errdetail("Parameters: %s", str);
    }
    return 0;
}

/* 报错路径 - src/backend/tcop/postgres.c: exec_bind_message() */
if (log_parameter_max_length_on_error != 0)
    params->paramValuesStr =
        BuildParamLogString(params, knownTextValues,
                            log_parameter_max_length_on_error);

/* src/backend/nodes/params.c: ParamsErrorCallback() */
if (data->portalName && data->portalName[0] != '\0')
    errcontext("portal \"%s\" with parameters: %s",
               data->portalName, data->params->paramValuesStr);
else
    errcontext("unnamed portal with parameters: %s",
               data->params->paramValuesStr);
```

## 报错现场记录

### 报错语句

SQL 执行过程中抛出错误（如语法错误、约束冲突、语句执行超时等）时，不会走正常结束后的 `check_log_duration()`，而报错日志本身只打印错误原因，不包含触发错误的 SQL。

`log_min_error_statement` 用于控制：当服务端日志消息的级别达到或高于该阈值，且当前进程正在执行 SQL 时，是否在日志后额外附带一行 `STATEMENT: <sql>` 输出对应的语句，默认为 `error`，即日志级别达到或高于 `ERROR` 时，除了报错信息以外，还会把相应的 SQL 也打印出来：

```c
/* src/backend/utils/error/elog.c: check_log_of_query() */
bool
check_log_of_query(ErrorData *edata)
{
    if (!is_log_level_output(edata->elevel, log_min_error_statement))
        return false;

    if (edata->hide_stmt)
        return false;

    if (debug_query_string == NULL)
        return false;

    return true;
}

/* src/backend/utils/error/elog.c: send_message_to_server_log() */
if (check_log_of_query(edata))
{
    log_line_prefix(&buf, edata);
    appendStringInfoString(&buf, _("STATEMENT:  "));
    append_with_tabs(&buf, debug_query_string);
    appendStringInfoChar(&buf, '\n');
}
```

### 报错详细度

一条服务端日志除了主信息外，还可能附带多行诊断字段。`log_error_verbosity` 控制服务端日志输出哪些附属字段：

- `terse`：只输出主信息，裁剪掉下面所有附属字段。
- `default`：补充 `DETAIL`（详细原因）、`HINT`（排查建议）、`QUERY`（内部执行的 SQL）、`CONTEXT`（调用上下文）以及 `BACKTRACE`（内核调用栈）。
- `verbose`：在 `default` 基础上，在主信息前增加 SQLSTATE 错误码，并追加 `LOCATION`（抛出日志的 C 函数名、源文件名与行号）。

```c
/* src/backend/utils/error/elog.c: send_message_to_server_log() */
if (Log_error_verbosity >= PGERROR_VERBOSE)
    appendStringInfo(&buf, "%s: ", unpack_sql_state(edata->sqlerrcode));

/* ... message ... */

if (Log_error_verbosity >= PGERROR_DEFAULT)
{
    /* 依次输出 DETAIL / HINT / QUERY / CONTEXT */
    /* ... */
    if (Log_error_verbosity >= PGERROR_VERBOSE)
    {
        if (edata->funcname && edata->filename)
            appendStringInfo(&buf, _("LOCATION:  %s, %s:%d\n"),
                             edata->funcname, edata->filename, edata->lineno);
    }
    if (edata->backtrace)
    {
        log_line_prefix(&buf, edata);
        appendStringInfoString(&buf, _("BACKTRACE:  "));
        append_with_tabs(&buf, edata->backtrace);
        appendStringInfoChar(&buf, '\n');
    }
}
```

### 内核调用栈

即使开启了 `log_error_verbosity = 'verbose'`，`LOCATION:` 也只能看到打印日志时的那个 C 函数，看不到当时的函数调用栈。

`backtrace_functions` 接受逗号分隔的 C 函数名列表（精确匹配，不支持 `*` 通配符）。每当内核在 `errfinish()` 处理日志时，会拿直接打印该日志的 C 函数名去匹配这个列表；命中后便尝试采集当前的 C 调用栈，输出到日志的 `BACKTRACE:` 字段中：

```c
/* src/backend/utils/error/elog.c: errfinish() */
if (!edata->backtrace &&
    edata->funcname &&
    backtrace_functions &&
    matches_backtrace_functions(edata->funcname))
    set_backtrace(edata, 2);
```

## 专项故障事件日志

除 SQL 语句与通用报错现场外，PostgreSQL 还为锁、后台维护、连接和复制等专项事件提供了独立参数，用于按需记录对应对象的运行状态：

- `log_lock_waits`：记录查询因等待锁而阻塞的过程及持锁、等锁进程信息。
- `log_lock_failures`：记录 `SELECT ... NOWAIT` 获取行锁失败时的详细信息及持锁进程信息。
- `log_recovery_conflict_waits`：记录只读备库回放 WAL 时，因锁、快照或 buffer pin 与只读查询发生恢复冲突而等待的事件。
- `log_autovacuum_min_duration`：记录 autovacuum 的执行情况及页面、dead tuple、buffer 与 WAL 统计。
- `log_autoanalyze_min_duration`：记录 autoanalyze 的执行情况。
- `log_temp_files`：记录超出工作内存后落盘的临时文件。
- `log_checkpoints`：记录每次 checkpoint 与 restartpoint 的开始、结束、触发原因及写盘与刷盘统计。
- `log_startup_progress_interval`：记录实例 crash recovery 回放 WAL 或启动同步数据目录期间的阶段性进度。
- `log_connections`：记录客户端建立连接过程，可按需组合开启：收到连接、认证、授权、建连耗时（总耗时 + fork + 认证耗时）。
- `log_disconnections`：记录客户端会话断开事件及整个会话的存活时长。
- `log_hostname`：在连接日志中对客户端 IP 做反向 DNS 解析并记录主机名。
- `log_replication_commands`：记录 walsender 收到的流复制与逻辑复制协议命令（如创建复制槽、启动复制）。

## 参考资料

- [PostgreSQL 19 Documentation - Error Reporting and Logging](https://www.postgresql.org/docs/19/runtime-config-logging.html)
- [PostgreSQL 19 Documentation - Developer Options (`backtrace_functions`)](https://www.postgresql.org/docs/19/runtime-config-developer.html)
