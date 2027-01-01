# 官方客户端 v2.6.3 完整性校验清单（SHA-256）

在运行任何客户端安装包前，建议核对文件字节大小与 SHA-256 哈希值，确保安装包来自 **润火星 RunToMars** 官方构建且未经第三方二次打包。

## 一、v2.6.3 各端校验值

| 平台与架构 | 文件名 | 文件大小（字节） | SHA-256 校验值 |
| :--- | :--- | ---: | :--- |
| Windows x64 安装包 | `runtomars-2.6.3.exe` | 30,226,695 | `be2034e67eec86e87919a6a2de2129b38830962d74a7857bcf1b37d4555b4716` |
| Windows x64 便携包 | `runtomars-2.6.3-win.zip` | 46,311,921 | `d6b392e03141a07242ea613602ae813d8c8aa566190a19e6020b67a510a1be81` |
| macOS Apple Silicon | `runtomars-2.6.3-arm64.dmg` | 55,583,085 | `05bb9c2bd4021491be6e5533f6b1720135dc2510ca3ea499b765f284b65d16b4` |
| Android arm64 主力包 | `runtomars-2.6.3.apk` | 43,711,769 | `3f850c242ee826bceb64a815531eef3357b719fdf7028ad90932e875562a7029` |
| Android armv7 兼容包 | `runtomars-2.6.3-armv7.apk` | 43,525,048 | `96f6d971f7eb493167dda447411d454753349e447c5259606dbe8ea0c72c2148` |

---

## 二、本机核验命令

### Windows（PowerShell）
```powershell
Get-FileHash .\runtomars-2.6.3.exe -Algorithm SHA256
```

### macOS（终端）
```bash
shasum -a 256 ~/Downloads/runtomars-2.6.3-arm64.dmg
```

### Linux
```bash
sha256sum runtomars-2.6.3.apk
```

比对输出的小写十六进制字符串与上表完全一致，即可确认安装包未被篡改。安装包获取入口请访问 [润火星官方下载页](https://runtomars.com/download/) 或 [中文主站下载页](https://xn--kiv90o1mc.com/download/)。
