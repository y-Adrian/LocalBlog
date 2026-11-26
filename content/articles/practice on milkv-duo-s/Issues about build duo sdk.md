---
title: Issues about build duo sdk
showArticleMeta: true
date: 2026/10/23
---

## 0.1 After I rebuilt the kernel, it can't boot successfully.

I rebuilt the kernel after I add some config, to enable ftrace, etc. After that, I just replaced the file `boot.sd`, then the board can't boot successfully, we can see the serial port output:
```bash
[    3.304515] bm-dwmac 4070000.ethernet eth0: PHY [stmmac-0:00] driver [CVITEK CV182XA] (irq=POLL)
Starting ntpd: [    3.328918] dwmac1000: Master AXI performs any burst length
[    3.335649] bm-dwmac 4070000.ethernet eth0: No Safety Features support found
[    3.343971] bm-dwmac 4070000.ethernet eth0: IEEE 1588-2002 Timestamp supported
[    3.353549] bm-dwmac 4070000.ethernet eth0: configuring for phy/rmii link mode
OK
Starting crond: OK
Starting dropbear sshd: OK
Starting dnsmasq: OK
[    3.642721] cv181x_saradc: bad vermagic: kernel tainted.
[    3.648420] Disabling lock debugging due to kernel taint
[    3.654424] cv181x_saradc: loading out-of-tree module taints kernel.
[    3.661853] Unable to handle kernel NULL pointer dereference at virtual address 0000000000000010
[    3.671310] Oops [#1]
[    3.673672] Modules linked in:
[    3.676846] CPU: 0 PID: 205 Comm: insmod Tainted: GF          O      5.10.4-tag- #25
[    3.684848] epc: ffffffe000296ea6 ra : ffffffe000296e8e sp : ffffffe002c0fcd0
[    3.692220]  gp : ffffffe000c852d8 tp : ffffffe00127e0c0 t0 : 617369645f6b6c63
[    3.699682]  t1 : ffffffdf80ccaa30 t2 : 0067756265645f72 s0 : ffffffe002c0fe10
[    3.707144]  s1 : ffffffdf80cc6a00 a0 : ffffffdf80cc75e0 a1 : ffffffdf80cc6c67
[    3.714605]  a2 : 0000000000000080 a3 : 0000000000000018 a4 : 0000000000000000
[    3.722066]  a5 : 0000000000000000 a6 : 0000000000000000 a7 : ffffffffffffdc38
[    3.729528]  s2 : ffffffe002c0fe20 s3 : 0000000000000001 s4 : ffffffdf80cc6a18
[    3.736989]  s5 : 0000000000000000 s6 : ffffffdf80cc6c50 s7 : ffffffe0009017a8
[    3.744450]  s8 : ffffffdf80cc9018 s9 : 0000000000000000 s10: 0000000000000018
[    3.751912]  s11: ffffffdf80cc75e0 t3 : ffffffdf80ccaa30 t4 : 616e655f6b6c6300
[    3.759372]  t5 : 00000000000011e8 t6 : 6172617300656c62
[    3.764862] status: 0000000200000120 badaddr: 0000000000000010 cause: 000000000000000d
[    3.773039] Call Trace:
[    3.775591] [<ffffffe000296ea6>] load_module+0x1506/0x1b9c
[    3.781291] [<ffffffe00035a30a>] kernel_read_file+0x104/0x1b6
[    3.787253] [<ffffffe000297720>] __do_sys_finit_module+0xb2/0xda
[    3.793481] [<ffffffe000297744>] __do_sys_finit_module+0xd6/0xda
[    3.799698] [<ffffffe0002349ee>] check_syscall_nr+0x1e/0x22
[    3.808189] ---[ end trace b56e66e1a20ad8c8 ]---
init mpp system...
[    6.316517] CVITEK CHIP ID = 21
[    6.327052] Unable to handle kernel NULL pointer dereference at virtual address 0000000000000020
[    6.336322] Oops [#2]
[    6.338682] Modules linked in: cv181x_base(K) cv181x_sys
[    6.344202] CPU: 0 PID: 234 Comm: insmod Tainted: GF     D    O      5.10.4-tag- #25
[    6.352203] epc: ffffffe000294e9a ra : ffffffe000294cbe sp : ffffffe002c73c50
[    6.359575]  gp : ffffffe000c852d8 tp : ffffffe001ed0ac0 t0 : 0062635f656c7564
[    6.367036]  t1 : ffffffe0004ad6e4 t2 : 6f6d5f6765725f65 s0 : ffffffe002c73cd0
[    6.374498]  s1 : ffffffdf80d075c0 a0 : ffffffdf80ce7858 a1 : ffffffdf80ce8a45
[    6.381959]  a2 : ffffffdf80ceb440 a3 : 0000000000000018 a4 : 0000000000000001
[    6.389420]  a5 : 0000000000000000 a6 : 0000000000000001 a7 : 0000000f7caa6730
[    6.396882]  s2 : ffffffdf80ceb440 s3 : ffffffdf80ce7858 s4 : ffffffe002c73d60
[    6.404343]  s5 : ffffffe000c88088 s6 : ffffffdf80ceb758 s7 : ffffffe0009017a8
[    6.411804]  s8 : 00000000000001d3 s9 : ffffffd00426e128 s10: 0000000000010000
[    6.419267]  s11: ffffffe000c62948 t3 : 6c69616d006b636f t4 : 6c5f6e6970735f77
[    6.426727]  t5 : 68006b636f6c5f65 t6 : 746972775f676572
[    6.432217] status: 0000000200000120 badaddr: 0000000000000020 cause: 000000000000000d
[    6.440394] Call Trace:
[    6.442945] [<ffffffe000294e9a>] resolve_symbol+0x24c/0x2b0
[    6.448727] [<ffffffe000296aa8>] load_module+0x1108/0x1b9c
[    6.454426] [<ffffffe00035a30a>] kernel_read_file+0x104/0x1b6
[    6.460388] [<ffffffe000297720>] __do_sys_finit_module+0xb2/0xda
[    6.466617] [<ffffffe000297744>] __do_sys_finit_module+0xd6/0xda
[    6.472833] [<ffffffe0002349ee>] check_syscall_nr+0x1e/0x22
[    6.482211] ---[ end trace b56e66e1a20ad8c9 ]---
Segmentation fault

```

The key lines:
```bash
cv181x_saradc: bad vermagic: kernel tainted.
Tainted: GF  O   5.10.4-tag- #25
```

+ `bad vermagic`: the vermagic umber of the module `cv181x_saradc` is different with new kernel, this means this ko is not compiled by new config.
+ `F`: this flag means forced loading, the module is loaded with `insmod` although the version check failed.

The common points of the two Oops:

|            | Oops #1                   | Oops #2                    |
| ---------- | ------------------------- | -------------------------- |
| module     | cv181x_saradc             | cv181x_sys/cv181x_base     |
| crashed at | load_module+0x1506/0x1b9c | resolve_symbol+0x24c/0x2b0 |
| address    | NULL+0x10                 | NULL+0x20                  |

To fix this, I replace the whole img (which is built through `build_all`), rather than `boot.sd`, and it works.

```bash
mount -t tracefs nodev /sys/kernel/tracing
```


## 0.2 Try to read CPU cycle

```c
#include <stdio.h>
#include <stdint.h>
#include <unistd.h>

#define read_csr(reg) ({ unsigned long __tmp; \
  asm volatile ("csrr %0, " #reg : "=r"(__tmp)); \
  __tmp; })

int main()
{
    uint64_t start, end;
    start = read_csr();
    sleep(2);
    end = read_csr();

    printf("start:%lu, end:%lu, duration:%lu\n", start, end, end - start);
    return 0;
}
```

```bash
adrian@adrian:~/test$ riscv64-unknown-linux-musl-gcc rdtsc.c
rdtsc.c: Assembler messages:
rdtsc.c:12: Error: Instruction csrr requires absolute expression
rdtsc.c:14: Error: Instruction csrr requires absolute expression
```

Although I called the function `read_csr`, I didn't pass any arguments. I should pass a argument `reg` to the function.

So the right version should be:
```c
/*
 * perf.h
 */

#ifndef PERF_H
#define PERF_H

#ifdef __GNUC__
#define read_csr(reg) ({ unsigned long __tmp; \
  asm volatile ("csrr %0, " #reg : "=r"(__tmp)); \
  __tmp; })
  
#define rdtime() read_csr(time)
#define rdcycle() read_csr(cycle)
#define rdinstret() read_csr(instret)

#endif /* PERF_H */
```