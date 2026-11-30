# SR7420 双核 WOE TX 全量 kmod 软件源

本分支提供 [双核 USB 固件](https://github.com/liuchuhan1/sr7420-immortalwrt/releases/tag/usb44-woe-tx-smp-20261201) 的 1109 个 kmod APK、1 个 kernel APK 和统一签名索引，均来自同一次全量构建。

- 架构 `aarch64_cortex-a53`
- 完整内核 ABI `6.18.60~2b497291254683b6ce56b38338fafb7e-r1`
- [在线签名索引](https://raw.githubusercontent.com/liuchuhan1/sr7420-kmods-woe-tx/smp-20261201/aarch64_cortex-a53/6.18.60~2b497291254683b6ce56b38338fafb7e-r1/packages.adb)
- [APK 大小和 SHA256](aarch64_cortex-a53/6.18.60~2b497291254683b6ce56b38338fafb7e-r1/manifest.json)
- [镜像内置的签名公钥](keys/public-key.pem)

双核 USB 固件已配置本软件源。离线归档见对应固件发布页。构建验收覆盖 APK 签名、模块架构、vermagic、依赖及从本索引在镜像副本中安装 fnoffload。逐个模块的硬件功能与组合仍待实机验证。
