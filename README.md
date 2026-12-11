# OpenWRT — Qihoo 360T7 云编译

用 GitHub Actions 编译我自己的 Qihoo 360T7 固件。

## 固件路线（重要）

- 路由器：**Qihoo 360T7**（MT7981B / 128MB Flash / 256MB RAM）
- 当前系统：**hanwckf 的 MTK SDK 版**（ImmortalWrt 21.02 + MTK Wi-Fi 驱动）
- 源码：[hanwckf/immortalwrt-mt798x](https://github.com/hanwckf/immortalwrt-mt798x)，分支 `openwrt-21.02`
- 设备 profile：`mt7981-360-t7-108M`（108M 大分区）

> ⚠️ 这里编译出的固件**只适用于已刷 hanwckf 配套 BL2/U-Boot 的 108M 大分区机器**。
> 不要刷到官方 OpenWrt 主线分区、原厂系统，或其他分区布局的机器上，否则可能变砖。
> 刷机前请先备份全部分区和现有配置。

## 怎么编译

1. 打开本仓库的 **Actions** 页
2. 左侧选择 **「编译 360T7 固件 (hanwckf MTK SDK)」**
3. 点 **Run workflow**；「同时发布到 Releases」默认勾选，编译成功后会自动发一个 Release
4. 等编译完成（首次通常要 1～2 小时），在仓库的 **Releases** 里下载固件，
   也可以在该次运行页面底部的 **Artifacts** 里下载 `360T7-hanwckf-<日期>`

工作流只支持手动触发，不会因为推送代码自动编译。

## 怎么定制

- **加/减软件包**：改 [`config/extra.config`](config/extra.config)，
  编译时会追加到上游 `defconfig/mt7981-ax3000.config` 后面再 `make defconfig`。
- **只编 360T7**：工作流会自动把上游多设备 defconfig 裁剪到只剩
  `mt7981-360-t7-108M` 一台设备，省时间和磁盘。
- 默认管理地址 `192.168.1.1`，用户名 `root`，无密码（上游默认），
  首次登录后请立刻改密码。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `.github/workflows/build-360t7.yml` | 编译工作流 |
| `config/extra.config` | 附加软件包/配置选项 |
