# macOS 客户端「无法验证开发者」放行指南

在 Apple Silicon Mac 上首次打开未向苹果单独公证的桌面镜像时，macOS Gatekeeper 会阻止启动。请按官方安全放行步骤操作：

1. 从官网获取 `runtomars-2.6.3-arm64.dmg` 并核对 [CHECKSUMS.md](../CHECKSUMS.md) 中的 SHA-256 哈希。
2. 双击挂载 `.dmg` 镜像，将 **RunToMars** 图标拖入 **「应用程序」** 文件夹。
3. 打开 Mac 左上角苹果菜单 → **「系统设置」→「隐私与安全性」**。
4. 向下滚动找到被拦截应用的提示条目，点击 **「仍要打开」** 并使用指纹或开机密码确认。
5. 如仍遇到“已损坏”提示，可在「终端」针对已放入应用程序目录的应用执行一次清除隔离属性命令：

```bash
xattr -cr /Applications/RunToMars.app
```

完整图文说明见：https://docs.runtomars.com/setup/macos/
