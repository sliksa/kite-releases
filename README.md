# Kite Releases

**Kite（纸鸢）** 的二进制发布仓库，仅存放 Linux / Windows 发布包与校验文件。Kite 为 egui 原生界面与 sing-box 单内核，发布包随包内置 sing-box 内核。

源码仓库为私有，不在此提供。请前往 [Releases](https://github.com/sliksa/kite-releases/releases) 下载最新版本。

## 发布包说明

- **Linux**：`kite-v<版本>-linux-x86_64.tar.gz`
- **Windows**：`kite-v<版本>-windows-x86_64-portable.zip`，解压后运行 `start.cmd`
- **校验文件**：`SHA256SUMS` 汇总清单与 `SHA256SUMS.minisign` 签名。客户端自更新会先用 minisign 验签清单，再按 SHA256 强校验发布包，验签或摘要不符一律拒收

手动校验示例：

```bash
sha256sum -c SHA256SUMS
minisign -V -p kite-release.pub -m SHA256SUMS -x SHA256SUMS.minisign
```
