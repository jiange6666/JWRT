# JWRT

JWRT 是一个个人基于 OpenWrt 的路由器固件定制项目。项目以 LEDE、LibWrt 和 Quens 的源码为基础，**补充了对部分机型的支持**，并对源码及已有机型的编译配置进行了部分修改。各机型均通过独立的配置模板进行编译。

## 支持机型

以下按当前编译清单列出。下载时可在固件文件名中查找对应的机型标识。

### 基于LEDE修改编译（补充了部分机型支持）

| 机型 | CPU 型号 | Wi-Fi | 固件标识 |
| --- | --- | --- | --- |
| Cudy TR3000（128MB/256MB） | MT7981 | 支持 | `cudy_tr3000` |
| 烽火 HG5585F-CU | AN7581 | 支持 | `fiberhome_hg5585f-cu` |
| 红米 AX5（RA67） | IPQ6000 | 支持 | `redmi_ax5` |
| 京东云百里 AX6000（RE-CS-05/RE-CP-03） | MT7986A | 支持 | `jdcloud_re-cs-05` |
| 诺基亚 XG-040G-MD（UBI 版） | AN7581 | 无内置 Wi-Fi | `nokia_xg-040g-md-ubi` |
| 荣耀 XT50/FUR-602/FUR-603（114M大分区） | MT7981 | 支持 | `honor_fur-602-expand` |
| 小米 AX1800（RM1800） | IPQ6000 | 支持 | `xiaomi_rm1800` |
| 小米 AX3000T | MT7981B | 支持 | `xiaomi_mi-router-ax3000t` |
| 小米 CR660X/TR60X | MT7621AT | 支持 | `xiaomi_mi-router-cr6606` |
| 兆能 M2 | IPQ6000 | 支持 | `zn_m2` |

### 基于LibWrt修改编译（补充了部分机型支持）

| 机型 | CPU 型号 | NSS 版本 | Wi-Fi | 固件标识 |
| --- | --- | --- | --- | --- |
| 飞利浦 LY1800 | IPQ6010 | 11.4 / 12.5 | 支持 | `philips_ly1800` |
| 红米 AX5 JDCloud版（RA50） | IPQ6000 | 11.4 / 12.5 | 支持 | `redmi_ax5-jdcloud` |
| 红米 AX5（RA67） | IPQ6000 | 12.5 | 仅有线（`NO-WIFI`） | `redmi_ax5` |
| 京东云亚瑟（RE-SS-01） | IPQ6000 | 11.4 / 12.5 | 支持 | `jdcloud_re-ss-01` |
| 小米 AX1800（RM1800） | IPQ6000 | 12.5 | 仅有线（`NO-WIFI`） | `xiaomi_ax1800` |
| 兆能 M2 | IPQ6000 | 12.5 | 仅有线（`NO-WIFI`） | `zn_m2` |

### 基于Quens（IPQ50XX-OpenWrt-NSS）修改编译（补充了部分机型支持）

| 机型 | CPU 型号 | NSS 版本 | 分区布局 | Wi-Fi | 固件标识 |
| --- | --- | --- | --- | --- | --- |
| 沛喆 PZ-L8 | IPQ5018 | 12.2 | 大分区 ubootmod | 支持 | `cmcc_pz-l8-ubootmod` |
| 小米 AX6000（RA72） | IPQ5018 | 12.5 | 大分区 ubootmod | 支持 | `xiaomi_ax6000-ubootmod` |
| 中国移动 RAX3000Q(Y) | IPQ5018 | 12.2 | 大分区 ubootmod | 支持 | `cmcc_rax3000q-ubootmod` |
| 红米 AX3000<br>小米 CR880X（M81/M79A） | IPQ5000 | 12.2 | 大分区 ubootmod (116.5MB) | 支持 | `redmi-ax3000-ubootmod` |
| 小米 CR881X<br>小米 CR880X（M79B） | IPQ5018 | 12.2 | 大分区 ubootmod (116.5MB) | 支持 | `cr881x-ubootmod` |
| 小米 AX3000T (高通) | IPQ5018 | 12.2 | 大分区 ubootmod (116.5MB) | 支持 | `xiaomi_mi-router-ax3000t-qualcommax` （尚未发布）|


#### 解锁分区写入权限命令如下

```sh
lsmod | grep -q mtd-rw || insmod /lib/modules/$(uname -r)/mtd-rw.ko i_want_a_brick=1; lsmod | grep mtd-rw
```


#### M81 / M79A 主板 2.4 GHz 无线专项适配

针对部分 M81、M79A 主板刷入 OpenWrt 后出现的 2.4 GHz 信号弱、覆盖范围小、速率低等问题（俗称“无线残血”），本固件分别从红米 AX3000（M81）和 CR8809（M79A）的原厂固件中提取无线板级数据（BDF），重新封装为 ath11k 驱动支持的 `board-2.bin`。

默认自动识别主板。

系统启动时读取本机 `bdata` 中的设备型号、主板标识及功放类型，按以下规则选择 BDF：

| 识别结果 | 加载的 BDF | SHA256 摘要前 8 位 |
| --- | --- | --- |
| M81（红米 AX3000，RA81） | 原厂 EPA b24 | `89378063......` |
| M79A（含 CR8806 / CR8808 / CR8809 + `xpa`） | 原厂 IPA b10 | `77c9a734......` |
| 无法识别 | 仓库默认 BDF | `ddb60333......` |

本次适配保留本机 ART 出厂校准数据、原有 Q6 无线固件及 NSS 硬件加速。已在 CR8809（M79A）和红米 AX3000（M81）实机上验证 BDF 自动选择与手动切换机制。

**查看当前 BDF**：通过 SSH 登录路由器，依次执行：

```sh
dmesg | grep cr880x:
cat /tmp/cr880x-bdf.bound 2>/dev/null
sha256sum /lib/firmware/ath11k/IPQ5018/hw1.0/board-2.bin
```

- 若存在 `/etc/cr880x-bdf-default`，表示已手动锁定为 `m81`、`m79a` 或 `default`。
- 在自动模式下，若日志出现 `cr880x: selected M81 BDF` 或 `cr880x: selected M79A BDF`，且 `/tmp/cr880x-bdf.bound` 有内容，说明自动识别已生效。
- 若前两条命令均无输出，且 SHA256 摘要以 `ddb60333` 开头，说明当前使用仓库默认 BDF。

**手动切换 BDF**：无需重新刷机。通过 SSH 登录路由器，按需执行以下命令中的**一条**：

| 命令 | 作用 |
| --- | --- |
| `cr880x-bdf m81` | 强制使用 M81 BDF（EPA b24） |
| `cr880x-bdf m79a` | 强制使用 M79A BDF（IPA b10） |
| `cr880x-bdf auto` | 恢复自动识别 |
| `cr880x-bdf default` | 强制使用仓库默认 BDF |

**切换成功后执行 `reboot` 重启路由器，设置才会生效。**


#### M79B主板双频无线及 NSS 硬件加速专项适配：

- 针对小米CR881X、小米CR880X (M79B, YT9215S 交换机）主板，新增独立设备树（DTS）及 116.5 MiB 单 rootfs 大分区固件支持，适配高通 IPQ5018 + QCN6122 无线方案、YT9215S 交换机、LAN/WAN 端口映射、LED 指示灯、复位按键及系统升级机制，与 M79A、M81（QCA8337 交换机版本）独立适配，避免不同硬件版本混用驱动及无线板级数据。
- 针对 M79B 无线板级数据缺失问题，从 CR881X 原厂固件中提取专用双频无线板级数据（BDF），根据原厂内核启动参数确认对应的 Board ID：2.4 GHz 使用 IPQ5018 原厂 b23，5 GHz 使用 QCN6122 原厂 b60，重新封装为 ath11k 驱动支持的 board-2.bin，并加入原厂数据完整性校验及多 Board ID 匹配机制，同时保留本机 ART 出厂校准数据，不再依赖其他型号的无线板级数据。
- 针对部分 M79B 刷入 OpenWrt 后出现的 5 GHz 无线初始化失败、无线管理界面缺少 5 GHz 射频等问题，参考同系列机型的上游适配方案，新增 QCN6122 无线固件兼容性修正，对 5 GHz BDF 及启动时提取的 ART 校准副本中的 ANTENNACHAIN_AXIS_Z 字段进行针对性处理，并同步修正校验和，不修改原厂 ART 分区及 2.4 GHz 无线数据。
- 针对 YT9215S 交换机缺少 NSS 硬件加速支持的问题，选择性引入上游 https://github.com/kuncy7/openwrt-nss-edma 的内核补丁，新增驱动及 DSA、VLAN、FDB、MTU、端口隔离等相关兼容性修正。针对 M79B 当前单 CPU 口拓扑进行独立适配，采用交换机 Port 8 通过 2500BASE-X 连接 GMAC1，LAN/WAN 共用单条 CPU 链路，NSS 固件掩码自动识别为 0x2，不直接套用上游 CR8816 的双 CPU 口方案。
- 保留 NSS 12.2 固件及 LOW 低内存配置，针对 256 MB 内存设备启用 zram 压缩交换空间，接入有线 NSS、ECM NAT、PPPoE 及 ath11k 无线硬件加速支持，并增加 NSS 启动保护机制。当交换机驱动、端口拓扑或 802.1Q 标签切换异常时，自动回退至 CPU 软件转发，降低硬件加速初始化失败导致网络不可用的风险。
- 本固件已通过双频 BDF 封装校验、无线校准模拟测试及 NSS 单 CPU 口拓扑回归测试，5 GHz 无线恢复情况、NSS 实际加速效果及长期运行稳定性仍待实机验证。本固件仅适用于对应硬件版本及兼容的 116.5 MiB 大分区 U-Boot，禁止与原厂双分区及其他主板版本固件混刷。



## 致谢

感谢以下项目的维护者和贡献者开放源码：

- [LEDE](https://github.com/coolsnowwolf/lede)
- [LibWrt](https://github.com/LiBwrt/LibWrt)
- [Quens](https://github.com/Quens/IPQ50XX-OpenWrt-NSS)

## 下载与刷机

请在 [GitHub Releases](https://github.com/jiange6666/JWRT/releases) 中下载与设备型号、硬件版本和分区布局匹配的固件。标有 `NO-WIFI` 的版本仅用于有线网络。

刷机前请备份配置，并使用对应机型的 SHA256 校验文件验证固件完整性。