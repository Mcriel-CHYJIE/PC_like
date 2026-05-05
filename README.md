# MCRIELSPC Retro Computer

一款基于 Web 的复古计算机模拟终端，运行在浏览器中的完整命令行环境。

## 快速启动

```bash
node server.js
```

打开浏览器访问 `http://localhost:8080`

## 功能特性

- **复古 CRT 显示器** — 扫描线、发光效果、开机自检动画
- **物理键盘** — 点击式复古键盘，支持真实键盘输入
- **文件系统** — 模拟 Unix 目录结构，支持完整文件操作
- **软盘系统** — 拖拽加载 Tetris / AI Chat / 动画
- **双屏镜像** — 小屏 + 大屏同步显示
- **状态栏** — 实时时钟、运行时间、硬盘指示灯
- **音效** — 打字音、开机音乐、错误提示音

## 指令列表 (64 个)

### 文件操作
`ls` `cd` `pwd` `cat` `mkdir` `rm` `rmdir` `touch` `mv` `cp` `wc` `head` `tail` `grep` `sort` `tree` `du` `chmod` `rev`

### 系统信息
`neofetch` `uname` `date` `uptime` `whoami` `hostname` `df` `ps` `shutdown` `reboot` `env` `id` `free`

### 网络
`ping` `nslookup` `curl`

### 常规
`help` `man` `echo` `clear` `cal` `history` `which` `tutorial` `expr` `factor` `yes` `seq`

### 趣味
`cowsay` `fortune` `banner` `cmatrix` `sl` `lolcat` `8ball` `coin` `dice` `weather` `moon` `rain` `starwars` `ponysay` `nyancat` `cacafire` `clock`

## 快捷键

| 按键 | 功能 |
|------|------|
| `Tab` | 自动补全命令/路径 |
| `↑/↓` | 命令历史 |
| `Ctrl+C` | 取消当前输入 |
| `Ctrl+L` | 清屏 |
| `Ctrl+U` | 清除整行 |
| `Ctrl+A/Home` | 跳到行首 |
| `Ctrl+E/End` | 跳到行尾 |
| `Enter/Space` | 开机（关机状态） |

## 语言切换

右侧面板底部 `EN/中` 按钮可切换所有指令说明的中英文显示。

## 项目结构

```
retro-computer.html  — 完整应用（HTML + CSS + JavaScript）
server.js            — 静态文件服务器 + API 代理
README.md            — 本文件
```
