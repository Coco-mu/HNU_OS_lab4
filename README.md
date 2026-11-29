# 实验四 异常处理与系统调用

## 一、实验内容

基于 AArch64 与 QEMU virt 实现异常入口、上下文保存恢复及一条 SVC 系统调用，并通过禁用 FPU 分析同步异常与嵌套异常。

1. 定义 16 项异常向量表，初始化 VBAR_EL1。
2. 使用 SAVE_EXC_REGS / RESTORE_EXC_REGS 保存恢复通用寄存器，按 ExcRegInfo 布局保存异常状态。
3. 从 EL1 返回 EL0，通过 x8 传递系统调用号、x0 传递字符串参数，执行 svc #0。
4. 解码 ESR_EL1.EC=0x15，调用 MyFirstSyscall 向串口输出字符串。
5. 禁用 CPACR_EL1.FPEN，通过 LLDB 的 ELR_EL1、ESR_EL1 定位 FP/SIMD 异常，并分析 PRT_Printf 再次触发异常的原因。

## 二、目录结构

```text
HNU_OS_lab4/
|-- README.md
|-- .gitignore
|-- src/
|   |-- CMakeLists.txt
|   |-- aarch64-qemu.ld
|   |-- main.c
|   |-- bsp/
|   |   |-- CMakeLists.txt
|   |   |-- start.S
|   |   |-- prt_reset_vector.S
|   |   |-- prt_vector.S
|   |   |-- prt_exc.c
|   |   |-- os_exc_armv8.h
|   |   |-- print.c
|   |   |-- memory.c
|   |   `-- vsnprintf_s.c
|   `-- include/prt_typedef.h
|-- 作业/
|   `-- FPU异常复现.md
|-- 实验截图/
|-- 验收终端操作.md
`-- 官方网页原文.rst
```

## 三、构建与运行

当前构建脚本面向 Apple Silicon macOS、Apple Clang 和 Homebrew LLD；Linux 使用时需调整 src/CMakeLists.txt 中的链接器搜索路径。以下命令在仓库根目录执行。

```sh
brew install cmake qemu lld
export PATH="/opt/homebrew/opt/lld/bin:$PATH"
cmake -S src -B build
cmake --build build
qemu-system-aarch64 -machine virt,gic-version=2 -m 1024M -cpu cortex-a53 -nographic -kernel build/miniEuler
```

镜像为 `build/miniEuler`，无 `.elf` 后缀。正常路径最终停在演示用死循环；按 Ctrl-A，松开后再按 X 退出 QEMU。

正常输出的关键内容：

```text
FPU probe result x100: 250
Catch a SVC call.
syscall number: 1, param 0: ...
Hello, my first system call!
```

参数地址随构建而变化；不要求与历史截图中的地址完全一致。

## 四、作业复现

完整操作见 [验收终端操作](验收终端操作.md)，调试记录见 [FPU 异常复现](作业/FPU异常复现.md)。

1. 注释 `src/bsp/start.S` 中 Enable_FPU 的 MRS、ORR、MSR、ISB 四条指令，保留跳转；重新构建。
2. 终端 A 启动带调试端口的镜像：

```sh
qemu-system-aarch64 -machine virt,gic-version=2 -m 1024M -cpu cortex-a53 -nographic -kernel build/miniEuler -S -gdb tcp::1234
```

3. 终端 B 在同一仓库根目录启动 LLDB：

```sh
lldb build/miniEuler
```

在 `(lldb)` 下依次输入：

```text
gdb-remote 127.0.0.1:1234
breakpoint set --name OsExcHandleEntry
continue
register read elr_el1 esr_el1
image lookup --address $elr_el1
disassemble --name main
```

4. 用 ELR_EL1 定位触发指令，以 `(ESR_EL1 >> 26) & 0x3f` 解码异常类别；连续观察异常入口，可分析打印函数引发的嵌套异常。
5. 在 LLDB 中执行 `detach`、`quit`，终端 A 按 Ctrl-A 后按 X；恢复四条指令并重新构建，验证正常输出恢复。

## 五、实验结论

| 观察 | 解释 |
|---|---|
| SVC 正常打印字符串 | EL0 经同步异常进入 EL1，读取 x8/x0，完成系统调用分发 |
| 禁用 FPU 后 EC=0x07 | FP/SIMD 访问受控陷入，并非普通访存故障 |
| 历史记录 ELR_EL1=0x40002044 | 对应 main.c:18 的 ldr d0；实际应以本次反汇编为准 |
| 后续 ELR_EL1 落到 PRT_Printf | 当前构建的打印函数序言保存 q 寄存器，再次触发异常，造成嵌套 |
| 恢复 FPU 后输出 250 | 浮点探针恢复正常，支持对禁用路径的原因判断 |

正常 SVC 入口为 VBAR_EL1+0x400；本实验在 EL1h 禁用 FPU 后的同步异常入口为 VBAR_EL1+0x200。两者的来源不同，汇编分发函数调用的 C 处理函数也不同。

## 六、材料说明

实验截图目录保留 18 张 PNG 与 2 份可编辑 SVG，包含终端截图、代码截图与机制示意图。调试记录和截图是既有实验材料，本上传包整理时未重新运行 QEMU。地址、源码行号与工具版本应结合实际构建核对。

课程指导原文存放于 `官方网页原文.rst`。仓库地址：<https://github.com/Coco-mu/HNU_OS_lab4>。
