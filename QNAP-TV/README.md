# QNAP 单网口 NAS 电视旁路由部署手册

**实机方案 v1.4** · TS-453B mini / OpenWrt / OpenClash / Sony BRAVIA

只让指定设备使用旁路由。主路由继续分配地址，NAS 保留管理 IP，切换订阅和节点均可在网页完成。

> **已有可用环境？** 从第 07 节开始。新装前先读第 03 节的内核依赖限制。所有地址均为局域网示例。

## 目录

[01　先确认网络和适用范围](#step-01) · [02　准备镜像和安装文件](#step-02) · [03　安装组件，先关闭 DHCP](#step-03) · [04　隔离试启动与 QNAP 兼容性](#step-04) · [05　接入家庭网络](#step-05) · [06　导入订阅和配置透明代理](#step-06) · [07　验证网络，再配置 Sony 电视](#step-07) · [08　日常使用与订阅切换](#step-08) · [09　故障速查](#step-09) · [10　备份和恢复](#step-10)

<a id="step-01"></a>

## 01　先确认网络和适用范围

| 角色 | 本例地址 | 职责 |
|---|---|---|
| Redmi 主路由 | 192.168.31.1 | 全家默认网关，唯一 DHCP 服务器 |
| 威联通 NAS | 192.168.31.253 | QTS 管理端口 5000，SSH 在这里执行 |
| 旁路由容器 | 192.168.31.254 | 网关和 DNS，LuCI 8080，面板 9090 |
| Sony 电视 | 192.168.31.118（示例） | 主路由预留后再改为手动 |

验证范围　实机使用 x86-64、QNAP 内核 5.10.60、Docker 27.1.2、OpenWrt 24.10、OpenClash 0.48.002。已验证容器重启、笔记本单地址透明访问、两份订阅网页切换、DNS 与节点延迟。电视持续播放和删除后恢复须在目标设备验收。以下从零部署命令按最终配置重整，未在第二台空白 NAS 上全程复跑。

从零搭建按 01–08 顺序操作。已有正常运行的旁路由直接看 07–10。不要把别人的 Docker 备份当安装包，其中可能含订阅、节点密码、管理密钥和密码散列。手册不附任何私人镜像。

确认家庭网段为 192.168.31.0/24。不同网段先替换所有地址和网段。确认 .253、.254 未被别的设备使用，检查静态绑定及租约，不能仅靠 ping 判断。

先把 .254 排除在主路由的动态地址池外。保留 NAS 现有地址。容器通过同一根网线使用独立的 macvlan 地址，不能再给 NAS 网口手工加 .254。

确认交换机允许同一网口出现多个 MAC。新建时由 Docker 分配 MAC，需要绑定时从本人路由器设备列表读取。重建后复核绑定，先解除失效记录。

安装 Container Station，在 QTS 临时启用 SSH。仅在可信内网使用管理页面，不要将 8080、9090、7893、53 转发至公网。

- [ ] 主路由和 NAS 可正常访问，已记录电视原设置并预留地址。

<a id="step-02"></a>

## 02　准备镜像和安装文件

除标注 Windows 的步骤外，在 NAS SSH 中逐块执行。看到 / # 表示已进入容器，不要在里面执行 docker 命令。每次重新登录可先运行第一块。遇到报错先停下，不要重复粘贴整段。

```sh
export PATH="$(getcfg container-station Install_Path -f /etc/config/qpkg.conf)/bin:$PATH"
docker --version
docker ps -a
docker network ls
ip -4 addr
ip route
ls -l /dev/net/tun
```

确认 TUN 为字符设备，确定接入家庭 LAN 的实际父接口。本例 eth0，部分 QNAP 使用虚拟交换机，名称可能不同。设备不存在或网络不匹配时先排查，勿开启特权模式。

### 准备软件

使用 OpenWrt Docker 的 x86-64 rootfs。示例标签可能随发布变化，优先选择可取得同版软件源的稳定版本。

从 OpenClash Releases 下载适合 opkg 的 luci-app-openclash IPK。从 Mihomo Releases 下载 Linux amd64 兼容版本，解压后将可执行文件命名为 clash_meta。核对发行方校验信息。

NAS 无法访问下载站时用笔记本下载，再经 File Station 放到 /share/Download/OpenWrt-TV-Packages。目录只放一份插件 IPK、内核及必要离线包。订阅文件请勿放到公共共享目录。

```sh
docker pull ghcr.io/openwrt/rootfs:x86-64-openwrt-24.10
```

如果 NAS 拉取失败，在装有 Docker 的笔记本上用 docker pull --platform linux/amd64 加上相同镜像名，再用 docker save -o openwrt-base.tar 加上相同镜像名。上传后在 NAS 用 docker load -i /share/Download/OpenWrt-TV-Packages/openwrt-base.tar 导入。

### 新建临时构建容器

只使用普通 Docker bridge，不映射端口，不接家庭 macvlan。若已有同名容器请先核对用途，禁止覆盖。以下命令假设 Docker 默认网桥能访问软件源。

```sh
docker run -d --name tv-build --network bridge \
-v /share/Download/OpenWrt-TV-Packages:/packages:ro \
--entrypoint /bin/sh ghcr.io/openwrt/rootfs:x86-64-openwrt-24.10 \
-c 'mkdir -p /tmp/lock /var/run; exec sleep 2147483647'
docker exec tv-build sh -c 'cat /etc/openwrt_release; cat /etc/opkg/distfeeds.conf; ls -lh /packages'
```

- [ ] 看到正确架构、软件源、插件 IPK 和已解压的 clash_meta。

<a id="step-03"></a>

## 03　安装组件，先关闭 DHCP

本节适用于 opkg 镜像。若使用 apk 或其他架构，请先换到匹配镜像。可在容器的 distfeeds.conf 中仅将 downloads.openwrt.org 替换为 mirrors.ustc.edu.cn/openwrt，保留版本、架构和签名校验。遇到 404、签名或依赖错误时换匹配镜像和源，不混用 SNAPSHOT、正式版或其他内核的 kmod。

```sh
docker exec tv-build sh -ec '
mkdir -p /var/lock /var/run /etc/crontabs
touch /etc/crontabs/root
chmod 600 /etc/crontabs/root
opkg update
opkg install luci luci-compat luci-i18n-base-zh-cn bash curl ca-bundle ruby ruby-yaml ip-full unzip
opkg install /packages/luci-app-openclash*.ipk
mkdir -p /etc/openclash/core
cp /packages/clash_meta /etc/openclash/core/clash_meta
chmod 755 /etc/openclash/core/clash_meta
/etc/openclash/core/clash_meta -v
test -s /etc/init.d/openclash
dnsmasq --version | head -3'
```

> 重要的版本差异　容器共享 QNAP 内核。本例的标准安装因内核依赖受限，曾手动提取插件及匹配的 iptables-legacy、ipset 用户态文件。原始离线包清单不全，以上标准安装若失败请勿继续生成镜像。先按插件发布页补齐依赖，确认主机具备 TUN、策略路由、ipset 和所需防火墙能力。不要直接强制忽略全部依赖。无法匹配时，使用带独立内核的 OpenWrt 虚拟机更容易维护。

### 设置自己的 root 密码

```sh
docker exec -it tv-build passwd
```

两次输入，不显示字符是正常行为。以下配置仅适合全新、单网卡容器。

```sh
docker exec -i tv-build sh -e <<'SETUP'
touch /etc/config/network /etc/config/system
uci -q get system.@system[0] >/dev/null || uci add system system
uci set system.@system[0].hostname=OpenWrt-TV
uci set system.@system[0].timezone=CST-8
uci set network.loopback=interface
uci set network.loopback.device=lo
uci set network.loopback.proto=static
uci set network.loopback.ipaddr=127.0.0.1
uci set network.loopback.netmask=255.0.0.0
uci set network.lan=interface
uci set network.lan.device=eth0
uci set network.lan.proto=static
uci set network.lan.ipaddr=192.168.31.254
uci set network.lan.netmask=255.255.255.0
uci set network.lan.gateway=192.168.31.1
uci set network.lan.dns=192.168.31.1
uci set network.lan.delegate=0
uci set dhcp.lan=dhcp
uci set dhcp.lan.interface=lan
uci set dhcp.lan.ignore=1
for key in dhcpv4 dhcpv6 ra ndp; do uci set dhcp.lan.$key=disabled; done
uci set dhcp.lan.ra_slaac=0
uci -q delete dhcp.lan.ra_flags || true
uci set dhcp.@dnsmasq[0].localservice=1
uci set dhcp.@dnsmasq[0].port=53
uci set dhcp.@dnsmasq[0].noresolv=1
uci -q delete dhcp.@dnsmasq[0].server || true
uci add_list dhcp.@dnsmasq[0].server=192.168.31.1
uci -q delete uhttpd.main.listen_http || true
uci -q delete uhttpd.main.listen_https || true
uci add_list uhttpd.main.listen_http=0.0.0.0:8080
uci set openclash.config.enable=0
uci commit
for s in odhcpd dropbear openclash; do
if [ -x /etc/init.d/$s ]; then /etc/init.d/$s disable; fi
done
for s in network rpcd uhttpd dnsmasq; do /etc/init.d/$s enable; done
uci show dhcp.lan
SETUP
```

- [ ] ignore=1，DHCPv4、DHCPv6、RA、NDP 均为 disabled。插件暂不启动。

<a id="step-04"></a>

## 04　隔离试启动与 QNAP 兼容性

本次用 /sbin/init 启动，检查 PID 1 是否为 procd。先使用 none 网络，首次启动可能执行默认初始化脚本。

```sh
docker commit tv-build openwrt-tv:stage
docker run -d --name tv-check --network none --cap-add NET_ADMIN \
--device /dev/net/tun:/dev/net/tun:rw --security-opt no-new-privileges:true \
--entrypoint /sbin/init openwrt-tv:stage
sleep 30
docker exec tv-check sh -c '
cat /proc/1/comm
uci show dhcp.lan
uci get uhttpd.main.listen_http
uci get openclash.config.enable
ubus call system board | head
for p in procd netifd rpcd uhttpd dnsmasq odhcpd; do echo "$p $(pidof "$p")"; done
netstat -lnut | grep -E ":53 |:67 |:547 |:8080 "
logread | grep -Ei "jail|crash|failed" | tail -8
nft list tables
iptables -V
ipset list -name'
```

预期 procd、netifd、rpcd、uhttpd 正常。隔离网络没有 eth0，外网和 LAN 绑定要接入后再测。若默认脚本改回配置，在 tv-check 重做第 03 节 SETUP 块，替换容器名后重启复查。若 DHCP 开启或 67、547 正在监听，禁止接入。

### 按症状选择补丁，仅针对本例旧版脚本

以下工具仅供隔离测试容器使用。把第一段保存到容器中，再按需选下方 单个 参数执行。每次从现有脚本复制、校验、原子替换。若匹配失败停止并检查版本。不要让 sed 同时读写同一文件。

```sh
docker exec -i tv-check sh -c 'cat > /root/tv-fix.sh' <<'FIX'
#!/bin/sh
set -eu
backup=/root/tv-original
mkdir -p "$backup"
patch_one() {
f=$1
test -s "$f"
mkdir -p "$backup$(dirname "$f")"
test -e "$backup$f" || cp -p "$f" "$backup$f"
tmp=$(mktemp "$f.tmp.XXXXXX")
sed -E "$2" "$f" > "$tmp"
test -s "$tmp"
bash -n "$tmp"
chmod 755 "$tmp"
mv -f "$tmp" "$f"
}
case "$1" in
dns)
grep -q procd_add_jail /etc/init.d/dnsmasq
patch_one /etc/init.d/dnsmasq 's/procd_add_jail(_mount_rw|_mount)?([[:space:]]|$)/: \2/g'
sh -n /etc/init.d/dnsmasq ;;
legacy)
iptables -V | grep legacy
iptables -t mangle -S >/dev/null
iptables -t nat -S >/dev/null
ipset list -name >/dev/null
grep -q 'command -v fw4' /etc/init.d/openclash
for f in /etc/init.d/openclash /etc/uci-defaults/luci-openclash \
/usr/share/openclash/openclash.sh /usr/share/openclash/openclash_watchdog.sh \
/usr/share/openclash/openclash_chnroute.sh /usr/share/openclash/openclash_debug.sh
do
if [ -s "$f" ]; then patch_one "$f" 's/command -v fw4/false/g'; fi
done
/etc/init.d/firewall disable ;;
quick)
grep -q '^QUICK_START=true$' /etc/init.d/openclash
patch_one /etc/init.d/openclash 's/^QUICK_START=true$/QUICK_START=false/' ;;
*) exit 1 ;;
esac
FIX
```

dns　仅当日志同时出现 jail: failed to clone/fork 和 dnsmasq crash loop，并且 dnsmasq --test 校验正常。移除 dnsmasq 的内部 ujail 会减少一层隔离，保留 Docker 非特权模式。

legacy　仅当 nft 不可用且 legacy 测试通过。本例关闭容器内 fw4，局域网管理端口可能被其他设备访问。只在可信、隔离的家庭 LAN 使用，先确认上游访问限制。不要关闭 NAS 或主路由的防火墙。

quick　仅当切换后日志提示 Quick Start 跳过生成且运行文件缺失或仅 16 B。本例关闭快速启动，使每次重启重新生成运行文件。

命令示例，按需把 dns 换成 legacy 或 quick。只在本例需要对应补丁时运行。补丁后重启 tv-check 并重复本节检查。

```sh
docker exec tv-check sh /root/tv-fix.sh dns
docker restart tv-check
```

- [ ] 已确认网络安全边界、服务和 DHCP 状态，保留原始脚本。未解决的依赖错误不能跳过。

<a id="step-05"></a>

## 05　接入家庭网络

以下仅适用于新装。先确认 .254 空闲，没有旧容器运行。如果已有 tv-gateway_television，使用 docker network inspect 核对 driver、parent、subnet、gateway，匹配时跳过 network create。不要删除其他应用创建的网络。

```sh
docker stop tv-check
docker commit tv-check openwrt-tv:ready
docker network create -d macvlan --subnet=192.168.31.0/24 \
--gateway=192.168.31.1 --ip-range=192.168.31.254/32 \
-o parent=eth0 tv-gateway_television
```

### 创建正式容器

以下启动命令也用于第 10 节恢复。新装使用 ready，恢复时替换镜像标签。Docker 自动分配 MAC。保留 /packages 只读挂载，恢复时也要准备这个目录。

```sh
docker run -d --name openwrt-router --hostname OpenWrt-TV \
--restart unless-stopped --entrypoint /sbin/init \
--network 'name=tv-gateway_television,ip=192.168.31.254,driver-opt=com.docker.network.endpoint.sysctls=net.ipv4.conf.IFNAME.send_redirects=0' \
--cap-add NET_ADMIN --device /dev/net/tun:/dev/net/tun:rw \
--security-opt no-new-privileges:true \
--sysctl net.ipv4.ip_forward=1 \
--sysctl net.ipv4.conf.all.send_redirects=0 \
--sysctl net.ipv4.conf.default.send_redirects=0 \
--sysctl net.ipv4.conf.all.rp_filter=0 \
--sysctl net.ipv4.conf.default.rp_filter=0 \
--sysctl net.ipv6.conf.all.disable_ipv6=1 \
-v /share/Download/OpenWrt-TV-Packages:/packages:ro \
openwrt-tv:ready
```

```sh
sleep 35
docker exec openwrt-router sh -c '
ip -4 addr show eth0
ip route
cat /proc/sys/net/ipv4/ip_forward /proc/sys/net/ipv4/conf/eth0/send_redirects
ping -c 2 192.168.31.1
netstat -lnut | grep -E ":53 |:67 |:547 |:8080 "
uci show dhcp.lan'
```

预期 eth0 为 .254，默认路由经 .1，两个内核值依次为 1、0。若有 67 或 547 监听，立即在 NAS 执行 docker stop openwrt-router，检查 DHCP。不要直接切换电视。

用同一 LAN 内的笔记本打开 LuCI，使用 root 和自己的密码登录。macvlan 模式下 NAS 宿主机可能无法直接访问容器。若 8080 无响应，先看 docker logs 和容器的 logread。确认登录后在主路由核对地址预留。

- [ ] 在笔记本打开 LuCI，原来的 NAS 管理地址仍可访问。

<a id="step-06"></a>

## 06　导入订阅和配置透明代理

打开 LuCI → 服务 → OpenClash → 配置订阅 → 添加。填写独立文件名，例如 ProviderA、ProviderB，分别粘贴本人 Clash Meta / Mihomo 订阅地址。不要把订阅地址发给他人。

有原生 Clash 订阅时，关闭第三方在线转换。保存并更新。在配置管理中确认文件大小、节点和协议，先选定一份配置。暂不把电视指向旁路由。

检查控制面板密钥和混合代理认证，使用本人设置的独立强密码。首次运行前确认服务仅对可信内网开放。不要把密钥写进浏览器书签。

若仅出现「客户端太老」等提示节点，在订阅编辑页尝试服务方支持的 User-Agent。本例选择 clash.meta/1.19.20 后取得真实节点。节点数随服务端变化。

在 NAS 上设置本例的运行参数。先保持自身代理关闭，避免缺少 owner 匹配时流量循环。插件已运行时先在首页关闭，待完全停止。

```sh
docker exec openwrt-router sh -ec '
test -s "$(uci -q get openclash.config.config_path)"
uci set openclash.config.router_self_proxy=0
uci set openclash.config.en_mode=redir-host-tun
uci set openclash.config.operation_mode=redir-host
uci set openclash.config.stack_type=gvisor
uci set openclash.config.ipv6_enable=0
uci set openclash.config.enable_redirect_dns=1
uci set openclash.config.dns_port=7874
uci set openclash.config.proxy_mode=rule
uci commit openclash
/etc/init.d/dnsmasq enable
/etc/init.d/openclash enable'
```

### 可选 · 安装本例多订阅 DNS 覆写

仅在需要代理解析指定域名时使用。以下是根据 1.4 逻辑整理的精简版。仅适合没有其他自定义覆写的全新安装，会备份并替换原脚本。已有自定义内容先人工合并。只修改 OpenClash 传入的临时配置。若规则找不到主代理组则保留原设置。

```sh
docker exec -i openwrt-router sh -e <<'INSTALL'
f=/etc/openclash/custom/openclash_custom_overwrite.sh
test -s "$f"
test ! -e /root/overwrite-before-tv.sh
cp -p "$f" /root/overwrite-before-tv.sh
t=$(mktemp /tmp/tv-script.XXXXXX)
y=$(mktemp /tmp/tv-config.XXXXXX)
trap 'rm -f "$t" "$y"' EXIT
cat > "$t" <<'SCRIPT'
#!/bin/sh
ruby -ryaml -E UTF-8 - "$1" <<'RUBY'
file = ARGV.fetch(0)
c = YAML.safe_load(File.read(file), aliases: true)
groups = Array(c["proxy-groups"]).map { |g| g["name"] }
rules = Array(c["rules"]).map { |r| r.split(",").map(&:strip) }
group = nil
%w[DOMAIN-KEYWORD,youtube DOMAIN-SUFFIX,youtube.com DOMAIN-KEYWORD,google DOMAIN-SUFFIX,google.com MATCH FINAL].each do |pattern|
fields = pattern.split(",")
hit = rules.find { |r| r.take(fields.size) == fields && groups.include?(r[fields.size]) }
if hit
group = hit[fields.size]
break
end
end
exit 0 unless group
d = c["dns"] ||= {}
p = d["nameserver-policy"] ||= {}
d["enable"] = true
d["ipv6"] = false
d["respect-rules"] = false
d["default-nameserver"] ||= %w[223.5.5.5 119.29.29.29]
d["nameserver"] ||= %w[https://dns.alidns.com/dns-query https://doh.pub/dns-query]
servers = Array(c["proxies"]).map { |n| n["server"].to_s.downcase }
special = p.keys.any? do |key|
domain = key.to_s.downcase.sub(/\A(?:\+\.|\*\.)/, "")
servers.any? { |s| s == domain || s.end_with?("." + domain) }
end
if Array(d["proxy-server-nameserver"]).empty?
if special
d.delete("proxy-server-nameserver")
else
d["proxy-server-nameserver"] = %w[223.5.5.5 119.29.29.29]
end
end
domains = %w[google.com googleapis.com googleapis.cn googlevideo.com gstatic.com youtube.com youtu.be ytimg.com ggpht.com youtube-nocookie.com facebook.com twitter.com x.com github.com githubusercontent.com openai.com chatgpt.com anthropic.com]
domains.each { |s| p["+." + s] = "https://dns.google/dns-query#" + group }
File.open(file + ".tvtmp", "w", 0600) { |f| f.write(YAML.dump(c)) }
File.rename(file + ".tvtmp", file)
puts "TV DNS override OK"
RUBY
SCRIPT
sh -n "$t"
count=0
for src in /etc/openclash/config/*.yaml /etc/openclash/config/*.yml; do
[ -s "$src" ] || continue
cp "$src" "$y"
sh "$t" "$y"
SAFE_PATHS=/usr/share/openclash:/etc/ssl /etc/openclash/core/clash_meta -t -d /etc/openclash -f "$y"
count=$((count+1))
done
test "$count" -gt 0
cp "$t" "$f.new"
chmod 755 "$f.new"
mv -f "$f.new" "$f"
echo INSTALLED
INSTALL
```

出现 INSTALLED 后，在 OpenClash 运行状态首页开启服务。等待 30–75 秒。若脚本校验失败，原脚本仍在，先检查报错。需要撤销时用 docker exec openwrt-router cp -p /root/overwrite-before-tv.sh /etc/openclash/custom/openclash_custom_overwrite.sh，随后只重启 OpenClash。

该脚本会将列出的 18 个域名后缀交由选定代理组访问 Google DoH。其他域名沿用订阅策略。节点仅由远程 provider 提供、规则使用 RULE-SET 或代理组命名复杂时，需单独确认识别结果。配置校验通过不代表节点一定能连接。

- [ ] 插件状态显示运行中，代理组与选定订阅一致。

<a id="step-07"></a>

## 07　验证网络，再配置 Sony 电视

### ① NAS 检查

```sh
docker exec openwrt-router sh -c '
for p in procd dnsmasq clash; do echo "$p $(pidof "$p")"; done
ip -4 addr show utun
ip rule show
ip route show table 354
uci -q get dhcp.@dnsmasq[0].server
netstat -lnut | grep -E ":53 |:67 |:547 |:7874 |:7893 |:9090 "
iptables -t mangle -S PREROUTING'
```

本例有 utun、表 354 指向 utun、PREROUTING 跳转 openclash，DNS 上游为 127.0.0.1#7874。不同版本的路由表号和网卡名可能变化。53、7874、7893、9090 有监听，67 和 547 无监听。

### ② 笔记本检查

退出笔记本自身代理和 VPN，普通 Windows PowerShell 执行。三项都应获得有效地址，无超时和 SERVFAIL。解析成功后还要测转发。

```powershell
nslookup www.google.com 192.168.31.254
nslookup www.youtube.com 192.168.31.254
nslookup www.baidu.com 192.168.31.254
```

可选，在管理员 PowerShell 仅为一个目标添加临时路由，自动清理。默认网关保持不变。

```powershell
& {
$gw = "192.168.31.254"
$nic = Get-NetIPConfiguration | Where-Object { $_.IPv4DefaultGateway.NextHop -eq "192.168.31.1" } | Select-Object -First 1
if (!$nic) { throw "LAN adapter not found" }
$ip = Resolve-DnsName www.google.com -Server $gw -Type A -DnsOnly | Where-Object Type -eq A | Select-Object -First 1 -ExpandProperty IPAddress
if (!$ip) { throw "No IPv4 address" }
$r = New-NetRoute -DestinationPrefix "$ip/32" -InterfaceIndex $nic.InterfaceIndex -NextHop $gw -RouteMetric 1 -PolicyStore ActiveStore -ErrorAction Stop
try {
curl.exe -4 --noproxy "*" --resolve "www.google.com:443:$ip" --max-time 20 -sS -o NUL -w "HTTP %{http_code}" https://www.google.com/generate_204
} finally {
$r | Remove-NetRoute -Confirm:$false -ErrorAction Stop
}
}
```

HTTP 204 表示这次 HTTPS 请求成功。在 Zashboard 连接页核对客户端和代理链。若系统错误 5，先以管理员身份重新打开 PowerShell。

### ③ Sony 电视

先在主路由给电视当前使用的 Wi-Fi 或有线接口预留现有地址。切换有线与无线后应重新确认。

电视进入「设置 → 网络和互联网 → 当前连接 → IP 设置 → 静态 / 手动」。不同机型名称可能不同。

| 参数 | 有线连接示例 |
|---|---|
| IPv4 / 前缀 | `192.168.31.118/24` |
| 网关 | `192.168.31.254` |
| DNS 1 | `192.168.31.254` |
| DNS 2 | `192.168.31.254` |
| HTTP 代理 | 无 |

> **实测**　BRAVIA 4K VH2（Android 12）使用 `8.8.4.4` 作为 DNS 2 时，电视解析结果与旁路由不一致，YouTube 首页无法加载。将两项 DNS 都设为旁路由后恢复，无需关闭 IPv6。若不允许重复且第二项可选，留空后复核实际解析。

重新连接。播放 YouTube 10 分钟，再测试国内应用和局域网访问。在面板按电视 IP 查连接。若电视仍有 IPv6 默认路由，IPv4 网关无法覆盖这部分流量，检查电视的 IPv6 和私人 DNS 设置。

电视断网时，先把 IP 和 DNS 恢复自动获取，重新连接即可退回主路由。无需改动其他设备。

可选检查（Windows PowerShell，已安装 ADB 并在可信局域网授权电视调试）。看路由中的 `via` 和 PING 首行的解析地址，ICMP 丢包本身不能判断视频能否播放。测试后关闭电视网络调试。

```powershell
adb connect 192.168.31.118:5555
adb -s 192.168.31.118:5555 shell ip route get 142.251.150.119
adb -s 192.168.31.118:5555 shell ping -c 1 -W 1 www.youtube.com
nslookup www.youtube.com 192.168.31.254
adb disconnect 192.168.31.118:5555
```

<a id="step-08"></a>

## 08　日常使用与订阅切换

| 任务 | 网页操作 |
|---|---|
| 切换订阅 | 运行状态首页 → 下拉菜单选择配置 → 点击旁边的 ⇄。等待约 20–40 秒再刷新面板。 |
| 只换节点 | Zashboard → 代理 → 主选择组 → 选节点或自动选择。重新打开视频以测试新连接。 |
| 新增 / 更新 | 配置订阅 → 添加独立文件名或编辑已有条目 → 保存 → 更新。需要定时更新时按服务商规则设置周期，并核对上次更新时间。 |
| 检查面板 | HTTP，主机 192.168.31.254，端口 9090，填写本机控制面板密钥。浏览器中的 127.0.0.1 指向浏览器所在设备。 |

### 三个容易混淆的按钮

卡片左右箭头用于浏览。首页 ⇄ 在本例版本中会保存配置并在后台重启 OpenClash，期间可能短暂断流。

「配置管理」每行的「切换」只保存路径。需要再用页面底部的「应用设置」或首页重启按钮。

每行「应用」执行同一行下拉菜单中的操作，例如节点管理或下载。勿连续点击重启。

### 验证容器重启后仍然生效

选空闲时段运行。等待后重新做第 07 节检查。Docker 的 unless-stopped 不会自动拉起手工停止的容器。

```sh
docker inspect openwrt-router --format '{{.HostConfig.RestartPolicy.Name}}'
docker restart -t 20 openwrt-router
sleep 75
docker exec openwrt-router sh -c '
uci get openclash.config.config_path
ps w | grep "/etc/openclash/clash " | grep -v grep
ip -4 addr show utun
nslookup -type=A www.youtube.com 192.168.31.254'
```

- [ ] 两份订阅来回切换后，面板主组、DNS 及视频播放均符合预期。

<a id="step-09"></a>

## 09　故障速查

| 现象 | 优先检查 |
|---|---|
| LuCI 返回 500 | 检查 PID 1 是否为 procd，ubus call system board 是否成功。若为 sleep，检查正式容器入口。 |
| LuCI 403 或 API 401 | 先看登录页是否出现。未认证的响应说明端口可达，核实账号或控制面板密钥。 |
| 代理返回 407 | 混合代理端口需要认证。电视只设置网关和 DNS，无需将 7893 填入 HTTP 代理。 |
| DNS 拒绝连接 | 看 53 监听、dnsmasq 进程和 jail 日志。仅在第 04 节条件成立时处理 ujail。 |
| 国内可用，境外 SERVFAIL | 检查 dnsmasq 上游、7874、代理组和 DoH 连通性。节点本身不通时，依赖它的 DNS 也会失败。 |
| 节点全超时 | 对照订阅原始的 nameserver-policy。若节点域名有专用 DNS，强制使用公共 proxy-server-nameserver 可能绕过这些策略。先恢复订阅策略，不要猜测固定 IP。 |
| 面板不变或只剩 7890 | 对照 UCI 和实际进程，核对运行配置是否只有 16 B。检查是否跳过生成。停止重复操作，必要时只重启容器一次。 |
| SAFE_PATHS 报错 | 手工校验时使用第 06 节的临时环境变量，允许插件 UI 和证书目录，不扩大到整个文件系统。 |
| NTP 权限或无 WAN 警告 | 核对 NAS 时钟和实际服务。不要授予修改宿主时钟的权限。单臂无 WAN 时需另查管理端口访问范围。 |
| 面板访问检查红色 | 本例关闭了自身代理，优先以客户端真实流量和面板连接记录判断。延迟数值不能代表视频带宽。 |

### 只读检查

```sh
docker exec openwrt-router sh -c '
uci get openclash.config.config_path
ps w | grep "/etc/openclash/clash " | grep -v grep
ls -lh /etc/openclash/*.yaml
logread | grep -Ei "jail|crash|dnsmasq" | tail -10
grep -E "Step 3:|Start Successful|Quick Start" /tmp/openclash.log | tail -8'
```

排错时只分享必要的错误行。遮挡订阅 URL、节点地址、文件名中的令牌、公网 IP、MAC、密钥与登录会话。曾出现的 sh: out of range 未确认根因，若伴随功能异常应保留前后日志。

<a id="step-10"></a>

## 10　备份和恢复

在 NAS SSH 中运行。以下脚本在数据卷下新建私有目录，路径仅适用于示例 NAS。每次使用不同时间戳。commit 会短暂停顿，备份不含外部挂载。把整个备份目录及 /packages 对应的原始安装包另行加密保存到其他设备。

```sh
(
set -e
umask 077
D=/share/CACHEDEV1_DATA/TV-Backup-$(date +%Y%m%d-%H%M%S)
mkdir -m 700 "$D"
cd "$D"
docker commit openwrt-router openwrt-tv:v1.4
docker save -o openwrt-tv-v1.4.tar openwrt-tv:v1.4
docker inspect openwrt-router > container-settings.json
docker network inspect tv-gateway_television > network-settings.json
sha256sum openwrt-tv-v1.4.tar container-settings.json network-settings.json > SHA256SUMS
sha256sum -c SHA256SUMS
echo "$D"
)
```

备份文件含真实凭证和硬件地址，权限限制不等于加密。只能私存，不能连同本手册分发。校验和用于发现文件损坏，不能证明来源可信。

仅在原容器丢失、明确需要恢复时执行

检查同名容器是否还在。若只是停止，优先检查原因再用 docker start openwrt-router，跳过重建。不要同时启动占用 .254 的旧容器。

进入本人备份目录，在 NAS 上确认环境和地址无冲突，再运行下方命令。若已有同名镜像，先另存以免标签被替换。

```sh
sha256sum -c SHA256SUMS && docker load -i openwrt-tv-v1.4.tar
docker network ls
ls -l /dev/net/tun
```

检查父接口、网段、包目录和主路由预留。若网络丢失，使用第 05 节 network create 那一条命令。已有网络时核对设置。

复制第 05 节正式容器的 docker run 块，将最后的 openwrt-tv:ready 替换为 openwrt-tv:v1.4。核对新分配 MAC 对应的预留。等待 75 秒，重复 07 和 08 的验证。无需重复安装或打补丁。

恢复失败时先将电视改回自动获取。不要删除旧备份。升级插件前另做备份，升级后核查兼容性修改是否保留。

- [ ] 已校验、异机加密保存、记录恢复所需的接口和网络信息。

## 清理旧环境

先执行 `docker ps -a`、`docker network ls` 和 `docker system df`。核实备份及电视播放后，只按名称移除已退出且无需保留数据的测试容器。保留 `openwrt-router`、其当前基础镜像、备份镜像、`tv-gateway_television` 和安装包目录。不要按应用名批量删除，也不要执行 `docker system prune -a`。

## 参考资料

[Docker macvlan](https://docs.docker.com/engine/network/drivers/macvlan/) · [OpenClash](https://github.com/vernesong/OpenClash/releases) · [Mihomo](https://github.com/MetaCubeX/mihomo/releases) · [DNS 策略](https://wiki.metacubex.one/config/dns/) · [Docker commit](https://docs.docker.com/reference/cli/docker/container/commit/)
