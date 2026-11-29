# FPU 异常作业复现点

## 一、复现点在哪

`src/main.c` 中的 `volatile double` 运算会生成真实 AArch64 FP 指令；`src/bsp/start.S` 的
`Enable_FPU` 四条指令负责设置 `CPACR_EL1.FPEN=0b11`。按 `验收终端操作.md` 注释这四行，
`FPEN` 停在复位值 `0b00`，任何 SIMD/FP 指令都会触发同步异常。

## 二、调试步骤

1. 注释 `src/bsp/start.S` 中 `Enable_FPU` 的四条指令，`cmake --build build` 重新构建。
2. 终端 A：`qemu-system-aarch64 -machine virt,gic-version=2 -m 1024M -cpu cortex-a53 -nographic -kernel build/miniEuler -S -gdb tcp::1234`
3. 终端 B：`lldb build/miniEuler` → `gdb-remote 127.0.0.1:1234` → `breakpoint set --name OsExcHandleEntry` → `continue`
4. 断点命中后 `register read elr_el1 esr_el1 far_el1 spsr_el1`，并 `memory read -s4 -fx -c4 0x40004000` 核对向量表。
5. 恢复四行，重新构建运行，确认串口输出回到 `FPU probe result x100: 250`。

## 三、实测结果（2026-11-04，QEMU 11.1.3 + LLDB）

| 寄存器 | 实测值 | 含义 |
| --- | --- | --- |
| `ELR_EL1` | `0x0000000040002044` | `main + 68 at main.c:18:16`，指令是 `ldr d0, [x29, #0x18]` |
| `ESR_EL1` | `0x000000001fe00000` | EC=`0x07`（SIMD/FP 访问陷入），IL=1，ISS=`0x01E00000` |
| `FAR_EL1` | `0x0000000000000000` | 该异常不带有效地址 |
| `SPSR_EL1` | `0x00000000600003c5` | 低 4 位 `0101`，异常来自 EL1h |
| `VBAR_EL1` | `0x0000000040004000` | 指向 `miniEuler\`OsVectorTable` |

`memory read -s4 -fx -c4 0x40004000` 读回 `0xa9bf03e1 0xa9bf0be3 0xa9bf13e5 0xa9bf1be7`，
第一条正是 `stp x1, x0, [sp, #-16]!`，说明向量表基址装对了。

反汇编 `main` 第 16—20 行可以看到：`str x8, [x29, #0x18]` 与 `str x9, [sp, #0x8]` 把
1.25 和 2.0 的位模式当整数存下去，不产生浮点指令；真正触发异常的是紧随其后的
`ldr d0, [x29, #0x18]`，与 `ELR_EL1` 完全对上。

## 四、串口一个字符都没有的原因

`PRT_Printf` 是变参函数，AAPCS64 要求把 q0—q7 溢出到栈，序言里生成 `stp q0, q1, [sp]`
等四条 FP 指令，同样被 `FPEN=0` 陷入。于是处理函数调用 `PRT_Printf` 又触发一次异常，
形成无限嵌套。连续 `continue` 三次读到的 `excRegs` 依次是 `0x400250c0` → `0x40024e80`
→ `0x40024c40`，每次下降 `0x240`（576 字节）；第二次起的 `ELR_EL1` 变成
`0x0000000040002298`（`PRT_Printf + 64 at print.c:122:13`），正好是那条 `stp q0, q1, [sp]`。

## 五、结论

禁用 FPEN 的路径已经实测：异常确实落在 `OsExcHandleEntry`，寄存器读数如上表，串口
零输出是处理函数自身被 FP 指令拖垮导致的嵌套，不是镜像没跑起来。FPU 使能路径的
正常输出为 `FPU probe result x100: 250`，随后 `Catch a SVC call.`、
`syscall number: 1, param 0: 0x400251f3`、`Hello, my first system call!`。
