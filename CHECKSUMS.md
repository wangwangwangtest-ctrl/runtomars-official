# 官方客户端 v2.6.4 完整性校验清单（SHA-256）

在运行任何客户端安装包前，建议核对文件字节大小与 SHA-256 哈希值，确保安装包来自 **润火星 RunToMars** 官方构建且未经第三方二次打包。

## 一、v2.6.4 各端校验值

| 平台与架构 | 文件名 | 文件大小（字节） | SHA-256 校验值 |
| :--- | :--- | ---: | :--- |
| Windows x64 安装包 | `runtomars-2.6.4.exe` | 30,248,314 | `96dbeaee65bad8a71a04870c384b1db9150b3490c038fdbee5c76de357ca7187` |
| Windows x64 便携包 | `runtomars-2.6.4-win.zip` | 46,349,382 | `37bb09f09d46c3ebf6a747f247141511cfb80a10f6f9360ceeffbcaae5ee4326` |
| macOS Apple Silicon | `runtomars-2.6.4-arm64.dmg` | 55,656,984 | `ab558b8079619260e2b2894f7203f139d0570824828f97620c8b25a5eaf10add` |
| Android arm64 主力包 | `runtomars-2.6.4.apk` | 43,743,303 | `f43c8277993006b816dcd5741d4a432a4b84eb2dc9378ed772b2aab397d6e957` |
| Android armv7 兼容包 | `runtomars-2.6.4-armv7.apk` | 43,553,748 | `5feb4fe1284674c3010d7f8e53fe786b299d5240ef5f0a01c94324865a9342ab` |

---

## 二、本机核验命令

### Windows（PowerShell）
```powershell
Get-FileHash .\runtomars-2.6.4.exe -Algorithm SHA256
```

### macOS（终端）
```bash
shasum -a 256 ~/Downloads/runtomars-2.6.4-arm64.dmg
```

### Linux
```bash
sha256sum runtomars-2.6.4.apk
```

比对输出的小写十六进制字符串与上表完全一致，即可确认安装包未被篡改。安装包获取入口请访问 [润火星官方下载页](https://runtomars.com/download/) 或 [中文主站下载页](https://xn--kiv90o1mc.com/download/)。
