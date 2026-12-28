# 胡桃延续版备用下载站

[最新发布](https://github.com/SnapHutaoExtended/Snap.Hutao.Extended.Static/releases/latest) · [安装说明](https://docs.hutao.dakang233.com/zh/quick-start) · [源码与仓库](https://docs.hutao.dakang233.com/zh/development/repositories) · [问题反馈](https://docs.hutao.dakang233.com/zh/statements/bug-report)

**胡桃非官方延续版**（Snap Hutao Unofficial Extended，简称 HutaoUE）由 [SnapHutaoExtended](https://github.com/SnapHutaoExtended) 独立维护。这里提供签名安装包和资源样本。Windows x64 用户首次安装请选择 Releases 中的 `.exe` 安装器。

[安装器源码](https://github.com/SnapHutaoExtended/Snap.Hutao.Extended.Deployment) · [客户端源码](https://github.com/SnapHutaoExtended/Snap.Hutao.Extended) · [下载页面源码](https://github.com/SnapHutaoExtended/Snap.Hutao.Extended.Docs/blob/main/docs/.vitepress/theme/components/DownloadPage.vue)

## [2.1.11.0 Release](https://github.com/SnapHutaoExtended/Snap.Hutao.Extended.Static/releases/tag/v2.1.11.0)

| 文件 | GitHub Releases | Cloudflare R2 |
| --- | --- | --- |
| 安装器 1.0.8 | [下载 EXE](https://github.com/SnapHutaoExtended/Snap.Hutao.Extended.Static/releases/download/v2.1.11.0/Snap.Hutao.Extended.Deployment_1.0.8_x64.exe) | [下载 EXE](https://static-hutao.dakang233.com/_assets/Snap.Hutao.Extended.Deployment_1.0.8_x64.exe) |
| 客户端 2.1.11.0 | [下载 MSIX](https://github.com/SnapHutaoExtended/Snap.Hutao.Extended.Static/releases/download/v2.1.11.0/Snap.Hutao.Extended_2.1.11.0_x64.msix) | [下载 MSIX](https://static-hutao.dakang233.com/_assets/Snap.Hutao.Extended_2.1.11.0_x64.msix) |

两种下载方式提供相同文件。使用 `Get-FileHash -Algorithm SHA256 .\文件名` 与 [SHA256SUMS.txt](SHA256SUMS.txt) 核对。客户端包适合已配置信任和桌面版 VCLibs 的设备。首次使用时建议运行安装器，它从 R2 获取安装清单、所需依赖和客户端包。

### 证书和数据

- 安装器与客户端使用 SnapHutaoExtended 代码签名证书。首次安装将请求把 Dakang233 Root CA 及签发中间证书导入本机相应的证书存储。信任对设备所有用户生效，可能使该 CA 签发的其他证书也获得信任。请核对指纹，仅在信任发行者时继续。
- 根证书 SHA-256 为 `94135C0CF2716E9F7371C9CAFCF9DE242E1267B293E25F58AB6C28F8787A900D`。
- 请先退出所有版本的胡桃。只找到一个数据库时，应用会备份后接管。发现多个数据库时，核对路径、大小、修改时间再选择。兼容库直接使用，旧结构按需升级。账号记录会保留，服务仍可能要求重新验证。
- 新库默认存放于 `文档\Hutao`。在卸载旧版本前，请确认使用的数据库已在包外。若旧版导入的副本中缺少账号，请选择记录完整的原库。不要用一份库覆盖另一份。[保留账号和数据库](https://docs.hutao.dakang233.com/zh/advanced/msix-migration)

### 文件来源

本次发布只包含签名安装器和客户端包。用于比较下载速度的三份样本保留在 [v2.1.6.0](https://github.com/SnapHutaoExtended/Snap.Hutao.Extended.Static/releases/tag/v2.1.6.0)。`GenshinMetadata.CHS.hutaobin` 由 [Snap.Metadata](https://github.com/SnapHutaoExtended/Snap.Metadata) 构建，随附[元数据许可](LICENSE.Snap.Metadata)。`Talent.zip` 和 `UI_ItemIcon_106.png` 来自已发布的首次初始化资源，游戏图像版权归相应权利人所有。正常安装无需手动下载这三项资源。

**Snap Hutao Unofficial Extended (HutaoUE)** is listed as **Snap Hutao Extended** in Windows. For Windows x64, download the signed Deployment EXE under [Releases](https://github.com/SnapHutaoExtended/Snap.Hutao.Extended.Static/releases/latest). [Installation guide](https://docs.hutao.dakang233.com/en/quick-start) · [Source repositories](https://docs.hutao.dakang233.com/en/development/repositories). On first install, approval adds the root and intermediate CA certificates to the machine stores for all users. Verify the SHA-256 fingerprint above and proceed only if you trust the issuer.

[Keeping your accounts and databases](https://docs.hutao.dakang233.com/en/advanced/msix-migration) · The app backs up your database before adopting it. Choose the original if an older import has incomplete records. Keep each copy when both contain new data.
