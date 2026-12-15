# Changelog

## 1.9.29-pro (2026-12-15)

Aura Grid Pro 1.9.29 修复了 Home Assistant Add-on（Ingress 反代）模式下户型图、图标与房间壁纸静态资源加载裂图问题，并完善了语音与 AIGC 合规提示。

### 问题修复与优化

- **HA Ingress 静态资源路径自动补全**。新增统一前端路径解析工具，在 Home Assistant Ingress 环境下自动为 `/floorplans/`、`/icons/`、`/room_images/` 及自定义图标接口路径拼接 `X-Ingress-Path` 前缀，彻底解决上传户型图及预览图裂图问题。
- **语音与 AIGC 合规校验增强**。完善智能体对话与语音链路中的合规校验与提示。

## 1.9.28-pro (2026-12-11)

Aura Grid Pro 1.9.28 是自 1.9.27-pro 以来的功能与体验升级版本，重点涵盖原生双栈 HTTP + HTTPS 共享 Socket.IO、语音与 MCP 工具增强、内置双态图标库扩充、Pro 设置页单列重构以及离线设备统计口径对齐。

### 功能升级

- **原生双栈 HTTP + HTTPS 共享 Socket.IO**。主端口（默认 `8500` / Host `8125`）、辅端口 `8501` 与辅 HTTPS 端口（默认 `8443`）通过独立 `engine.io` 实例接入同一 `Socket.IO` 服务，消除辅端口无实时连接通道的缺陷。
- **持久化自签 SAN 证书与零停机热重载**。按标准 Compose（数据目录 `tls/`）与 HA Add-on 模式（`/data/tls/`）持久化保存自签 SAN 证书（含 `aura-grid.local` 并自动排除 `fe80::`），支持在语音网关页面查看证书指纹与一键补签当前访问地址并热加载。
- **语音与 MCP 工具增强**。新增 TV 与 Music 相关 MCP 工具支持、订阅校验逻辑及序数候选回退处理。
- **内置图标库扩充**。新增 8 套地暖电磁阀双态 SVG 图标（共 16 个文件）并注册至 `switch` 预设分类；新增 18 个内置空调风口与温控徽章 SVG 图标（覆盖关机、制冷、制热、除湿、送风与自动状态）。

### 界面改进与修复

- **Pro 设置页布局重构**。媒体播放、备份与恢复、网络与节点、通用、版本与更新、管家行为、模型、天气与能耗等页面调整为单列结构；Music Assistant 与 Aura Video Manager 改为独立配置弹窗测试与保存；已注册推送设备列表移入独立查看弹窗；成员与账号安全合并当前身份与密码修改入口；对齐管家行为开关布局。
- **语音 TLS 凭证智能折叠**。当语音网关已配对且 TLS 状态正常时，默认折叠 HTTPS 语音接入凭证区块并保留手动展开状态记忆；未配对或证书异常时自动保持展开。
- **离线设备统计口径对齐**。常用设备快捷组的离线数量与诊断列表统一基于设备监控中所选实体统计（按 Home Assistant `unavailable` 状态判定），并对跨楼层重复实体去重。
- **辅端口启动容错**。为辅端口监听挂载错误捕获，避免端口冲突影响主服务正常启动。

### 升级提示

此版本无破坏性数据库结构变更；如启用辅 HTTPS 端口（`8443`），请确保容器或 HA Add-on 端口映射及防火墙放行对应端口。

容器镜像支持 `linux/amd64` 和 `linux/arm64`。Docker 与 Home Assistant 加载项均可使用版本标签 `v1.9.28-pro`，加载项使用对应的无 `v` 标签（`1.9.28-pro`）。GHCR 与阿里云 ACR 的 `latest` 已同步至本版。

双架构清单摘要 `sha256:4a3ed793b68ec46ed44a2aa01abdc296c5248f56cc3677178081367e5fb92e8d`。

## 1.9.27-pro (2026-12-08)

Aura Grid Pro 1.9.27 是自 1.9.24-pro 以来的累计更新，涵盖语音网关管理、影视联动、移动端首页配置和四套界面配色。

### 功能升级

- **语音网关与唤醒词**。可在网页端管理语音网关，使用一次性连接码完成配对，并在切换前核对候选网关的词表。支持查看已配对音箱、编辑 BOX-3 的多组唤醒词，以及通过语音添加唤醒词并下发更新。
- **模型与语音**。新增独立语音模型配置和试听入口，支持阿里云百炼 TTS。对话模型可在保存前测试当前连接配置。
- **影视联动**。接入影视 MCP，支持语音搜索、查询下载和在授权后提交下载。下载完成并在 Emby 可见后，按发起账号或音箱绑定关系发送通知。管理员可逐台配置已配对音箱的下载权限。
- **联网搜索**。MCP 工具支持配置搜索接口、测试草稿配置和恢复默认接口。
- **移动端首页**。增加竖屏首页布局配置，支持调整房间及首页模块。

### 界面改进与修复

- 曜石冰蓝、陶瓷白·钴蓝、曜石·信号橙和曜石琥珀同步覆盖横屏设置、首页、导航、安防、通知抽屉、消息详情、常用设备快捷组及全屏代码工作台。
- 提高推送通知规则和高级设置的文字、状态与操作控件辨识度，简化备份弹窗的按钮文字和排版。
- 调整户型图设备控制弹窗定位。已登录的普通成员和管理员均可从 App 横屏设置侧栏打开原生 App 设置，并修复桥接调用超时后重复触发的问题。

### 升级提示

此版本包含影视下载授权与通知记录相关的 SQLite 迁移。升级前请备份数据库和持久化数据，并确认数据盘留有空间供启动备份和迁移使用。

容器镜像支持 `linux/amd64` 和 `linux/arm64`。Docker 与 Home Assistant 加载项均可使用版本标签 `v1.9.27-pro`，加载项使用对应的无 `v` 标签。GHCR 与阿里云 ACR 的 `latest` 已同步至本版。

双架构清单摘要 `sha256:d287cc0fd80714d316eb49e7e7864232c1bfbdc80e44a2954a82c3a6830c3974`。

## 1.9.24-pro (2026-11-28)

### Design & Usability
- Unified Obsidian dual-palette theme (`obsidian-cobalt` and `obsidian-amber`) across Settings and top navigation banner, with an upgraded Bento Studio appearance page.
- Extended the Settings font-scale selector (`small` / `medium` / `large`) across the Settings sidebar, subpanels, and modals without affecting the main dashboard or information sidebar.
- Extracted the Page Size Adjuster into a backdrop-free floating card (`Teleport` outside the scaled shell) so dragging the width slider stays completely steady while previewing live canvas scaling.
- Improved Settings sidebar visual hierarchy (larger group headings with divider lines), replaced the developer edit mode icon with a wrench, and refined toolbar typography.

## 1.9.21-pro (2026-11-24)

### Improvements & Fixes
- Enabled `homeassistant_api: true` in add-on manifest for seamless Supervisor / Home Assistant core API communication.
- Fixed member logout and APNs account binding cleanup in frontend client.
- Improved SQLite journal recovery and automatic cleanup of failed backup directories on startup.

## 1.9.20-pro (2026-11-18)

### Security and reliability
- Added independent, expiring APNs authorization for Pro notifications, with background credential renewal.
- Lite installations remain unable to use APNs.
- Existing iOS apps do not need a source update or device re-pairing.
- Existing Pro installations can use the legacy authorization path until 2027-01-01 00:00 China Standard Time.

## 1.9.18-pro.1 (2026-11-15)

### Initial Home Assistant Add-on Release
* **Multi-Arch Support**: Official pre-built images for both `linux/arm64` and `linux/amd64` architectures.
* **Home Assistant Ingress**: Fully integrated into Home Assistant sidebar with seamless sub-path fallback and WebSocket streaming.
* **Embedded Redis**: Integrated lightweight internal Redis server running on `127.0.0.1:6379`, zero external dependencies.
* **Storage Alignment**: All persistent assets (SQLite database, floorplans, icons, JWT secret, and install ID) unified under `/data`.
* **Supervisor Watchdog**: Integrated with native `/health` probe for automated self-healing.
