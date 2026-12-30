# 弹窗拦截 · 离线启动器

**[直接下载 PopBlock-Offline.exe（Windows x64，约 10.7 MB）](https://github.com/LeonIdris/PopBlock-Offline/releases/latest/download/PopBlock-Offline.exe)** · [校验文件](https://github.com/LeonIdris/PopBlock-Offline/releases/latest/download/SHA256.txt)

基于火绒个人版 6.0.13.6 原版组件。只需下载 EXE，无需安装火绒或 Sandboxie，GitHub 自动生成的 Source code 压缩包中不含可执行程序。

## 使用方法

非官方封装，需管理员权限，外层启动器未签名。请先核对 SHA-256，确认信任后再运行。

查看弹窗规则、开关和窗口记录。使用时请保持程序运行，退出后拦截会停止。请勿启用开机启动。

## 已验证范围

在 Windows 11 x64 上连续两次启动并正常退出。已验证加载规则列表，未实测拦截真实弹窗。

## 离线限制

启动器临时展开原版文件，使用 Windows 筛选平台限制该进程直接进行 IPv4 和 IPv6 通信，并限制子进程。建立限制失败时会停止启动。原版网络代码仍保留，限制不覆盖其他系统服务代发的请求。未安装火绒服务或驱动。

一次只运行一个火绒工具。若检测到已有火绒配置，启动器会停止，请勿删除原有配置。正常退出会清理临时程序、临时注册表路径和网络限制。本机设置或记录可能保存在 %ProgramData%\LocalUtilityData\PopBlock 下。请勿分享这个目录。

## 核对 v1.0.0

在下载目录用 PowerShell 执行以下命令。

    Get-FileHash -LiteralPath '.\PopBlock-Offline.exe' -Algorithm SHA256

预期 SHA-256 为

    2AD1F20023D46034C06D3363D86ECDBB69BD20400CF78B368C417301E6C596B7

[版本记录](https://github.com/LeonIdris/PopBlock-Offline/releases/latest) · [反馈问题](https://github.com/LeonIdris/PopBlock-Offline/issues)

本项目与火绒官方无隶属关系。原版组件、规则和图标的权利归相应权利人所有。第三方许可见仓库中的 notices 目录。
