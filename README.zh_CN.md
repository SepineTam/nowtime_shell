# nowtime

[![English](https://img.shields.io/badge/README-English-blue.svg)](README.md)
[![中文](https://img.shields.io/badge/README-中文-red.svg)](README.zh_CN.md)

一个简单的时间显示命令行工具。

## 安装

### 快速安装（推荐）

```bash
cargo install --git https://github.com/sepinetam/nowtime_shell.git
```

### 手动下载和编译

1. **从GitHub下载**
   ```bash
   git clone https://github.com/sepinetam/nowtime_shell.git
   cd nowtime_shell
   ```

2. **编译**
   ```bash
   cargo build --release
   ```

3. **安装到shell**
   
   **方式A：使用cargo install（推荐）**
   ```bash
   cargo install --path .
   ```
   
   **方式B：手动复制二进制文件**
   ```bash
   # macOS/Linux
   sudo cp target/release/nowtime /usr/local/bin/
   
   # 或安装到用户目录
   mkdir -p ~/bin
   cp target/release/nowtime ~/bin/
   echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
   source ~/.zshrc
   ```

执行文件将作为全局 `nowtime` 命令可用。

## 使用方法

直接运行命令：

```bash
./nowtime
```

输出示例：
```
2025-08-06 14:54
```

该工具以 `YYYY-MM-DD HH:MM` 格式显示当前本地时间。

## 开发

本项目使用 Rust 构建。开发模式下运行：

```bash
cargo run
```

## 许可证

MIT 许可证