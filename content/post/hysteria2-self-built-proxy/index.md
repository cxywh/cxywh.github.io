---
title: '自建代理实操经验汇总'
author: luoji
date: 2026-11-26T23:20:00+08:00
description: '从一台空 VPS 到能用的 Hysteria2 代理：系统准备、一键脚本、客户端导入，以及每一步容易踩的坑。'
tags:
  - 代理
  - Hysteria2
  - VPS
  - Clash Verge
categories:
  - 技术
---

> **免责声明**：本文记录的代理节点搭建过程，仅用于学习与研究网络代理协议的实现原理（QUIC 传输、TLS 握手与拥塞控制等），以及进行符合目标站点 `robots.txt` 与服务条款的合法数据采集。请勿将其用于任何违反你所在国家或地区法律法规的用途；文中脚本请只在你自己的服务器上执行，因使用不当造成的一切后果由使用者自行承担。

## 0. 环境准备

自行采购港澳台或海外节点的 VPS（最好准备一个域名，了解 Cloudflare 域名托管操作，非必须）。

以下操作均对应**无域名、无托管、代理应用为 Clash Verge** 的情况，且只有 Hysteria2 协议——只能说能用，但都是最基础的配置，可能会被管控。

## 1. 协议选择

可以询问 AI 当前主流的代理协议。鉴于国内复杂的网络环境，建议稳定优先、速度其次。

我目前选择的是 **Hysteria2 协议为主，搭配 VLESS + WebSocket + TLS 为辅**。

但实际情况下可根据自己使用的代理客户端进行选择。我使用的是以 mihomo 为内核的 Clash Verge，实测下来该内核对 VLESS + Reality 这一最稳的协议的支持并不完美，所以选择 VLESS + WebSocket + TLS，牺牲了一定的稳定性。

## 2. 服务器系统选择与准备

日常生活中我们一般接触到的都是图形化操作系统，但服务器不行。尤其是用来搭建代理的轻量服务器，通常只有 2 核 CPU、1G 内存、30G 存储空间，图形化操作开销太大，所以选择命令行界面。

我选择的系统镜像是 Ubuntu 24.04。选择后一般需要配置管理员密码，要牢记，否则可能废了。之后添加防火墙规则，如图：

![某轻量应用服务器：添加防火墙规则，协议 UDP、端口 8443、来源 0.0.0.0/0](firewall-udp-8443.jpg)

上图对应的是某轻量应用服务器的防火墙：协议选 UDP，端口范围填 `8443`，来源 IP 填 `0.0.0.0/0`。

在配置好之后，如果您的服务器提供商提供了远程连接，则可以进行远程连接进入您的服务器界面。接下来我所述的是通用方法，即使用自己的电脑连接自己的服务器。

**第一步，打开 PowerShell**，无需管理员权限，是管理员也无所谓。

**第二步，尝试连接自己的服务器**，输入：

```bash
ssh root@xx.xxx.xx.xx
```

`xx.xxx.xx.xx` 替换为您的服务器公网 IP 地址，同下。

**第三步，回车**，您应该会看到：

```bash
root@xx.xxx.xx.xx's password:
```

**第四步，输入您的管理员密码**。输入时可能会遇到「输入了但什么都不显示」的情况，无需担心，输入正确密码后回车即可。

**第五步，进入服务器**。成功后就会进入到服务器操作系统的界面。

**第六步，断开连接**。关掉 PowerShell，或在已进入的操作系统界面输入 `exit` 回车。

以上均为熟悉系统，了解的直接跳过，无所谓。

## 3. 脚本安装与执行

将下面代码保存为 `.sh` 文件。注意开启文件名后缀显示，不要保存成 `.sh.txt` 了。

具体操作如下：在英文名文件夹下右击「新建文本文档」，打开，把代码复制粘贴，保存，关闭；右击重命名为 `hy2setup.sh`，回车确定。正常情况下会弹出弹窗警告，提示修改文件名后缀可能会导致文件不可用；如果没有弹窗警告，大概率是只改了文件名没改后缀，则不成功。

```bash
#!/usr/bin/env bash
# Hysteria2 one-click setup, self-signed cert, no domain. Usage: bash hy2setup.sh
set -euo pipefail
IP="${IP:-}"; PORT="${PORT:-8443}"
CONF_DIR=/etc/hysteria; CONF=$CONF_DIR/config.yaml; PW_FILE=$CONF_DIR/passwords.txt
CERT=$CONF_DIR/cert.pem; KEY=$CONF_DIR/key.pem; CLIENT=$CONF_DIR/general.yaml
fail() { printf '\nError: %s\n' "$*" >&2; exit 1; }
[[ ${EUID} -eq 0 ]] || fail "run as root: sudo -i, then bash hy2setup.sh"
if [[ -z $IP ]]; then
  for u in https://api.ipify.org https://ifconfig.me/ip https://ipinfo.io/ip; do
    t=$(curl -4 -s --max-time 5 "$u" 2>/dev/null | tr -d '[:space:]' || true)
    [[ $t =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}$ ]] && { IP=$t; break; }
  done
fi
[[ -n $IP ]] || fail "cannot detect public ip, retry with: IP=1.2.3.4 bash hy2setup.sh"
echo "public ip: $IP"
command -v curl >/dev/null 2>&1 || {
  apt-get update -y >/dev/null 2>&1 || true
  apt-get install -y curl >/dev/null 2>&1 || fail "install curl failed"
}
command -v openssl >/dev/null 2>&1 || apt-get install -y openssl >/dev/null 2>&1 || fail "install openssl failed"
command -v hysteria >/dev/null 2>&1 || {
  bash <(curl -fsSL https://get.hy2.sh/) >/dev/null 2>&1 || fail "install hysteria2 failed, check network"
}
command -v ss >/dev/null 2>&1 || apt-get install -y iproute2 >/dev/null 2>&1 || true
if ! systemctl is-active --quiet hysteria-server 2>/dev/null; then
  ss -lunp 2>/dev/null | grep -qE ":$PORT[[:space:]]" && fail "udp $PORT already in use"
fi
install -d -m 755 "$CONF_DIR"
PASS=""
if [[ -s $PW_FILE ]]; then
  line=$(head -n 1 "$PW_FILE" || true)
  PASS=${line#*:}
fi
[[ -n $PASS ]] || PASS=$(openssl rand -hex 8 2>/dev/null || head -c 8 /dev/urandom | od -An -tx1 | tr -d ' \n')
printf 'general:%s\n' "$PASS" > "$PW_FILE"
chmod 600 "$PW_FILE"
if [[ ! -f $CERT || ! -f $KEY ]]; then
  openssl req -x509 -nodes -newkey rsa:2048 -days 3650 -keyout "$KEY" -out "$CERT" \
    -subj "/CN=$IP" -addext "subjectAltName=IP:$IP" >/dev/null 2>&1 \
    || fail "generate certificate failed"
fi
cat > "$CLIENT" <<EOF
mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
ipv6: false
dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  nameserver:
    - 223.5.5.5
    - 119.29.29.29
  nameserver-policy:
    "geosite:geolocation-!cn":
      - https://1.1.1.1/dns-query#PROXY
      - https://8.8.8.8/dns-query#PROXY
proxies:
  - name: hy2
    type: hysteria2
    server: $IP
    port: $PORT
    password: "general:$PASS"
    sni: $IP
    skip-cert-verify: true
proxy-groups:
  - name: PROXY
    type: select
    proxies:
      - hy2
      - DIRECT
rules:
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - IP-CIDR,100.64.0.0/10,DIRECT,no-resolve
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
EOF
chmod 600 "$CLIENT"
BAK=""
if [[ -f $CONF ]]; then
  BAK="$CONF.bak.$(date +%Y%m%d-%H%M%S)"
  cp -a "$CONF" "$BAK"
fi
{
  echo "listen: :$PORT"
  echo "tls:"
  echo "  cert: $CERT"
  echo "  key: $KEY"
  echo "auth:"
  echo "  type: userpass"
  echo "  userpass:"
  echo "    general: \"$PASS\""
  echo "masquerade:"
  echo "  type: proxy"
  echo "  proxy:"
  echo "    url: https://www.bing.com/"
  echo "    rewriteHost: true"
} > "$CONF"
SVC_USER=hysteria
id -u "$SVC_USER" >/dev/null 2>&1 || SVC_USER=root
chmod 644 "$CERT"; chmod 600 "$KEY"; chmod 640 "$CONF"
if [[ $SVC_USER != root ]]; then
  chown "$SVC_USER:$SVC_USER" "$CONF" "$KEY" "$CERT" 2>/dev/null || true
  su -s /bin/sh "$SVC_USER" -c "test -r '$CONF' && test -r '$KEY' && test -r '$CERT'" 2>/dev/null \
    || fail "permission denied for $SVC_USER: chown $SVC_USER:$SVC_USER $CONF $KEY $CERT"
else
  chown root:root "$CONF" "$KEY" "$CERT" 2>/dev/null || true
fi
systemctl enable hysteria-server >/dev/null 2>&1 || true
if ! systemctl restart hysteria-server; then
  journalctl -u hysteria-server -n 15 --no-pager >&2 || true
  [[ -n $BAK ]] && echo "old config kept: $BAK" >&2
  fail "service failed to start, see log above"
fi
UP=0
for _ in $(seq 1 30); do
  if journalctl -u hysteria-server --since "3 min ago" --no-pager 2>/dev/null | grep -qi "server up and running"; then
    UP=1; break
  fi
  systemctl is-active --quiet hysteria-server || break
  sleep 2
done
if [[ $UP -ne 1 ]]; then
  journalctl -u hysteria-server -n 20 --no-pager >&2 || true
  [[ -n $BAK ]] && echo "old config kept: $BAK" >&2
  fail "service not ready: check udp $PORT in cloud firewall, port conflict, cert permissions"
fi
ss -lunp 2>/dev/null | grep -qE ":$PORT[[:space:]]" || fail "udp $PORT not listening, check $CONF"
echo "success!"
echo "server: $IP:$PORT"
echo "password: $PASS"
echo "config: $CLIENT"
echo "run on your pc:"
echo "scp root@$IP:$CLIENT ."
```

正确保存后，复制该文件路径，例如 `D:\file\hy2setup.sh`。

打开 PowerShell，输入：

```bash
scp D:\file\hy2setup.sh root@xx.xxx.xx.xx:/root/
```

将 `D:\file\hy2setup.sh` 替换为你复制的路径。

回车，还是要输入管理员密码回车，等待完成。

完成后输入：

```bash
ssh root@xx.xxx.xx.xx "bash /root/hy2setup.sh"
```

成功后会有：

```bash
success!
server: xx.xxx.xx.xx:8443
password: 16位随机值，你的密码，不重要一般不会出错
config: /etc/hysteria/general.yaml
run on your pc:
scp root@xx.xxx.xx.xx:/etc/hysteria/general.yaml .
```

失败会有相应输出，例如：

```bash
Error: udp 8443 already in use
```

此时可以询问 AI 该错误怎么解决，最好附上 `hy2setup.sh` 文件。

## 4. 最后一步

安装对应的代理客户端。如果您完全使用的是上面的脚本代码，则选择 Clash Verge。

下载官网：<https://github.com/clash-verge-rev/clash-verge-rev/releases>

下载安装完成后，打开 PowerShell 输入：

```bash
cd D:\file
scp root@xx.xxx.xx.xx:/etc/hysteria/general.yaml .
```

`cd D:\file` 意思是移动到 D 盘的 `file` 文件夹下，可换成你的文件夹名称，回车再输入下一行代码；最后的 `.` 不要忘记。

回车后去到刚刚移动到的文件夹下，找有没有一个 `general.yaml` 文件，有就对了。

之后打开安装的 Clash Verge，导入 `general.yaml` 文件，开启虚拟网卡模式即可。首次会让安装一个插件，安装就行。

检验：访问 <https://www.google.com> 看是否能够访问。
