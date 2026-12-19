# 🖥️ RackNerd VPS 自建 Xray Reality 节点方案

> 适用：RackNerd（或任意有公网 IP 的便宜 VPS）→ 搭建 VLESS + Reality 代理节点，配合 v2rayN / Clash / Mihomo 使用。
> 配套脚本在本目录：`install-xray-reality.sh`、`enable-bbr.sh`。

---

## 一、为什么选 RackNerd

| 项目 | 说明 |
|---|---|
| 价格 | 年付套餐常年 **$10~$30/年**（1C / 1GB~2GB 内存 / 20~50GB 硬盘 / 2~3TB 流量），几乎是最便宜的带独立公网 IP 的 VPS |
| 网络 | 美国洛杉矶等机房，到国内的延迟一般 150~250ms；部分套餐是 9929 / CMIN2 回程会好些 |
| 优势 | 独立 IPv4、可装任意系统（Debian / Ubuntu / CentOS）、不限流量的套餐也不少 |
| 购买 | [RackNerd 购买链接（含优惠）](https://my.racknerd.com/aff.php?aff=5771) → 选套餐 → 系统选 **Debian 11/12** 或 **Ubuntu 22.04** → 下单（支付宝/PayPal/信用卡）→ 邮件收到 root 密码和 IP |

> 系统建议：**Debian 11/12** 或 **Ubuntu 20.04/22.04**（内核自带 BBR，无需换内核）。
> 如果买的是 CentOS 7 系统，记得先按「yum 源修复」处理（见下文）。

---

## 二、整体流程

```
买 VPS → SSH 登录 → 更新系统 → 安装 Xray（VLESS+Reality）→ 开 BBR → 放行端口 → 客户端导入 → 测试
```

## 三、第一步：SSH 登录

```bash
ssh root@你的VPS_IP
```

第一次连接会提示 fingerprint，输入 `yes`，再输入邮件里的 root 密码。

登录后建议：

```bash
apt update && apt upgrade -y        # Debian/Ubuntu
# 或 CentOS/RHEL: yum update -y
```

## 四、第二步：安装 Xray（VLESS + Reality）

把本目录的 `install-xray-reality.sh` 上传到服务器并执行：

```bash
# 本地上传（PowerShell）
scp F:\美国VPN\install-xray-reality.sh root@你的IP:/root/

# 服务器上执行
sudo bash /root/install-xray-reality.sh
```

脚本会：
1. 装依赖（curl、openssl、unzip）
2. 检查/放行 443 端口
3. 检测伪装站 TLS1.3
4. 安装 Xray-core 官方版
5. 生成 UUID、密钥、shortId，写 `/usr/local/etc/xray/config.json`
6. 启动 xray 服务
7. 输出 **节点信息** 到 `/root/xray-node-info.txt`，并生成 **分享链接**（可直接粘进客户端，或手机扫码）

**脚本顶部可改的参数**（`PORT`、`SNI`、`REMARK`）：
- `PORT`：默认 443；被占用就改成 8443 等，改完记得在防火墙放行
- `SNI`：伪装目标，默认 `www.microsoft.com`，需支持 TLS1.3（如 `www.samsung.com`、`www.apple.com`）

执行完会打印类似：

```
地址(address)  : 1.2.3.4
端口(port)     : 443
用户ID(uuid)   : xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
公钥(pbk)      : xxxxx
ShortId(sid)   : xxxxx
伪装域名(sni)  : www.microsoft.com
指纹(fp)       : chrome
流控(flow)     : xtls-rprx-vision
传输方式       : tcp + reality

分享链接: vless://uuid@1.2.3.4:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.microsoft.com&fp=chrome&pbk=...&sid=...&type=tcp&headerType=none#US-VPS-Reality
```

> ⚠️ 这条分享链接就是你的节点凭据，**不要外传**。

## 五、第三步：开启 BBR 加速（可选但推荐）

BBR 对跨境线路有明显提速作用。**Debian/Ubuntu 新内核已内置 BBR**，只需写 sysctl：

```bash
cat >/etc/sysctl.d/99-bbr.conf <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
EOF
sysctl -p /etc/sysctl.d/99-bbr.conf
sysctl net.ipv4.tcp_congestion_control    # 应显示 bbr
```

**如果是 CentOS 7 / 老内核**：用本目录的 `enable-bbr.sh`（Oracle UEK 内核改造版，换内核后重启生效）：

```bash
scp F:\美国VPN\enable-bbr.sh root@你的IP:/root/
sudo bash /root/enable-bbr.sh      # 会 reboot，重启后 sysctl 生效
```

## 六、第四步：放行端口

- **RackNerd 没有安全组**，一般无需在面板放行；只要服务器本机防火墙放行即可
- 本机防火墙：
  - firewalld：`firewall-cmd --permanent --add-port=443/tcp && firewall-cmd --reload`
  - ufw：`ufw allow 443/tcp`
- 脚本已自动处理 firewalld，若你用 ufw 请手动放行

## 七、第五步：客户端导入

### v2rayN（Windows，已放网盘）
1. 打开 v2rayN → 服务器 → **从剪贴板导入**（先把分享链接复制到剪贴板）
2. 或：服务器列表点「+」→ 选择 **VLESS** → 填入 地址/端口/UUID/pbk/sid/sni/flow
3. 启动所选服务器 → 开启系统代理

### Clash / Mihomo（配置文件在 `mihomo-vless-reality.yaml`）
```yaml
proxies:
  - name: US-VPS-Reality
    type: vless
    server: 1.2.3.4
    port: 443
    uuid: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.microsoft.com
    reality-opts:
      public-key: xxxxx
      short-id: xxxxx
    client-fingerprint: chrome
```

### 手机
v2rayNG（Android）/ Shadowrocket（iOS）→ 扫脚本输出的二维码，或粘贴分享链接。

## 八、常问问题 / 排错

| 问题 | 处理 |
|---|---|
| 连不上，端口没监听 | `systemctl status xray`、`journalctl -u xray -n 50` 看日志 |
| 443 被占用 | 改脚本 `PORT` 为 8443 等，重跑脚本，并在客户端改端口 |
| TLS 握手失败 / 伪装失败 | 换 SNI（`www.samsung.com`、`www.apple.com` 等支持 TLS1.3 的站） |
| CentOS 7 装不了包 | CentOS 7 已 EOL，yum 源要指到 `vault.centos.org`（见 README.md「修复 yum 源」） |
| 节点被墙 | 换 IP（RackNerd 可付费/工单换）、换端口、换 SNI、升级 Xray（`bash -c "$(curl -fsSL https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install`） |
| 速度慢 | 开 BBR；换 9929/CMIN2 线路的套餐；换时间（晚高峰拥堵） |
| 无法访问 IPv6 | Reality 走 IPv4 即可，不影响 |

## 九、安全与维护

- 定期 `apt upgrade / yum update` 更新系统
- 定期升级 Xray：`bash -c "$(curl -fsSL https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install`
- 备份 `/usr/local/etc/xray/config.json` 和 `/root/xray-node-info.txt`
- 只给自己用，不要公开分享链接（容易被滥用导致 IP 被封）
- 建议改 SSH 端口 / 禁用密码登录（可选，自行评估）

---

## 相关脚本一览

| 文件 | 用途 |
|---|---|
| `install-xray-reality.sh` | Xray VLESS+Reality 一键安装 |
| `enable-bbr.sh` | CentOS 7 老内核开 BBR（Oracle UEK 内核） |
| `mihomo-vless-reality.yaml` | Clash/Mihomo 客户端配置模板 |
| `节点信息.txt` | 已搭建节点的信息（敏感，勿外传） |
