<!-- for jfei study -->
# FlClash Windows x64

这是基于 [FlClash v0.9.7](https://github.com/concord-net/FlClash/tree/d488ab617865816df06690b39a98f5a14c9b7f46) 的个人学习构建。上游项目采用 [GPL-3.0](https://github.com/concord-net/FlClash/blob/d488ab617865816df06690b39a98f5a14c9b7f46/LICENSE) 许可。

## 获取和使用

打开 [Actions](https://github.com/jerry3423/FlClash-Windows-x64/actions/workflows/windows-x64.yml)，选择成功的运行记录，在 Artifacts 中下载并解压构建包。下载 GitHub Actions 产物需要登录，保留期为 14 天。

- 安装版请运行 `FlClash-0.9.7-windows-amd64-setup.exe`。
- 便携版请完整解压 `FlClash-0.9.7-windows-amd64-portable.zip` 到可写目录，保留所有 DLL 和 data 目录，双击其中的 `FlClash.exe`。
- 在 PowerShell 中运行 `Get-FileHash .\FlClash-0.9.7-windows-amd64-*.exe, .\FlClash-0.9.7-windows-amd64-*.zip -Algorithm SHA256`，将结果与同一构建包的 `SHA256SUMS.txt` 核对。

## 修改和复现

[工作流](.github/workflows/windows-x64.yml) 使用 Windows Server 2022 x64，固定上游提交及子模块，使用 Flutter 3.50.3、Go 1.27.3 和 Rust。工作流在以下文件开头各加一行 `// for jfei study`，然后用上游打包工具编译。注释不改变程序行为，也不会显示在界面上。

- `lib/main.dart`
- `windows/runner/main.cpp`
- `tool/package.dart`
- `tool/src/package/windows.dart`

构建包内的 `for-jfei-study.patch` 记录源码差异，`SOURCE.txt` 指向对应上游提交。工作流检查便携包的 ZIP 完整性和主程序的 x64 架构，并生成 SHA-256 清单。要重新构建，请在 Actions 中选择 **FlClash Windows x64 → Run workflow**。

本仓库公开可见，请勿提交个人订阅、代理配置或密钥。
