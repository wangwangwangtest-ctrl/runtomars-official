# Windows 客户端「Windows 已保护你的电脑」放行指南

首次运行未购买商业 EV 代码签名的桌面安装包时，Windows Defender SmartScreen 会例行弹出蓝色提示框。按以下步骤放行即可：

1. 通过官方渠道下载 `runtomars-2.6.3.exe` 并核对 [CHECKSUMS.md](../CHECKSUMS.md) 中的 SHA-256 哈希。
2. 双击安装包，若弹出「Windows 已保护你的电脑」，点击窗口左侧文字链接 **「更多信息」**。
3. 页面展开后点击右下角 **「仍要运行」**，即可进入正常安装向导。
4. 安装完成后启动客户端，使用用户中心注册邮箱登录即可自动同步节点列表。
5. 如精简版 Windows 10/11 启动界面空白，请先安装微软官方 **WebView2 Runtime**。

更多 Windows 配置与虚拟网卡（TUN）模式说明见：https://docs.runtomars.com/setup/windows/
