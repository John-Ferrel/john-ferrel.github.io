---
title: Terminal, TTY, PTY, and Shell
draft: false
tags:
  - terminal
  - shell
  - linux
  - unix
  - command-line
created: 2026-12-31 00:11
modified: 2026-12-31 00:20
---

Console、Terminal、TTY、PTY 和 Shell 处在命令行系统的不同层次：Terminal 提供交互端点，PTY 提供终端语义，Shell 解释命令并启动应用。本文沿着这条链路，补上它们的历史来源和接口边界。

## 1. 先区分几个概念

| 术语              | 中文           | 定义                           | 实例                           |
| ----------------- | -------------- | ------------------------------ | ------------------------------ |
| Console           | 控制台         | 用于控制、管理和观察系统的入口 | System Console、Serial Console |
| Terminal          | 终端           | 人与计算机交互的端点           | Teletype、VT100                |
| TTY               | 终端设备       | Unix 对终端设备的抽象          | `/dev/tty1`                    |
| PTY               | 伪终端         | 由软件驱动的终端设备及通信机制 | `/dev/pts/0`                   |
| Terminal Emulator | 终端模拟器     | 模拟传统终端行为的软件         | xterm、Kitty、Ghostty          |
| Shell             | 壳层           | 解释命令、执行并组织程序的软件 | Bash、Zsh、Fish                |
| CLI               | 命令行界面     | 通过文本命令交互的方式         | Git、curl                      |
| TUI               | 文本用户界面   | 基于字符终端构建的界面         | Vim、htop                      |
| REPL              | 交互式解释循环 | 读取、求值、输出并重复         | Python REPL                    |

## 2. 从 Console 到 Shell

### 2.1 Console：计算机控制台

早期计算机的 Console 通常是一套物理控制设备，由开关、按钮、指示灯等组成。操作员可以启动或停止计算机、读取或修改寄存器与内存、加载程序、观察机器状态。

Console 侧重控制、管理和观察系统；文本输入输出只是可能包含的功能。System Console、Serial Console、Cloud Console 和 Developer Console 都延续了这一含义。

### 2.2 Teletype：电传打字机

Teletype 原本是一种远程通信设备，将键盘输入转换为电信号发送出去，并将接收到的字符打印在纸上。20 世纪 60 年代，电传打字机被广泛用于计算机交互。

![[terminal-shell-assets/teletype.svg]]

| 术语        | 历史含义                  |
| ----------- | ------------------------- |
| TTY         | Teletype / Teletypewriter |
| CR（`\r`）  | 字车回到行首              |
| LF（`\n`）  | 纸张向前推进一行          |
| BEL（`\a`） | 响铃提醒                  |
| Backspace   | 字车向后移动一个字符位置  |

### 2.3 Terminal：终端与分时系统

随着分时系统的发展，多个用户可以通过不同终端共享同一台计算机。Terminal 负责输入输出，计算任务主要由主机完成。

![[terminal-shell-assets/timesharing.svg]]

Console 侧重系统控制和管理，Terminal 侧重人机交互。Terminal 可以承担 Console 的职责，但两者概念并不等同。

### 2.4 Video Terminal：从纸张到屏幕

CRT 屏幕逐渐替代纸张，终端可以移动光标、清屏、覆盖字符、修改显示属性。1978 年推出的 DEC VT100 支持 ANSI 控制序列，成为后来许多终端模拟器的重要兼容对象。

```bash
printf '\033[31mHello\033[0m\n'
```

| 控制序列  | 作用                 |
| --------- | -------------------- |
| `ESC[31m` | 设置红色前景         |
| `ESC[0m`  | 重置显示属性         |
| `ESC[2J`  | 清除屏幕             |
| `ESC[H`   | 光标移至默认起始位置 |

这些控制序列由 Terminal 解释，Shell 不处理它们。现代 Vim、htop 等 TUI 应用仍建立在字符流与终端控制协议之上。

### 2.5 Shell：命令解释器

1963—1964 年，Louis Pouzin 为 MIT 的 CTSS 开发 RUNCOM，使用户能够通过脚本组合已有命令。随后他在 Multics 的设计过程中提出 Shell 概念，Unix 继承并发展了这一思想。

![[terminal-shell-assets/shell-evolution.svg]]

Shell 可以作为独立、可替换的用户态程序存在，不属于内核。它兼具命令解释器、编程语言和交互环境三种身份。

### 2.6 Virtual Console 与 Terminal Emulator

Linux Virtual Console 允许多个虚拟终端共享物理键盘和显示器，例如 `/dev/tty1`、`/dev/tty2`。图形桌面中的 xterm、Kitty、Ghostty 则在用户空间模拟传统终端的行为，并通过 PTY 与应用通信。

## 3. 现代终端架构

### 3.1 Terminal Emulator、PTY 与 Shell

![[terminal-shell-assets/terminal-architecture.svg]]

| 组件              | 职责                     | 处理对象                   |
| ----------------- | ------------------------ | -------------------------- |
| Terminal Emulator | 接收输入、渲染输出       | 键盘事件、字节流、控制序列 |
| PTY               | 双向通信与终端接口       | 字节流、终端状态、信号     |
| Shell             | 解释命令、启动和组织程序 | 命令字符串、脚本           |
| Application       | 执行业务逻辑             | 参数、输入数据             |
| Kernel            | 管理资源、提供系统服务   | 进程、内存、文件、设备     |

用户输入 `ls` 时，Terminal Emulator 和 PTY 不需要理解它是一条命令；只有 Shell 才需要理解其命令语义。

### 3.2 TTY 与 PTY

TTY 最初指物理电传打字机，在现代 Unix 中则指操作系统的终端设备抽象。

| 设备           | 含义                |
| -------------- | ------------------- |
| `/dev/tty`     | 当前进程的控制终端  |
| `/dev/tty1`    | 虚拟控制台          |
| `/dev/ttyS0`   | 串行终端            |
| `/dev/console` | 系统控制台          |
| `/dev/ptmx`    | PTY Master 分配接口 |
| `/dev/pts/0`   | PTY Slave           |

PTY 提供一对双向通信端点：Master 由终端模拟器、SSH Server 等程序操作；Slave 向 Shell 或其他应用提供传统终端设备接口。

PTY 在双向通信之外，还提供行规程、输入回显、按行输入、信号生成、前后台进程组管理和窗口尺寸等终端语义。

![[terminal-shell-assets/ctrl-c.svg]]

默认配置下，按下 Ctrl+C，终端发送字节 `0x03`，TTY 行规程识别 VINTR 并向前台进程组发送 SIGINT。如果应用关闭 ISIG，则可以自行处理该输入。

### 3.3 Shell 如何解释命令

```bash
ls -l /home
```

![[terminal-shell-assets/shell-execution.svg]]

`ls` 已经是可执行程序。Shell 只负责解析命令和参数、查找程序，并通过操作系统机制启动它。`cd` 等内建命令则通常由 Shell 自身执行。

```bash
ls -l /home | grep john > result.txt
```

![[terminal-shell-assets/pipeline.svg]]

Shell 创建管道、启动两个程序，并设置输入输出重定向。`|` 和 `>` 属于 Shell 语法，`ls` 与 `grep` 不负责解释它们。

### 3.4 Shell 与 Kernel

Shell 是普通用户态程序，不属于 Kernel。执行 `mkdir test` 时，Shell 启动 mkdir，mkdir 再通过系统调用请求内核创建目录。更换 Bash、Zsh 或 Fish 不需要更换内核。

## 4. Terminal、Shell 与应用程序

### 4.1 Shell 可以脱离 Terminal 运行

创建 `hello.sh`：

```bash
#!/bin/bash
echo "Hello World"
mkdir -p /tmp/demo
```

通过 Python 执行：

```python
import subprocess
result = subprocess.run(
    ["bash", "hello.sh"],
    stdin=subprocess.DEVNULL,
    capture_output=True,
    text=True,
    start_new_session=True
)
print(result.stdout)
```

Python 直接启动 Bash，通过普通管道获取输出，无需分配 PTY。CI/CD、定时任务和自动化脚本常采用这种非交互式运行方式。

### 4.2 Terminal 可以不运行 Shell

Terminal 通常先启动 Bash，再由 Bash 启动 Python；它也可以直接启动应用：

```bash
kitty python3
xterm -e python3
kitty vim
kitty htop
kitty opencode
```

新终端窗口不需要运行 Shell。Terminal 只提供交互环境，Shell 只是其中最常见的应用。

### 4.3 CLI 程序可以脱离 TTY 运行

| 接口   | 文件描述符 | 含义         |
| ------ | ---------: | ------------ |
| stdin  |          0 | 标准输入     |
| stdout |          1 | 标准输出     |
| stderr |          2 | 标准错误输出 |

这些接口可以连接到终端、文件或管道。

```bash
curl -s https://example.com > page.html
curl -s https://example.com | grep title
```

也可以通过 Python 直接启动 curl：

```python
import subprocess
result = subprocess.run(
    ["curl", "-s", "https://example.com"],
    stdin=subprocess.DEVNULL,
    capture_output=True,
    start_new_session=True
)
html = result.stdout
```

这条路径不需要 Shell 或 TTY；Vim、htop 等交互式程序通常仍依赖 TTY 的额外能力。

### 4.4 实验：判断程序是否连接到 TTY

```python
# test.py
import sys
print("stdin is TTY:", sys.stdin.isatty())
print("stdout is TTY:", sys.stdout.isatty())
```

在普通交互式终端中：

```bash
python3 test.py
# True, True
python3 test.py > result.txt
cat result.txt
# True, False
python3 test.py < /dev/null > result.txt
cat result.txt
# False, False
```

程序本身没有变化，变化的是文件描述符连接的对象。CLI 程序可以据此调整颜色、进度条和交互提示。

## 5. 其他相关概念

### 5.1 CLI、TUI 与 GUI

| 类型 | 实例           | 交互方式             |
| ---- | -------------- | -------------------- |
| CLI  | Git            | 命令、参数           |
| TUI  | lazygit        | 字符界面、面板、菜单 |
| GUI  | GitHub Desktop | 图形界面、窗口、控件 |

它们描述应用的交互方式，不代表具体的操作系统实现。广义 TUI 可以包含 CLI，但现代开发者通常用 TUI 特指具有布局、面板、菜单的字符界面。

### 5.2 REPL 与 Prompt

REPL（Read–Eval–Print Loop）是一种交互式执行模式：读取、求值、输出、循环。

```text
user@localhost:~$ python3
>>> 1 + 2
3
>>>
```

这里先后出现 Bash 和 Python REPL。交互式 Shell 可以视为广义 REPL，但也可以非交互式执行脚本。Prompt 是程序提示用户输入的内容，例如 `$`、`>>>`、`PS C:\>`。Starship、Oh My Posh 主要负责生成和美化 Prompt。

### 5.3 SSH

![[terminal-shell-assets/ssh.svg]]

SSH Client 将本地输入通过网络发送给 SSH Server，后者通过远程 PTY 与 Shell 或应用交互。SSH 也可以不分配远程 PTY：

```bash
ssh -T user@server 'uname -a'
ssh -t user@server htop
```

### 5.4 Terminal Multiplexer

![[terminal-shell-assets/tmux.svg]]

tmux、GNU Screen 属于终端复用器。tmux Server 维护内部会话和 PTY，使多个终端会话共享外部终端，并将应用生命周期与外部连接解耦。即使 SSH 断开，内部程序通常仍可继续运行。

### 5.5 其他工具

| 工具         | 定位                       |
| ------------ | -------------------------- |
| GNU Readline | 命令行编辑库               |
| ncurses      | 字符终端界面开发库         |
| terminfo     | 终端能力描述数据库         |
| xterm.js     | Web Terminal Emulator 组件 |
| Starship     | Shell Prompt 生成工具      |
| Expect       | 终端交互自动化工具         |

## 6. Windows 的终端架构

Windows 采用了不同于 Unix 的终端架构。传统 Windows 使用 Console Subsystem、Console Screen Buffer 和 Console API，应用可以通过专门 API 操作控制台。

2018 年引入的 ConPTY 与 Unix PTY 在功能定位上相似，使终端前端能够通过字符流与控制台应用交互，同时兼容传统 Console API。

| 名称             | 定位                        |
| ---------------- | --------------------------- |
| `cmd.exe`        | 命令解释器                  |
| `powershell.exe` | Windows PowerShell          |
| `pwsh.exe`       | 跨平台 PowerShell           |
| `conhost.exe`    | Windows Console Host        |
| ConPTY           | Windows 伪控制台机制        |
| Windows Terminal | 现代终端模拟器              |
| WSL              | Windows Subsystem for Linux |

传统 Unix 管道主要传递字节流，而 PowerShell 内部管道可以传递结构化 .NET 对象：

```bash
ps aux | grep nginx
```

```powershell
Get-Process | Where-Object CPU -gt 10
```

## 7. 现代 Terminal 的演进

现代终端支持 GPU 加速、Unicode、Emoji、True Color、鼠标事件、超链接、剪贴板、位图显示和扩展键盘协议。具体能力取决于终端协议和模拟器实现。

传统字符流通信模型仍然存在，但交互能力已经远超早期物理终端。

## 8. 总结

![[terminal-shell-assets/evolution.svg]]

在 1970 年代的 Unix 系统中，操作员可以坐在一台作为 Console 使用的 Terminal 前，通过 TTY 接口与计算机上的 Shell 交互。

现代 Linux 用户则通过 Terminal Emulator，借助 PTY 接口，与 Shell 或其他应用交互。

| 常见说法                     | 更准确的理解                                 |
| ---------------------------- | -------------------------------------------- |
| Terminal 就是 Shell          | 一个提供交互环境，一个解释命令               |
| PTY 就是 Pipe                | PTY 还提供终端语义                           |
| PTY 就是终端模拟器           | PTY 是系统机制，模拟器使用该机制             |
| Shell 是 Kernel 的一部分     | Unix Shell 通常是独立用户态程序              |
| Console 就是管理员终端       | 强调系统控制角色，不意味着天然拥有 root 权限 |
| Shell 必须运行在 Terminal 中 | Shell 可以脱离终端执行脚本                   |
| Terminal 必须运行 Shell      | 可以直接运行其他应用                         |
| CLI 程序一定需要 TTY         | 可以通过管道、文件等接口输入输出             |
| Terminal 只能显示纯文本      | 现代终端可以支持图像、超链接等               |

**Console 强调角色，Terminal 强调交互，TTY 强调接口，Shell 强调逻辑。**

硬件不断被替换，软件不断被扩展，而相对稳定的抽象与接口被保留了下来。

## 参考资料

- [The TTY demystified](https://www.linusakesson.net/programming/tty/) — Linus Åkesson
- [The Origin of the Shell](https://www.multicians.org/shell.html) — Louis Pouzin
- [Windows Command-Line: Backgrounder](https://devblogs.microsoft.com/commandline/windows-command-line-backgrounder/) — Microsoft
- [pty(7) — Linux manual page](https://man7.org/linux/man-pages/man7/pty.7.html)
