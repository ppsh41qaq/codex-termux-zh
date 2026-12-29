# Codex Termux 中文补丁

在 Android 原生 Termux 中使用简体中文的 Codex CLI。运行 `codex-zh` 打开中文界面，运行 `codex` 仍可使用原版。两个入口默认共用登录状态、配置和会话

目前适配 **Termux ARM64 的 `codex 0.178.0-1`**。本机安装器翻译了 259 条界面文案，包括斜杠命令说明、模型选择、代码审查、会话恢复和状态栏选项。部分标题、帮助和服务端下发的说明仍显示英文

## 安装

先在 Termux 中确认已安装的软件包版本和架构

```sh
dpkg-query -W codex
dpkg --print-architecture
```

输出应为 `codex 0.178.0-1` 和 `aarch64`。其他版本的字符串位置可能不同，请勿跳过校验或为安装补丁强行降级

需要 Git、Python 3.11 或更高版本，以及约 280 MiB 可用空间。在 Termux 的主目录中执行

```sh
cd "$HOME"
git clone https://github.com/ppsh41qaq/codex-termux-zh.git
cd codex-termux-zh
python termux-0.178.0/install.py
~/.local/bin/codex-zh
```

安装器从本机的 Codex 生成副本，分别校验原版和中文版的 SHA-256，不下载或覆盖可执行文件。已有中文入口时会停止。只想验证兼容性时，运行 `python termux-0.178.0/install.py --check`

如果 `~/.local/bin` 已加入 PATH，之后可直接运行 `codex-zh`，也可以用 `codex-zh resume --last` 继续最近的会话

## 更新和维护

Termux 更新原版后，已有中文副本不会自动更新。新版适配完成前建议使用 `codex`，避免副本与系统包提供的 Code Mode 辅助程序版本不一致

- [安装原理、卸载和源码构建说明](termux-0.178.0/README.md)
- [0.178.0 中文词条](termux-0.178.0/zh_CN.json) · [Rust 源码补丁](patches/0001-localize-codex-tui-0.178.0.patch)
- [维护与测试指南](CONTRIBUTING.md) · [报告问题或申请适配](https://github.com/ppsh41qaq/codex-termux-zh/issues)

## 来源与许可

这是由 [ppsh41qaq](https://github.com/ppsh41qaq) 独立维护的社区项目。翻译基于 [AaTempSpoof 的 Termux 中文版](https://github.com/AaTempSpoof/codex-cli-termux-zh)，从 [0.178.0 移植 PR](https://github.com/AaTempSpoof/codex-cli-termux-zh/pull/1) 延续开发。感谢 [OpenAI Codex](https://github.com/openai/codex)、[DioNanos/codex-termux](https://github.com/DioNanos/codex-termux) 和 [Termux 社区](https://github.com/termux/termux-packages)

本项目与 OpenAI 无官方隶属关系，按 [Apache-2.0](LICENSE) 发布，第三方声明见 [NOTICE](NOTICE)
