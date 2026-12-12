## **你好！👋**

### **✨ 这里是 OmenTwwnmfm！✨**

#### **个人博客**
#### **https://www.omentwwnmfm.top/**

<a href="https://ghfind.com/u/omentwwnmfm?ref=badge">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://ghfind.com/api/card/mini/omentwwnmfm?theme=dark&lang=zh" />
    <img src="https://ghfind.com/api/card/mini/omentwwnmfm?theme=light&lang=zh" alt="GitHub Roast 评分卡" width="440" />
  </picture>
</a>

<a id="vhm-maintainer-signing-key"></a>

## 维护者签名公钥

两个项目使用**不同的**专用 Ed25519 SSH 密钥签署维护者提交，钥匙互不通用。启用签名更新前，请按项目核对这里与项目文档中的公钥指纹，两处一致再安装可信公钥。

### VBM（Vaultwarden Backup Manager）

自 v1.8.0 起，维护者提交和正式版本标签均使用专用密钥签名，用于验证项目代码与发布版本的维护者身份和完整性。

公钥指纹：`SHA256:pgeB7ayCw3Mif6QpGQXpXcf6YOfE2LcXbT9YSiVzMDs`

公钥：
​```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDlWOYkhxUOm1p7j1/xoBx8OyIa3msFjIKw5/fKvf2Ef OmenTwwnmfm vaultwarden-backup-manager code signing 2026-12-11
​```

首次从旧版迁移时，先核对指纹，再按指南安装可信公钥；配置完成后，可通过 VBM 主菜单 [22] 验签更新。详见[验证与迁移步骤](https://github.com/OmenTwwnmfm/vaultwarden-backup-manager/blob/main/docs/维护者签名.md)。

### VHM（Vaultwarden Hardening Manager）

自 v0.7.1 起，维护者提交和正式版本标签均使用专用密钥签名，用于验证项目代码的维护者身份和完整性。

公钥指纹：`SHA256:1EniG6dNmegDkhCKvgXmL3uZWLN/YsqWJD2Ei4cUQEE` 

公钥：
​```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIB2HhYq5pPL8jQlHACPILE5HjRlDJfgPTA4IUUFBvzfi OmenTwwnmfm vaultwarden-hardening-manager code signing 2026-12-09
​```

安装或更新时，先核对指纹，再按项目文档配置可信公钥并验证签名。详见[公钥与验证步骤](https://github.com/OmenTwwnmfm/vaultwarden-hardening-manager/blob/main/docs/维护者签名.md)。


======================================================


### VBM 维护者签名公钥

Vaultwarden Backup Manager（VBM）从 v1.8.0 起，使用专用 Ed25519 SSH 密钥签署维护者提交和正式版本标签。签名用于验证项目代码与发布版本的维护者身份和完整性。

公钥的 SHA256 指纹为 `SHA256:pgeB7ayCw3Mif6QpGQXpXcf6YOfE2LcXbT9YSiVzMDs`。

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDlWOYkhxUOm1p7j1/xoBx8OyIa3msFjIKw5/fKvf2Ef OmenTwwnmfm vaultwarden-backup-manager code signing 2026-12-11
```

首次从旧版迁移时，先核对这里与项目文档中的公钥指纹，再按指南安装可信公钥。配置完成后，可通过 VBM 主菜单 `[22]` 验签更新。[验证与迁移步骤](https://github.com/OmenTwwnmfm/vaultwarden-backup-manager/blob/main/docs/%E7%BB%B4%E6%8A%A4%E8%80%85%E7%AD%BE%E5%90%8D.md)

### VHM 维护者签名公钥

Vaultwarden Hardening Manager（VHM）从 v0.7.1 起，使用专用 Ed25519 SSH 密钥签署维护者提交。签名用于验证项目代码的维护者身份和完整性。

公钥的 SHA256 指纹为 `SHA256:1EniG6dNmegDkhCKvgXmL3uZWLN/YsqWJD2Ei4cUQEE`。

安装或更新时，先核对公钥指纹，再按项目文档配置可信公钥并验证签名。[公钥与验证步骤](https://github.com/OmenTwwnmfm/vaultwarden-hardening-manager/blob/main/docs/%E7%BB%B4%E6%8A%A4%E8%80%85%E7%AD%BE%E5%90%8D.md)

<a id="vbm-maintainer-signing-key"></a>
