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
| 小米 CR881X<br>小米 CR880X（M79B） | IPQ5018 | 12.2 | 大分区 ubootmod (116.5MB) | 支持 | `cr881x-ubootmod`（尚未发布） |
| 小米 AX3000T (高通) | IPQ5018 | 12.2 | 大分区 ubootmod (116.5MB) | 支持 | `xiaomi_mi-router-ax3000t-qualcommax` （尚未发布）|

## 致谢

感谢以下项目的维护者和贡献者开放源码：

- [LEDE](https://github.com/coolsnowwolf/lede)
- [LibWrt](https://github.com/LiBwrt/LibWrt)
- [Quens](https://github.com/Quens/IPQ50XX-OpenWrt-NSS)

## 下载与刷机

请在 [GitHub Releases](https://github.com/jiange6666/JWRT/releases) 中下载与设备型号、硬件版本和分区布局匹配的固件。标有 `NO-WIFI` 的版本仅用于有线网络。

刷机前请备份配置，并使用对应机型的 SHA256 校验文件验证固件完整性。