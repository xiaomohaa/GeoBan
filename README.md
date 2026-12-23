# GeoBan

Linux 服务器访问管理面板，支持按网站查看访问 IP、筛选 SSH 事件、查询归属地、管理全局和端口策略、手动封禁与自动封禁。此仓库提供 **Linux x86_64 安装包和使用说明**。

[下载安装包](https://github.com/xiaomohaa/GeoBan/releases/latest/download/geoban-linux-amd64.tar.gz) · [版本和校验文件](https://github.com/xiaomohaa/GeoBan/releases/latest)

## 新服务器安装

使用运行 systemd 的 x86_64 Linux。需有 Bash、curl、tar、gzip、sha256sum、iproute2、util-linux 和系统账号管理工具。在 Ubuntu 或 OpenCloudOS 上准备一个单独的 HTTPS 域名，将它反代到同机的 **127.0.0.1:54967**，无需向公网开放这个端口。准备好域名和后台密码后，在服务器交互终端执行以下命令。

```bash
(
  set -eu
  umask 077
  mkdir -p "$HOME/geoban-releases"
  cd "$(mktemp -d "$HOME/geoban-releases/install.XXXXXXXX")"
  echo "解压目录 $(pwd)"
  url=https://github.com/xiaomohaa/GeoBan/releases/latest/download
  curl -fLSs --retry 3 -O "$url/geoban-linux-amd64.tar.gz"
  curl -fLSs --retry 3 -O "$url/SHA256SUMS"
  sha256sum -c SHA256SUMS
  tar -xzf geoban-linux-amd64.tar.gz
  sudo ./start.sh
)
```

使用 root 身份且系统未安装 sudo 时，去掉命令中的 `sudo`。首次安装会询问域名（不带协议）、用户名（默认 admin）和密码（14–128 个字符）。打开 `https://你的域名` 登录。再次执行 `start.sh` 只启动已有服务。安装包解压目录和实际数据目录相互独立。

首次安装会尝试从 GitHub 下载双栈国家库。若网络不通，可先登录面板，在「IP 地址库」重新下载或导入，检查后保存。省市库可单独更新。安装包不附带第三方 IP 数据，使用时请遵守各数据源的许可。

### Nginx 反代

在独立 HTTPS 站点里配置以下内容，已有 `location /` 时请修改原配置。完整示例见包内 `templates/nginx-location.conf`。设置后检查 Nginx 配置并重载。

```nginx
location / {
    proxy_pass http://127.0.0.1:54967;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto https;
    proxy_cache off;
    proxy_read_timeout 300s;
    client_max_body_size 256m;
}
```

此示例适用于 Nginx 直接接收客户端请求。前面还有 CDN 或其他代理时，请先在 Nginx 端限定可信代理并还原客户端 IP，否则请先关闭基于网站来源的自动封禁。

### 启用防火墙管理（可选）

新装默认只观察。脚本不会改写现有 Nginx、UFW 或 firewalld 配置。需要实际封禁时，先确认公网网卡为 `eth0`、SSH 监听 TCP 22，已安装 nftables 和 Python 3，已保存双栈国家库。保留 SSH 会话并确认可以通过云控制台应急登录。在解压目录运行以下命令。

```bash
sudo ./enable-firewall.sh
```

按提示输入**管理员的固定公网出口 IP**。该步骤开放管理功能，拦截规则需在后台检查后手动应用。先核对管理地址、SSH 和站点例外，再应用策略。共用出口或经过代理时请谨慎设置自动封禁。网卡或 SSH 端口不符合条件时请保留观察模式。

## 更新

- **已安装 0.4.0 或更高版本**，登录后台打开「系统更新」，点击「检查更新」。需要升级时，保存草稿后点击「更新至最新版」并确认。升级期间后台短暂重启，请重新登录。也可在服务器上使用下面的命令。
- **已有 0.3.x 服务**，先备份配置和数据，确认原服务正常，再按上面的下载步骤将最后一行换为 `sudo ./upgrade.sh`。这一步只需执行一次，要求标准的 `/home/geoban` 目录和 `geoban.service`，主目录和程序由 root 管理。旧版不支持直接从网页升级。
- 在线升级需要访问 GitHub Releases，免登录。程序会验证 Ed25519 签名和安装包 SHA-256，拒绝降级，只替换已安装的程序文件，保留账号、数据、策略和服务设置。更新后如健康检查失败会尝试恢复旧程序。切勿在升级中途关机。手工升级前建议保留快照。

```bash
sudo /home/geoban/bin/geoban update -check
sudo /home/geoban/bin/geoban update
```

## 日常维护

```bash
sudo systemctl status geoban geoban-update.socket
sudo systemctl restart geoban
sudo journalctl -u geoban -n 50 --no-pager
sudo tail -n 50 /home/geoban/geoban.log
```

程序和业务数据位于 `/home/geoban`，包括 `auth/`、`data/` 及可选的 `firewall/`。系统服务单元位于 `/etc/systemd/system/`。后台「日志与采集」可设置 GeoBan 日志和快照保留时间，默认 7 天。原始网站及系统日志仍由原服务管理。未开启对应日志或超出保留期时，部分统计可能不完整。

找不到「系统更新」时，请确认使用的是安装版托管后台，检查 `geoban-update.socket`。若已是 0.4.0 或更高版本且升级服务缺失，可在对应版本解压目录执行 `sudo ./enable-updates.sh`。在线升级不需要把 GitHub 密码或令牌填进后台。
