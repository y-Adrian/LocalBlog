---
contentType: article
date: 2026/11/26
showArticleMeta: true
---

**写在前边：**

家里有一个房间中 Wi-Fi 信号比较差，虽然有网线接口，但是没有多余的路由器了。自己买的 Milk-V Duo S 开发板能接网线，也有 Wi-Fi 模块，能否用它做一个 AP？

这里我使用的镜像是官方 SDK 代码进行 Buildroot 构建的镜像。默认内核没有启用 NAT 支持，默认也没有编译诸多网络工具，因此我们需要自行编译。

## 0.1 检查当前镜像的基本情况
### 0.1.1 确定驱动支持

先确认驱动是否支持 AP：
```bash
[root@milkv-duo]~# iw list | grep -i ap
	Device supports AP-side u-APSD.
		 * AP
		 * AP/VLAN
		Capabilities: 0x963
		VHT Capabilities (0x03987132):
		HE Iftypes: managed, AP
			HE MAC Capabilities (0x000000020000):
			HE PHY Capabilities: (0x06e02b580dc0cf04023000):
				Rx HE MU PPDU from Non-AP STA
		Capabilities: 0x963
		VHT Capabilities (0x03987132):
		HE Iftypes: managed, AP
			HE MAC Capabilities (0x000000020000):
			HE PHY Capabilities: (0x06e02b580dc0cf04023000):
				Rx HE MU PPDU from Non-AP STA
		 * start_ap
		 * #{ managed, mesh point } <= 1, #{ AP } <= 1, #{ P2P-client, P2P-GO } <= 1, #{ P2P-device } <= 1,
	Driver/device bandwidth changes during BSS lifetime (AP/GO mode)
		 * AP: 0x00 0x10 0x20 0x30 0x40 0x50 0x60 0x70 0x80 0x90 0xa0 0xb0 0xc0 0xd0 0xe0 0xf0
		 * AP/VLAN: 0x00 0x10 0x20 0x30 0x40 0x50 0x60 0x70 0x80 0x90 0xa0 0xb0 0xc0 0xd0 0xe0 0xf0
		 * AP: 0x00 0x20 0x40 0xa0 0xb0 0xc0 0xd0
		 * AP/VLAN: 0x00 0x20 0x40 0xa0 0xb0 0xc0 0xd0
```

这里可以看到是支持 AP 的。

### 0.1.2 检查现有系统是否自带所需工具

```bash
[root@milkv-duo]~# which hostapd udhcpd dnsmasq
/usr/sbin/dnsmasq
```

这里只有 `dnsmasq`，比 `udhcpd` 更好用，因此这里只需要编译 `hostapd` 即可。

## 0.2 固件编译

### 0.2.1 `hostapd` 编译

```bash
cd duo-sdk
source build/envsetup_milkv.sh
defconfig sg2000_milkv_duos_musl_riscv64_sd

# 进入 buildroot 目录
make menuconfig

# / 搜索 hostapd，之后回车
# 按键盘上的数字，我这里是 1，跳转到该选项，空格键选中 [*] hostapd
# 展开 hostapd 子菜单，确认这些也勾选了
#   [*] Enable nl80211 driver interface （AIC8800 依赖此接口）
#   [*] Enable WPA2/IEEE 802.11i support （用于支持 WPA2 密码加密）我这里没有这个，直接选了 WPA3
# 之后保存退出
# 记得要保存配置
make savedefconfig

# 之后直接在 buildroot 路径直接执行
cd buildroot
make hostapd
```

编译号的文件在 `./output/per-package/hostapd/target/usr/sbin/hostapd`。如果编译过程中遇到解析软链接后的路径不存在的问题，可以参考[0.7.1 编译过程中，无法找到软连接指向的文件](#0.7.1%20编译过程中，无法找到软连接指向的文件)。

之后就可以将二进制文件上传到开发板上了。可以放在 `/usr/sbin` 中。

### 0.2.2 把 `iptables` 加入根文件系统

同样在 `buildroot` 目录下：
```bash
make menuconfig

# / 搜索 BR2_PACKAGE_IPTABLES
# 按下数字选中
# 空格选中即可 [*]iptables
# 保存退出，之后记得保存配置
make savedefconfig
```

### 0.2.3 启用内核 NAT 功能

在 SDK 目录下找到这个`build/boards/cv181x/sg2000_milkv_duos_musl_riscv64_sd/linux/cvitek_sg2000_milkv_duos_musl_riscv64_sd_defconfig` 文件：
```bash
# 在文件末尾加入这些
CONFIG_NETFILTER=y
CONFIG_NETFILTER_XTABLES=y
CONFIG_NF_CONNTRACK=y
CONFIG_IP_NF_IPTABLES=y
CONFIG_IP_NF_FILTER=y
CONFIG_IP_NF_NAT=y
CONFIG_IP_NF_TARGET_MASQUERADE=y
CONFIG_NETFILTER_XT_MATCH_STATE=y
```

之后重新编译内核。重新编译内核之后，只替换 `boot.sd` 文件可能会有固件版本不一致的问题，不能只替换这个文件。参考[0.7.2 内核启用 NAT 功能之后启动失败，内核版本不匹配](#0.7.2%20内核启用%20NAT%20功能之后启动失败，内核版本不匹配)。

## 0.3 创建配置文件，启动网卡并拉起热点

```bash
killall wpa_supplicant dnsmasq 2>/dev/null

cat << 'EOF' > /etc/hostapd.conf
interface=wlan0
driver=nl80211
ssid=MilkV-DuoS-AP
hw_mode=g
channel=6
wmm_enabled=1
auth_algs=1
wpa=2
wpa_passphrase=12345678
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
EOF

# 设置网关 IP
ifconfig wlan0 192.168.4.1 netmask 255.255.255.0 up

# 启动 dnsmasq 分配 IP（无需额外配置文件，命令行直接指定即可）
dnsmasq --interface=wlan0 --bind-interfaces --dhcp-range=192.168.4.100,192.168.4.200,255.255.255.0,12h

# 后台启动 Wi-Fi 热点
hostapd -B /etc/hostapd.conf
```

## 0.4 配置上行网络

连接网线，之后查看：
```bash
cat /sys/class/net/eth0/carrier
```

如果输出 1 表示检测到链路，如果输出为 0 表示链路未通。

链路起来之后，让 `eth0` 通过 DHCP 获取上游地址：
```bash
[root@milkv-duo]~# udhcpc -i eth0
udhcpc: started, v1.37.0
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.31.156, server 192.168.31.1
udhcpc: lease of 192.168.31.156 obtained from 192.168.31.1, lease time 43200
deleting routers
adding dns 192.168.31.1
[root@milkv-duo]~# ip addr show eth0
 route2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP qlen 1000
    link/ether 72:29:d0:b6:86:43 brd ff:ff:ff:ff:ff:ff
    inet 192.168.31.156/24 brd 192.168.31.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 2409:8a2b:cea:dcb0::745/128 scope global dynamic noprefixroute
       valid_lft 42807sec preferred_lft 42807sec
    inet6 2409:8a2b:cea:dcb0:7191:f7b0:385a:b7da/64 scope global dynamic noprefixroute flags 100
       valid_lft 85943sec preferred_lft 85943sec
    inet6 fe80::301:b64d:22b4:3c6/64 scope link
       valid_lft forever preferred_lft forever
[root@milkv-duo]~# ip route
default via 192.168.31.1 dev eth0
169.254.0.0/16 dev wlan0 scope link  src 169.254.210.87  metric 3005
192.168.31.0/24 dev eth0 scope link  src 192.168.31.156
192.168.42.0/24 dev usb0 scope link  src 192.168.42.1
```

这里可以看到，`eth0` 应从上游路由器拿到地址 `192.168.31.156`，默认路由也正确指向 `192.168.31.1`。网络上行侧已经连通，热点侧是 `wlan0` 的`192.168.4.1`。

现在只需要让 Duo S 把无线客户端的流量从 `wlan0` 转发并 NAT 到 `eth0`。

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward

iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
iptables -A FORWARD -i wlan0 -o eth0 -j ACCEPT
iptables -A FORWARD -i eth0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
```

手机连接热点之后，查看 IP 地址与网关是否符合预期。（预期 IP 地址应该是 192.168.4.x，网关，也就是路由器 IP，应该是 192.168.4.1）

## 0.5 部署开机自启动脚本

固件编译成功之后，替换镜像，启动板子：

```bash
cp /etc/dnsmasq.conf /etc/dnsmasq.conf.bak
cp /root/duo-ap-dnsmasq.conf /etc/dnsmasq.conf
cp /root/duo-ap-network.sh /etc/init.d/S99zz-ap-network
cp /root/hostapd.conf /etc/hostapd.conf
chmod +x /etc/init.d/S99zz-ap-network
/etc/init.d/S99zz-ap-network
```

文件 `/root/duo-ap-dnsmasq.conf` 、`/root/hostapd.conf`和`/root/duo-ap-network.sh` 如下：
### 0.5.1 DNS 配置文件 `/root/duo-ap-dnsmasq.conf`
```bash
# Milk-V Duo: DHCP/DNS for USB networking and Wi-Fi AP
interface=usb0
interface=wlan0
bind-interfaces

# Keep the existing USB gadget DHCP subnet
# The "usb" tag preserves the previous behavior of not advertising
# a default router or DNS server to USB clients.
dhcp-range=set:usb,192.168.42.2,192.168.42.242,1h
dhcp-option=tag:usb,option:router
dhcp-option=tag:usb,option:dns-server

# Wi-Fi AP subnet
dhcp-range=set:ap,192.168.4.100,192.168.4.200,255.255.255.0,12h
dhcp-option=tag:ap,option:router,192.168.4.1
dhcp-option=tag:ap,option:dns-server,192.168.4.1
```

文件中前边是原有配置，我们保留，后边的几行新加的是与 AP 相关的。

### 0.5.2 hostapd.conf
这里给出两个版本：2.4G版本和5G版本，任选其一即可，实测5G版本的网络质量要好一些。

2.4G版本
```bash
interface=wlan0
driver=nl80211
ssid=MilkV-DuoS-AP
hw_mode=g
channel=6
wmm_enabled=1
auth_algs=1
wpa=2
wpa_passphrase=12345678
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
ieee80211n=1
ctrl_interface=/var/run/hostapd
ctrl_interface_group=0
```

5G版本
```bash
interface=wlan0
driver=nl80211
ssid=MilkV-DuoS-AP
hw_mode=a
channel=36
wmm_enabled=1
auth_algs=1
wpa=2
wpa_passphrase=12345678
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
ieee80211n=1
ht_capab=[HT40+]
ieee80211ac=1
vht_oper_chwidth=1
vht_oper_centr_freq_seg0_idx=42
ctrl_interface=/var/run/hostapd
ctrl_interface_group=0
```

两个版本主要差别：
+ hw_mode
+ channel
+ ht_capab
+ vht_oper_chwidth
+ vht_oper_centr_freq_seg0_idx

### 0.5.3 AP 服务启动脚本 `/root/duo-ap-network.sh`
```bash
#!/bin/sh
# Milk-V Duo S: share eth0 Internet to Wi-Fi clients on wlan0.
# Run as root after wlan0 and eth0 have been brought up by the system.

set -eu

WAN_IF="eth0"
AP_IF="wlan0"
AP_ADDR="192.168.4.1/24"
AP_NET="192.168.4.0/24"
LOG_FILE="/tmp/ap-network.log"

# Keep boot-time diagnostics available even when init output is not visible.
exec >>"$LOG_FILE" 2>&1
echo "--- AP network setup: $(date) ---"

if [ "$(id -u)" -ne 0 ]; then
    echo "Run this script as root." >&2
    exit 1
fi

for cmd in ip iptables hostapd; do
    if ! command -v "$cmd" >/dev/null 2>&1; then
        echo "Required command not found: $cmd" >&2
        exit 1
    fi
done

# The Wi-Fi driver may appear after this init script starts.
tries=0
while [ ! -d "/sys/class/net/$AP_IF" ] && [ "$tries" -lt 30 ]; do
    sleep 1
    tries=$((tries + 1))
done
if [ ! -d "/sys/class/net/$AP_IF" ]; then
    echo "Interface $AP_IF did not appear within 30 seconds." >&2
    exit 1
fi

# Keep hostapd and the existing eth0 DHCP client under system control.
ip link set "$AP_IF" up
ip addr replace "$AP_ADDR" dev "$AP_IF"
ip route replace "$AP_NET" dev "$AP_IF" src 192.168.4.1

echo 1 > /proc/sys/net/ipv4/ip_forward

# Add rules only when they are not already present.
iptables -C FORWARD -i "$AP_IF" -o "$WAN_IF" -j ACCEPT 2>/dev/null || \
    iptables -A FORWARD -i "$AP_IF" -o "$WAN_IF" -j ACCEPT
iptables -C FORWARD -i "$WAN_IF" -o "$AP_IF" -m state --state RELATED,ESTABLISHED -j ACCEPT 2>/dev/null || \
    iptables -A FORWARD -i "$WAN_IF" -o "$AP_IF" -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables -t nat -C POSTROUTING -o "$WAN_IF" -j MASQUERADE 2>/dev/null || \
    iptables -t nat -A POSTROUTING -o "$WAN_IF" -j MASQUERADE

# Start the AP daemon if another init script did not already start it.
if ! ps | grep -q '[h]ostapd'; then
    hostapd -B /etc/hostapd.conf
    sleep 1
fi

# Use the system's single dnsmasq service for both USB and Wi-Fi DHCP.
if [ -x /etc/init.d/S80dnsmasq ] && [ -f /etc/dnsmasq.conf ]; then
    /etc/init.d/S80dnsmasq restart
else
    echo "S80dnsmasq or /etc/dnsmasq.conf is missing." >&2
    exit 1
fi

if ! ip route show default | grep -q "dev $WAN_IF"; then
    echo "Warning: no default route via $WAN_IF; check the Ethernet link and DHCP." >&2
fi

echo "AP routing configured. Reconnect Wi-Fi clients to renew DHCP settings."
```


## 0.6 效果实测
### 0.6.1 网络质量
用 Mac 连接 Wi-Fi，对此 AP 测试网络质量：
```bash
~> networkQuality -s
==== SUMMARY ====
Uplink capacity: 50.935 Mbps
Downlink capacity: 31.388 Mbps
Uplink Responsiveness: Low (1.831 seconds | 32 RPM)
Downlink Responsiveness: Low (319.459 milliseconds | 187 RPM)
Idle Latency: 46.679 milliseconds | 1285 RPM
~> networkQuality -s
==== SUMMARY ====
Uplink capacity: 49.611 Mbps
Downlink capacity: 48.800 Mbps
Uplink Responsiveness: Low (1.687 seconds | 35 RPM)
Downlink Responsiveness: Low (862.449 milliseconds | 69 RPM)
Idle Latency: 53.562 milliseconds | 1120 RPM
```

---
## 0.7 过程中遇到的问题
### 0.7.1 编译过程中，无法找到软连接指向的文件

```bash
2026-11-25T22:16:39 >>> toolchain-external-custom Copying external toolchain libraries to target...  
2026-11-25T22:16:39 LIBPATH empty after trying to resolve symlink /home/adrian/pocket/duo-sdk/buildroot/output/milkv-duos-musl-riscv64-sd/per-package/toolchain-external-custom/host/riscv64-buildroot-linux-musl/sysroot/lib/ld-musl-riscv64.so.1  
2026-11-25T22:16:39 make[2]: *** [package/pkg-generic.mk:364: /home/adrian/pocket/duo-sdk/buildroot/output/milkv-duos-musl-riscv64-sd/build/toolchain-external-custom/.stamp_target_installed] Error 1  
2026-11-25T22:16:39 make[2]: *** Waiting for unfinished jobs....  
2026-11-25T22:16:39 CC driver.lo  
2026-11-25T22:16:39 yes  
2026-11-25T22:16:39 checking whether isnanl works... /usr/bin/perl "-I." "-Mconfigdata" "util/dofile.pl" "-oMakefile" include/openssl/ssl.h.in > include/openssl/ssl.h  
2026-11-25T22:16:39 yes  
2026-11-25T22:16:39 checking whether iswcntrl works... CC expirelist.lo  
2026-11-25T22:16:39 yes  
2026-11-25T22:16:39 checking for towlower... /usr/bin/perl "-I." "-Mconfigdata" "util/dofile.pl" "-oMakefile" include/openssl/ui.h.in > include/openssl/ui.h
```

查看这个文件：
```bash
ll /home/adrian/pocket/duo-sdk/buildroot/output/milkv-duos-musl-riscv64-sd/per-package/toolchain-external-custom/host/riscv64-buildroot-linux-musl/sysroot/lib/ld-musl-riscv64.so.1 

# 结果如下
lrwxrwxrwx 1 adrian adrian 21 Nov 25 22:16 /home/adrian/pocket/duo-sdk/buildroot/output/milkv-duos-musl-riscv64-sd/per-package/toolchain-external-custom/host/riscv64-buildroot-linux-musl/sysroot/lib/ld-musl-riscv64.so.1 -> ../../usr/lib/libc.so
```

查看 `libc.so` 文件的实际位置：
```bash
find  /home/adrian/pocket/duo-sdk/buildroot/output/milkv-duos-musl-riscv64-sd/per-package/toolchain-external-custom/host/riscv64-buildroot-linux-musl/sysroot -name libc.so

# 结果如下：
/home/adrian/pocket/duo-sdk/buildroot/output/milkv-duos-musl-riscv64-sd/per-package/toolchain-external-custom/host/riscv64-buildroot-linux-musl/sysroot/usr/lib/libc.so
```

由此可见，**这里软链接的路径不对**，可以删除此软链接，并以正确的路径重新创建：
```bash
cd /home/adrian/pocket/duo-sdk/buildroot/output/milkv-duos-musl-riscv64-sd/per-package/toolchain-external-custom/host/riscv64-buildroot-linux-musl/sysroot/lib/

rm ld-musl-riscv64.so.1
ln -s ../usr/lib/libc.so  ld-musl-riscv64.so.1
```

### 0.7.2 内核启用 NAT 功能之后启动失败，内核版本不匹配

具体串口输出如下：
```bash
[    3.521753] cv181x_sys: bad vermagic: kernel tainted.
[    3.527047] Disabling lock debugging due to kernel taint
[    3.532969] cv181x_sys: loading out-of-tree module taints kernel.
[    3.554965] CVITEK CHIP ID = 21
[    3.566146] cvi_rtos_cmdqu_probe start ---
[    3.570541] name=1900000.rtos_cmdqu
[    3.574902] res-reg: start: 0x1900000, end: 0x1900fff, virt-addr(0xffffffd004272000).
[    3.583430] cvi_rtos_cmdqu_probe DONE
[    3.587809] [cvi_spinlock_init] success
[    3.610332] cif a0c2000.cif: cam0 clk installed
[    3.615199] cif a0c2000.cif: cam1 clk installed
[    3.620392] cif a0c2000.cif: vip_sys_2 clk installed
[    3.625902] cif a0c2000.cif: clk_mipimpll clk installed (____ptrval____)
[    3.633185] cif a0c2000.cif: clk_disppll clk installed (____ptrval____)
[    3.640452] cif a0c2000.cif: clk_fpll clk installed (____ptrval____)
[    3.647367] cif a0c2000.cif: (0) res-reg: start: 0xa0c2000, end: 0xa0c3fff.
[    3.654875] cif a0c2000.cif:  virt-addr((____ptrval____))
[    3.660780] cif a0c2000.cif: (1) res-reg: start: 0xa0d0000, end: 0xa0d0fff.
[    3.668283] cif a0c2000.cif:  virt-addr((____ptrval____))
[    3.674188] cif a0c2000.cif: (2) res-reg: start: 0xa0c4000, end: 0xa0c5fff.
[    3.681682] cif a0c2000.cif:  virt-addr((____ptrval____))
[    3.687588] cif a0c2000.cif: (3) res-reg: start: 0xa0c6000, end: 0xa0c7fff.
[    3.695092] cif a0c2000.cif:  virt-addr((____ptrval____))
[    3.700998] cif a0c2000.cif: (4) res-reg: start: 0x3001c30, end: 0x3001c5f.
[    3.708501] cif a0c2000.cif:  virt-addr((____ptrval____))
[    3.714385] cif a0c2000.cif: no pad_ctrl for cif
[    3.719543] cif a0c2000.cif: request irq-29 as cif-irq0
[    3.725408] cif a0c2000.cif: request irq-30 as cif-irq1
[    3.730908] cif a0c2000.cif: rst_pin = 482, pol = 1
[    3.743258] snsr_i2c snsr_i2c: i2c:-------hook 1
[    3.748339] snsr_i2c snsr_i2c: i2c:-------hook 2
[    3.753809] snsr_i2c snsr_i2c: i2c:-------hook 3
[    3.759064] snsr_i2c snsr_i2c: i2c:-------hook 4
[    3.789103] vi_core_probe:193(): res-reg: start: 0xa000000, end: 0xa07ffff, virt-addr(ffffffd004600000).
[    3.799007] vi_core_probe:206(): irq(31) for isp get from platform driver.
[    3.806986] sync_task_init:177(): sync_task_init vi_pipe 0
[    3.812990] sync_task_init:177(): sync_task_init vi_pipe 1
[    3.818952] sync_task_init:177(): sync_task_init vi_pipe 2
[    3.824913] sync_task_init:177(): sync_task_init vi_pipe 3
[    3.830913] sync_task_init:177(): sync_task_init vi_pipe 4
[    3.837505] vi_core_probe:242(): isp registered as cvi-vi
[    3.872086] vpss_start_handler:5143(): handler for dev(0) started
[    3.872268] vpss_start_handler:5143(): handler for dev(1) started
[    3.908955] cvi-mipi-tx mipi_tx: IRQ index 0 not found
[    3.920837] cvi-mipi-tx mipi_tx: vbat irq(-6)
[    3.925967] cvi-mipi-tx mipi_tx: reset gpio pin(354) active(0)
[    3.932341] cvi-mipi-tx mipi_tx: power ctrl gpio pin(353) active(1)
[    3.939155] cvi-mipi-tx mipi_tx: pwm gpio pin(352) active(1)
[    3.962100] cv181x-cooling cv181x_cooling: elems of dev-freqs=6
[    3.968389] cv181x-cooling cv181x_cooling: dev_freqs[0]: 1050000000 700000000
[    3.976280] cv181x-cooling cv181x_cooling: dev_freqs[1]: 450000000 375000000
[    3.983917] cv181x-cooling cv181x_cooling: dev_freqs[2]: 450000000 300000000
[    3.991651] cv181x-cooling cv181x_cooling: Cooling device registered: cv181x_cooling
[    4.017832] [INFO] Register SBM IRQ ###################################
[    4.017866] [INFO] pvctx->s_sbm_irq = 37
[    4.032172] jpu ctrl reg pa = 0xb030000, va = (____ptrval____), size = 256
[    4.043867] end jpu_init result = 0x0
[    4.092981] cvi_vc_drv_init result = 0x0
[    4.158531] sh (194): drop_caches: 3
Starting app...

[root@milkv-duo]~# [    7.356492] Out of memory: Killed process 178 (ntpd) total-vm:5716kB, anon-rss:752kB, file-rss:4kB, shmem-rss:0kB, UID:0 pgtables:36kB oom_score_adj:0
[    7.458206] Out of memory: Killed process 313 (sleep) total-vm:4844kB, anon-rss:492kB, file-rss:4kB, shmem-rss:0kB, UID:0 pgtables:32kB oom_score_adj:0
[    7.563122] Out of memory: Killed process 147 (bluetoothd) total-vm:4324kB, anon-rss:244kB, file-rss:4kB, shmem-rss:0kB, UID:0 pgtables:32kB oom_score_adj:0
[    7.583186] Out of memory: Killed process 160 (dhcpcd) total-vm:1172kB, anon-rss:196kB, file-rss:0kB, shmem-rss:0kB, UID:101 pgtables:20kB oom_score_adj:0
[    7.604224] Out of memory: Killed process 306 (dhcpcd) total-vm:1180kB, anon-rss:164kB, file-rss:0kB, shmem-rss:0kB, UID:101 pgtables:20kB oom_score_adj:0
[    7.624822] Out of memory: Killed process 161 (dhcpcd) total-vm:1172kB, anon-rss:160kB, file-rss:4kB, shmem-rss:0kB, UID:0 pgtables:20kB oom_score_adj:0
[    7.647794] Out of memory: Killed process 299 (dhcpcd) total-vm:1176kB, anon-rss:160kB, file-rss:0kB, shmem-rss:0kB, UID:101 pgtables:20kB oom_score_adj:0
[    7.669259] Out of memory: Killed process 163 (dhcpcd) total-vm:1152kB, anon-rss:140kB, file-rss:0kB, shmem-rss:0kB, UID:101 pgtables:20kB oom_score_adj:0
[    7.695376] Out of memory: Killed process 162 (dhcpcd) total-vm:1148kB, anon-rss:140kB, file-rss:0kB, shmem-rss:0kB, UID:101 pgtables:20kB oom_score_adj:0
[    7.723243] Out of memory: Killed process 140 (dbus-daemon) total-vm:1344kB, anon-rss:112kB, file-rss:0kB, shmem-rss:0kB, UID:100 pgtables:20kB oom_score_adj:0
[    7.743380] Out of memory: Killed process 192 (dnsmasq) total-vm:1328kB, anon-rss:104kB, file-rss:0kB, shmem-rss:0kB, UID:65534 pgtables:24kB oom_score_adj:0
[    7.763040] Out of memory: Killed process 230 (sh) total-vm:1552kB, anon-rss:72kB, file-rss:4kB, shmem-rss:0kB, UID:0 pgtables:24kB oom_score_adj:0
Killed
[    8.029473] Out of memory: Killed process 222 (S99user) total-vm:1548kB, anon-rss:72kB, file-rss:4kB, shmem-rss:0kB, UID:0 pgtables:24kB oom_score_adj:0
[    8.162422] Out of memory: Killed process 223 (S99user) total-vm:1544kB, anon-rss:64kB, file-rss:4kB, shmem-rss:0kB, UID:0 pgtables:24kB oom_score_adj:0
[    8.183375] Out of memory: Killed process 183 (crond) total-vm:1532kB, anon-rss:48kB, file-rss:4kB, shmem-rss:0kB, UID:0 pgtables:28kB oom_score_adj:0
[    8.203790] Out of memory: Killed process 121 (syslogd) total-vm:1536kB, anon-rss:44kB, file-rss:4kB, shmem-rss:0kB, UID:0 pgtables:28kB oom_score_adj:0
[    8.219718] Out of memory: Killed process 125 (klogd) total-vm:1532kB, anon-rss:48kB, file-rss:4kB, shmem-rss:0kB, UID:0 pgtables:20kB oom_score_adj:0
[    8.235725] Out of memory: Killed process 189 (dropbear) total-vm:1004kB, anon-rss:44kB, file-rss:0kB, shmem-rss:0kB, UID:0 pgtables:24kB oom_score_adj:0
[    8.255328] Out of memory: Killed process 240 (insmod) total-vm:1532kB, anon-rss:40kB, file-rss:4kB, shmem-rss:0kB, UID:0 pgtables:20kB oom_score_adj:0
[    8.269461] cmd timed-out
[    8.272330] tkn[1]  flags:0012  result: -4  cmd:1035 - reqcfm(1036)
[    8.280382] aicbsp: sdio_err:<aicwf_sdio_bustx_thread,1391>: sdio bustx thread stop
[    8.290123] Kernel panic - not syncing: System is deadlocked on memory
[    8.296880] ---[ end Kernel panic - not syncing: System is deadlocked on memory ]---

FATAL: read from port failed: Device not configured
term_exitfunc: reset failed for dev UNKNOWN: Device not configured
```

这里可以看到 **cv181x_sys: bad vermagic: kernel tainted.** 这是问题的根源。本次修改内核配置之后，重新进行 `build_kernel`，在 `pack_boot` 之后，直接将 `boot.sd` 文件替换到板子上，没有进行完整的固件构建并重新打包镜像，导致部分固件内核版本不匹配。

**解决办法**：修改内核配置之后，执行完整的固件构建，打包镜像。

### 0.7.3 手机 IP 地址符合预期，但是不显示网关（路由器）IP 地址

给 `dnsmasq` 明确指定网关 `192.168.4.1`，并让客户端使用 Duo S 做 DNS。先临时重启 dnsmasq 测试：
```bash
kill "$(pidof dnsmasq)"

dnsmasq --conf-file=/dev/null \
  --interface=wlan0 --bind-interfaces \
  --dhcp-range=192.168.4.100,192.168.4.200,255.255.255.0,12h \
  --dhcp-option=3,192.168.4.1 \
  --dhcp-option=6,192.168.4.1
```

如果测试可行，可以将 `--dhcp-option` 加入参数中。

### 0.7.4 开机自启动失败，`dnsmasq` 绑定 `DHCP` 时发现端口被占用

```bash
--- AP network setup: Thu Jan  1 00:00:04 UTC 1970 ---
wlan0: interface state UNINITIALIZED->ENABLED
wlan0: AP-ENABLED

dnsmasq: failed to bind DHCP server socket: Address in use
```

先排查下原有哪些服务占据了端口：
```bash
[root@milkv-duo]~# ps | grep -E '[d]nsmasq|[u]dhcpd|[d]hcpd'  
p 2>/dev/null | grep ':67'  
grep -R -n -E 'dnsmasq|udhcpd' /etc/init.d /etc 2>/dev/null 887 root grep -E [d]nsmasq|[u]dhcpd|[d]hcpd  
[root@milkv-duo]~# netstat -ulnp 2>/dev/null | grep ':67'  
[root@milkv-duo]~# grep -R -n -E 'dnsmasq|udhcpd' /etc/init.d /etc 2>/dev/null  
/etc/init.d/S99zz-ap-network:12:LEASE_FILE="/var/lib/misc/dnsmasq.leases"  
/etc/init.d/S99zz-ap-network:13:PID_FILE="/var/run/dnsmasq-ap.pid"  
/etc/init.d/S99zz-ap-network:25:for cmd in ip iptables dnsmasq hostapd; do  
/etc/init.d/S99zz-ap-network:64:# dnsmasq must advertise the AP as the clients' gateway and DNS server.  
/etc/init.d/S99zz-ap-network:65:# Stop any existing dnsmasq instance so the corrected DHCP options take effect.  
/etc/init.d/S99zz-ap-network:66:old_pids="$(ps | awk '$0 ~ /dnsmasq/ && $0 !~ /awk/ {print $1}')"  
/etc/init.d/S99zz-ap-network:73:dnsmasq \  
/etc/init.d/S80dnsmasq:3:DAEMON="dnsmasq"  
/etc/init.d/S80dnsmasq:6:[ -f /etc/dnsmasq.conf ] || exit 0  
/etc/init.d/S80dnsmasq:9: printf "Starting dnsmasq: "  
/etc/init.d/S80dnsmasq:19: printf "Stopping dnsmasq: "  
/etc/init.d/S99zz-ap-network:12:LEASE_FILE="/var/lib/misc/dnsmasq.leases"  
/etc/init.d/S99zz-ap-network:13:PID_FILE="/var/run/dnsmasq-ap.pid"  
/etc/init.d/S99zz-ap-network:25:for cmd in ip iptables dnsmasq hostapd; do  
/etc/init.d/S99zz-ap-network:64:# dnsmasq must advertise the AP as the clients' gateway and DNS server.  
/etc/init.d/S99zz-ap-network:65:# Stop any existing dnsmasq instance so the corrected DHCP options take effect.  
/etc/init.d/S99zz-ap-network:66:old_pids="$(ps | awk '$0 ~ /dnsmasq/ && $0 !~ /awk/ {print $1}')"  
/etc/init.d/S99zz-ap-network:73:dnsmasq \  
/etc/init.d/S80dnsmasq:3:DAEMON="dnsmasq"  
/etc/init.d/S80dnsmasq:6:[ -f /etc/dnsmasq.conf ] || exit 0  
/etc/init.d/S80dnsmasq:9: printf "Starting dnsmasq: "  
/etc/init.d/S80dnsmasq:19: printf "Stopping dnsmasq: "
```

这里可以看到系统原本有 `/etc/init.d/S80dnsmasq`，它会从 `/etc/dnsmasq.conf` 启动一个 DHCP/DNS 服务，我们又启动了一个，于是新实例抢占端口失败。
```bash
/etc/init.d/S80dnsmasq:3:DAEMON="dnsmasq"  
/etc/init.d/S80dnsmasq:6:[ -f /etc/dnsmasq.conf ] || exit 0  
/etc/init.d/S80dnsmasq:9: printf "Starting dnsmasq: "  
/etc/init.d/S80dnsmasq:19: printf "Stopping dnsmasq: "    
/etc/init.d/S80dnsmasq:3:DAEMON="dnsmasq"  
/etc/init.d/S80dnsmasq:6:[ -f /etc/dnsmasq.conf ] || exit 0  
/etc/init.d/S80dnsmasq:9: printf "Starting dnsmasq: "  
/etc/init.d/S80dnsmasq:19: printf "Stopping dnsmasq: "
```

我们这里应该只保留系统的 `S80dnsmasq` 来管理 DHCP。