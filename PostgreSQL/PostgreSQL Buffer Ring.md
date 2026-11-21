# PostgreSQL - Buffer Ring

Created by: Mr Dk.

Co-authored by: GPT-6.2 Sol

2026 / 11 / 17 18:26

---

## 背景

在有热点数据的 OLTP 负载中，核心事务会反复访问同一批索引页和堆页，这些页通常已经在 buffer pool 里缓存。与此同时，同一个 PostgreSQL 上又可能执行大表顺序扫描、数据导入或 VACUUM，这些批量操作通常需要读写很多页，也要从 buffer pool 中分配 buffer，其中大部分页处理完就暂时用不上了。如果这些批量操作每次分配 buffer 都从整个 buffer pool 中选，就非常可能把热点查询常用的页挤出去，造成缓存污染。等热点查询再次访问被逐出的页时，就得重新把它们换入 buffer pool，读写时延都会受到影响。

PostgreSQL 引入了 buffer ring 来解决这个问题。环里记着一组 buffer 的编号，批量操作需要分配 buffer 时，先尝试在环里复用。

1. 顺序扫描：需要读很多页，但同时用到的只有正在处理的页和预读的页。用完的干净 buffer 可以用于读后面的页。
2. 批量导入：COPY FROM 会接连写满一批页面，写完的 buffer 可以给后面的写入复用，但复用前需要写回脏页，必要时还得先刷 WAL。
3. VACUUM：扫描的页面中，有些页面只需检查无需修改，有些会因清理或冻结而变为脏页。处理完一页，通常就可以把用过的 buffer 交给后面的页复用。复用前同样需要先回写脏页，必要时先刷 WAL。

本文基于 PostgreSQL 19 浅析 buffer ring 的实现方法和上述几种场景下的处理策略区别，以及 direct I/O 模式下的一些设计思考。

## Buffer Ring 的数据结构

Buffer ring 的数据结构表示为 `BufferAccessStrategyData`，被 backend 进程放在私有内存里。这个结构记录了 buffer 编号和环的当前使用位置。

```c
typedef struct BufferAccessStrategyData
{
    BufferAccessStrategyType btype;
    int         nbuffers;
    int         current;
    Buffer      buffers[FLEXIBLE_ARRAY_MEMBER];
} BufferAccessStrategyData;
```

不同的场景下，定义了不同的 buffer ring 默认大小：

```c
typedef enum BufferAccessStrategyType
{
    BAS_NORMAL,                 /* Normal random access */
    BAS_BULKREAD,               /* Large read-only scan (hint bit updates are
                                 * ok) */
    BAS_BULKWRITE,              /* Large multi-block write (e.g. COPY IN) */
    BAS_VACUUM,                 /* VACUUM */
} BufferAccessStrategyType;
```

- `BAS_NORMAL` 用于普通访问，直接走默认替换策略。
- `BAS_BULKREAD` 以 256 kB 为基准，为 `io_combine_limit` × `effective_io_concurrency` 个预读块留空间。追加量受 backend 的 pin 预算限制。
- `BAS_BULKWRITE` 默认 16 MB。槽位多一些，导入进程就能多写几页再绕回同一个槽位。这给 WAL writer 批量刷 WAL 和后台进程提前写回脏页留出了时间。轮到复用时，如果旧页已经写回，导入进程就能节省刷脏的等待开销。
- `BAS_VACUUM` 默认 2 MB。调大 VACUUM 的 ring 后，可以先处理几页再复用最早用过的 buffer，一次 WAL 刷盘也有机会覆盖多页修改。

请求容量按块大小换算成槽位数。单个 ring 的槽位数最多是 buffer pool 中 buffer 总数的八分之一。新建 ring 时槽位都是空的，等分配 buffer 时再填入编号。

调用方在后续读页面或扩展表时，把已经建好的 buffer ring 传给 Buffer Manager。需要分配 buffer 时，Buffer Manager 会接着试环里的下一个槽位，看看能不能复用里面记录的 buffer。

## 查找与分配 Buffer

访问一个已有页面时，Buffer Manager 先查共享映射表。查到映射就 pin 住已经分配给这个页面的 buffer。普通访问策略会累加使用计数，让常用的页面升级为热点页。使用 buffer ring 策略访问时，只有使用计数为 0 时才会把它提高到 1。因此，批量访问过的页面比热点页更容易在后续的选择中被淘汰。

```c
/* PinBuffer(), when acquiring a new shared pin */
/* BAS_NORMAL (default strategy) */
if (strategy == NULL)
{
    if (BUF_STATE_GET_USAGECOUNT(buf_state) < BM_MAX_USAGE_COUNT)
        buf_state += BUF_USAGECOUNT_ONE;
}
else
{
    if (BUF_STATE_GET_USAGECOUNT(buf_state) == 0)
        buf_state += BUF_USAGECOUNT_ONE;
}
```

查不到映射，或者需要用新页面来扩展表时，Buffer Manager 要选一个 buffer 来装目标页。默认策略直接走 Clock Sweep；而带有 buffer ring 的策略则优先从环里找候选。

## 从 Buffer Ring 复用 Buffer

从 buffer ring 里获取下一个 buffer 使用时，首先尝试下一个槽位或绕回：比如 ring 有 16 个槽位，上次用到槽位 15，这次就绕回槽位 0。

```c
/* GetBufferFromRing() */
/* Advance to next ring slot */
if (++strategy->current >= strategy->nbuffers)
    strategy->current = 0;

bufnum = strategy->buffers[strategy->current];
if (bufnum == InvalidBuffer)
    return NULL;

buf = GetBufferDescriptor(bufnum - 1);
```

槽位里有编号时，先检查对应的 buffer。如果 buffer 已经被 pin 住，或使用计数较高，则跳过这个 buffer，因为里面的页可能还会被访问。通过检查后，就尝试 pin 住这个 buffer。

```c
/* GetBufferFromRing() */
old_buf_state = pg_atomic_read_u64(&buf->state);
for (;;)
{
    local_buf_state = old_buf_state;

    if (BUF_STATE_GET_REFCOUNT(local_buf_state) != 0
        || BUF_STATE_GET_USAGECOUNT(local_buf_state) > 1)
        break;

    /* See equivalent code in PinBuffer() */
    if (unlikely(local_buf_state & BM_LOCKED))
    {
        old_buf_state = WaitBufHdrUnlocked(buf);
        continue;
    }

    /* pin the buffer if the CAS succeeds */
    local_buf_state += BUF_REFCOUNT_ONE;

    if (pg_atomic_compare_exchange_u64(&buf->state, &old_buf_state,
                                       local_buf_state))
    {
        *buf_state = local_buf_state;

        TrackNewBufferPin(BufferDescriptorGetBuffer(buf));
        return buf;
    }
}

return NULL;
```

如果 buffer ring 的槽位是空的，或者里面的 buffer 没通过检查，就从整个 buffer pool 里选一个新的 buffer，再用选到的编号更新槽位。否则后续将开始尝试复用这个已有的 buffer。

```c
/* StrategyGetBuffer() */
*from_ring = false;

if (strategy != NULL)
{
    buf = GetBufferFromRing(strategy, buf_state);
    if (buf != NULL)
    {
        *from_ring = true;
        return buf;
    }
}
```

## 用 Clock Sweep 选 Buffer 并填槽

全局分配用 Clock Sweep 算法从整个 buffer pool 选 buffer。扫描时，逐步降低未被 pin 的 buffer 的使用计数，直到找到一个未被 pin 且计数已经归零的 buffer 并 pin 住它。

如果带有 buffer ring 的策略，则会把选到的 buffer 编号写进刚才试过的槽位，覆盖里面原有的编号。

```c
/* StrategyGetBuffer() */
/* Use the "clock sweep" algorithm to find a free buffer */
trycounter = NBuffers;
for (;;)
{
    uint64      old_buf_state;
    uint64      local_buf_state;

    buf = GetBufferDescriptor(ClockSweepTick());

    old_buf_state = pg_atomic_read_u64(&buf->state);
    for (;;)
    {
        local_buf_state = old_buf_state;

        if (BUF_STATE_GET_REFCOUNT(local_buf_state) != 0)
        {
            /* ... still pinned */
            break;
        }

        /* ... header locked */

        if (BUF_STATE_GET_USAGECOUNT(local_buf_state) != 0)
        {
            local_buf_state -= BUF_USAGECOUNT_ONE;

            if (pg_atomic_compare_exchange_u64(&buf->state, &old_buf_state,
                                               local_buf_state))
            {
                trycounter = NBuffers;
                break;
            }
        }
        else
        {
            /* pin the buffer if the CAS succeeds */
            local_buf_state += BUF_REFCOUNT_ONE;

            if (pg_atomic_compare_exchange_u64(&buf->state, &old_buf_state,
                                               local_buf_state))
            {
                /* Found a usable buffer */
                if (strategy != NULL)
                    AddBufferToRing(strategy, buf);
                *buf_state = local_buf_state;

                TrackNewBufferPin(BufferDescriptorGetBuffer(buf));

                return buf;
            }
        }
    }
}

static void
AddBufferToRing(BufferAccessStrategy strategy, BufferDesc *buf)
{
    strategy->buffers[strategy->current] = BufferDescriptorGetBuffer(buf);
}
```

## 复用 buffer 并绑定新页

如果从 buffer ring 里选到了 buffer，在换入新页之前，还要看里面的旧页要不要写回。干净页可以跳过这一步。碰到脏页，就先试着拿页面内容锁：

- 拿不到锁时，释放当前 buffer 的 pin，并尝试下一个槽位的 buffer。等 buffer ring 绕回这里时，还可以再次尝试这个 buffer。
- 能拿到锁，则具备刷脏页的前提。

```c
/* GetVictimBuffer() */
again:
    buf_hdr = StrategyGetBuffer(strategy, &buf_state, &from_ring);
    buf = BufferDescriptorGetBuffer(buf_hdr);

    /*
     * We shouldn't have any other pins for this buffer.
     */
    CheckBufferIsPinnedOnce(buf);

    if (buf_state & BM_DIRTY)
    {
        Assert(buf_state & BM_TAG_VALID);
        Assert(buf_state & BM_VALID);

        if (!BufferLockConditional(buf, buf_hdr, BUFFER_LOCK_SHARE_EXCLUSIVE))
        {
            UnpinBuffer(buf_hdr);
            goto again;
        }

        if (strategy && from_ring &&
            buf_state & BM_PERMANENT &&
            XLogNeedsFlush(BufferGetLSN(buf_hdr)) &&
            StrategyRejectBuffer(strategy, buf_hdr, from_ring))
        {
            UnlockReleaseBuffer(buf);
            goto again;
        }

        /* OK, do the I/O */
        FlushBuffer(buf_hdr, NULL, IOOBJECT_RELATION, io_context);
        LockBuffer(buf, BUFFER_LOCK_UNLOCK);

        ScheduleBufferTagForWriteback(&BackendWritebackContext, io_context,
                                      &buf_hdr->tag);
    }

    /* ... */

    if ((buf_state & BM_TAG_VALID) && !InvalidateVictimBuffer(buf_hdr))
    {
        UnpinBuffer(buf_hdr);
        goto again;
    }
```

对于批量读的 `BAS_BULKREAD` 策略，在刷脏页之前有个特殊处理。如果从 buffer ring 中选到一个脏页，在刷脏前还需要等待刷 WAL，就清空这个 buffer ring 槽位，将这个 buffer 从 buffer ring 中踢出去，然后释放这个 buffer 的内容锁和 pin，再试下一个槽位。等 ring 绕回空槽，就从整个 buffer pool 里重新选一个 buffer 补回。这个处理可以避免批量读取被刷 WAL 阻塞。

```c
bool
StrategyRejectBuffer(BufferAccessStrategy strategy, BufferDesc *buf, bool from_ring)
{
    /* We only do this in bulkread mode */
    if (strategy->btype != BAS_BULKREAD)
        return false;

    /* Don't muck with behavior of normal buffer-replacement strategy */
    if (!from_ring ||
        strategy->buffers[strategy->current] != BufferDescriptorGetBuffer(buf))
        return false;

    /*
     * Remove the dirty buffer from the ring; necessary to prevent infinite
     * loop if all ring members are dirty.
     */
    strategy->buffers[strategy->current] = InvalidBuffer;

    return true;
}
```

最终，进入到了修改这个 buffer 映射的环节。换入新页之前，如果这个 buffer 还有旧页的映射，就得先删掉共享映射表里的这条记录。

删除前还要再检查一次。如果其他 backend 又 pin 住了这个 buffer，或者旧页又变脏了，就还需要重新选一个 buffer。

```c
/* InvalidateVictimBuffer() */
LWLockAcquire(partition_lock, LW_EXCLUSIVE);

/* lock the buffer header */
buf_state = LockBufHdr(buf_hdr);

/* ... */

if (BUF_STATE_GET_REFCOUNT(buf_state) != 1 || (buf_state & BM_DIRTY))
{
    Assert(BUF_STATE_GET_REFCOUNT(buf_state) > 0);

    UnlockBufHdr(buf_hdr);
    LWLockRelease(partition_lock);

    return false;
}

/* ... */

/* finally delete buffer from the buffer mapping table */
BufTableDelete(&tag, hash);
```

旧映射删除后，读页路径会在共享映射表里登记新页对应的 buffer，并更新这个 buffer 的页标识。

```c
/* BufferAlloc() */
victim_buffer = GetVictimBuffer(strategy, io_context);
victim_buf_hdr = GetBufferDescriptor(victim_buffer - 1);

LWLockAcquire(newPartitionLock, LW_EXCLUSIVE);
existing_buf_id = BufTableInsert(&newTag, newHash, victim_buf_hdr->buf_id);
if (existing_buf_id >= 0)
{
    /* ... */
    UnpinBuffer(victim_buf_hdr);
    /* ... */
    return existing_buf_hdr;
}

victim_buf_state = LockBufHdr(victim_buf_hdr);
/* ... */
victim_buf_hdr->tag = newTag;
/* ... */
set_bits |= BM_TAG_VALID | BUF_USAGECOUNT_ONE;
if (relpersistence == RELPERSISTENCE_PERMANENT || forkNum == INIT_FORKNUM)
    set_bits |= BM_PERMANENT;

UnlockBufHdrExt(victim_buf_hdr, victim_buf_state,
                set_bits, 0, 0);

LWLockRelease(newPartitionLock);

*foundPtr = false;

return victim_buf_hdr;

/* StartReadBuffersImpl() records the returned buffer as the read destination. */
```

新页的映射建好后，就可以发起 I/O 就把页面装进刚才为它登记的 buffer 中。

## 从统计信息看 Buffer Ring 的复用

`pg_stat_io` 把三种策略的统计记在 `bulkread`、`bulkwrite` 和 `vacuum` context 下。`reuses` 和 `evictions` 都只在选中的 buffer 原来装着有效页时计数。

- `reuses` 表示 buffer ring 中的 buffer 被复用。
- `evictions` 表示 buffer ring 中的 buffer 被新选中的 buffer 覆盖。

```sql
SELECT backend_type, context, hits, reads, writes, evictions, reuses
FROM pg_stat_io
WHERE object = 'relation'
  AND context IN ('bulkread', 'bulkwrite', 'vacuum')
ORDER BY backend_type, context;
```

## 对 Direct I/O 设计的思考

如果数据文件使用 direct I/O，读写会绕过 OS 的 page cache。对于 buffer ring 的容量和使用策略都会发生一定变化。

批量扫描原来可以借助 OS 预读，把后面要用到的页提前读进 page cache。Direct I/O 绕过这一层以后，如果等到用页时再发读请求，原本被 OS 预读掩盖的 I/O 等待就会落到扫描上。PostgreSQL 需要提前准备好 buffer 并通过异步 I/O 提前预读后面的页。比如目标读带宽是 128 MiB/s，读延时为 1 ms，那么两者相乘就是预计需要占用的 buffer ring 的空间下界，正在处理和已经读完还没处理的页也要留位置。当带宽上限较高时，可以通过 buffer ring 的容量和读延时反推出顺序扫描的预期带宽。

批量导入的场景有所不同。I/O 模型变为 direct I/O 后，刷脏页的时延会比原先高不少，因为原先刷脏可能只需复制回 OS page cache 即可完成。如果 buffer ring 回绕复用 buffer 时页面依旧是脏的，那么导入进程只能自行刷脏。因此，刷脏页的带宽会成为限制 buffer ring 性能的主导因素。单进程同步刷脏的带宽是有上限的，所以需要通过后台的异步刷脏和并行刷脏来提升刷脏带宽上限，PostgreSQL 目前暂未实现。其中，刷 WAL 的带宽又可能成为刷脏带宽的瓶颈。通常来说更大的 buffer ring 能够使刷 WAL 的 I/O 更容易被合并，从而提升整体的刷脏带宽。

VACUUM 既会大量读页面，又会在页面清理或冻结后产生脏页，更像是前两个场景的结合。较小的 buffer ring 会同时压制读写带宽，此时影响性能的决定因素就是 buffer ring 大小本身。当 buffer ring 的容量逐渐变大以后，读写 I/O 带宽和 VACUUM 进程的 on-CPU 利用率会同步上升，最终性能止步于这三者中的短板。如果读带宽或刷脏带宽先跟不上 VACUUM 的需求，那么最终 VACUUM 进程会被阻塞在 I/O 等待上；反之，VACUUM 性能会受制于单核 CPU 使用率上限或者锁。

## 参考资料

[PostgreSQL Source Code - bufmgr.h](https://github.com/postgres/postgres/blob/5c839a2a08b9b87a349be97371fac6c5a2873b10/src/include/storage/bufmgr.h)

[PostgreSQL Source Code - freelist.c](https://github.com/postgres/postgres/blob/5c839a2a08b9b87a349be97371fac6c5a2873b10/src/backend/storage/buffer/freelist.c)

[PostgreSQL Source Code - bufmgr.c](https://github.com/postgres/postgres/blob/5c839a2a08b9b87a349be97371fac6c5a2873b10/src/backend/storage/buffer/bufmgr.c)

[PostgreSQL Source Code - read_stream.c](https://github.com/postgres/postgres/blob/5c839a2a08b9b87a349be97371fac6c5a2873b10/src/backend/storage/aio/read_stream.c)

[PostgreSQL Documentation - vacuum_buffer_usage_limit](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-VACUUM-BUFFER-USAGE-LIMIT)

[PostgreSQL Documentation - pg_stat_io](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW)

[PostgreSQL Documentation - debug_io_direct](https://www.postgresql.org/docs/19/runtime-config-developer.html#GUC-DEBUG-IO-DIRECT)

[PostgreSQL Hackers - BAS_BULKREAD vs read stream](https://www.postgresql.org/message-id/lqwghabtu2ak4wknzycufqjm5ijnxhb4k73vzphlt2a3wsemcd@gtftg44kdim6)

[PostgreSQL Hackers - AIO / read stream heuristics adjustments for index prefetching](https://www.postgresql.org/message-id/f3xxfrkafjxpyqxywcxricxgyizjirfceychyxsgn7bwjp5eda@kwbduhy7tfmu)

[PostgreSQL Hackers - Checkpointer write combining (v16)](https://www.postgresql.org/message-id/CAAKRu_Z%2BGEgkHqQPajsy0ApDWYTvfmR5G6AjnE7mVcy1_00kxQ@mail.gmail.com)

[PostgreSQL Hackers - Checkpointer write combining (review)](https://www.postgresql.org/message-id/CAGRkXqRqJq%2B_wmyzbD5%2BHOQ4C4DPQ6f68d00qaVJzXHq5%2BiEbQ@mail.gmail.com)

[PostgreSQL CommitFest - Write Combining](https://commitfest.postgresql.org/patch/7171/)
