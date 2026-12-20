# **👋你好！这里是 OmenTwwnmfm！**

## 项目
- [vaultwarden-backup-manager](https://github.com/OmenTwwnmfm/vaultwarden-backup-manager) — Vaultwarden 备份/恢复管理器：加密快照、签名校验、GitHub + WebDAV 双目标、签名自更新。支持 1Panel / Docker Compose / Docker Run 部署。
- [vaultwarden-hardening-manager](https://github.com/OmenTwwnmfm/vaultwarden-hardening-manager) — Vaultwarden 所在主机的安全加固管理器：SSH/PAM/防火墙加固、变更确认与自动回滚、签名自更新。
- [tailscale-vps-manager](https://github.com/OmenTwwnmfm/tailscale-vps-manager) — VPS 零公网入站管理器（命令 `tvm`）：Tailscale 管理面、Cloudflare Tunnel 公开应用、带确认与自动回滚的锁网流程；当前为 experimental 预发布，签名自更新尚未启用。

<a href="https://ghfind.com/u/omentwwnmfm?ref=badge">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://ghfind.com/api/card/mini/omentwwnmfm?theme=dark&lang=zh" />
    <img src="https://ghfind.com/api/card/mini/omentwwnmfm?theme=light&lang=zh" alt="GitHub Roast 评分卡" width="440" />
  </picture>
</a>

<a id="vhm-maintainer-signing-key"></a>

## 维护者签名公钥

各项目使用不同的**专用 Ed25519 SSH** 密钥签署维护者提交和正式版本标签，钥匙互不通用，用于验证项目代码与发布版本的维护者身份和完整性；启用签名更新前，请按项目核对这里与项目文档中的公钥指纹，两处一致再安装可信公钥。

### VBM 维护者签名公钥

Vaultwarden Backup Manager 使用以下专用签名公钥。

公钥指纹：`SHA256:pgeB7ayCw3Mif6QpGQXpXcf6YOfE2LcXbT9YSiVzMDs`

公钥：
​```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDlWOYkhxUOm1p7j1/xoBx8OyIa3msFjIKw5/fKvf2Ef OmenTwwnmfm vaultwarden-backup-manager code signing 2026-12-11
​```

安装或更新时，先核对指纹，再按项目文档配置可信公钥并验证签名。详见[验证与迁移步骤](https://github.com/OmenTwwnmfm/vaultwarden-backup-manager/blob/main/docs/维护者签名.md)。

### VHM 维护者签名公钥

Vaultwarden Hardening Manager 使用以下专用签名公钥。

公钥指纹：`SHA256:1EniG6dNmegDkhCKvgXmL3uZWLN/YsqWJD2Ei4cUQEE` 

公钥：
​```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIB2HhYq5pPL8jQlHACPILE5HjRlDJfgPTA4IUUFBvzfi OmenTwwnmfm vaultwarden-hardening-manager code signing 2026-12-09
​```

安装或更新时，先核对指纹，再按项目文档配置可信公钥并验证签名。详见[公钥与验证步骤](https://github.com/OmenTwwnmfm/vaultwarden-hardening-manager/blob/main/docs/维护者签名.md)。

<a id="tvm-maintainer-signing-key"></a>

### TVM 维护者签名公钥

Tailscale VPS Manager 使用以下专用签名公钥，与 VBM、VHM 的钥匙互不通用。

公钥指纹：`SHA256:SsXM5w5ceggTS2jIItprVFrhQS1RmnO5L0xzSlDmoc8`

公钥：
```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIL05OqbXWnQrGD6ORaR2spqA8Sa55TuQTzm9N+M9AOsE OmenTwwnmfm tailscale-vps-manager code signing 2026-12-13
```

安装可信公钥前，先与项目仓库公布的指纹逐字核对，再按[公钥与验证步骤](https://github.com/OmenTwwnmfm/tailscale-vps-manager/blob/main/docs/维护者签名.md)验证签名。公钥在此公布不代表 GitHub 账户已注册 Signing Key，也不代表正式版本已发布或签名自更新已启用；当前 TVM 的签名自更新仍未启用。
