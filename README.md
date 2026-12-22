# sing-box-yg-auto-renew

这是一个面向 VPS 的 sing-box-yg 维护版，重点修复 ACME 证书自动续签、证书部署和 Hysteria2 分享链接导出问题。

## 安装

```bash
bash <(curl -Ls https://raw.githubusercontent.com/yuanc1204/sing-box-yg-auto-renew/main/sb.sh)
```

安装后使用 `sb` 打开菜单。

## 原项目问题与本项目修复

本项目不改变原脚本的协议、端口或菜单功能，只处理证书生命周期和 HY2 分享链接的可靠性问题。

| 原项目/旧安装中可能出现的问题 | 会造成什么结果 | 本项目如何处理 |
| --- | --- | --- |
| 旧安装可能在 root 的用户 crontab 中留下 `root bash ~/.acme.sh/acme.sh --cron -f`。用户 crontab 不需要 `root` 字段，`root` 会被当作命令；`-f` 还会要求每天强制续签。 | ACME 检查没有真正执行，或产生无意义的强制续签；证书最终过期。 | 删除错误行，写入标准的每日 `acme.sh --cron` 检查任务。它只在 ACME 判定需要续签时申请证书。 |
| acme.sh 的已保存部署路径和重启命令可能仍指向旧的 nginx/x-ui 或其他证书目录，而 sing-box HY2 实际使用 `/root/ygkkkca/cert.crt` 与 `private.key`。 | 即使 ACME 成功签发新证书，HY2 仍读取旧证书；或 sing-box 没有重启加载新证书。 | 每次通过本脚本申请/管理 ACME 后，都重新绑定部署路径到 `/root/ygkkkca/` 并保存 `systemctl restart sing-box` 作为续签钩子。 |
| 原 `sb.sh` 只在密钥路径严格等于 `/etc/s-box/private.key` 时计算 HY2 指纹；其他路径仍无条件导出 `pinSHA256=`。 | 自签或自定义证书路径可能导出空 pin；链接含义不清，容易误以为已固定证书。 | 从 HY2 inbound 的实际 `certificate_path` 读取证书并计算指纹；仅自签模式附带非空 `pinSHA256`。 |
| 原 HY2 导出行把 `insecure=0` 写死。 | 自签模式的导出链接与证书校验策略不一致。 | 公认证书导出 `insecure=0`；自签模式导出 `insecure=1` 加实际 pin。 |
| 从自定义副本安装后，原脚本的更新、版本检查和资源下载仍会回到上游 `yonggekkk/sing-box-yg`。 | 一次菜单更新就会覆盖本地修复。 | 安装、更新、版本检查及随附资源下载全部固定到本仓库。 |

### 对客户端意味着什么

- 使用 Let’s Encrypt 等公认证书时：链接不固定会轮换的叶证书，v2rayN 保持 `sni=域名`、`insecure=0` 即可。服务端自动续签后，客户端无需点击“获取证书”。
- 使用自签证书时：链接会携带当前证书的 `pinSHA256`，并使用与自签验证匹配的 TLS 设置。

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

## 首次安装：UDP/Socket 缓冲区调优

首次安装（`instsllsingbox`）时，脚本会新增交互式选项，用于设置系统网络最大缓冲区 `net.core.rmem_max` 与 `net.core.wmem_max`（持久化写入 `/etc/sysctl.d/99-z-sing-box-buffer.conf`，并在卸载时自动清理）。

Linux 默认缓冲区约 `208 KB`，在高延迟 VPS 上运行 Hysteria2 / TUIC 等 UDP 协议容易丢包限速。推荐大小如下：

| 场景 | 推荐大小 |
| --- | --- |
| 高延迟 VPS（150ms–300ms+，如美西/美东/欧洲），1G 内存及以下 | `8 MB`（默认选项，兼顾速度与内存） |
| 高延迟 VPS，2G 内存及以上 / 大带宽（500M–1G+） | `16 MB` |
| 低延迟 VPS（<80ms，如香港/日本/新加坡） | `4 MB` – `8 MB` |

也支持自定义 `1`–`128 MB` 之间的整数或跳过保持系统默认；如果当前虚拟化环境不支持修改内核参数，脚本会提示并跳过，不会中断安装。

## Hysteria2 客户端

对于本仓库申请的有效公认证书，客户端保持 `sni` 为证书域名、`insecure=0` 即可；不要固定旧的完整证书或叶证书指纹。这样服务器自动续签后客户端可直接连接。

自签证书模式会导出对应的 `pinSHA256`，用于固定服务器身份。

## 来源

本项目基于 [yonggekkk/sing-box-yg](https://github.com/yonggekkk/sing-box-yg) 维护，保留原项目的许可证和其他功能代码；本仓库仅聚焦于证书生命周期与 HY2 链接可靠性修复。
