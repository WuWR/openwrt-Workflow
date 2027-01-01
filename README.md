# openwrt-Workflow

基于官方 OpenWrt `openwrt-25.12`（`armsr/armv8` generic EFI）的 ARM64 虚拟机固件，面向 UTM 桥接旁路由场景：

- **honk**（TC/eBPF 透明代理）+ LuCI 管理页面
- **IPv4 旁路由网关**：OpenWrt 负责 DHCPv4 与转发，上游主路由做唯一一层 IPv4 NAT
- **IPv6 旁路由网关**：上游主路由 SLAAC 分配公网 `/64`，OpenWrt 负责 RA/RDNSS；无 NAT66，终端保留独立公网地址
- **中文环境**：LuCI 中文（基础/防火墙/包管理器）、Asia/Shanghai、国内 NTP、BBR/fq/conntrack 调优
- **双镜像**：`ext4` 与 `squashfs` 两种 `combined-efi` 镜像（256MB rootfs）
- 构建全部在 **GitHub Actions** 完成，不需要本地编译

## 通过 GitHub 工作流编译

1. 将本仓库 fork 或推送到自己的 GitHub 仓库。
2. 打开 **Actions → Build OpenWrt for ARM64 → Run workflow**。
3. 填写参数后运行：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `branch` | `openwrt-25.12` | OpenWrt 分支或 tag（如 `v25.12.5`，建议用稳定 tag 以便与官方软件源版本一致） |
| `bypass_ipv4` | `192.168.1.2` | OpenWrt 旁路由静态 IPv4，必须与上游主路由同网段且未冲突；**留空则回退为 DHCP 客户端模式** |
| `bypass_netmask` | `255.255.255.0` | 旁路由 IPv4 子网掩码 |
| `bypass_gateway` | `192.168.1.1` | 上游主路由 IPv4 地址（OpenWrt 的默认网关） |

4. 编译完成后在 **Releases** 下载产物：

| 产物 | 用途 |
| --- | --- |
| `*squashfs-combined-efi.img.gz` | **推荐**，支持 sysupgrade、failsafe、factory reset |
| `*ext4-combined-efi.img.gz` | 整个 rootfs 直接可写，无 failsafe/factory reset |
| `*rootfs.tar.gz` | 自定义磁盘/容器场景 |

## UTM 部署步骤

1. 在宿主机解压镜像得到 raw 镜像：
   ```bash
   gunzip -c openwrt-*-squashfs-combined-efi.img.gz > openwrt.img
   ```
2. UTM 新建虚拟机：
   - 「虚拟化 → 其他（Other）」（不是 Linux ISO 流程）
   - Boot Device 设为 **None**
   - 内存建议 1–2GB，CPU 建议 2–4 核
   - 删除默认的 Display、Sound 和空白 VirtIO 磁盘
   - 新增 **Serial** 设备（串口控制台，用于首次登录/查看地址）
   - Drive 选 VirtIO，Import 上面解压出的 `openwrt.img`
   - **Network → Network Mode 选 Bridged（桥接）**，Interface 选宿主机的**有线网卡（以太网）**（桥接 Wi-Fi 在 macOS 上不可靠）
3. 启动虚拟机，进入串口控制台：
   - `root` 无密码，首次登录后立即用 `passwd` 设置强密码
   - 管理地址为构建时的 `bypass_ipv4`（默认 `http://192.168.1.2`），LuCI 已中文化
   - 查看 IPv6 地址：`ip -6 addr show br-lan`（应有上游前缀公网地址与 `fd6f:7065:6e77:1::1` 的 ULA 地址）

## 上游主路由设置

### IPv4

- **关闭上游主路由的 DHCPv4 服务器**（由 OpenWrt 负责下发地址、网关、DNS）。
- 主路由 LAN IP 保持为构建参数 `bypass_gateway`（默认 `192.168.1.1`）。
- OpenWrt 的 `bypass_ipv4` 选该网段内未被占用的地址，不要落在 OpenWrt DHCP 池（默认 `.100–.250`）内。
- 建议操作顺序：先让 OpenWrt 以静态 IP 上线并确认能访问 → 再关闭主路由 DHCPv4 → 终端重连获取新地址。

### IPv6

上游主路由 WAN 只有单个 `/64` 前缀时，不需要（也无法）使用 DHCPv6-PD；采用同链路共享 `/64` 方案：

1. 主路由保持 **RA（路由通告）开启**，LAN IPv6 优先选 **SLAAC + O 模式**（`M=0`、`O=1`），或仅 SLAAC；不建议 M 模式（有状态 DHCPv6，部分终端兼容性差，且不改变网关归属）。
2. 主路由的 **自定义 IPv6 DNS 必须填写 OpenWrt 的稳定 IPv6 地址**：
   - 镜像内置固定 ULA 前缀 `fd6f:7065:6e77::/48`，OpenWrt 的 LAN ULA 地址通常为 `fd6f:7065:6e77:1::1`；
   - 用串口 `ip -6 addr show br-lan` 确认实际 `fd6f:...` 地址后填入；
   - 若主路由只接受公网地址，也可填 OpenWrt 的公网 SLAAC 地址（前缀变化后需要更新）或 link-local（若界面接受）。
3. 不再单独设置其他 IPv6 DNS 服务器，确保终端 IPv6 DNS 解析经过 OpenWrt。

## 上网行为与预期

### IPv4

- OpenWrt `lan` 为静态 IPv4 + `dnsmasq-full` DHCPv4 服务器，下发 `router`、`dns` 都指向 OpenWrt。
- 防火墙 LAN 区 `masq=0`：客户端流量经 OpenWrt L3 转发到主路由，**只有主路由一层 NAT**，无双层 NAT。
- 回程由主路由直接发给客户端（非对称路径），属于性能优先的设计：OpenWrt 不转发回程包，`send_redirects=0` 防止内核通知终端直连主路由。
- 所有 IPv4 客户端出站流量、DNS 请求都会经过 OpenWrt，honk 与广告过滤（DNS/出站规则）可见。

### IPv6

- OpenWrt 通过内核 SLAAC（`accept_ra=2` + `autoconf=1`）获取上游 `/64` 内的自身公网地址与默认路由；不依赖 `lan6`/DHCPv6，也不配置静态公网前缀。
- OpenWrt 自身使用固定 ULA 做 LAN 侧 RA/RDNSS 与 DNS 服务地址；**不启用 DHCPv6 服务器，不启用 `masq6`**。
- OpenWrt 在 LAN 上发送 RA（`ra_default=2`、`ra_preference=high`）通告自身为 IPv6 默认网关。
- 终端同时收到上游主路由的 RA（公网 `/64` 前缀）与 OpenWrt 的 RA（默认网关/RDNSS/ULA 前缀）：
  - 终端从上游前缀生成**独立公网 IPv6 地址**；
  - 支持 RFC 4191 路由器优先级的终端会优先把 OpenWrt 作为 IPv6 默认网关；
  - 若某终端仍选择上游主路由作为 IPv6 默认网关，其 IPv6 流量会直走上游（速度最快），不经过 OpenWrt/honk。这是「不配置静态前缀、不依赖 PD」方案的固有限制；请用 `ip -6 route`（Linux/macOS）或 `route print -6`（Windows）确认终端默认网关。
  - 即使部分终端 IPv6 直连主路由，只要主路由自定义 DNS 填的是 OpenWrt，IPv6 DNS 过滤仍然生效。
- IPv6 回程通常由主路由直接回给终端（非对称），OpenWrt 只看出站；对性能有利，不依赖回程状态检测的 NAT66 未启用。

### 广告过滤

- 镜像不内置具体广告过滤插件，按需在 LuCI/软件包中安装配置（推荐 DNS 类，如域名黑名单/DNS 过滤）。
- DNS 类过滤生效前提：所有终端使用 OpenWrt 作为 DNS —— IPv4 由 DHCP option 6 强制；IPv6 由主路由自定义 DNS + OpenWrt RA RDNSS 保证。
- 硬编码 DNS、DoH/DoT 的终端无法通过 DHCP/RA 强制，如要全覆盖需在 OpenWrt 上额外做 DNS 劫持/53 端口重定向（按需自行配置，默认不开以免影响排障）。
- IP/出站类规则对默认网关为 OpenWrt 的 IPv4/IPv6 出站流量生效。

### 首启默认项

- 时区 `Asia/Shanghai`、NTP：`ntp.aliyun.com`/`ntp.tencent.com` 等国内服务器
- BBR + `fq`、conntrack、rmem/wmem 调优；`send_redirects=0`
- 多 vCPU 自动开启 `network.globals.packet_steering=1`
- `honk` 已安装但**默认不启动**：在 LuCI「服务」中配置订阅/规则后启用；`/etc/honk/data` 升级时保留
- LuCI 中文：base / firewall / package-manager / daeuniverse

## 性能建议

- UTM 分配 2–4 vCPU、1–2GB 内存；网卡使用 Bridged 到有线以太网。
- 已开启 `packet_steering`，充分利用多 vCPU 转发；保留 BBR/fq/sysctl 调优。
- **不要开启** flow offload、硬件 offload、fullcone：
  - 虚拟网卡没有硬件 offload 可用；
  - 软件 flow offload 会绕过 netfilter/TC 路径，可能跳过 honk 拦截与广告过滤；
  - 旁路由由主路由做 IPv4 NAT，IPv6 保留公网源地址，不需要 fullcone。
- 宿主机有线网口速率会成为经过 OpenWrt/honk 流量的上限（例如 1GbE 约 940Mbps）；不经过 OpenWrt 的非对称回程/直连流量不受该上限影响。

## 磁盘、overlay 与扩容

- `CONFIG_TARGET_ROOTFS_PARTSIZE=256`（MB）：squashfs 镜像中只读系统占用一部分，剩余空间即 overlay（配置、日志、后装包）；`ext4` 则整个 256MB 可直接写。
- 登录后 `df -h` 查看 `/overlay` 可用空间；构建工作流第 9 步会打印 squashfs 实际大小与预计 overlay 大小，过小会告警/失败。
- 后续扩容（不重装）：
  1. 关闭虚拟机，在宿主机对 UTM 虚拟磁盘扩容（如 `qemu-img resize <磁盘路径> +1G`，或 UTM 磁盘设置）；
  2. 启动 OpenWrt，用镜像已预置的 `parted`/`resize2fs` 扩大分区与文件系统（squashfs 的 overlay 按 OpenWrt 官方 expand-root 流程），完成后重启生效；
  3. 配置保留，无需重刷固件。
- 回退模式：构建时留空 `bypass_ipv4` 则不启用本地 DHCPv4/RA 服务，OpenWrt 作为上游 DHCP 客户端，适合首次查看环境；串口 `ip a` 查看分配的地址，或用上游主路由的租约列表找到它。

## 升级与软件包限制

- **squashfs 镜像**支持通过 LuCI/`sysupgrade` 刷入新的 `*combined-efi.img.gz` 并保留 `/etc` 配置（含 honk 配置与 `/etc/honk/data`）；ext4 镜像无 failsafe/factory reset。
- 升级后，手工 `apk add` 安装的非内核包可能需要重装；已烘焙进镜像的包随新镜像更新。
- 本固件为自定义内核配置（BTF、cgroup/netns 等），内核版本 hash 与官方发布不同：
  - **不能**从官方源安装 `kmod-*` 内核模块；honk、IPv6、DHCP、防火墙等所需内核模块已全部内置；
  - 不要安装依赖官方内核模块的第三方插件；需要新内核模块时只能修改 `seed.config` 重新编译镜像；
  - 同版本官方源中的纯用户态/`all` 包（如部分 LuCI 翻译/工具）通常仍可安装，建议构建 `branch` 使用稳定 tag（如 `v25.12.5`）以匹配软件源版本；
  - 如需国内 apk 镜像可手动替换（数据包/用户态包可加速；自定义内核模块仍不可用）：
    ```bash
    sed -i 's_https\?://downloads.openwrt.org_https://mirrors.tuna.tsinghua.edu.cn/openwrt_' /etc/apk/repositories.d/distfeeds.list
    apk update
    ```
- 未包含 `attendedsysupgrade`/`owut`（官方在线构建服务无法包含 honk 与自定义内核）；升级使用整包镜像。
- 未包含 fullcone（非官方内核模块且本拓扑无需要）。
