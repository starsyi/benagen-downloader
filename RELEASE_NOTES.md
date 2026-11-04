# Benagen Downloader 1.0.0 rc3 for macOS

适用于 macOS 13.0 或更高版本。Apple 芯片请选择 AppleSilicon 安装包，Intel 芯片请选择 Intel 安装包。命令行版分别提供 arm64 和 x86_64 构建。

- 大批次清单支持按页加载，可按需选择文件或下载整个批次。
- 校验结果按类分页，翻页时保留全批次的通过和失败计数。
- 下载引擎改进了中断后的恢复流程，减少需要手动重试的情况。

本次构建未使用 Developer ID 签名，也未经过 Apple 公证。通过浏览器下载后，macOS 可能拦截首次启动。下载文件的 SHA256 可与随附的 SHA256SUMS.txt 比对。
