# aiWrtOS-Vanilla-X86_64_20261203

本文记录从空环境编译 OpenWrt x86_64 自定义固件的完整流程，内置 OpenClash、PassWall、PassWall2、Tailscale、iStore，主题仅保留 LuCI 默认 Bootstrap 和 Glass。文档不附带预编译固件或第三方源码包，所有组件均从各自官方渠道获取。

本次构建在 `aiWrtOS-Vanilla-X86_64_20261123` 基础上，落实 [Issue #1](https://github.com/CoolingRabbit/aiwrtos/issues/1) 的全部默认配置改动：`eth0` 固定 WAN、其余网口自动加入 LAN、LAN 地址 `192.168.88.1/24`、移除 Argon/Aurora、Glass 设置界面中文补全、HDMI 免登录网络状态页、LuCI 关机按钮、默认时区 `Asia/Shanghai`、统一 `aiWrtOS` 标识、默认 DNS `223.5.5.5` 与 `4.2.2.2`。

版本表记录 2026-12-03 的核对结果。实际构建时应执行文中的版本查询命令，以官方当日发布为准。

模型：Kimi K3.1 Pro · High
Harness：Kimi Code Desktop 1.5.1

## 一、构建目标与版本核对

截至 2026-12-03 核对时，各组件版本如下：

| 组件 | 核对版本 | 官方来源 |
|---|---:|---|
| OpenWrt | 25.12.6，提交 `64900e756efa667774214f9c6b17c113222e01f7` | [稳定版目录](https://downloads.openwrt.org/releases/) |
| OpenClash | v0.48.002，提交 `e553e82` | [Releases](https://github.com/vernesong/OpenClash/releases/latest) |
| Mihomo | v1.19.34 | [Releases](https://github.com/MetaCubeX/mihomo/releases/latest) |
| PassWall | 主分支 `74103b6`（2026-12-03） | [源码](https://github.com/Openwrt-Passwall/openwrt-passwall) |
| PassWall2 | 主分支 `07d5968`（2026-12-03） | [源码](https://github.com/Openwrt-Passwall/openwrt-passwall2) |
| PassWall 专用依赖 | 主分支 `f28b775`（2026-12-02） | [源码](https://github.com/Openwrt-Passwall/openwrt-passwall-packages) |
| Xray-core | 26.11.9，`go.mod` 要求 Go 1.27 | [源码](https://github.com/XTLS/Xray-core) |
| Tailscale | 随 OpenWrt 25.12.6 packages feed | [packages/net/tailscale](https://github.com/openwrt/packages/tree/master/net/tailscale) |
| iStore | 主分支 `a97ace3`（2026-09-25） | [源码](https://github.com/istoreos/istore) |
| Glass | v1.2.0，提交 `d3207f5`（2026-11-27） | [源码](https://github.com/rchen14b/luci-theme-glass) |
| Argon、Aurora | 本次移除，不进入固件 | — |

Tailscale 采用 OpenWrt 当前稳定版锁定的 packages feed，而不是强行替换为上游最新提交，这样更符合当前构建系统的兼容要求。

## 二、本次相对 20261123 的变更总览

| Issue #1 目标 | 实现方式 |
|---|---|
| `eth0` 固定 WAN，其余网口自动 LAN | `files/etc/uci-defaults/99-aiwrtos-defaults` 按 `/sys/class/net` 实际网口生成，不写死双网口 |
| LAN `192.168.88.1/24` | 同上，首启及恢复默认后均生效 |
| 仅保留 Bootstrap、Glass | 不获取 Argon/Aurora 源码，`.config` 不启用对应软件包 |
| Glass 设置界面汉化 | 上游 `po/zh_Hans/glass.po` 已覆盖设置界面，构建时补全剩余未翻译条目 |
| HDMI 免登录状态页 | `files/usr/bin/aiwrtos-status` 每 5 秒刷新，`files/etc/inittab` 将 `tty1` 改为该脚本，回车可进入登录 |
| LuCI 关机按钮 | `files/www/luci-static/resources/view/system/reboot.js` 增加关机按钮与中文二次确认，ACL 增加 `/sbin/poweroff` 执行权限 |
| 时区 `Asia/Shanghai` | uci-defaults 设置 `zonename='Asia/Shanghai'`、`timezone='CST-8'` |
| 统一 `aiWrtOS` 标识 | `files/etc/aiwrtos-release` 为唯一来源，主机名、终端 banner、HDMI 页面均读取；`.config` 的 `CONFIG_VERSION_DIST` 同源 |
| 默认 DNS `223.5.5.5`、`4.2.2.2` | uci-defaults 设置 `network.wan.dns` 并关闭 `peerdns`，LAN 客户端仍经本机 dnsmasq 转发 |

## 三、准备构建虚拟机

本次实测配置：

- 操作系统：Ubuntu 26.04.1 LTS（Hyper-V 虚拟机）；
- CPU：8 核；
- 内存：3.3 GiB，另加 8 GiB 构建用 swap 文件，合计约 10 GiB 可用交换空间；
- 磁盘：97 GiB（构建前实际 77 GiB 可用）。

本次内存和磁盘均低于建议值，通过增加 swap 并降低并行度完成构建。新构建环境仍建议使用以下配置，避免 OOM 和磁盘写满：

- 操作系统：Linux Mint 22.3 或 Ubuntu 24.04 LTS 及以上；
- CPU：8 核；
- 内存：推荐 16 GiB，最低 8 GiB；
- 磁盘：推荐 150 GiB，最低 120 GiB；
- 网络：能够访问 OpenWrt 官方 Git、GitHub 及软件源；
- 使用普通用户构建，不要直接使用 root。

OpenWrt 官方构建说明：[Build System Setup](https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem)。

Ubuntu 24.04 及以上可将 `archive.ubuntu.com`、`security.ubuntu.com` 切换为 USTC 镜像，然后安装编译工具和版本查询工具：

```bash
sudo sed -i 's|//cn.archive.ubuntu.com|//mirrors.ustc.edu.cn|g; s|//security.ubuntu.com|//mirrors.ustc.edu.cn|g' \
  /etc/apt/sources.list.d/ubuntu.sources
sudo apt update
sudo apt install -y build-essential clang flex bison g++ gawk \
  gcc-multilib gettext git libncurses-dev libssl-dev \
  python3-dev python3-setuptools rsync swig unzip zlib1g-dev \
  file wget curl ca-certificates libelf-dev libdw-dev \
  dwarves pahole qemu-utils time jq
```

内存不足 8 GiB 时，增加 8 GiB 构建用 swap 文件（重启后如需保留，请自行写入 `/etc/fstab`）：

```bash
sudo fallocate -l 8G /swapfile-build
sudo chmod 600 /swapfile-build
sudo mkswap /swapfile-build
sudo swapon /swapfile-build
free -h
```

## 四、查询当天的稳定版本

查询 OpenWrt 最新稳定版，排除 RC 和 Snapshot：

```bash
OPENWRT_VERSION=$(curl -fsSL https://downloads.openwrt.org/releases/ \
  | grep -oE 'href="[0-9]+\.[0-9]+\.[0-9]+/"' \
  | cut -d'"' -f2 | tr -d '/' | sort -V | tail -n 1)

test -n "$OPENWRT_VERSION" || { echo "未获取到 OpenWrt 版本"; exit 1; }
echo "$OPENWRT_VERSION"
```

查询 OpenClash 和 Mihomo 最新 Release：

```bash
OPENCLASH_TAG=$(curl -fsSL \
  https://api.github.com/repos/vernesong/OpenClash/releases/latest \
  | jq -r '.tag_name')

MIHOMO_TAG=$(curl -fsSL \
  https://api.github.com/repos/MetaCubeX/mihomo/releases/latest \
  | jq -r '.tag_name')

printf 'OpenClash: %s\nMihomo: %s\n' "$OPENCLASH_TAG" "$MIHOMO_TAG"
```

GitHub API 未认证请求有速率限制，失败时应先检查网络和返回内容，不要用一个猜测的版本号继续。

## 五、获取 OpenWrt 源码和 feeds

```bash
git clone --depth 1 --branch "v$OPENWRT_VERSION" \
  https://git.openwrt.org/openwrt/openwrt.git "$HOME/openwrt"
cd "$HOME/openwrt"

cp feeds.conf.default feeds.conf
sed -i 's|https://github.com/openwrt/video.git|https://git.openwrt.org/feed/video.git|' feeds.conf

./scripts/feeds update -a
./scripts/feeds install -a
```

核对源码：

```bash
git describe --tags --always
git rev-parse HEAD
grep '^src-git' feeds.conf
```

如果 GitHub 无法访问，OpenWrt 主仓库和 video feed 都使用上述官方 `git.openwrt.org` 地址，不要直接换成来源不明的镜像。

## 六、获取全部自定义组件

将第三方源码集中放在构建目录之外，便于核对和保留许可证。本次不再获取 Argon、Aurora：

```bash
SRC="$HOME/aiwrtos-sources"
mkdir -p "$SRC" package/custom

git clone --depth 1 --branch "$OPENCLASH_TAG" \
  https://github.com/vernesong/OpenClash.git "$SRC/OpenClash"
git clone --depth 1 \
  https://github.com/Openwrt-Passwall/openwrt-passwall.git "$SRC/openwrt-passwall"
git clone --depth 1 \
  https://github.com/Openwrt-Passwall/openwrt-passwall2.git "$SRC/openwrt-passwall2"
git clone --depth 1 \
  https://github.com/Openwrt-Passwall/openwrt-passwall-packages.git "$SRC/passwall-packages"
git clone --depth 1 \
  https://github.com/istoreos/istore.git "$SRC/istore"
git clone --depth 1 \
  https://github.com/rchen14b/luci-theme-glass.git "$SRC/luci-theme-glass"
```

复制到 OpenWrt 的自定义 package 目录：

```bash
cp -a "$SRC/OpenClash/luci-app-openclash" package/custom/
cp -a "$SRC/OpenClash/LICENSE" package/custom/luci-app-openclash/LICENSE

cp -a "$SRC/openwrt-passwall/luci-app-passwall" package/custom/
cp -a "$SRC/openwrt-passwall/LICENSE" package/custom/luci-app-passwall/LICENSE
cp -a "$SRC/openwrt-passwall2/luci-app-passwall2" package/custom/
cp -a "$SRC/openwrt-passwall2/LICENSE" package/custom/luci-app-passwall2/LICENSE
cp -a "$SRC/passwall-packages" package/custom/passwall-packages

for pkg in luci-app-store luci-lib-taskd luci-lib-xterm taskd; do
  cp -a "$SRC/istore/luci/$pkg" package/custom/
  cp -a "$SRC/istore/LICENSE" "package/custom/$pkg/LICENSE"
done

cp -a "$SRC/luci-theme-glass" package/custom/luci-theme-glass
```

## 七、处理 PassWall 专用依赖

PassWall 官方要求用其专用 packages 仓库替换一批同名包，避免核心版本与当前插件配置不匹配。官方说明以 [openwrt-passwall README](https://github.com/Openwrt-Passwall/openwrt-passwall) 为准。

当前上游列出的替换范围如下；未来执行时也应重新核对 README：

```bash
mkdir -p "$HOME/aiwrtos-feed-backup"
for pkg in xray-core v2ray-geodata sing-box chinadns-ng dns2socks \
  hysteria ipt2socks microsocks naiveproxy shadowsocks-rust \
  shadowsocksr-libev simple-obfs tcping v2ray-plugin xray-plugin \
  geoview shadow-tls smartdns; do
  official=$(find feeds/packages -path "*/$pkg/Makefile" -print -quit)
  if [ -n "$official" ]; then
    mv "$(dirname "$official")" "$HOME/aiwrtos-feed-backup/$pkg"
  fi
  rm -f "package/feeds/packages/$pkg"
done

official_passwall=$(find feeds/luci -path '*/luci-app-passwall/Makefile' -print -quit)
if [ -n "$official_passwall" ]; then
  mv "$(dirname "$official_passwall")" "$HOME/aiwrtos-feed-backup/luci-app-passwall"
fi
rm -f package/feeds/luci/luci-app-passwall
```

这里替换的是 Xray、Sing-Box、Hysteria、Shadowsocks 等代理核心及 DNS/分流工具，不是 Linux 内核或网卡驱动。

### Go 版本必须按源码要求选择

在 OpenWrt 25.12.6 中，默认 Go 为 1.26（实际工具链为 1.26.9），feed 同时提供 1.27（1.27.1）。本次实测两个版本约束：

- Xray-core 26.11.9 的 `go.mod` 要求 `go 1.27`；
- v2ray-plugin 5.57.0 的 `go.mod` 要求 `go 1.26.11`，高于默认工具链的 1.26.9，日志表现为 `go.mod requires go >= 1.26.11 (running go 1.26.9; GOTOOLCHAIN=local)`。

因此本次将 PassWall 专用 packages 中使用 `golang/host` 的包统一改为 `golang1.27/host`，一次覆盖上述要求，避免逐个失败重试。本次涉及 6 个包：`xray-core`、`xray-plugin`、`v2ray-plugin`、`sing-box`、`hysteria`、`geoview`：

```bash
sed -i 's|^PKG_BUILD_DEPENDS:=golang/host$|PKG_BUILD_DEPENDS:=golang1.27/host|' \
  package/custom/passwall-packages/*/Makefile
grep -H '^PKG_BUILD_DEPENDS' package/custom/passwall-packages/*/Makefile | grep golang
```

该修改只作用于 PassWall 专用 packages，不改动 OpenWrt 官方包和系统默认 Go 版本。

未来版本不要机械照抄这一条。正确检查方式是：

```bash
find build_dir -name go.mod -exec grep -H '^go ' {} \;
ls feeds/packages/lang/golang/golang1.*
grep '^GO_DEFAULT_VERSION' feeds/packages/lang/golang/golang-values.mk
```

如果日志出现 `go.mod requires go >= X.Y`，就把对应软件包的 `PKG_BUILD_DEPENDS` 改成 feed 中满足要求的 `golangX.Y/host`，不要全局替换所有包的 Go 版本。

## 八、内置 Mihomo 内核

OpenClash 是 LuCI 管理界面，Mihomo 是实际运行的代理内核。下面下载最新 Release 的通用 amd64 版本，并校验 GitHub 提供的 SHA-256：

```bash
curl -fsSL https://api.github.com/repos/MetaCubeX/mihomo/releases/latest \
  -o /tmp/mihomo-release.json

MIHOMO_URL=$(jq -r '.assets[] \
  | select(.name | test("^mihomo-linux-amd64-compatible-.*[.]gz$")) \
  | .browser_download_url' /tmp/mihomo-release.json)
MIHOMO_SHA256=$(jq -r '.assets[] \
  | select(.name | test("^mihomo-linux-amd64-compatible-.*[.]gz$")) \
  | .digest | sub("^sha256:"; "")' /tmp/mihomo-release.json)

test -n "$MIHOMO_URL" && test -n "$MIHOMO_SHA256"
curl -fL "$MIHOMO_URL" -o /tmp/mihomo.gz
echo "$MIHOMO_SHA256  /tmp/mihomo.gz" | sha256sum -c -

mkdir -p files/etc/openclash/core
gzip -dc /tmp/mihomo.gz > files/etc/openclash/core/clash_meta
chmod 0755 files/etc/openclash/core/clash_meta
files/etc/openclash/core/clash_meta -v
```

`compatible` 版本适合不确定 CPU 指令集等级的通用 x86_64 软路由。确认设备支持更高指令集后，也可以选择相应的 v2/v3 构建。

## 九、配置默认及备用 APK 源

OpenWrt 25.12 使用 apk。默认源使用 USTC，官方源和 TUNA 作为备用，不同时启用多个内容相同的仓库：

```bash
mkdir -p files/etc/apk/repositories.d
cat > files/etc/apk/repositories.d/alternatives.list <<EOF
# To switch: comment out distfeeds.list, uncomment exactly one provider,
# then run: apk update. No custom-kernel modules are provided here.

# Official OpenWrt
# https://downloads.openwrt.org/releases/$OPENWRT_VERSION/targets/x86/64/packages/packages.adb
# https://downloads.openwrt.org/releases/$OPENWRT_VERSION/packages/x86_64/base/packages.adb
# https://downloads.openwrt.org/releases/$OPENWRT_VERSION/packages/x86_64/luci/packages.adb
# https://downloads.openwrt.org/releases/$OPENWRT_VERSION/packages/x86_64/packages/packages.adb
# https://downloads.openwrt.org/releases/$OPENWRT_VERSION/packages/x86_64/routing/packages.adb
# https://downloads.openwrt.org/releases/$OPENWRT_VERSION/packages/x86_64/telephony/packages.adb
# https://downloads.openwrt.org/releases/$OPENWRT_VERSION/packages/x86_64/video/packages.adb

# TUNA
# https://mirrors.tuna.tsinghua.edu.cn/openwrt/releases/$OPENWRT_VERSION/targets/x86/64/packages/packages.adb
# https://mirrors.tuna.tsinghua.edu.cn/openwrt/releases/$OPENWRT_VERSION/packages/x86_64/base/packages.adb
# https://mirrors.tuna.tsinghua.edu.cn/openwrt/releases/$OPENWRT_VERSION/packages/x86_64/luci/packages.adb
# https://mirrors.tuna.tsinghua.edu.cn/openwrt/releases/$OPENWRT_VERSION/packages/x86_64/packages/packages.adb
# https://mirrors.tuna.tsinghua.edu.cn/openwrt/releases/$OPENWRT_VERSION/packages/x86_64/routing/packages.adb
# https://mirrors.tuna.tsinghua.edu.cn/openwrt/releases/$OPENWRT_VERSION/packages/x86_64/telephony/packages.adb
# https://mirrors.tuna.tsinghua.edu.cn/openwrt/releases/$OPENWRT_VERSION/packages/x86_64/video/packages.adb
EOF
```

不要给自定义内核直接配置官方 kmod 仓库。即使 OpenWrt 版本号相同，官方模块也可能与自定义内核配置不匹配。

## 十、生成 Issue #1 默认配置

以下所有文件都放在构建目录的 `files/` 下，固件组装时覆盖到根文件系统。先定义本次构建标识，后续主机名、banner、HDMI 页面和 `.config` 均使用同一组变量；修改名称时只需改这三行：

```bash
OPENWRT_VERSION=25.12.6
AIWRTOS_NAME=aiWrtOS
AIWRTOS_VERSION=Vanilla-X86_64_20261203
```

### 10.1 统一标识来源与终端 banner

```bash
cat > files/etc/aiwrtos-release <<EOF
AIWRTOS_NAME=$AIWRTOS_NAME
AIWRTOS_VERSION=$AIWRTOS_VERSION
AIWRTOS_OPENWRT_VERSION=$OPENWRT_VERSION
EOF

cat > files/etc/banner <<EOF

  $AIWRTOS_NAME — 基于 OpenWrt 的 x86 软路由固件
  版本：$AIWRTOS_VERSION（OpenWrt $OPENWRT_VERSION）
  管理地址：http://192.168.88.1

EOF
```

### 10.2 首次启动默认配置脚本

该脚本由 `/etc/init.d/boot` 在首次启动及恢复默认配置后执行一次，随后自动删除。网口列表按 `/sys/class/net` 实际存在的 `eth*` 生成，`eth0` 固定 WAN，其余全部加入 `br-lan`；设备没有 `eth0` 时取第一个网口做 WAN，避免生成空 WAN。

```bash
mkdir -p files/etc/uci-defaults
cat > files/etc/uci-defaults/99-aiwrtos-defaults <<'EOF'
#!/bin/sh
# aiWrtOS 首次启动默认配置：系统标识、时区、网口、LAN、DNS、默认主题。
# 由 /etc/init.d/boot 在首次启动及恢复默认配置后执行一次，随后自动删除。

. /etc/aiwrtos-release

# 系统标识与时区
uci set system.@system[0].hostname="$AIWRTOS_NAME"
uci set system.@system[0].zonename='Asia/Shanghai'
uci set system.@system[0].timezone='CST-8'
uci commit system

# 网口分配：eth0 固定 WAN，其余有线网口全部加入 LAN，不写死双网口。
wan_if='eth0'
if [ ! -d "/sys/class/net/$wan_if" ]; then
	wan_if=$(cd /sys/class/net && ls -d eth* 2>/dev/null | sort -V | head -n1)
fi
lan_ifs=''
for ifn in $(cd /sys/class/net && ls -d eth* 2>/dev/null | sort -V); do
	[ "$ifn" = "$wan_if" ] && continue
	lan_ifs="$lan_ifs $ifn"
done
lan_ifs=$(echo $lan_ifs)

# WAN 使用 DHCP，不采用上级下发的 DNS，默认上游 DNS 固定为以下两个地址。
uci set network.wan=interface
uci set network.wan.device="$wan_if"
uci set network.wan.proto='dhcp'
uci set network.wan.peerdns='0'
uci set network.wan.dns='223.5.5.5 4.2.2.2'
uci set network.wan6=interface
uci set network.wan6.device="$wan_if"
uci set network.wan6.proto='dhcpv6'

# 确保 br-lan 桥存在且包含全部 LAN 网口。
br_found=0
idx=0
while uci -q get "network.@device[$idx]" >/dev/null 2>&1; do
	if [ "$(uci -q get network.@device[$idx].name)" = 'br-lan' ]; then
		uci set network.@device[$idx].type='bridge'
		uci set network.@device[$idx].ports="$lan_ifs"
		br_found=1
	fi
	idx=$((idx + 1))
done
if [ "$br_found" = 0 ]; then
	uci set network.lan_dev=device
	uci set network.lan_dev.type='bridge'
	uci set network.lan_dev.name='br-lan'
	uci set network.lan_dev.ports="$lan_ifs"
fi
uci set network.lan.device='br-lan'
uci set network.lan.proto='static'
uci set network.lan.ipaddr='192.168.88.1'
uci set network.lan.netmask='255.255.255.0'
uci commit network

# 默认主题为 Glass，Bootstrap 仍保留可选。
uci set luci.main.mediaurlbase='/luci-static/glass'
uci commit luci

exit 0
EOF
chmod +x files/etc/uci-defaults/99-aiwrtos-defaults
```

### 10.3 HDMI 免登录网络状态页

状态脚本每 5 秒重新读取网口链路、WAN 地址并刷新画面，不会一直显示启动时的旧状态；WAN 未获取地址时显示“未获取到地址”。按回车可进入原有登录流程，注销后自动回到状态页。

```bash
mkdir -p files/usr/bin
cat > files/usr/bin/aiwrtos-status <<'EOF'
#!/bin/sh
# aiWrtOS HDMI 本地控制台网络状态页。
# 免登录显示系统标识、各网口用途/链路/地址，5 秒自动刷新，按回车进入登录。

. /etc/aiwrtos-release

lan_ip=$(uci -q get network.lan.ipaddr)
[ -n "$lan_ip" ] || lan_ip='192.168.88.1'
wan_if=$(uci -q get network.wan.device)

while true; do
	clear
	echo "$AIWRTOS_NAME 网络状态"
	echo "版本：$AIWRTOS_VERSION（OpenWrt $AIWRTOS_OPENWRT_VERSION）"
	echo
	for ifn in $(cd /sys/class/net && ls -d eth* 2>/dev/null | sort -V); do
		role='LAN'
		[ "$ifn" = "$wan_if" ] && role='WAN'
		if [ "$(cat "/sys/class/net/$ifn/carrier" 2>/dev/null)" = '1' ]; then
			link='已连接'
		else
			link='未连接'
		fi
		ipaddr=''
		if [ "$role" = 'WAN' ]; then
			ipaddr=$(ip -4 -o addr show dev "$ifn" scope global | awk '{print $4}' | head -n1)
			[ -n "$ipaddr" ] || ipaddr='未获取到地址'
		fi
		printf '%-6s %-4s %-6s %s\n' "$ifn" "$role" "$link" "$ipaddr"
	done
	echo
	echo "LAN 地址：${lan_ip}/24"
	echo "管理地址：http://${lan_ip}"
	echo "默认网关：${lan_ip}"
	echo
	echo "按回车键登录控制台（5 秒自动刷新）"
	read -t 5 _key && exec /usr/libexec/login.sh
done
EOF
chmod +x files/usr/bin/aiwrtos-status
```

将 x86 的 `inittab` 中 `tty1` 改为状态脚本，串口控制台等其他登录入口保持不变：

```bash
sed 's|^tty1::askfirst:.*|tty1::respawn:/usr/bin/aiwrtos-status|' \
  target/linux/x86/base-files/etc/inittab > files/etc/inittab
cat files/etc/inittab
```

### 10.4 LuCI 关机按钮

在系统“重启”页面追加“关机”区域，点击后弹出中文二次确认，确认后通过 rpcd 执行 `/sbin/poweroff`；busybox `poweroff` 会先同步磁盘再关闭设备。完整覆盖文件如下，其余逻辑与上游 `luci-mod-system` 的 `reboot.js` 一致：

```bash
mkdir -p files/www/luci-static/resources/view/system
cat > files/www/luci-static/resources/view/system/reboot.js <<'EOF'
'use strict';
'require view';
'require rpc';
'require fs';
'require ui';
'require uci';

var callReboot = rpc.declare({
	object: 'system',
	method: 'reboot',
	expect: { result: 0 }
});

return view.extend({
	load: function() {
		return uci.changes();
	},

	render: function(changes) {
		var body = E([
			E('h2', _('Reboot')),
			E('p', {}, _('Reboots the operating system of your device'))
		]);

		for (var config in (changes || {})) {
			body.appendChild(E('p', { 'class': 'alert-message warning' },
				_('Warning: There are unsaved changes that will get lost on reboot!')));
			break;
		}

		body.appendChild(E('hr'));
		body.appendChild(E('button', {
			'class': 'cbi-button cbi-button-action important',
			'click': ui.createHandlerFn(this, 'handleReboot')
		}, _('Perform reboot')));

		body.appendChild(E('hr'));
		body.appendChild(E('h3', {}, '关机'));
		body.appendChild(E('p', {}, '同步磁盘数据并关闭设备。关机后需要现场重新上电或按电源键开机。'));
		body.appendChild(E('button', {
			'class': 'cbi-button cbi-button-negative',
			'click': ui.createHandlerFn(this, 'handlePoweroff')
		}, '关机'));

		return body;
	},

	handleReboot: function(ev) {
		return callReboot().then(function(res) {
			if (res != 0) {
				L.ui.addNotification(null, E('p', _('The reboot command failed with code %d').format(res)));
				L.raise('Error', 'Reboot failed');
			}

			L.ui.showModal(_('Rebooting…'), [
				E('p', { 'class': 'spinning' }, _('Waiting for device...'))
			]);

			window.setTimeout(function() {
				L.ui.showModal(_('Rebooting…'), [
					E('p', { 'class': 'spinning alert-message warning' },
						_('Device unreachable! Still waiting for device...'))
				]);
			}, 150000);

			L.ui.awaitReconnect();
		})
		.catch(function(e) { L.ui.addNotification(null, E('p', e.message)) });
	},

	handlePoweroff: function(ev) {
		L.ui.showModal('确认关机', [
			E('p', {}, '确定要关闭设备吗？系统将先同步磁盘数据再关机，已保存的网络、主题和时区配置不会丢失。'),
			E('p', {}, '关机后需要现场重新上电或按电源键开机。'),
			E('div', { 'class': 'right' }, [
				E('button', {
					'class': 'cbi-button',
					'click': L.hideModal
				}, '取消'),
				' ',
				E('button', {
					'class': 'cbi-button cbi-button-negative',
					'click': ui.createHandlerFn(this, 'doPoweroff')
				}, '确认关机')
			])
		]);
	},

	doPoweroff: function(ev) {
		L.hideModal();
		return fs.exec('/sbin/poweroff').then(function(res) {
			if (res.code != 0) {
				L.ui.addNotification(null, E('p', {}, '关机命令执行失败，返回码：' + res.code));
				return;
			}
			L.ui.showModal('正在关机…', [
				E('p', {}, '系统正在同步磁盘数据并关闭设备，请等待设备完全停止后再断开电源。')
			]);
		}).catch(function(e) {
			L.ui.addNotification(null, E('p', e.message));
		});
	},

	handleSaveApply: null,
	handleSave: null,
	handleReset: null
});
EOF
```

为 rpcd 增加关机执行权限。用 `jq` 在 feed 原始 ACL 上追加一项，不整文件手写，避免覆盖掉上游其他权限：

```bash
mkdir -p files/usr/share/rpcd/acl.d
jq '.["luci-mod-system-reboot"].write.file["/sbin/poweroff"]=["exec"]' \
  feeds/luci/modules/luci-mod-system/root/usr/share/rpcd/acl.d/luci-mod-system.json \
  > files/usr/share/rpcd/acl.d/luci-mod-system.json
```

### 10.5 Glass 设置界面中文补全

Glass v1.2.0 的 `po/zh_Hans/glass.po` 已覆盖设置项名称、说明、按钮和保存提示，本次核对后仅需补全一条未翻译的 JavaScript 提示。未来版本可先检查该 po 文件是否仍有空 `msgstr`：

```bash
python3 - <<'PY'
p = 'package/custom/luci-theme-glass/po/zh_Hans/glass.po'
s = open(p, encoding='utf-8').read()
old = '"You must enable JavaScript in your browser or LuCI will not work properly."\nmsgstr ""'
new = '"You must enable JavaScript in your browser or LuCI will not work properly."\nmsgstr "您必须在浏览器中启用 JavaScript，否则 LuCI 将无法正常工作。"'
if old in s:
    open(p, 'w', encoding='utf-8').write(s.replace(old, new))
    print('GLASS_PO_PATCHED')
else:
    print('目标条目不存在或已被上游翻译，跳过')
PY
```

`luci.mk` 会在构建时把 `po/zh_Hans/glass.po` 编译进固件，无需手工生成 `.lmo`。

## 十一、生成 x86_64 完整配置

下面的配置同时启用 BIOS、UEFI、1024 MiB 根分区、LuCI 中文翻译和全部目标组件，不包含 Argon、Aurora。`CONFIG_VERSION_DIST`、`CONFIG_VERSION_CODE` 与第十节的标识变量保持同源：

```bash
cat > .config <<EOF
CONFIG_TARGET_x86=y
CONFIG_TARGET_x86_64=y
CONFIG_TARGET_x86_64_DEVICE_generic=y
CONFIG_GRUB_IMAGES=y
CONFIG_GRUB_EFI_IMAGES=y
CONFIG_TARGET_ROOTFS_PARTSIZE=1024
CONFIG_IMAGEOPT=y
CONFIG_VERSIONOPT=y
CONFIG_VERSION_DIST="$AIWRTOS_NAME"
CONFIG_VERSION_NUMBER="$OPENWRT_VERSION"
CONFIG_VERSION_CODE="$AIWRTOS_VERSION"
CONFIG_VERSION_REPO="https://mirrors.ustc.edu.cn/openwrt/releases/$OPENWRT_VERSION"

CONFIG_LUCI_LANG_zh_Hans=y
CONFIG_PACKAGE_luci=y
CONFIG_PACKAGE_luci-base=y
CONFIG_PACKAGE_luci-compat=y

CONFIG_PACKAGE_luci-app-openclash=y
CONFIG_PACKAGE_luci-app-passwall=y
CONFIG_PACKAGE_luci-app-passwall2=y
CONFIG_PACKAGE_tailscale=y
CONFIG_PACKAGE_luci-app-store=y
CONFIG_PACKAGE_luci-theme-glass=y

# CONFIG_PACKAGE_dnsmasq is not set
CONFIG_PACKAGE_dnsmasq-full=y
CONFIG_PACKAGE_dnsmasq_full_nftset=y
CONFIG_PACKAGE_firewall4=y
CONFIG_PACKAGE_kmod-nft-tproxy=y
CONFIG_PACKAGE_kmod-nft-socket=y
CONFIG_PACKAGE_kmod-nft-nat=y
CONFIG_PACKAGE_kmod-tun=y
CONFIG_PACKAGE_kmod-inet-diag=y

CONFIG_PACKAGE_bash=y
CONFIG_PACKAGE_curl=y
CONFIG_PACKAGE_ca-bundle=y
CONFIG_PACKAGE_ip-full=y
CONFIG_PACKAGE_ruby=y
CONFIG_PACKAGE_ruby-yaml=y
CONFIG_PACKAGE_unzip=y
CONFIG_PACKAGE_wget-ssl=y
CONFIG_PACKAGE_jsonfilter=y
CONFIG_PACKAGE_ucode-mod-math=y
CONFIG_PACKAGE_flock=y

CONFIG_PACKAGE_chinadns-ng=y
CONFIG_PACKAGE_dns2socks=y
CONFIG_PACKAGE_microsocks=y
CONFIG_PACKAGE_resolveip=y
CONFIG_PACKAGE_tcping=y
CONFIG_PACKAGE_lyaml=y
CONFIG_PACKAGE_geoview=y
CONFIG_PACKAGE_v2ray-geoip=y
CONFIG_PACKAGE_v2ray-geosite=y
CONFIG_PACKAGE_libuci-lua=y
CONFIG_PACKAGE_lua=y
CONFIG_PACKAGE_luci-lib-jsonc=y

CONFIG_PACKAGE_coreutils=y
CONFIG_PACKAGE_coreutils-base64=y
CONFIG_PACKAGE_coreutils-nohup=y
CONFIG_PACKAGE_coreutils-timeout=y

CONFIG_PACKAGE_luci-lib-taskd=y
CONFIG_PACKAGE_taskd=y
CONFIG_PACKAGE_tar=y
CONFIG_PACKAGE_xz-utils=y
CONFIG_PACKAGE_mount-utils=y
EOF

make defconfig
```

检查关键包是否在展开配置后仍为 `y`，并确认 Argon、Aurora 未进入配置：

```bash
for symbol in \
  CONFIG_TARGET_x86_64_DEVICE_generic \
  CONFIG_LUCI_LANG_zh_Hans \
  CONFIG_PACKAGE_luci-app-openclash \
  CONFIG_PACKAGE_luci-app-passwall \
  CONFIG_PACKAGE_luci-app-passwall2 \
  CONFIG_PACKAGE_tailscale \
  CONFIG_PACKAGE_luci-app-store \
  CONFIG_PACKAGE_luci-theme-glass; do
  grep -qx "$symbol=y" .config || { echo "MISSING: $symbol"; exit 1; }
done

! grep -q 'CONFIG_PACKAGE_luci-theme-argon=y' .config
! grep -q 'CONFIG_PACKAGE_luci-theme-aurora=y' .config
```

如果某个包消失，应先在 `tmp/.config-package.in` 检查其 `depends on`，不要盲目反复执行 `make defconfig`。

## 十二、编译固件

国内 Go 模块使用可验证连通的镜像：

```bash
export GOPROXY="https://goproxy.cn,direct"
free -h
df -h .
```

本次实测环境（3.3 GiB 内存 + 8 GiB swap）使用：

```bash
make -j2 V=s > build.log 2>&1
```

16 GiB 内存可以使用 `make -j4`。首次构建需要编译工具链、Rust、Go、内核和全部软件包，耗时会明显长于后续增量构建。

### 常见错误的正确处理

- `cc1plus: fatal error: Killed signal`：通常是 OOM。降低并行度、增加内存或交换空间，不要先怀疑插件源码。
- `proxy.golang.org ... i/o timeout`：确认当前 shell 的 `GOPROXY=https://goproxy.cn,direct` 已生效。
- `go.mod requires go >= ...`：按第七节的说明给对应包选择满足要求的 Go 工具链。
- `No space left on device`：先检查 `df -h` 和 `du -sh build_dir/*`。只清理确定可重建且不会被当前构建立即重新要求的文件，不要删除 Rust 中间目录来“救急”，否则会触发数小时的重编。
- GitHub 连接失败：在能访问 GitHub 的机器上下载官方仓库或 `codeload.github.com` 源码包并上传，核对提交或 Release；不要换成不明第三方镜像。
- `dl/chinadns-ng-... Error 2`，且日志出现 `OpenSSL SSL_read: ... unexpected eof`：本次实测遇到的是 GitHub Release 预编译二进制下载中断，不是源码问题；后续 `sources.openwrt.org` 等镜像返回 404 属于正常，官方镜像不托管该第三方文件。按对应包 Makefile 中的 `PKG_SOURCE_URL` 手动重试下载，用 `PKG_HASH` 校验后放入 `dl/`，再重新执行 `make -j2` 即可增量续编：

  ```bash
  cd "$HOME/openwrt"
  curl -fL --connect-timeout 10 --retry 5 --retry-all-errors \
    'https://github.com/zfl9/chinadns-ng/releases/download/2025.08.09/chinadns-ng+wolfssl@x86_64-linux-musl@x86_64@fast+lto?/chinadns-ng-2025.08.09-x86_64' \
    -o dl/chinadns-ng-2025.08.09-x86_64
  echo '842ea4e9816efd91d39bc76ead5c4a42e79011757e37c521b4270b675cfcb30c  dl/chinadns-ng-2025.08.09-x86_64' | sha256sum -c -
  ```

  其他包遇到同类下载失败时按同样方式处理：以 Makefile 记录的官方 URL 和哈希为准，不使用第三方镜像。

后续更新时保留 `build_dir`、`staging_dir`、`dl` 和 `.config`，直接重新执行 `make -j2` 即可增量编译。`make dirclean` 会清除大量中间成果，不应作为常规更新步骤。

## 十三、验证产物

镜像输出目录：

```bash
cd "$HOME/openwrt"
ls -lh bin/targets/x86/64/
```

四个主要镜像代表两种启动方式和两种根文件系统：

| 启动方式 | 文件系统 | 文件名 | 用途 |
|---|---|---|---|
| UEFI | SquashFS | `openwrt-$OPENWRT_VERSION-x86-64-generic-squashfs-combined-efi.img.gz` | 推荐大多数现代 x86 软路由 |
| BIOS | SquashFS | `openwrt-$OPENWRT_VERSION-x86-64-generic-squashfs-combined.img.gz` | 老设备或传统 BIOS |
| UEFI | ext4 | `openwrt-$OPENWRT_VERSION-x86-64-generic-ext4-combined-efi.img.gz` | 需要可写 ext4 根分区的高级用户 |
| BIOS | ext4 | `openwrt-$OPENWRT_VERSION-x86-64-generic-ext4-combined.img.gz` | 传统 BIOS 加 ext4 |

验证压缩包、关键软件包和校验值：

```bash
for image in bin/targets/x86/64/*combined*.img.gz; do
  gzip -t "$image"
done

for pkg in luci-app-openclash luci-app-passwall luci-app-passwall2 \
  tailscale luci-app-store luci-theme-glass; do
  grep -E "^$pkg - " \
    bin/targets/x86/64/openwrt-*-x86-64-generic.manifest \
    || { echo "MISSING: $pkg"; exit 1; }
done

! grep -E '^luci-theme-(argon|aurora) - ' \
  bin/targets/x86/64/openwrt-*-x86-64-generic.manifest

sha256sum bin/targets/x86/64/*combined*.img.gz
```

最后还应确认默认仓库、Mihomo 以及本次默认配置文件均已进入根文件系统：

```bash
head -n 2 build_dir/target-*/root-x86/etc/apk/repositories.d/distfeeds.list
build_dir/target-*/root-x86/etc/openclash/core/clash_meta -v

build_dir/target-*/root-x86/etc/aiwrtos-release
grep -E 'hostname|zonename|timezone' \
  build_dir/target-*/root-x86/etc/uci-defaults/99-aiwrtos-defaults
grep poweroff build_dir/target-*/root-x86/usr/share/rpcd/acl.d/luci-mod-system.json
grep aiwrtos-status build_dir/target-*/root-x86/etc/inittab
```

编译成功只证明产物已生成并通过基本检查，不代表已经通过实际软路由的启动、网卡识别、代理和 Tailscale 功能验收。首次刷机前应备份原配置，并在备用设备或可恢复环境中测试。

### 本次实测结果

2026-12-03 在前述实测环境（Ubuntu 26.04.1 LTS，8 核，3.3 GiB 内存 + 8 GiB swap，`make -j2`）完成构建。过程中出现两次可恢复失败：chinadns-ng 下载中断、v2ray-plugin 的 Go 小版本要求不足，分别按第十二节和第七节的方式处理后增量续编成功。

以下检查全部通过：

- 四个 combined 镜像 `gzip -t` 完整。
- manifest 关键包：`luci-app-openclash 0.48.002`、`luci-app-passwall 26.12.1-r1`、`luci-app-passwall2 26.12.1-r1`、`tailscale 1.104.1-r1`、`luci-app-store 0.2.1-r1`、`luci-theme-glass 1.2.0-r1`，无 Argon/Aurora。
- 默认 APK 源为 USTC；内置 Mihomo 输出 `Mihomo Meta v1.19.34 linux amd64`。
- `/etc/openwrt_release` 为 `DISTRIB_DESCRIPTION='aiWrtOS 25.12.6 Vanilla-X86_64_20261203'`；`/etc/aiwrtos-release`、uci-defaults、`poweroff` ACL、`tty1` 状态页均已进入根文件系统。
- Glass 中文语言包 `glass.zh-cn.lmo` 已编译进固件；关机页面包含中文二次确认。
- **结论：编译及产物检查通过，尚未实机验证。**

本次镜像 SHA-256：

| 镜像 | SHA-256 |
|---|---|
| `aiwrtos-25.12.6-x86-64-generic-squashfs-combined-efi.img.gz` | `7fd7586c81d4301e7c93d15137538c28018d07b7032f10eb6af3c32fef10054f` |
| `aiwrtos-25.12.6-x86-64-generic-squashfs-combined.img.gz` | `3d7c4d054186bb984e473c636bc5d49347aa771c36faec414d44756ba73bacc9` |
| `aiwrtos-25.12.6-x86-64-generic-ext4-combined-efi.img.gz` | `8c5e5c3f6733cc44d00989c0214bb74fdb99096e107f2d3e3cf6a94ea491100a` |
| `aiwrtos-25.12.6-x86-64-generic-ext4-combined.img.gz` | `76badeec12ef051ae1bc9ecc2ce3d171e1061bbe540aba40a22f5cb5408b0881` |

## 十四、首次使用注意事项

- 默认 LAN 地址为 `192.168.88.1/24`，管理地址为 `http://192.168.88.1`，LAN 侧网关同为 `192.168.88.1`。
- `eth0` 固定为 WAN（DHCP），其余有线网口全部在 LAN；新增网口在恢复默认配置后也会自动加入 LAN。
- 默认主机名为 `aiWrtOS`，SSH 和本地终端提示符为 `root@aiWrtOS`；系统标识统一读取 `/etc/aiwrtos-release`。
- 默认时区 `Asia/Shanghai`（CST-8，UTC+8），NTP 仍负责校准具体时间。
- 默认主题为 Glass，系统主题列表中仅保留 Bootstrap 和 Glass。
- HDMI 本地控制台启动后直接显示网络状态页，每 5 秒自动刷新，按回车进入登录。
- 系统“重启”页面提供独立“关机”按钮，中文二次确认后同步磁盘并关机。
- 默认上游 DNS 为 `223.5.5.5`、`4.2.2.2`，WAN DHCP 不采用上级下发的 DNS；LAN 客户端可将 `192.168.88.1` 作为 DNS。
- 原版 OpenWrt 不自带系统级首次开机向导；OpenClash 当前版本提供插件首页初始引导。
- OpenClash、PassWall、PassWall2 可以同时装入固件，但不要同时启动，以免 DNS、防火墙和透明代理规则互相冲突。
- 刷机后仍需添加自己的订阅或节点配置，并单独登录 Tailscale。

## 十五、Issue #1 实机验收清单

以下项目已写入固件默认配置，但仍需在实机（双网口及多网口设备）上验证后，才能关闭 Issue #1：

- [ ] 首次启动及恢复默认配置后，`eth0` 均为 WAN，其余网口自动加入 LAN。
- [ ] LAN 默认地址为 `192.168.88.1/24`，接入 LAN 的电脑可通过 `http://192.168.88.1` 打开管理界面。
- [ ] WAN 接入上级网络后可通过 DHCP 正常获取地址，默认 DNS 不被上级覆盖，首选 DNS 故障时可切换备用。
- [ ] 主题列表只有 Bootstrap 和 Glass，Glass 设置界面中文完整、排版和保存正常。
- [ ] HDMI 页面免登录显示系统名称、网口状态、IP 地址、管理地址和网关，插拔网线或 WAN 地址变化后能自动更新。
- [ ] “关机”按钮二次确认后设备正常停止运行且不重启，取消操作不会关机，关机后已保存配置不丢失。
- [ ] 首次启动、重启、恢复默认配置及 NTP 校时后，时区均保持 `Asia/Shanghai`。
- [ ] SSH、本地终端、LuCI 和 HDMI 页面中的 `aiWrtOS` 标识一致；修改第十节标识变量重新构建后各页面同步变化。
