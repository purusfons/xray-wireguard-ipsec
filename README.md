使用 Linux 内核级 `WireGuard` 或 `IPsec ESP + AES-GCM` 将一台 VPS 的指定流量中转到另一台 VPS。

适用于 Debian/Ubuntu、systemd、原生 nftables、宿主网络中的 Xray。使用面板时在面板的持久配置中合并 JSON。若使用 Docker, Xray 必须能使用宿主的隧道地址, 最简单的是 host 网络。以下命令在对应 Linux VPS 上以 root 执行, 工作目录是解压后的目录。

选 `wireguard` 或 `ipsec` 其中一种。两套模板共用隧道地址, 想切换时先停用旧隧道并移除其专用防火墙表及启动依赖, 再启用另一套。

| VPS | 公网示例        | 隧道地址     |
| --- | --------------- | ------------ |
| A   | `198.51.100.10` | `10.77.24.1` |
| B   | `203.0.113.20`  | `10.77.24.2` |

## 部署前检查

1. **地址和端口。** 在两端用 `ip -br -4 addr` 和 `ip -4 route show table all` 检查两个隧道地址是否与已有 VPC、容器或 VPN 网段重叠。已有 nftables 配置时, 用 `nft list tables` 核对表名。完整模板会替换 `inet firewall` 表, 需保留现有业务规则的主机请使用下文的合并步骤。

   在 B 执行 `ss -H -lnt 'sport = :40080'`, 无输出表示当前没有 TCP 监听占用该端口。如有冲突, 可另选空闲端口, 同步修改 A 的 Xray 出站、B 的 Xray 入站、B 的防火墙规则和验证命令。

2. **公网 UDP 往返。** WireGuard 需要 A 能访问 B 的 `UDP/51820` 并收到回包。IPsec 模板使用 `UDP/500` 和 `UDP/4500`, 两端都要允许对端收发。确认服务商允许 UDP, 在云安全组和主机防火墙中仅向对端公网 IP 放行相应的 VPN 端口, 保留已有 SSH 和 XHTTP/TLS 规则。

   两端用 `ss -H -uan` 查看待测端口是否已被本地进程占用。端口空闲时, 可用 Debian/Ubuntu 的 `netcat-openbsd` 做以下测试（若缺少命令, 安装同名软件包）。已运行 VPN 的端口直接用下文的真实隧道握手验证。

   以 WireGuard 为例, 在两台 VPS 各打开一个 SSH 终端, 先启动 B, 再启动 A。将命令中的 `203.0.113.20` 替换为 B 的实际公网 IPv4。

   ```sh
   # B
   timeout 60 nc.openbsd -4 -u -l 51820
   ```

   ```sh
   # A
   timeout 60 nc.openbsd -4 -u -p 51820 203.0.113.20 51820
   ```

   在 A 输入 `from-A` 并回车, 看到它出现在 B 后, 在 B 输入 `from-B` 并回车。A 收到回复才说明这个端口可往返。用 Ctrl+C 结束两端测试。选 IPsec 时, 把两条命令里的 `51820` 全部换成 `500` 测一次, 再换成 `4500` 测一次。若超时, 先排查地址、监听和两层防火墙；服务商明确封禁所需 UDP 时, 当前模板无法建立隧道。

3. **内核和权限。** 两端均需能以 root 管理网络接口和 nftables。WireGuard 可用 `ip link add dev ab-wg-check type wireguard && ip link del dev ab-wg-check` 验证能否创建接口。IPsec 可用 `ip xfrm policy count` 检查能否读取内核策略, 输出为零也正常。IPsec 的防火墙还需要内核支持 `CONFIG_NFT_XFRM`。安装软件包后, 先执行下一节的 `nft -c` 校验, 再加载规则。

## 一、安装所选加密隧道及防火墙

### 安装软件包

使用 WireGuard 时, 两端安装 `wireguard-tools` 和 nftables。使用 IPsec 时, 两端安装 `charon-systemd`、`strongswan-swanctl`、`libstrongswan-standard-plugins`、nftables、`openssl` 和 `iproute2`。两套服务分别使用 `wg-quick@wg-ab.service` 和 `strongswan.service`。IPsec 示例使用 Linux `kernel-netlink`/XFRM 处理 ESP。已有 strongSwan 的机器先确认已使用 `swanctl` 后端及 `reqid 7421` 未被其他 CHILD_SA 占用。

```sh
# 新装 WireGuard 的两端
apt install wireguard-tools nftables
```

```sh
# 选择 IPsec 时的安装命令
apt install charon-systemd strongswan-swanctl libstrongswan-standard-plugins nftables iproute2 openssl python3
```

两端各自选择对应目录。以下示例在 A 上选择 WireGuard, B 上将 A 改成 B, 选 IPsec 时将 `wireguard` 改成 `ipsec`。

```sh
ab_side=A
ab_mode=wireguard
ab_src="$ab_mode/$ab_side"
```

### 加载防火墙保护规则

先安装所选隧道的防火墙保护规则。这些规则只保护这对隧道地址, 防止隧道停用后流量误走明文。使用原生 nftables 时, 两端执行。

```sh
install -d -m 0755 /etc/nftables.d
install -m 0644 "$ab_src/"*-guard.nft /etc/nftables.d/ab-encrypted.nft
nft -c -f /etc/nftables.d/ab-encrypted.nft
nft -f /etc/nftables.d/ab-encrypted.nft
```

#### 使用完整的 `/etc/nftables.conf` 示例

按本机角色选一份主配置。四份都在文件末尾包含上一步安装的 `/etc/nftables.d/ab-encrypted.nft`。

| 方案                | A（入口）                                              | B（出口）                                              |
| ------------------- | ------------------------------------------------------ | ------------------------------------------------------ |
| WireGuard           | [wireguard/A/nftables.conf](wireguard/A/nftables.conf) | [wireguard/B/nftables.conf](wireguard/B/nftables.conf) |
| IPsec ESP + AES-GCM | [ipsec/A/nftables.conf](ipsec/A/nftables.conf)         | [ipsec/B/nftables.conf](ipsec/B/nftables.conf)         |

示例沿用 TCP 80、443、40022 和 UDP 443 的公网入站规则, 以及原有的 ICMP/ICMPv6 规则。`input` 和 `forward` 默认丢弃, `output` 默认放行。安装前确认实际 SSH 端口与示例的 40022 一致, 并备份当前主配置。

```sh
install -m 0644 "$ab_src/nftables.conf" /etc/nftables.conf.new
```

编辑 `/etc/nftables.conf.new`, 将 `define peer_public_v4` 中的占位符（含尖括号）替换为对端实际的公网 IPv4。A 上的 `<B_PUBLIC_IPV4>` 指 B, B 上的 `<A_PUBLIC_IPV4>` 指 A。WireGuard 的 A 主动握手, 回包由连接跟踪放行, 所以该文件只在注释中提及 B 的公网 IP。`10.77.24.1` 和 `10.77.24.2` 是隧道地址。

```sh
nft -c -f /etc/nftables.conf.new &&
    nft -f /etc/nftables.conf.new &&
    install -m 0644 /etc/nftables.conf.new /etc/nftables.conf &&
    systemctl enable --now nftables.service
```

加载成功后, 继续下方的 WireGuard 或 IPsec 部署步骤。完整示例已经包含对应的隧道放行规则。

#### 合并到自有防火墙配置

使用原生 nftables 并保留自己的主配置时, 在现有 `/etc/nftables.conf` 顶层、任何 `flush ruleset` 之后加入下列 `include`。如已有覆盖该文件的通配符 `include`, 沿用现有项。

```nftables
include "/etc/nftables.d/ab-encrypted.nft"
```

使用 UFW、firewalld 或其他防火墙管理器时, 通过该管理器保存并应用保护规则和下述放行规则, 并将模板里依赖 `nftables.service` 的位置改为实际加载规则的服务。

### 放行隧道流量

放行规则应写进现有实际过滤链, 并位于最终丢弃规则之前。独立保护表内的 `accept` 无法覆盖其他链的 `drop`。普通出站和已建立连接的回包须可通过。

- **WireGuard** 的公网入口为 B 的 `UDP/51820`, 仅允许 A 的公网 IP。A 主动联系 B, 状态防火墙需允许回包。若希望两端静态互放, 也可在 A 向 B 的公网 IP 放行 `UDP/51820`。
- **IPsec** 的两端互相允许对端公网 IP 的 `UDP/500` 及 `UDP/4500`。模板 `encap=yes` 强制将 ESP 封装在 UDP 中。

B 只在隧道地址开放 SOCKS5。对已有默认拒绝的主机防火墙, WireGuard 在 B 的 `input` 链加入下面两行。IPsec 请换成紧接着列出的两行。UDP 允许范围只针对经过认证的 A 隧道地址。Xray `v26.10.31` 的 SOCKS UDP 数据端口由 B 动态分配。

**WireGuard**

```nftables
iifname "wg-ab" ip saddr 10.77.24.1 ip daddr 10.77.24.2 tcp dport 40080 accept
iifname "wg-ab" ip saddr 10.77.24.1 ip daddr 10.77.24.2 meta l4proto udp accept
```

**IPsec**

```nftables
ipsec in reqid 7421 ip saddr 10.77.24.1 ip daddr 10.77.24.2 tcp dport 40080 accept
ipsec in reqid 7421 ip saddr 10.77.24.1 ip daddr 10.77.24.2 meta l4proto udp accept
```

两端现有 `input` 链通常已有 `ct state established,related accept` 回包规则。A 若单独限制隧道内入站 UDP, 也要允许 B.2 → A.1 的已建立 UDP 回包。公网无需开放 `TCP/40080` 或 SOCKS 的 UDP 临时端口。切换自旧公网代理时, 撤下旧监听和为它开放的公网入口。

自行合并原生 nftables 配置的用户, 在两端分别确认 `/etc/nftables.conf` 已包含本机的 SSH 和其他业务规则、保护表 `include` 及所选隧道的放行规则, 然后执行以下命令。

```sh
nft -c -f /etc/nftables.conf &&
    nft -f /etc/nftables.conf &&
    systemctl enable --now nftables.service
```

## 二、WireGuard 步骤

选择 IPsec 可跳到[第三节](#三ipsec-esp--aes-gcm-步骤)。

1. 在 A、B 分别生成各自的密钥, 再安全交换公钥。下列命令保留已存在的密钥, 仅把公钥输出到终端。请勿交换私钥。

   ```sh
   install -d -m 0700 /etc/wireguard
   umask 077
   test -s /etc/wireguard/wg-ab.key || wg genkey > /etc/wireguard/wg-ab.key
   wg pubkey < /etc/wireguard/wg-ab.key
   ```

2. 两端分别将本端模板装到服务目录。编辑已安装的 `wg-ab.conf`, 将 `PublicKey` 换成对端公钥。在 A 将 `Endpoint` 的 `203.0.113.20` 换成 B 的真实公网 IPv4。A/B 的 `AllowedIPs` 分别只有对端的一个 `/32`。

   ```sh
   install -m 0600 "$ab_src/wg-ab.conf" /etc/wireguard/wg-ab.conf
   ```

3. B 上为 Xray 安装启动顺序配置。如果你的服务名不是 `xray.service`, 请替换服务目录。保留现有其他 drop-in。

   ```sh
   install -D -m 0644 wireguard/B/xray.service.d/20-wg-ab.conf /etc/systemd/system/xray.service.d/20-wg-ab.conf
   ```

4. 两端执行, 建议先 B 后 A。

   ```sh
   systemctl daemon-reload
   systemctl enable --now wg-quick@wg-ab.service
   ```

在 A 查看 `ip route get 10.77.24.2`, 预期为 `dev wg-ab` 和 `src 10.77.24.1`。使用 B 端代理后, 在两端执行 `wg show wg-ab`, 预期出现最近握手及增长的传输计数。隧道是按需握手, 刚启动时没有 `latest handshake` 是正常的。A 的默认路由仍指向原网卡。

## 三、IPsec ESP + AES-GCM 步骤

已选 WireGuard 可跳到[第四节](#四两套方案共用的-xray-设置)。

1. 两端使用对应目录里的 `ab.conf`。A 将 `remote_addrs` 替换为 B 的公网 IP, B 替换为 A 的公网 IP。生成一个 32 字节高熵 PSK, 通过已有的 SSH/SFTP 安全通道将同一个密钥分发到两端。例如只在 A 生成一次到权限受限的临时文件。

   ```sh
   umask 077
   openssl rand -hex -out /etc/swanctl/ab.psk.hex 32
   ```

   在每台 VPS 将上述密钥文件放在 `/etc/swanctl/ab.psk.hex`, 所有者 `root`, 权限 `0600`。先在本端模板修改 `remote_addrs`, 保留其中的密钥占位符, 再执行以下命令写入最终配置。命令从文件中读取密钥。

   ```sh
   install -d -m 0700 /etc/swanctl/conf.d
   install -m 0600 "$ab_src/ab.conf" /etc/swanctl/conf.d/ab.conf
   python3 -c 'from pathlib import Path; import re; p=Path("/etc/swanctl/conf.d/ab.conf"); k=Path("/etc/swanctl/ab.psk.hex").read_text().strip(); assert re.fullmatch("[0-9A-Fa-f]{64}",k); t=p.read_text(); assert t.count("0xREPLACE_WITH_64_HEX_DIGITS")==1; p.write_text(t.replace("0xREPLACE_WITH_64_HEX_DIGITS","0x"+k))'
   ```

   确保 `/etc/swanctl/swanctl.conf` 顶层有 `include conf.d/*.conf`。密钥文件和最终配置只允许 `root` 读取。两端都会为对端的 `/32` 安装策略, A 到普通网站的流量使用原路径。若现有系统另做全局 SNAT/MASQUERADE, 在发生源 NAT 的实际 `postrouting` 链前部给匹配 `ipsec out reqid 7421` 的包设置 NAT 例外。新部署的代理无需添加 SNAT。

2. 两端安装 strongSwan 的启动配置。在守卫确认已加载后, 服务会在 `lo` 上设置本端隧道地址。B 再增加 Xray 对 strongSwan 的启动顺序。

   ```sh
   install -D -m 0644 "$ab_src/10-ab-address.conf" /etc/systemd/system/strongswan.service.d/10-ab-address.conf
   ```

   ```sh
   # 仅 B
   install -D -m 0644 ipsec/B/20-ab-order.conf /etc/systemd/system/xray.service.d/20-ab-order.conf
   ```

3. 两端执行, 建议先 B 后 A。若安装软件时已自动启动 strongSwan, 新增的 `ExecStartPre` 在服务下一次启动时生效。下面的 `ip address replace` 可以立即补上地址, 已有生产隧道无需为此重启。

   ```sh
   case "$ab_side" in
     A) ip address replace 10.77.24.1/32 dev lo ;;
     B) ip address replace 10.77.24.2/32 dev lo ;;
   esac

   systemctl daemon-reload
   systemctl enable --now strongswan.service
   swanctl --load-all
   ```

在 A 执行 `swanctl --initiate --child ab-inner`, 再运行 `swanctl --list-sas`。预期出现 `ESTABLISHED`、`INSTALLED` 和 `AES_GCM_16-128`。生成业务流量后, 应看到 ESP 收发字节数增长。`nft -c` 若提示 `ipsec reqid` 不受支持, 请检查 VPS 内核 `nft_xfrm`/`CONFIG_NFT_XFRM`；WireGuard 方案不需要此模块。

## 四、两套方案共用的 Xray 设置

1. B 的 [xray/B-config.json](xray/B-config.json) 是独立实例的完整配置。若 B 已有 Xray, 把其中的 `from-a` 入站加入现有 `inbounds`, 确保该入站路由至 B 的 `freedom` 出站。绑定地址和 SOCKS UDP 应答地址都为 `10.77.24.2`。此配置把隧道对端身份作为认证, 依赖前面的防火墙和唯一对端设置。监听地址须先在 B 上就绪。

2. A 把 [xray/A-outbound.json](xray/A-outbound.json) 对象追加到 `outbounds`, 保留现有第一个 `direct` 出站。在 [xray/A-routing-rule.json](xray/A-routing-rule.json) 内把 `xhttp-in` 换成原 VLESS 入站标签, 插入 `routing.rules`, 位于必要拦截之后、会匹配这些域名的宽泛规则之前。若已配置过 `via-b` 规则, 直接复用；若已有同名出站, 就替换该出站。

3. 确认 A 安装的 `geosite.dat` 含 `anthropic` 和 `openai`, 可使用 [Geo 数据查看器](https://xtls.github.io/tools/geofileviewer.html)。客户端应把真实的目标域名交给 A。若客户端只发 IP, 可在 A 入站使用 `sniffing.enabled=true`、`destOverride=["http","tls","quic"]`、`routeOnly=true`；纯 IP 或 ECH 隐藏域名时, 域名匹配可能无法命中。

4. 两端用 `xray run -test -c /实际配置路径/config.json` 检查合并后的配置, 再由原有服务或面板加载。B 新建的专用实例可以用 `systemctl restart xray`。A 当前 XHTTP/TLS 入站继续承载客户端。B 的 Xray 发起到最终网站的本机连接, 因此无需为隧道额外配置 `ip_forward` 或 `MASQUERADE`。B 有公网 IPv6 出口时, IPv4 隧道内的 SOCKS5 也能请求 IPv6 目标。

## 五、验证

1. 先从 A 单独检查隧道与 B 代理, 无需客户端。使用带 h 的 `socks5h` 让 B 解析测试域名。

   ```sh
   curl --interface 10.77.24.1 --proxy socks5h://10.77.24.2:40080 https://api.ipify.org
   ```

   输出应为 B 的公网 IPv4。两端公网端口连通但此步失败时, 先查 B 是否成功绑定 `10.77.24.2:40080` 和内层防火墙。SOCKS TCP 能用而 QUIC 失败时, 检查 UDP 临时端口规则。

2. 在 A 中分别运行:

   ```sh
   # A 直接访问
   curl https://openai.com/cdn-cgi/trace
   # A 经由 B 访问
   curl --interface 10.77.24.1 --proxy socks5h://10.77.24.2:40080 https://openai.com/cdn-cgi/trace
   ```

## 参考文档

- [WireGuard](https://www.wireguard.com/quickstart/)
- [strongSwan](https://docs.strongswan.org/docs/latest/swanctl/swanctlConf.html)
- [IPsec 策略](https://docs.strongswan.org/docs/latest/howtos/securityRecommendations.html)
- [Xray 路由](https://xtls.github.io/config/routing.html)
- [Xray SOCKS](https://xtls.github.io/config/inbounds/socks.html)
- [Xray UDP 中继实现](https://github.com/XTLS/Xray-core/blob/v26.10.31/proxy/socks/protocol.go#L184-L207)
