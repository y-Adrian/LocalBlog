---
contentType: article
showArticleMeta: true
date: 2026/10/23
---
## 0.1 Objectives

- Determine the wall-clock time and CPU time consumed at each stage of the static image inference pipeline.
- Understanding Data Flow: Where are buffers allocated? Are data passed between stages via copies or via pointers/physical addresses?
- Providing a basis for designing zero-copy data paths: Which copies remain, and where does the CPU-side overhead occur?

## 0.2 Basic information & preparation

> Board information:
> Milk-V Duo-S（SG2000）RISC-V (C906)
> 850MHz, about the frequency, you can see [[articles/practice on milkv-duo-s/About the frequency of Milk-V Duo S|About the frequency of Milk-V Duo S]]

The linux kernel on board (Milk-V Duo S) is built by myself, with `PERF_EVENTS`, `KPROBES`, `UPROBES`, `FREACE`, `DYNAMIC_FTRACE`, `FUNCTION_TRACER` open.

I changed the Linux Kernel config in `build/boards/cv181x/sg2000_milkv_duos_musl_riscv64_sd/linux/cvitek_sg2000_milkv_duos_musl_riscv64_sd_defconfig`:
```bash
CONFIG_PERF_EVENTS=y
CONFIG_KPROBES=y
CONFIG_UPROBES=y
CONFIG_FTRACE=y
CONFIG_FUNCTION_TRACER=y
CONFIG_FUNCTION_GRAPH_TRACER=y
CONFIG_DYNAMIC_FTRACE=y
CONFIG_FUNCTION_PROFILER=y
CONFIG_KPROBE_EVENTS=y
CONFIG_UPROBE_EVENTS=y
CONFIG_KALLSYMS_ALL=y
CONFIG_FRAME_POINTER=y
CONFIG_FTRACE_SYSCALLS=y
CONFIG_RISCV_BASE_PMU=y
```

Then I flashed the image file onto the board and boot it up.

```bash
[root@milkv-duo]/mnt/tpu/tpu-sdk# uname -a
Linux milkv-duo 5.10.4-tag- #28 PREEMPT Sat Oct 24 17:28:05 CST 2026 riscv64 GNU/Linux
```

Here is no perf tool in my `milkv-duos-musl-riscv64-sd.img` built by myself. So here I compile it:
```bash
# build perf
cd ~/pocket/duo-sdk
source build/cvisetup.sh          # 让 riscv64-unknown-linux-musl-gcc 进入 PATH
which riscv64-unknown-linux-musl-gcc

mkdir -p /tmp/perf-build
cd linux_5.10
make -C tools/perf O=/tmp/perf-build ARCH=riscv \
  CROSS_COMPILE=riscv64-unknown-linux-musl- \
  LDFLAGS=-static WERROR=0 \
  NO_LIBELF=1 NO_LIBUNWIND=1 NO_LIBBPF=1 NO_BACKTRACE=1 \
  NO_LIBPYTHON=1 NO_LIBPERL=1 NO_SLANG=1 NO_GTK2=1 NO_LIBNUMA=1 \
  NO_LIBAUDIT=1 NO_LIBCRYPTO=1 NO_ZLIB=1 NO_LZMA=1 NO_DEMANGLE=1 \
  NO_SDT=1 NO_JVMTI=1 NO_LIBBABELTRACE=1 NO_LIBCAP=1

file /tmp/perf-build/perf

# tranfer it to my board
[root@milkv-duo]/mnt/tpu/tpu-sdk# perf --version
perf version 5.10.4
```

## 0.3 What perf can see and can't see

A static-image inference pipeline looks roughly like this:
```bash
read file/decode -> preprocess(resize/normalize) -> copy into ION/VB -> TPU inference -> postprocess(NMS) -> output
   CPU + IO              CPU(or VPSS)     memcopy/flush      TPU runs,CPU waits                   CPU
```

There do have a PMU (Performance Monitor Unit) on Milk-V Duo S (C906).

## 0.4 Steps in detail

+ The board has a **single** big core, and perf sampling itself uses some CPU. Don't mix perf runs and timing runs in the same pass; do them separately.
+ When measuring only the post-decode pipeline for static image, keep reading and decoding outside the loop, otherwise they mask the preprocessing and inference shares.
+ Disable unnecessary `printf` calls in the sample. Serial output at 115200 baud is very slow and will inflate the "postprocess" time.

### 0.4.1 step 0: Make the measurement meaningful

+ **Run inference in a loop**. A single YOLOv5 run takes tens of milliseconds. which gives too few samples. Put the inference call in a loop, or write a small wrapper
+ **Exclude warm-up**. Model loading (reading the cvimodel, putting weights into ION) and the first inference are much slower than steady state. Time them separately and keep them out of the stady-state numbers.
+ **Keep the sampling rate modest**. `-F 499`  or `-F 999` is enough. A higher rate on a single slow core will distort the results.

```bash
# You need this command only if you are not a root user
echo -1 > /proc/sys/kernel/perf_event_paranoid
```

What will this command do?
> It will set a limitation on what non-privilege user can do with perf.
  2: ordinary users can only use perf to analyze in user space, not in kernel space
  1: ordinary users can not access CPU events
  0: ordinary users can not use original tracepoint
  -1: almost no restriction
  If you are user `root`,  you don't have to use this command

### 0.4.2 step 1: classify the bottleneck(perf stat)

```bash
perf stat -e cycles,task-clock,context-switches,cpu-migrations,page-faults \
./samples/samples_extra/bin/cvi_sample_detector_yolo_v5_fused_preprocess \
./yolov5n_int8_fuse.cvimodel \
./samples/samples_extra/data/dog.jpg \
yolov5n_out.jpg
```

Compare `task-clock` (time the CPU was busy) with `elapsed` (wall-clock time):

| Ratio                 | Meaning                                                | Next step                           |
| --------------------- | ------------------------------------------------------ | ----------------------------------- |
| task-clock≈elapsed    | CPU-bound: preprocessing, postprocessing, or copies    | Find hotspots with step2            |
| task-clock\<\<elapsed | Mostly waiting(TPU, IO, locks)                         | Use Step 3 for wall-clock breakdown |
| many page-faults      | First-touch memory, mmap, buffers allocated repeatedly | Check that buffers are reused       |
This is the output of my terminal:
```bash
 Performance counter stats for './samples/samples_extra/bin/cvi_sample_detector_yolo_v5_fused_preprocess ./yolov5n_int8_fuse.cvimodel ./samples/samples_extra/data/dog.jpg yolov5n_out.jpg':

         338906665      cycles                    #    0.850 GHz
            398.82 msec task-clock                #    0.918 CPUs utilized
                89      context-switches          #    0.223 K/sec
                 0      cpu-migrations            #    0.000 K/sec
              3211      page-faults               #    0.008 M/sec

       0.434304200 seconds time elapsed

       0.315344000 seconds user
       0.083825000 seconds sys
```

In my case: 
- `cycles`: 338906665 CPU cycles, 0.850 GHz (cycles/task-clock)
+ `task-clock`: 399ms = `user` 315ms + `sys` 84ms, it is the time that process runs on CPU
+ `elapsed`: 434ms is wall-clock time
+ `0.918 CPUs utilized` = 399/434, half of the time the process is not on the CPU
+ 89 `context-switches`: not much, which means it's not about frequent lock snatching or thread switching, but rather a few longer waits.
+ 0 `cpu-migrations`: single core, so there is no cpu migration
+ 3211 `page-faults`: approximately 12.5MB of pages were touched for the first time, coming from loading dynamic libraries such as OpenCV, model files, heap memory, and ION buffers.

### 0.4.3 step 2: CPU hotspot sampling

```bash
perf record -e cycles,cpu-clock -F 499 -a -o /tmp/perf.data -- \
./samples/samples_extra/bin/cvi_sample_detector_yolo_v5_fused_preprocess \
./yolov5n_int8_fuse.cvimodel \
./samples/samples_extra/data/dog.jpg \
yolov5n_out.jpg
perf report -i /tmp/perf.data --sort comm,dso,sym --stdio | head -60


perf record -e cpu-clock -F 499 -o /tmp/perf.data -- \
sh -c '
i=1; 
while [ "$i" -le 5 ]; do 
	echo "=== START $i/5 ==="; ./samples/samples_extra/bin/cvi_sample_detector_yolo_v5_fused_preprocess ./yolov5n_int8_fuse.cvimodel ./samples/samples_extra/data/dog.jpg yolov5n_out.jpg; 
rc=$?; 
echo "=== END $i/5 exit=$rc ==="; 
if [ "$rc" -ne 0 ]; then 
	exit "$rc"; 
fi; i=$((i + 1)); 
done
'
```

`-a` records system-wide, so you also see kernel threads and time spent in interrupts. Look for three kinds of symbols:
+ `memcpy`/`memset` (**libc**): musl on RISC-V usually uses the generic C implementation with no assembly optimization, so heavy coping stands out. In a zero-copy project, this share is exactly the "copies you haven't eliminated yet".
+ **Resize/color conversion/normalization loops**: if preprocessing runs on the CPU, this is usually the biggest CPU-side cost, and it is your justification for moving preprocessing to VPSS or the TPU.
+ **NMS and output decoding**: the postprocessing share. It is normally small. If it is large, your candidate-box threshold is probably too low. 

Here is my result:
```bash
# To display the perf.data header info, please use --header/--header-only options.
#
#
# Total Lost Samples: 0
#
# Samples: 403  of event 'cpu-clock'
# Event count (approx.): 807615224
#
# Overhead  Command          Shared Object                                 Symbol
# ........  ...............  ............................................  ...................................
#
    45.91%  kworker/0:1+eve  [kernel.kallsyms]                             [k] __delay
     1.99%  cvi_sample_dete  [kernel.kallsyms]                             [k] memset
     0.74%  cvi_sample_dete  [kernel.kallsyms]                             [k] get_page_from_freelist
     0.74%  cvi_sample_dete  [kernel.kallsyms]                             [k] handle_mm_fault
     0.74%  cvi_sample_dete  libopencv_core.so.3.2                         [.] 0x000000000014946c
     0.74%  cvi_sample_dete  libopencv_imgproc.so.3.2                      [.] 0x00000000000ec082
     0.50%  cvi_sample_dete  [kernel.kallsyms]                             [k] do_page_fault
     0.50%  cvi_sample_dete  [kernel.kallsyms]                             [k] kmap_atomic
     0.50%  cvi_sample_dete  [kernel.kallsyms]                             [k] pagevec_lru_move_fn
     0.50%  cvi_sample_dete  libc.so                                       [.] 0x0000000000016c0c
     0.50%  cvi_sample_dete  libopencv_imgcodecs.so.3.2                    [.] 0x000000000001f7e4
     0.50%  cvi_sample_dete  libopencv_imgcodecs.so.3.2                    [.] 0x000000000001f7e8
     0.50%  cvi_sample_dete  libopencv_imgcodecs.so.3.2                    [.] 0x000000000001f7f8
     0.50%  cvi_sample_dete  libopencv_imgcodecs.so.3.2                    [.] 0x0000000000052518
     0.50%  cvi_sample_dete  libopencv_imgcodecs.so.3.2                    [.] 0x000000000005260c
     0.50%  cvi_sample_dete  libopencv_imgcodecs.so.3.2                    [.] 0x0000000000058498
     0.50%  cvi_sample_dete  libopencv_imgcodecs.so.3.2                    [.] 0x00000000000584c0
     0.50%  cvi_sample_dete  libopencv_imgcodecs.so.3.2                    [.] 0x0000000000061906
     0.50%  cvi_sample_dete  libopencv_imgproc.so.3.2                      [.] 0x000000000004cf08
     0.50%  cvi_sample_dete  libopencv_imgproc.so.3.2                      [.] 0x00000000000ec3ac
     0.50%  cvi_sample_dete  libopencv_imgproc.so.3.2                      [.] 0x00000000000ec3b0
     0.50%  sleep            [kernel.kallsyms]                             [k] memcpy
     0.25%  S99user          [kernel.kallsyms]                             [k] atime_needs_update
     0.25%  S99user          [kernel.kallsyms]                             [k] generic_permission
     0.25%  S99user          [kernel.kallsyms]                             [k] lookup_fast
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] __add_to_page_cache_locked
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] __alloc_pages_nodemask
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] __blk_rq_map_sg
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] __ext4_journal_get_write_access
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] __page_set_anon_rmap
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] __rcu_read_unlock
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] _save_context
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] compound_head
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] compound_head
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] copy_process
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] count_vm_event
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] crc32_body
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] dma_wb_range
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] dma_wbinv_range
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] do_futex
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] finish_task_switch.isra.0
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] kfree
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] memcpy
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] page_add_new_anon_rmap
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] page_copy_sane
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] path_noexec
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] perf_event_exit_task
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] pmd_offset.isra.0
     0.25%  cvi_sample_dete  [kernel.kallsyms]                             [k] release_pages
```



Let's transfer these information into a chart:

| process                            | proportion | time   |
| ---------------------------------- | ---------- | ------ |
| kworker/0:1+eve `__delay`          | 45.91%     | ≈370ms |
| cvi_sample_dete                    | 50%        | ≈400ms |
| others(S99user, sleep, perf, etc.) | 4%         | ≈35ms  |
The total of the three items is exactly 807ms, so when the process runs on TPU, the CPU is occupied by a kernel thread.

> If you want to check which process called `__delay`, whether it is related to your process or not, you can do this to make it for sure:
> ```
> perf record -e cpu-clock -F 499 -a -o /tmp/idle.data -- sleep 1
  perf report -i /tmp/idle.data --sort comm,sym --stdio | head -20
> ```
> If there is also `kworker/0:1+eve  [k] __delay` when it is idle, it means it has nothing to do with your process.

**Symbol resolution**: the perf on your board is built without `libelf`, so it can't resolve userspace symbols. Let the board only collect, and analyze on the PC:
```bash
# Copy perf.data to the PC; point --symfs at a rootfs directory containing ELF files with symbols perf report -i perf.data --symfs=<rootfs dir> --vmlinux=<path to vmlinux> --sort dso,sym --stdio
```

Paths under `--sysfd` must match where the process actually loaded files on the board (e.g. `/usr/lib/libcviruntime.so`, and the directory the sample binary ran from). Your sample binary is unstripped, so symbols should be easy.

**About`-g` call stacks**: musl's libc and most libraries have no frame pointers, so frame-pointer unwinding with `-g` will likely be unreliable. Start with the flat hotspot list. If you need call relationships, rebuild your own code with `-fno-omit-frame-pointer`.
### 0.4.4 step 3: Per-stage wall-clock time (this is how you see the TPU)

#### 0.4.4.1 Method A: timestamps in code(most reliable)

Wrap each stage with `clock_gettime(CLOCK_MONOTONIC)` and print milliseconds per stage: read/decode, preprocess, copy/flush, TPU inference (around the `run` call), postprocess. If your ION buffers are cached, time the flush/invalidate separately too.

#### 0.4.4.2 Method B: no code changes, using the `uprobes` you just enabled

Your kernel has `UPROBES` and `UPROBE_EVENTS`, so you can attach probes at function entry/return in the sample binary or `.so` files, and the trace timestamps give you per-stage durations. perf's own `perf probe` needs `libelf`, so write to `tracefs` by hand:
```bash
mount -t tracefs nodev /sys/kernel/tracing 2>/dev/null
cd /sys/kernel/tracing

# Compute the offset on the PC: offset = symbol address - (p_vaddr - p_offset of the executable LOAD segment)
#   readelf -lW <file> shows LOAD segments; nm -D or nm shows symbol addresses
echo 'p:s_pre  /mnt/tpu/tpu-sdk/samples/samples_extra/bin/cvi_sample_detector_yolo_v5_fused_preprocess 0x<preprocess function offset>'  >> uprobe_events
echo 'r:s_pre_ret /mnt/tpu/tpu-sdk/samples/samples_extra/bin/cvi_sample_detector_yolo_v5_fused_preprocess 0x<same offset>'              >> uprobe_events
echo 1 > events/uprobes/enable
# Run the sample, then:
cat trace
```

Subtracting the timestamps of the entry (`p:`) and return (`r:`) events gives the function's duration. Which library holds the TPU run function (a runtime `forward`/`run`-style API) depends on your SDK, so check symbol names with `nm -D` first.

#### 0.4.4.3 Methos C: kernel-side TPU driver timing

```bash
cd /sys/kernel/tracing
grep -iE 'tpu|tdma|cvi' available_filter_functions | head -30   # find the driver's ioctl / submit function
echo function_graph > current_tracer
echo <driver function name> > set_graph_function
echo 1 > tracing_on; <run one inference>; echo 0 > tracing_on
cat trace | head -50
```

The `DURATION` column in `function_graph` gives the function's time directly, so you can see how long a submit-to-completion cycle takes and whether there is extra overhead.

### 0.4.5 step 4: Turn the data into conclusions about zero-copy

Combine both kinds of data in one table, one row per stage:

| Stage         | Wall-clock(ms) | CPU time(ms) | Notes                                                          |
| ------------- | -------------- | :----------: | -------------------------------------------------------------- |
| Read+decode   |                |              | Specific to static images, absent in the video-stream pipeline |
| Preprocess    |                |              | CPU hardware                                                   |
| Copy/flush    |                |              | What zero-copy is meant to eliminate                           |
| TPU inference |                | ≈0           | CPU is waiting                                                 |
| Postprocess   |                |              |                                                                |

Rows with a large gap between wall-clock and CPU time are where you're waiting on hardware. The usual optimization priority is: eliminate CPU-side copies and preprocessing first, then worry about the TPU itself, because TPU time is determined by the model, while CPU-side overhead is what your pipeline design can actually change.

The whole process:
- CPU prepares the input
- CPU enters the runtime
- Runtime submits accelerator work
- Driver starts the TPU
- CPU waits for completion
- CPU process the results

The function which will be executed in TPU: `CVI_NN_Forward`