# SR7420 WOE TX 全量 kmod 软件源

本仓库提供 SR7420 **usb44-woe-tx-20261201**（5 GHz Wi-Fi 下行硬件加速版）对应的全量 1109 个 kmod APK、1 个 kernel APK 及统一签名索引 `packages.adb`。

- 架构：`aarch64_cortex-a53`
- 完整 kernel ABI：`6.18.60~2b497291254683b6ce56b38338fafb7e-r1`
- 索引：`aarch64_cortex-a53/6.18.60~2b497291254683b6ce56b38338fafb7e-r1/packages.adb`
- 软件源配置：`repositories/sr7420-woe-tx.list`
- 公钥：`keys/public-key.pem`（与配套镜像及 r2 信任公钥一致；不包含私钥）
- 对应固件发行：[usb44-woe-tx-20261201](https://github.com/liuchuhan1/sr7420-immortalwrt/releases/tag/usb44-woe-tx-20261201)

## 相对 r2 全量源的更新

在保留 r2 其余 1107 个同 ABI 签名包不变的基础上，以下 3 个模块替换为已实测的 5 GHz WOE TX（b6）版本并重新生成签名索引：

- `kmod-ath12k-6.18.60.6.18.26-r2.apk`
- `kmod-zte-fnoffload-6.18.60-r2.apk`
- `kmod-zte-npu-6.18.60-r2.apk`

历史仓库 `sr7420-kmods`（r1）与 `sr7420-kmods-r2`（r2）均保持不变。

## 使用方法

在路由器上将以下地址写入 `/etc/apk/repositories.d/sr7420.list` 后执行 `apk update`：

```text
https://raw.githubusercontent.com/liuchuhan1/sr7420-kmods-woe-tx/main/aarch64_cortex-a53/6.18.60~2b497291254683b6ce56b38338fafb7e-r1/packages.adb
```

每个 APK 的大小与 SHA256 见同目录 `manifest.json`。1110 个 APK 与 `packages.adb` 均已通过宿主 `apk verify` 签名校验。
