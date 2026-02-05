# CS614 Project Proposal: Performance vs. Integrity - Analyzing and Optimizing Ext4 Ordered-Mode Journaling

## 1. Project Overview

### 1.1 Theme
**Analyzing and Optimizing the Ext4 Consistency Mechanism**

### 1.2 Project Title
**Performance vs. Integrity: Benchmarking and Tuning Ext4 Journaling Modes Under Multiple Load Conditions**

### 1.3 Objective
Quantify the "cost of consistency" (performance overhead) in Ext4's journaling mechanism and identify optimization opportunities in the **ordered mode** (default mode globally used). The goal is to:
1. Understand the internals of JBD2 (Journaling Block Device 2) and Ext4 journaling
2. Benchmark all three journaling modes under various workloads
3. Identify and implement concrete optimizations
4. Provide measurable proof of improvement

---

## 2. Background: Understanding Ext4 Journaling

### 2.1 What is Journaling?
Journaling is a technique that ensures filesystem consistency after crashes. Before making changes to the actual filesystem, changes are first recorded in a **journal** (a dedicated area on disk). If a crash occurs, the journal can be "replayed" to complete or roll back partially written operations.

### 2.2 The Three Journaling Modes

| Mode | Mount Option | What Gets Journaled | Performance | Safety |
|------|-------------|---------------------|-------------|--------|
| **Journal** | `data=journal` | Both data and metadata | Slowest | Highest |
| **Ordered** | `data=ordered` (default) | Only metadata; data written before metadata | Medium | Medium |
| **Writeback** | `data=writeback` | Only metadata; no ordering guarantee | Fastest | Lowest |

### 2.3 Key Insight: Ordered Mode Trade-offs
In **ordered mode**, data blocks must be flushed to disk **before** the corresponding metadata transaction commits. This provides a good balance between performance and safety, but introduces latency during commit operations due to:
- Waiting for data buffers to be written
- Barrier operations (flush commands to disk)
- Synchronization between file data and journal

---

## 3. Codebase Structure

### 3.1 Key Source Files

#### JBD2 Layer (`fs/jbd2/`)
| File | Lines | Purpose |
|------|-------|---------|
| [journal.c](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/jbd2/journal.c) | 3201 | Core journal management, kjournald2 daemon |
| [transaction.c](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/jbd2/transaction.c) | 2783 | Handle management, transaction lifecycle |
| [commit.c](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/jbd2/commit.c) | 1201 | **Primary commit function** - critical for optimization |
| [checkpoint.c](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/jbd2/checkpoint.c) | 809 | Reclaim journal space after data is safely on disk |
| [recovery.c](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/jbd2/recovery.c) | ~600 | Journal replay after crash |
| [revoke.c](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/jbd2/revoke.c) | ~550 | Revoke records for freed blocks |

#### Ext4 Layer (`fs/ext4/`)
| File | Lines | Purpose |
|------|-------|---------|
| [ext4_jbd2.c](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/ext4/ext4_jbd2.c) | 392 | Ext4-JBD2 integration wrappers |
| [ext4_jbd2.h](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/ext4/ext4_jbd2.h) | 517 | Journaling mode helpers, handle types |
| [fsync.c](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/ext4/fsync.c) | 188 | fsync implementation - **triggers commit** |
| [fast_commit.c](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/ext4/fast_commit.c) | 2319 | Fast commit optimization |
| [super.c](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/ext4/super.c) | 7310 | Mount options, filesystem initialization |
| [inode.c](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/ext4/inode.c) | ~5000 | Data/metadata block mapping |

#### Header Files
| File | Purpose |
|------|---------|
| [include/linux/jbd2.h](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/include/linux/jbd2.h) | Core JBD2 structures (journal_t, transaction_t, handle_t) |
| [fs/ext4/ext4.h](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/ext4/ext4.h) | Ext4 mount flags, inode structures |

### 3.2 Key Mount Options (from `ext4.h:1219-1222`)
```c
#define EXT4_MOUNT_DATA_FLAGS       0x00C00  /* Mode for data writes */
#define EXT4_MOUNT_JOURNAL_DATA     0x00400  /* Write data to journal */
#define EXT4_MOUNT_ORDERED_DATA     0x00800  /* Flush data before commit */
#define EXT4_MOUNT_WRITEBACK_DATA   0x00C00  /* No data ordering */
```

### 3.3 Transaction State Machine (from `jbd2.h:576-586`)
```
T_RUNNING → T_LOCKED → T_SWITCH → T_FLUSH → T_COMMIT → T_COMMIT_DFLUSH → T_COMMIT_JFLUSH → T_COMMIT_CALLBACK → T_FINISHED
```

---

## 4. Operations That Trigger Force Commits

Understanding what triggers journal commits is crucial for optimization:

| Operation | Trigger Point | Code Location |
|-----------|--------------|---------------|
| **fsync()** | `ext4_sync_file()` calls `ext4_fc_commit()` or `ext4_force_commit()` | [fsync.c:118-187](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/ext4/fsync.c#L118-L187) |
| **fdatasync()** | Same as fsync, but uses `i_datasync_tid` instead of `i_sync_tid` | [fsync.c:109](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/ext4/fsync.c#L109) |
| **O_SYNC writes** | Sets `h_sync` flag on handle, forces commit on stop | [ext4_jbd2.h:280-284](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/ext4/ext4_jbd2.h#L280-L284) |
| **Journal space pressure** | `__jbd2_log_wait_for_space()` forces checkpoint | [checkpoint.c:94](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/jbd2/checkpoint.c#L94) |
| **Commit timer expiry** | Default 5 seconds, `j_commit_interval` | [jbd2.h:1116](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/include/linux/jbd2.h#L1116) |
| **umount** | Forces commit and checkpoint | super.c |

---

## 5. Available Statistics and Tracepoints

### 5.1 Transaction Run Statistics (`jbd2.h:731-742`)
```c
struct transaction_run_stats_s {
    unsigned long rs_wait;            /* Time waiting for transaction */
    unsigned long rs_request_delay;   /* Delay from request to start */
    unsigned long rs_running;         /* Time in running state */
    unsigned long rs_locked;          /* Time in locked state */
    unsigned long rs_flushing;        /* Time flushing data */
    unsigned long rs_logging;         /* Time writing to journal */
    __u32 rs_handle_count;            /* Number of handles */
    __u32 rs_blocks;                  /* Number of blocks */
    __u32 rs_blocks_logged;           /* Blocks actually logged */
};
```

### 5.2 JBD2 Tracepoints ([include/trace/events/jbd2.h](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/include/trace/events/jbd2.h))
- `jbd2_start_commit` - Transaction commit started
- `jbd2_commit_locking` - Entered locking phase
- `jbd2_commit_flushing` - Started flushing data
- `jbd2_commit_logging` - Started logging to journal
- `jbd2_end_commit` - Commit completed
- `jbd2_run_stats` - Per-transaction statistics
- `jbd2_checkpoint_stats` - Checkpoint statistics
- `jbd2_handle_stats` - Per-handle statistics

### 5.3 Procfs Statistics
```bash
# Available at runtime
cat /proc/fs/jbd2/<device>/info
cat /proc/fs/jbd2/<device>/history
```

---

## 6. Concrete Project Milestones

### Phase 1: Learning & Environment Setup (Weeks 1-3)
| Task | Deliverable | Owner |
|------|-------------|-------|
| Set up kernel development environment | VM with custom kernel | Member 1 |
| Study JBD2 commit path in detail | Code walkthrough document | Member 2 |
| Study Ext4-JBD2 integration | Integration diagram | Member 3 |
| Learn fio and perf tools | Benchmark script templates | Member 4 |

### Phase 2: Baseline Benchmarking (Weeks 4-6)
| Task | Deliverable | Owner |
|------|-------------|-------|
| Design benchmark workloads | Test matrix document | All |
| Benchmark all 3 journaling modes | Baseline performance data | All |
| Collect tracepoint data | Latency breakdown analysis | Member 1-2 |
| Collect perf counters | CPU/cache analysis | Member 3-4 |

### Phase 3: Analysis & Optimization Selection (Weeks 7-9)
| Task | Deliverable | Owner |
|------|-------------|-------|
| Analyze bottlenecks in ordered mode | Bottleneck report | All |
| Select optimization target | Optimization proposal | All |
| Prototype optimization | Kernel patch | Member 1-2 |
| Design verification tests | Test plan | Member 3-4 |

### Phase 4: Implementation & Validation (Weeks 10-13)
| Task | Deliverable | Owner |
|------|-------------|-------|
| Implement optimization | Clean kernel patch | Member 1-2 |
| Run benchmarks with optimization | Comparison data | Member 3-4 |
| Write final report | Project report | All |
| Prepare presentation | Slides + demo | All |

---

## 7. Potential Optimization Opportunities

Based on code analysis, here are concrete optimization targets:

### 7.1 Fast Commit Enhancement (Recommended - High Impact)
**Location**: [fast_commit.c](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/ext4/fast_commit.c)

Fast commits (introduced in kernel 5.10) allow lightweight fsync operations. Currently:
- Limited to specific operations (see ineligible cases at line 333-361)
- Not enabled by default

**Optimization Ideas**:
1. Extend fast commit to cover more operations
2. Reduce cases that fall back to full commit
3. Parallelize fast commit with data writeback

### 7.2 Commit Batching Optimization
**Location**: [jbd2.h:1183-1197](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/include/linux/jbd2.h#L1183-L1197)

```c
u32 j_min_batch_time;  /* Min wait for batching (microseconds) */
u32 j_max_batch_time;  /* Max wait for batching */
```

**Optimization Ideas**:
1. Dynamic batch time adjustment based on workload
2. Adaptive commit coalescing under high concurrency

### 7.3 Data Writeback Ordering Optimization
**Location**: [commit.c:233-268](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/jbd2/commit.c#L233-L268) - `journal_submit_data_buffers()`

In ordered mode, data must be written before metadata commits. The current implementation:
1. Submits all inode data buffers sequentially
2. Waits for all to complete

**Optimization Ideas**:
1. Parallel data submission across multiple inodes
2. Early barrier submission
3. Reduce lock contention in `j_list_lock`

### 7.4 Checkpoint Efficiency
**Location**: [checkpoint.c:190-362](file:///home/lkp-ubuntu/Downloads/linux-6.1.4/fs/jbd2/checkpoint.c#L190-L362) - `jbd2_log_do_checkpoint()`

**Optimization Ideas**:
1. Background checkpoint preemption
2. Smarter checkpoint buffer selection
3. Reduce checkpoint-induced commit delays

---

## 8. Verification Methodology

### 8.1 Benchmarking Tools
| Tool | Purpose | Command |
|------|---------|---------|
| **fio** | I/O workload generation | `fio --name=test --rw=randwrite --sync=1 --numjobs=8 --size=1G` |
| **fs_mark** | Metadata-heavy workloads | `fs_mark -d /mnt/test -n 10000 -s 4096` |
| **perf** | CPU profiling | `perf record -g -a -- sleep 10` |
| **trace-cmd** | Tracepoint recording | `trace-cmd record -e jbd2 -e ext4` |
| **blktrace** | Block layer tracing | `blktrace -d /dev/sda` |

### 8.2 Key Metrics to Measure
| Metric | Description | Tool |
|--------|-------------|------|
| Throughput (IOPS) | Operations per second | fio |
| Latency (P50, P99) | Time per operation | fio |
| Commit time breakdown | Time in each commit phase | tracepoints |
| CPU utilization | Kernel vs user time | perf |
| Journal space usage | Efficiency of journal allocation | procfs |

### 8.3 Test Workloads
| Workload | Description | Represents |
|----------|-------------|------------|
| Sequential sync writes | `fsync` after each write | Database logging |
| Random sync writes | Random `O_SYNC` writes | OLTP database |
| Metadata storm | Create/delete many small files | Build system, git |
| Large file streaming | Sequential non-sync writes | Video recording |
| Mixed read/write | 70% read, 30% write | General server |

### 8.4 Experimental Setup
```bash
# Mount with specific journaling mode
mount -t ext4 -o data=ordered /dev/sdb1 /mnt/test

# Run fio benchmark
fio --name=ordered_test \
    --directory=/mnt/test \
    --rw=randwrite \
    --bs=4k \
    --size=1G \
    --numjobs=8 \
    --sync=1 \
    --runtime=60 \
    --time_based \
    --group_reporting

# Collect traces
trace-cmd record -e jbd2:jbd2_run_stats &
# ... run benchmark ...
trace-cmd stop
trace-cmd report
```

---

## 9. Expected Deliverables

1. **Codebase Documentation**: Detailed walkthrough of JBD2/Ext4 journaling
2. **Baseline Benchmark Report**: Performance comparison of all 3 modes
3. **Bottleneck Analysis**: Identification of latency sources in ordered mode
4. **Optimization Patch**: Kernel patch with concrete improvement
5. **Validation Report**: Before/after performance comparison
6. **Final Presentation**: Summary of findings and contribution

---

## 10. Risk Assessment

| Risk | Mitigation |
|------|------------|
| Kernel development complexity | Start with smaller changes, use QEMU for testing |
| Benchmark variability | Multiple runs, statistical analysis |
| Optimization doesn't help | Have backup optimization targets |
| Time constraints | Prioritize benchmarking even if optimization is incomplete |

---

## 11. Resources

### 11.1 Documentation
- [Ext4 Disk Layout](https://ext4.wiki.kernel.org/index.php/Ext4_Disk_Layout)
- [Journaling in Ext4](https://www.kernel.org/doc/html/latest/filesystems/ext4/journal.html)
- [JBD2 Design](https://www.kernel.org/doc/html/latest/filesystems/journalling.html)

### 11.2 Tools Setup
```bash
# Install benchmarking tools
sudo apt install fio fs-mark blktrace trace-cmd linux-tools-common

# Build custom kernel
make menuconfig  # Enable CONFIG_JBD2_DEBUG, CONFIG_EXT4_DEBUG
make -j$(nproc)
```

### 11.3 Kernel Configuration for Debugging
```
CONFIG_JBD2_DEBUG=y
CONFIG_EXT4_DEBUG=y
CONFIG_FTRACE=y
CONFIG_FUNCTION_TRACER=y
```