# Android 与 iOS 客户端配置及安全红线

## Android 客户端

1. 从官方下载页获取 `runtomars-2.6.4.apk`（绝大多数机型选 `arm64` 主力包，老旧 32 位设备选 `armv7`），并核对 [CHECKSUMS.md](../CHECKSUMS.md)。
2. 安装非应用商店来源包时，按手机提示允许「安装未知应用」。
3. 打开客户端登录账号，首次点击连接开关时同意创建本地网络通道权限。
4. 建议在手机系统「应用管理 → 电池」中设为 **无限制 / 允许后台运行**，避免锁屏后被系统清理断连。

详细教程：https://docs.runtomars.com/setup/android/

---

## iOS / iPadOS 配置红线与步骤

> **绝对安全红线**：使用非中国大陆地区 Apple 账号下载任何商店应用时，**只允许在 App Store 右上角切换登录，下载完立刻退回自己的账号**。绝对禁止在手机「系统设置 → iCloud」中登录他人账号，以免触发设备锁风险！

1. 使用外区 App Store 账号搜索下载通用兼容客户端（如 Shadowrocket 或 Karing）。
2. 打开 iPhone 自带 **Safari** 浏览器登录用户中心，复制或一键导入订阅配置到客户端。
3. 选择「规则模式」与低延迟节点，开启开关并授权添加本地网络配置。

详细教程：https://docs.runtomars.com/setup/ios/
