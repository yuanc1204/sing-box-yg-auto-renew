# sing-box-yg-auto-renew

这是一个面向 VPS 的 sing-box-yg 维护版，重点修复 ACME 证书自动续签、证书部署和 Hysteria2 分享链接导出问题。

## 安装

```bash
bash <(curl -Ls https://raw.githubusercontent.com/yuanc1204/sing-box-yg-auto-renew/main/sb.sh)
```

安装后使用 `sb` 打开菜单。

## 修复内容

- ACME 续签任务使用正确的 root crontab 格式：每日检查，但不每日强制申请证书。
- 续签后的证书自动部署到 `/root/ygkkkca/cert.crt` 和 `/root/ygkkkca/private.key`。
- ACME 续签成功后自动执行 `systemctl restart sing-box`，让 HY2 立即加载新证书。
- Hysteria2 分享链接仅在自签证书模式附带实际 `pinSHA256`；使用 Let’s Encrypt 等公认证书时不固定会轮换的叶证书，v2rayN 无需在每次续签后点击“获取证书”。
- 脚本安装、菜单更新、版本检查和随附资源下载都指向本仓库，不会更新回上游版本而丢失修复。

## 证书续签前提

域名必须解析到 VPS 的实际公网 IP，且 Let’s Encrypt 的验证方式必须可用。使用独立 80 端口验证时，请确保 TCP 80 能从公网访问且未被其他服务占用。

查看当前证书日期：

```bash
openssl x509 -in /root/ygkkkca/cert.crt -noout -dates
```

手动检查/续签所有已到期证书：

```bash
/root/.acme.sh/acme.sh --cron
```

## Hysteria2 客户端

对于本仓库申请的有效公认证书，客户端保持 `sni` 为证书域名、`insecure=0` 即可；不要固定旧的完整证书或叶证书指纹。这样服务器自动续签后客户端可直接连接。

自签证书模式会导出对应的 `pinSHA256`，用于固定服务器身份。

## 来源

本项目基于 [yonggekkk/sing-box-yg](https://github.com/yonggekkk/sing-box-yg) 维护，保留原项目的许可证和其他功能代码；本仓库仅聚焦于证书生命周期与 HY2 链接可靠性修复。
