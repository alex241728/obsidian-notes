---
title: Pop!_OS 26.04 家庭服务器（aspire）配置与运维手册
date: 2026-12-23
tags:
  - home-server
  - pop-os
  - cosmic
  - linux
  - qbittorrent
  - rustdesk
  - networking
host: aspire
---

# Pop!_OS 26.04 家庭服务器（`aspire`）配置与运维手册

本文档记录将 **Acer Aspire A515-56** 笔记本电脑配置为 7×24 小时稳定运行的家庭局域网服务器（BitTorrent 长期做种、SSH 管理与实体图形桌面远程控制）的完整方案、配置文件、排查经验与复现步骤。

> [!NOTE] 安全声明
> 本文档不包含任何明文密码、密钥、PBKDF2 哈希或敏感凭据。所有密码均在本地终端交互设置。

---

## 1. 系统环境

| 项目             | 配置详情                                                                                                                                    |
| :------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **硬件型号**       | Acer Aspire A515-56（BIOS `V1.26`）                                                                                                       |
| **CPU**        | 11th Gen Intel Core i5-1135G7（4 核 8 线程，集成 Intel Iris Xe 核显）                                                                             |
| **内存 / Swap**  | 12 GB RAM（系统可见 11 GiB）+ 11.5 GiB `zram0` + `/swapfile`                                                                                  |
| **磁盘布局**       | 单块 NVMe SSD（`nvme0n1`，476.9 GB）：`/boot/efi`（4G）、`/recovery`（4G）、`/`（ext4，461G，可用约 402G）                                                 |
| **操作系统**       | Pop!_OS 26.04 LTS（`resolute`）                                                                                                           |
| **内核版本**       | `Linux 7.3.9-76070309-generic`                                                                                                          |
| **桌面环境**       | COSMIC 1.12.0（Wayland，`cosmic-comp`）                                                                                                    |
| **有线网卡**       | Realtek RTL8111/8168 Gigabit Ethernet（`enp1s0`，驱动 `r8169`，1000Mb/s 全双工）                                                                 |
| **无线网卡**       | MediaTek MT7921 Wi-Fi 6（`wlp2s0`，驱动 `mt7921e`）                                                                                          |
| **主机名 / mDNS** | `aspire` / `aspire.local`                                                                                                               |
| **管理用户**       | `alexyang04`（非 root，属 `sudo` 组）                                                                                                         |
| **下载与做种目录**    | `/home/alexyang04/Torrents/Complete Files`（临时目录 `/home/alexyang04/Torrents/incomplete`，种子备份 `/home/alexyang04/Torrents/Torrent Backup`） |

---

## 2. 整体架构

服务按**解耦原则**分层部署，确保图形桌面或远程桌面崩溃时，SSH 与 BitTorrent 做种服务完全不受影响：

```mermaid
flowchart LR
    Client["主力电脑 (Windows / 局域网 192.168.2.0/24)"]
    Router["家庭路由器 (192.168.2.1)"]
    Internet["公网 BitTorrent 节点"]

    subgraph Server["Acer Home Server (aspire.local)"]
        direction TB
        NIC["网络层: enp1s0 优先 (metric 100) / wlp2s0 热备 (metric 600)"]
        UFW["UFW 防火墙 (IPv4 + IPv6, 默认拒绝入站)"]
        Avahi["avahi-daemon (mDNS 5353/udp)"]
        SSH["ssh.socket -> ssh.service (22/tcp, 仅局域网)"]
        QBT["qbittorrent-nox@alexyang04 (系统级服务)\nWebUI: 8080/tcp (仅局域网)\nBT 数据: 51413/tcp+udp (开放)"]
        RD["rustdesk.service (21118/tcp, 仅局域网直连)\nIntel DRM 硬件采集 + UInput 键鼠"]
        COSMIC["COSMIC Wayland 实体桌面会话"]
    end

    Client -->|"mDNS / SSH / WebUI / Direct IP"| Router
    Router --> NIC
    Internet <-->|"BT 51413/tcp+udp"| Router
    NIC --> UFW
    UFW --> Avahi
    UFW --> SSH
    UFW --> QBT
    UFW --> RD
    RD --> COSMIC
```

**核心设计原则：**
- `ssh.socket` 与 `qbittorrent-nox@alexyang04.service` 均为系统级服务，开机自启，不依赖 COSMIC 图形桌面登录。
- `rustdesk.service` 以直连模式共享当前实体 COSMIC 桌面，与做种服务无依赖耦合。
- 严格区分**管理端口**（`22`、`8080`、`21118`，仅限局域网）与 **BitTorrent 数据端口**（`51413/tcp+udp`）。

---

## 3. 安装的软件包

| 软件包 | 版本 | 来源 | 用途 |
| :--- | :--- | :--- | :--- |
| `openssh-server` | `1:10.2p1-2ubuntu3.8` | 系统官方 APT 源 | SSH 远程管理 |
| `qbittorrent-nox` | `5.1.4-dmo1` | 系统官方 APT 源 | 无界面 BitTorrent 后台做种与 WebUI |
| `rustdesk` | `1.5.5` | GitHub 官方开源 `.deb` | 局域网直连远程实体桌面控制 |
| `gstreamer1.0-pipewire`、`libxdo3` | 官方源版本 | 系统官方 APT 源 | RustDesk 运行依赖 |
| `avahi-daemon`、`libnss-mdns` | `0.8-18ubuntu1.1.26.04.1` / `0.15.1-5` | 系统预装 | mDNS（`aspire.local`）局域网解析 |
| `ufw` | `0.36.2-9build1` | 系统预装 | IPv4/IPv6 主机防火墙 |

**已清理的冲突软件：**
- 已卸载未初始化的用户级 Flatpak 版 `org.qbittorrent.qBittorrent 5.3.1`，防止误启导致双实例冲突。
- 实测 TigerVNC 1.16.2 `w0vncserver` 后因与 COSMIC PipeWire 格式协商不兼容已卸载清理。

---

## 4. 网络配置

### 4.1 原始有线网络故障根因

初始排查确认网线、路由器、Realtek `r8169` 驱动及物理链路（`1000Mb/s Full Duplex`）均完全正常，真正根因为 **Linux 双网卡同网段 ARP Flux 导致的自我 IP 冲突（ACD）**：

1. `enp1s0` 与 `wlp2s0` 同时连接在同一局域网（`192.168.2.0/24`）。
2. 系统默认 `arp_ignore=0`，当 `enp1s0` 拿到 DHCP 地址 `192.168.2.31` 并发出冲突检测（ACD）ARP 探测时，本机 `wlp2s0`（MAC `XX:XX:XX:XX:XX:XX`）误应答了该请求。
3. NetworkManager 误判发生 IP 冲突，撤销了 `enp1s0` 的全部 IPv4 路由（`192.168.2.0/24` 与 `default via 192.168.2.1`），导致 `enp1s0` 有 IP 无路由。
4. 此外默认 `Wired connection 1` 优先级为 `-999`（低于 Wi-Fi 的 `0`），且系统开启了 `wifi.powersave = 3`。

### 4.2 最终修复与单活热备策略

1. **内核 ARP 隔离**（`/etc/sysctl.d/99-home-server-net.conf`）：
   - `net.ipv4.conf.all.arp_ignore = 1`、`net.ipv4.conf.default.arp_ignore = 1`
   - `net.ipv4.conf.all.arp_announce = 2`、`net.ipv4.conf.default.arp_announce = 2`
2. **关闭 Wi-Fi 省电**（`/etc/NetworkManager/conf.d/99-wifi-powersave-off.conf`）：
   - `wifi.powersave = 2`（避免长期运行时 Wi-Fi 休眠断流，同时未改动发行版默认文件）。
3. **NetworkManager 优先级、路由跃点与无限重连**：
   - `Wired connection 1`：`autoconnect=yes`、`autoconnect-priority=100`、`autoconnect-retries=0`、`ipv4.route-metric=100`、`ipv6.route-metric=100`、`ipv4.may-fail=no`
   - `<YOUR_WIFI_SSID>`（备用 Wi-Fi）：`autoconnect=yes`、`autoconnect-priority=10`、`autoconnect-retries=0`、`ipv4.route-metric=600`、`ipv6.route-metric=600`、`802-11-wireless.powersave=2`
4. **单活切换脚本**（`/etc/NetworkManager/dispatcher.d/99-wired-primary-wifi-fallback`）：
   - 当 `enp1s0` 获取有效 IPv4 默认路由后自动断开 `wlp2s0`，杜绝双网卡同网段路由混乱与 mDNS 双 IP 问题；
   - 当 `enp1s0` 断开时自动拉起 `<YOUR_WIFI_SSID>` 作为备用链路；
   - 当有线恢复并拿到默认路由后自动切回 `enp1s0` 并断开 `wlp2s0`。

---

## 5. 主机名与 mDNS 配置

- 使用 `hostnamectl set-hostname aspire` 将静态主机名修改为 `aspire`。
- 更新 `/etc/hosts`，添加 `127.0.1.1 aspire`（保留 `127.0.0.1 localhost` 与 `::1 localhost`）。
- 通过 drop-in 文件 `/etc/systemd/resolved.conf.d/10-disable-mdns.conf` 明确关闭 `systemd-resolved` 的 `MulticastDNS=no`，彻底避免与 `avahi-daemon` 抢占 `5353/udp`。
- 确认 `/etc/nsswitch.conf` 包含 `mdns4_minimal [NOTFOUND=return]`，`avahi-daemon.service` 开机自启。
- DHCP 地址变更或有线/Wi-Fi 切换时，`avahi-daemon` 会自动更新 `aspire.local` 对应的 IP 地址。

---

## 6. 合盖与电源管理配置

### 6.1 systemd-logind（持久化 drop-in）

配置文件：`/etc/systemd/logind.conf.d/10-home-server-lid.conf`

```ini
[Login]
HandleLidSwitch=suspend
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
IdleAction=ignore
```

- **插电合盖 / 外接扩展坞合盖**：忽略合盖事件，不休眠、不中断网络与后台服务。
- **纯电池合盖**：保留正常休眠保护，避免拔电合盖后电量耗尽。
- 保留系统原生 CPU 节能调频、低电量保护和过热保护机制，未做暴力禁用。

### 6.2 COSMIC 空闲电源管理

配置文件位于 `~/.config/cosmic/com.system76.CosmicIdle/v1/`：
- `screen_off_time`：`Some(600000)`（10 分钟无操作后正常熄屏省电，允许正常锁屏）
- `suspend_on_ac_time`：`None`（插电时永不因空闲自动睡眠）
- `suspend_on_battery_time`：`Some(900000)`（电池供电 15 分钟无操作自动睡眠）

### 6.3 电池充电上限调研结果（暂未启用）

- Acer Aspire A515-56 在 Linux 主线内核 `acer-wmi` 及 `/sys/class/power_supply/BAT1/` 中**没有原生充电阈值接口**（无 `charge_control_end_threshold`）。
- 硬件 EC/WMI 实际支持 Acer 的 80% 电池健康保护模式（`health_mode`），但需额外安装社区维护的树外 DKMS 内核模块 `acer-wmi-battery`（本机当前 Secure Boot 已关闭）。出于长期稳定和减少内核升级维护成本考虑，**当前未安装修改**，后续如有需要可按需评估引入。

---

## 7. SSH 配置

- Pop!_OS 26.04 原生采用 **`ssh.socket` 套接字按需激活模式**（由 `ssh.socket` 开机监听 `0.0.0.0:22` 与 `[::]:22`，连接到达时拉起 `ssh.service`），已保持该原生机制并确认开机自启。
- 安全加固 drop-in（`/etc/ssh/sshd_config.d/50-home-server.conf`）：
  - `PermitRootLogin no`（禁止 root 远程登录）
  - `PubkeyAuthentication yes`（启用公钥认证）
  - `PasswordAuthentication yes`（按要求在公钥登录完成验证前暂时保留密码认证）
  - `KbdInteractiveAuthentication no`、`X11Forwarding no`、`MaxAuthTries 5`
  - `ClientAliveInterval 60`、`ClientAliveCountMax 3`（维持长连接心跳，防止 NAT/闲置断开）
- 服务自愈 drop-in（`/etc/systemd/system/ssh.service.d/10-restart.conf`）：`Restart=on-failure`、`RestartSec=5`。

> [!TIP] 完成 SSH 公钥登录验证后可进一步加固
> 在主力电脑通过 `ssh-copy-id` 配置公钥并成功免密登录后，可将 `/etc/ssh/sshd_config.d/50-home-server.conf` 中的 `PasswordAuthentication` 改为 `no`，执行 `sudo sshd -t && sudo systemctl reload ssh.service` 即可关闭密码登录。

---

## 8. qBittorrent-nox 配置

- 使用系统原生 `qbittorrent-nox`（5.1.4），通过系统级 systemd 服务 `qbittorrent-nox@alexyang04.service` 以非 root 用户 `alexyang04` 运行，开机自启、不依赖桌面登录、注销桌面后继续运行。
- systemd 增强 drop-in（`/etc/systemd/system/qbittorrent-nox@alexyang04.service.d/10-home-server.conf`）：
  - `After=network-online.target local-fs.target`、`Wants=network-online.target`
  - `RequiresMountsFor=/home/alexyang04/Torrents`（未来若在该路径挂载独立数据盘，挂载失败时不会误向系统盘写入数据）
  - `Restart=on-failure`、`RestartSec=5`
  - `LimitNOFILE=65536`（避免长期做种时文件描述符耗尽）
  - `MemoryHigh=3G`、`MemoryMax=5G`、`OOMScoreAdjust=-200`（12GB 内存环境下防止内存失控导致系统 OOM）
- WebUI 与性能调优（`/home/alexyang04/.config/qBittorrent/qBittorrent.conf`，权限 `600`）：
  - WebUI：`Port=8080`，`Username=alexyang04`，密码已本地生成 PBKDF2-SHA512 哈希写入
  - 安全保护：保持 `WebUI\CSRFProtection=true`、`WebUI\ClickjackingProtection=true`、`WebUI\HostHeaderValidation=true`，并设置 `WebUI\ServerDomains=aspire.local;aspire;localhost`（注意必须用分号分隔）
  - 做种策略：不设自动删除，不设分享率限制（`-1`），不设做种时长限制（`-1`）；已启用下载完成自动备份 `.torrent` 至 `/home/alexyang04/Torrents/Torrent Backup`（`export_dir_fin`）
  - 性能参数（针对 4C/8T、12GB 内存、NVMe SSD、千兆局域网）：全局连接数 `400`、单任务 `80`、全局上传槽 `24`、单任务 `6`、最大同时下载 `4`、最大活动上传/活动种子建议设为 `-1`（不限，确保百余个长期做种任务全部在线向 Tracker 汇报而不进入 `Queued`）、异步 IO 线程 `8`、文件句柄池 `200`、内存工作集上限 `512 MiB`、BT 数据端口 `51413`（仅 BT 数据端口启用 UPnP）。

---

## 9. 远程桌面配置

### 9.1 方案调研与实测结论

| 方案 | 实测 / 调研结果 | 结论 |
| :--- | :--- | :--- |
| **TigerVNC `w0vncserver` 1.16.2** | APT 默认仅 1.15.0（无 `w0vncserver`）。实测官方 1.16.2 `.deb` 在本机可正常启动、`TLSPlain` PAM 认证通过并弹出 COSMIC 授权框，但授权后立即报 `main: no more output formats` 并退出（COSMIC 1.12.0 PipeWire DMA-BUF 格式协商不兼容）。 | ❌ 当前版本不可用 |
| **WayVNC** | `cosmic-comp` 未提供 wlroots `virtual-pointer` 协议，仅能只读观看无法远程键鼠控制。 | ❌ 不满足要求 |
| **GNOME Remote Desktop / xrdp** | 前者强依赖 Mutter 私有接口不支持 COSMIC；后者为独立 X11 会话，无法共享实体桌面。 | ❌ 不满足要求 |
| **RustDesk 1.5.5（官方开源 `.deb`）** | 支持纯局域网直连（Direct IP `21118/tcp`）、Intel 核显 DRM/KMS 硬件采集（`/dev/dri/renderD128`）与 UInput 键鼠注入，绕开 COSMIC PipeWire 协商故障，支持固定密码、无人值守免弹窗与剪贴板同步，已实测通过 `aspire.local:21118` 成功直连实体桌面。 | ✅ 最终采用方案 |

### 9.2 RustDesk 关键配置

- 服务：`rustdesk.service`（开机自启，另配置 `/etc/systemd/system/rustdesk.service.d/10-restart.conf` 实现 `Restart=on-failure`、`RestartSec=5`）
- 启用纯局域网直连：`direct-server = 'Y'`（监听 `21118/tcp`）
- 启用 Intel DRM 硬件采集：`allow-drm-capture = 'Y'`
- 密码模式：固定访问密码（无 8 位长度限制，本地终端无回显设置）
- 防火墙严格限制 `21118/tcp` 仅允许局域网设备访问。

---

## 10. 防火墙配置

使用系统原生 `ufw`（`IPV6=yes`），默认策略为 **拒绝全部入站（deny incoming）**、**允许全部出站（allow outgoing）**：

| 端口 / 协议 | 允许来源（IPv4） | 允许来源（IPv6） | 用途 |
| :--- | :--- | :--- | :--- |
| `22/tcp` | `192.168.2.0/24` | `fe80::/10`、`fc00::/7` | SSH 远程管理（仅局域网） |
| `8080/tcp` | `192.168.2.0/24` | `fe80::/10`、`fc00::/7` | qBittorrent WebUI（仅局域网） |
| `21118/tcp` | `192.168.2.0/24` | `fe80::/10`、`fc00::/7` | RustDesk 局域网直连（仅局域网） |
| `5353/udp` | `192.168.2.0/24` → `224.0.0.251` | `fe80::/10` → `ff02::fb` | Avahi mDNS 局域网解析 |
| `51413/tcp`、`51413/udp` | `Anywhere` | `Anywhere (v6)` | BitTorrent 数据传输（与管理端口隔离） |

同时已通过 `/etc/systemd/journald.conf.d/10-home-server.conf` 开启持久化系统日志（`Storage=persistent`、`SystemMaxUse=500M`、`MaxRetentionSec=1month`），便于长期运行后的故障回溯并防止日志占满磁盘。

---

## 11. 修改过的配置文件及完整路径

### 系统级配置文件（全部优先使用 drop-in）
- `/etc/sysctl.d/99-home-server-net.conf` — 双网卡 ARP 隔离（`arp_ignore=1`, `arp_announce=2`）
- `/etc/NetworkManager/conf.d/99-wifi-powersave-off.conf` — 禁用 Wi-Fi 省电（`wifi.powersave = 2`）
- `/etc/NetworkManager/dispatcher.d/99-wired-primary-wifi-fallback` — 有线优先 / Wi-Fi 自动热备单活切换脚本
- `/etc/hostname` & `/etc/hosts` — 主机名 `aspire` 与本地映射
- `/etc/systemd/resolved.conf.d/10-disable-mdns.conf` — 禁用 `systemd-resolved` mDNS 防与 Avahi 冲突
- `/etc/systemd/logind.conf.d/10-home-server-lid.conf` — 插电合盖不休眠、保留电池合盖休眠
- `/etc/ssh/sshd_config.d/50-home-server.conf` — OpenSSH 安全加固配置
- `/etc/systemd/system/ssh.service.d/10-restart.conf` — SSH 服务异常自启
- `/etc/systemd/system/qbittorrent-nox@alexyang04.service.d/10-home-server.conf` — qBittorrent 挂载保护、FD 限制、内存限制与崩溃自启
- `/etc/systemd/system/rustdesk.service.d/10-restart.conf` — RustDesk 服务崩溃自启
- `/etc/systemd/journald.conf.d/10-home-server.conf` — journald 持久化日志及 500M 上限

### 用户级配置文件
- `/home/alexyang04/.config/cosmic/com.system76.CosmicIdle/v1/screen_off_time`
- `/home/alexyang04/.config/cosmic/com.system76.CosmicIdle/v1/suspend_on_ac_time`
- `/home/alexyang04/.config/cosmic/com.system76.CosmicIdle/v1/suspend_on_battery_time`
- `/home/alexyang04/.config/qBittorrent/qBittorrent.conf`
- `/home/alexyang04/.config/rustdesk/RustDesk2.toml`

### 原始配置备份路径
- `/var/backups/home-server-init-20261223-144713/`

---

## 12. 常用管理命令

### 管理核心服务
```bash
# 重启 / 查看 qBittorrent-nox
sudo systemctl restart qbittorrent-nox@alexyang04.service
systemctl status qbittorrent-nox@alexyang04.service

# 重启 / 查看 RustDesk
sudo systemctl restart rustdesk.service
systemctl status rustdesk.service

# 查看 OpenSSH（socket 激活模式）
systemctl status ssh.socket ssh.service

# 重启 Avahi（mDNS）
sudo systemctl restart avahi-daemon.service
```

### 网络管理
```bash
# 查看网卡状态与路由
nmcli device status
ip -br addr
ip route

# 手动测试有线重连
nmcli connection up "Wired connection 1"

# 查看 mDNS 解析结果
avahi-resolve -n -4 aspire.local
```

### 修改密码（仅本地交互）
```bash
# 修改 RustDesk 固定密码（在 Acer 本地终端执行）
sudo rustdesk --password

# qBittorrent WebUI 密码可直接在浏览器 WebUI -> 设置 -> Web UI 中修改
```

---

## 13. 从其他电脑连接的方法

> [!IMPORTANT] 前提条件
> 主力电脑（Windows / macOS / Linux）必须连接在同一个家庭局域网（`<YOUR_WIFI_SSID>`，`192.168.2.0/24`）内，且未开启会劫持局域网路由的全局 VPN/TUN。

### 13.1 SSH 连接
```bash
ssh alexyang04@aspire.local
```

配置 Windows SSH 公钥免密登录（PowerShell）：
```powershell
# 若尚未生成密钥，先运行：ssh-keygen -t ed25519
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh alexyang04@aspire.local "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

### 13.2 qBittorrent WebUI
浏览器直接访问：
```text
http://aspire.local:8080/
```
用户名：`alexyang04`，密码为本地设置的 WebUI 密码。

### 13.3 RustDesk 远程实体桌面（纯局域网直连）
打开主力电脑上的 RustDesk 客户端，在远程地址框输入（**必须带端口 `:21118` 才会走主机名直连**）：
```text
aspire.local:21118
```
或直接使用当前有线 IP：
```text
192.168.2.31:21118
```
输入本地设置的 RustDesk 固定密码即可直连控制当前实体 COSMIC 桌面。

---

## 14. 服务状态检查方法

一键巡检脚本命令（可在 SSH 中随时执行）：
```bash
echo "=== 核心服务 ==="
systemctl is-active NetworkManager avahi-daemon systemd-resolved ssh.socket qbittorrent-nox@alexyang04.service rustdesk.service ufw.service

echo "=== 网络与 mDNS ==="
nmcli device status
ip -4 route show
avahi-resolve -n -4 aspire.local

echo "=== 监听端口 ==="
ss -tulnp | grep -E ':(22|5353|8080|21118|51413)\b'

echo "=== 资源与磁盘 ==="
free -h
df -h / /home/alexyang04/Torrents

echo "=== 防火墙 ==="
sudo ufw status verbose
```

---

## 15. 常见故障及排查方法

### 15.1 `aspire.local` 无法解析或连接超时
1. 先确认主力电脑是否连在家里路由器 `<YOUR_WIFI_SSID>`（`192.168.2.x`），不要误连手机热点（如 `172.20.10.x`）或开启劫持内网段的全局 VPN。
2. 在 Windows PowerShell 检查：
   ```powershell
   ipconfig
   ping -4 aspire.local
   Test-NetConnection 192.168.2.31 -Port 22
   ```
3. 在 Acer 端检查 Avahi 与网络日志：
   ```bash
   systemctl status avahi-daemon
   journalctl -u NetworkManager --since "1 hour ago" --no-pager | grep -v "MTU too small"
   ```

### 15.2 qBittorrent WebUI 返回 `401 Unauthorized`
- 属于 `HostHeaderValidation` 拦截了非白名单 Host 头。确认 `/home/alexyang04/.config/qBittorrent/qBittorrent.conf` 中为分号分隔：
  ```ini
  WebUI\HostHeaderValidation=true
  WebUI\ServerDomains=aspire.local;aspire;localhost
  ```
- 修改前务必先 `sudo systemctl stop qbittorrent-nox@alexyang04.service`，改完再启动（否则服务退出时会覆盖配置文件）。

### 15.3 RustDesk 提示连不上或找不到 ID
- 确认输入的是 `aspire.local:21118` 或 `192.168.2.31:21118`（**不能漏掉 `:21118`**，否则客户端会将其当作云端 ID 查找）。
- 查看 RustDesk 服务端日志：
  ```bash
  tail -n 50 ~/.local/share/logs/RustDesk/server/rustdesk_rCURRENT.log
  journalctl -u rustdesk.service -n 50 --no-pager
  ```

### 15.4 长期运行后服务失联排查（避免历史 Linux Mint 问题复现）
```bash
# 检查是否触发 OOM
journalctl -k -g "Out of memory|oom-kill" --no-pager

# 检查是否出现网卡断开或 DHCP 续约失败
journalctl -u NetworkManager -u NetworkManager-dispatcher --since "24 hours ago" --no-pager | grep -v "MTU too small"

# 检查 qBittorrent 文件描述符使用量
ls /proc/$(pgrep -x qbittorrent-nox)/fd | wc -l

# 检查磁盘剩余空间与 inode
df -h && df -i
```

---

## 16. 配置备份与恢复方法

### 备份所有关键配置与 qBittorrent 任务数据（不含下载媒体大文件）
```bash
BACKUP_TGZ="/home/alexyang04/home-server-backup-$(date +%Y%m%d).tar.gz"
sudo tar -czf "$BACKUP_TGZ" \
  /etc/sysctl.d/99-home-server-net.conf \
  /etc/NetworkManager/conf.d/99-wifi-powersave-off.conf \
  /etc/NetworkManager/dispatcher.d/99-wired-primary-wifi-fallback \
  /etc/systemd/resolved.conf.d/10-disable-mdns.conf \
  /etc/systemd/logind.conf.d/10-home-server-lid.conf \
  /etc/ssh/sshd_config.d/50-home-server.conf \
  /etc/systemd/system/ssh.service.d/10-restart.conf \
  /etc/systemd/system/qbittorrent-nox@alexyang04.service.d/10-home-server.conf \
  /etc/systemd/system/rustdesk.service.d/10-restart.conf \
  /etc/systemd/journald.conf.d/10-home-server.conf \
  /etc/hosts \
  /home/alexyang04/.config/cosmic/com.system76.CosmicIdle \
  /home/alexyang04/.config/qBittorrent \
  /home/alexyang04/.local/share/qBittorrent
sudo chown alexyang04:alexyang04 "$BACKUP_TGZ"
chmod 600 "$BACKUP_TGZ"
```

> [!WARNING] 备份文件包含密码哈希与做种会话数据
> 请妥善离线保存该压缩包（如 U 盘或主力电脑），切勿上传至公开网盘或 Git 仓库。

### 恢复配置
```bash
# 恢复前先停止 qBittorrent 服务
sudo systemctl stop qbittorrent-nox@alexyang04.service
sudo tar -xzf /path/to/home-server-backup-YYYYMMDD.tar.gz -C /
sudo sysctl --system
sudo systemctl daemon-reload
sudo systemctl reload systemd-logind
sudo systemctl restart systemd-resolved avahi-daemon systemd-journald
sudo systemctl start qbittorrent-nox@alexyang04.service
```

---

## 17. 系统重装后的完整复现步骤

```bash
# 1. 设置主机名与 /etc/hosts
sudo hostnamectl set-hostname aspire
echo -e "127.0.1.1\taspire" | sudo tee -a /etc/hosts

# 2. 修复双网卡 ARP 冲突并关闭 Wi-Fi 省电
sudo tee /etc/sysctl.d/99-home-server-net.conf <<'EOF'
net.ipv4.conf.all.arp_ignore = 1
net.ipv4.conf.all.arp_announce = 2
net.ipv4.conf.default.arp_ignore = 1
net.ipv4.conf.default.arp_announce = 2
EOF
sudo sysctl --system

sudo tee /etc/NetworkManager/conf.d/99-wifi-powersave-off.conf <<'EOF'
[connection]
wifi.powersave = 2
EOF

nmcli connection modify "Wired connection 1" connection.autoconnect yes connection.autoconnect-priority 100 connection.autoconnect-retries 0 ipv4.route-metric 100 ipv6.route-metric 100 ipv4.may-fail no
nmcli connection modify "<YOUR_WIFI_SSID>" connection.autoconnect yes connection.autoconnect-priority 10 connection.autoconnect-retries 0 ipv4.route-metric 600 ipv6.route-metric 600 802-11-wireless.powersave 2

# 3. 恢复 /etc/NetworkManager/dispatcher.d/99-wired-primary-wifi-fallback（权限 755）并验证有线连通性

# 4. 禁用 systemd-resolved mDNS，确保 Avahi 运行
sudo mkdir -p /etc/systemd/resolved.conf.d
printf '[Resolve]\nMulticastDNS=no\n' | sudo tee /etc/systemd/resolved.conf.d/10-disable-mdns.conf
sudo systemctl restart systemd-resolved
sudo systemctl enable --now avahi-daemon

# 5. 配置电源与插电合盖不休眠
sudo mkdir -p /etc/systemd/logind.conf.d
sudo tee /etc/systemd/logind.conf.d/10-home-server-lid.conf <<'EOF'
[Login]
HandleLidSwitch=suspend
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
IdleAction=ignore
EOF
sudo systemctl reload systemd-logind

mkdir -p ~/.config/cosmic/com.system76.CosmicIdle/v1
printf 'Some(600000)\n' > ~/.config/cosmic/com.system76.CosmicIdle/v1/screen_off_time
printf 'None\n' > ~/.config/cosmic/com.system76.CosmicIdle/v1/suspend_on_ac_time
printf 'Some(900000)\n' > ~/.config/cosmic/com.system76.CosmicIdle/v1/suspend_on_battery_time

# 6. 安装核心软件包与 RustDesk 官方 .deb
sudo apt update && sudo apt install -y openssh-server qbittorrent-nox
# 从 https://github.com/rustdesk/rustdesk/releases 下载最新版 rustdesk-*-x86_64.deb 后：
# sudo apt install -y ./rustdesk-*-x86_64.deb

# 7. 配置 SSH、qBittorrent-nox、RustDesk drop-in 与 journald（参见第 7、8、9、10 节）
mkdir -p ~/Torrents/incomplete
# 按第 16 节恢复配置文件或在本地交互设置 WebUI 密码与 sudo rustdesk --password
sudo systemctl daemon-reload
sudo systemctl enable --now ssh.socket qbittorrent-nox@alexyang04.service rustdesk.service

# 8. 配置 UFW 防火墙（IPv4 + IPv6）
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in from 192.168.2.0/24 to any port 22 proto tcp comment 'SSH LAN IPv4'
sudo ufw allow in from fe80::/10 to any port 22 proto tcp comment 'SSH LAN IPv6 link-local'
sudo ufw allow in from fc00::/7 to any port 22 proto tcp comment 'SSH LAN IPv6 ULA'
sudo ufw allow in from 192.168.2.0/24 to any port 8080 proto tcp comment 'qBittorrent WebUI LAN IPv4'
sudo ufw allow in from fe80::/10 to any port 8080 proto tcp comment 'qBittorrent WebUI LAN IPv6 link-local'
sudo ufw allow in from fc00::/7 to any port 8080 proto tcp comment 'qBittorrent WebUI LAN IPv6 ULA'
sudo ufw allow in from 192.168.2.0/24 to any port 21118 proto tcp comment 'RustDesk Direct IP LAN IPv4'
sudo ufw allow in from fe80::/10 to any port 21118 proto tcp comment 'RustDesk Direct IP LAN IPv6 link-local'
sudo ufw allow in from fc00::/7 to any port 21118 proto tcp comment 'RustDesk Direct IP LAN IPv6 ULA'
sudo ufw allow in from 192.168.2.0/24 to 224.0.0.251 port 5353 proto udp comment 'mDNS IPv4'
sudo ufw allow in from fe80::/10 to ff02::fb port 5353 proto udp comment 'mDNS IPv6'
sudo ufw allow 51413/tcp comment 'BitTorrent Data TCP'
sudo ufw allow 51413/udp comment 'BitTorrent Data UDP'
sudo ufw --force enable
```

---

## 18. 已知问题和技术限制

1. **TigerVNC `w0vncserver` 与 COSMIC 1.12.0 不兼容**：实测 `w0vncserver 1.16.2` 在 COSMIC 下授权后会触发 PipeWire `no more output formats` 协商失败退出；已改用 RustDesk 1.5.5 DRM 局域网直连方案。
2. **合盖后内置显示状态（已实测通过）**：实测 Acer Aspire A515-56 在插电合盖（`/proc/acpi/button/lid/*/state: closed`）状态下，`/sys/class/drm/card1-eDP-1/status` 仍保持 `connected`，RustDesk 的 Intel DRM 采集可**无需 HDMI 虚拟显示器（欺骗器）直接流畅渲染并控制实体桌面**。如未来长时间 10 分钟熄屏（DPMS）后画面暂停，移动鼠标/按键唤醒或加插 HDMI 欺骗器即可。
3. **RustDesk 后台探测日志**：RustDesk 1.5.5 服务端启动时默认仍会尝试探测公网 `rs-ny.rustdesk.com` 延迟（即便连接实际走 `21118/tcp` 局域网直连），如需彻底屏蔽出站探测，可在 RustDesk 图形界面的“设置 → 网络”中手动将 ID/中继服务器设为 `127.0.0.1` 并保存。
4. **路由器 IPv6 RA 告警日志**：家庭路由器定期广播 MTU=0 的 IPv6 RA 包，NetworkManager 会打印 `ndisc-lndp: MTU too small for IPv6 ignored: 0` 警告，属路由器固件特性，不影响网络使用。
5. **电池充电 80% 上限**：Acer Aspire A515-56 无主线内核原生接口，当前未安装第三方树外内核模块 `acer-wmi-battery`。
6. **SSH 密码认证暂未关闭**：按安全流程，需你在主力电脑完成 SSH 公钥免密登录验证后，再手动将 `PasswordAuthentication` 改为 `no`。

---

## 19. 最终测试结果

> 以下清单严格按实际执行结果记录，未现场实测的项目均标记为**待验证**。

- [x] 有线网络独立访问互联网（`enp1s0` 单活模式 `ping 1.1.1.1` / `google.com` 0% 丢包，RTT 3–4 ms）
- [x] 有线网络断开后的 Wi-Fi 备用连接（断开 `enp1s0` 后自动拉起 `<YOUR_WIFI_SSID>` 获取 `192.168.2.24` 并正常上网）
- [x] 有线网络恢复后重新优先使用有线网络（恢复 `enp1s0` 后自动设为主路由 metric 100 并断开 `wlp2s0`）
- [x] `aspire.local` 名称解析（Avahi 在有线/Wi-Fi 切换时自动更新 IP，Windows 端成功通过 `aspire.local` 解析连接）
- [x] SSH 远程连接（Windows 端成功登录 `ssh alexyang04@aspire.local`）
- [x] qBittorrent WebUI 远程访问（本机与局域网监听 `*:8080`，`http://aspire.local:8080/` 与 `http://192.168.2.31:8080/` 均返回 `HTTP 200`；建议在 Windows 浏览器实际登录一次做最终复核）
- [x] qBittorrent 正常下载和做种（已实测：从 U 盘移动并导入全部 134 个历史种子与 41 GB 数据，134/134 均 100% 哈希校验通过并启动做种）
- [x] 远程实体桌面连接（Windows 端 RustDesk 成功通过 `aspire.local:21118` 局域网直连，Intel DRM 正常捕获 `eDP-1 1920x1080`）
- [x] 远程键盘及鼠标操作（已实测：在 Windows 端通过 RustDesk 流畅进行远程键鼠与打字操作）
- [ ] 远程桌面断开后重新连接（待验证：请手动断开 RustDesk 再重连，确认无人值守免弹窗）
- [ ] 锁屏后的远程访问（待验证：请按 `Super+L` 锁屏后从 Windows 端重连解锁）
- [x] 合盖后的网络连接（已实测：`/proc/acpi/button/lid/*/state` 为 `closed` 且 `ACAD=1` 时，`enp1s0` 有线连接持续在线）
- [ ] 合盖后的 SSH 连接（待验证：合盖状态 `ssh.socket` 处于 `active` 监听状态，待 Windows 端实际 SSH 登录复核）
- [x] 合盖后的 WebUI 访问（已实测：合盖状态下 `qbittorrent-nox@alexyang04.service` 正常运行且 `http://aspire.local:8080/` 返回 `HTTP 200`）
- [x] 合盖后的远程桌面连接（已实测：插电合盖状态下 `eDP-1` 保持 `connected`，无需 HDMI 欺骗器即可通过 RustDesk 流畅控制实体桌面）
- [x] 网络中断后的自动恢复（已实测有线断开切 Wi-Fi、有线恢复自动回切，且配置了 `autoconnect-retries=0`）
- [x] 后台服务异常退出后的自动恢复（已实测 `qbittorrent-nox@alexyang04.service` `kill -9` 后 5 秒内自动恢复并响应 `HTTP 200`；`rustdesk.service` 已配置 `Restart=on-failure` 待实测）
- [ ] 注销桌面后的做种服务（待验证：`qbittorrent-nox` 已作为系统级服务运行，待手动注销 COSMIC 桌面复核）
- [ ] 系统重启后的服务自动启动（待验证：按要求未经确认未重启电脑，待你择机重启后按第 14 节一键巡检验收）
