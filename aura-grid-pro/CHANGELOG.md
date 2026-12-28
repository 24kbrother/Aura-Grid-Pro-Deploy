# Changelog

## 1.9.31-pro (2026-12-28)

Aura Grid Pro 1.9.31 完整包含 1.9.30-pro 的全部功能（音箱主动推送、定时语音提醒、室内跨房传话、远程全屋与单房广播以及 Home Assistant 媒体音箱广播通道），并在此基础上新增房间音乐播控多实体分层消歧、HA 音箱广播 TV / Apple TV 过滤边界、快路径追问审计完善与 SQLite 启动自动冷备轮转机制。

### 1.9.31-pro 新增更新与修复

- **房间音乐播控多实体分层消歧**。在 `controlRoomMusic` 中按顺序执行消歧，保留现有 Home Assistant 控制与状态核验链路（含 `media_stop` 转 `media_pause` 兜底）：
  1. 停止播放优先选择 `playing` / `buffering` 活跃实体，忽略残留 `paused` 设备；
  2. 复用 `MediaDeviceDefault` 房间默认音箱配置：若配置原生 `entityId` 则直接命中，若配置 `maPlayerId` 则精确匹配对应 MA 实体的 `attributes.active_queue`；
  3. 未配置默认播放器时，仅当归一化名称相同且恰好为 1 个 MA 实体与 1 个原生实体配对时去重为 MA 实体，绝不误合并两台真实独立的音箱；
  4. 仍需向用户追问且存在同名候选时，自动附带 `entity_id` 便于区分；
  5. 完整兼容未安装或未配置 Music Assistant 的纯原生 HomeKit 环境（零网络请求、零报错）。
- **快路径追问与拦截步骤审计完善**。修复快路径在返回追问（`SKIPPED`）或拦截（`BLOCKED`）时未落库 `error` 摘要的问题，与慢路径执行记录保持一致。
- **HA 音箱广播 TV / Apple TV 过滤边界统一**。为 `HaMediaAnnounceService` 接入 `DeviceProfileService`，在候选音箱列表中默认排除 `apple_tv` 与 `tv` 实体（画像缺失时回退按 `device_class: tv` 与 `source_list` 应用列表规则判定），同时保留此前已手动启用（`enabled: true`）的历史条目，避免升级后静默丢失配置。
- **SQLite 启动自动冷备轮转**。仅在本次启动自动备份通过 `PRAGMA integrity_check === 'ok'` 校验后执行轮转，默认保留最新 `5` 份 `.sqlite-backup-*` 目录（可通过 `SQLITE_BACKUP_KEEP` 调整，最小 `1`），严格不触碰手动冷备文件 `prod.db.bak_*`；删除异常仅记录警告不阻断启动。

### 功能升级（继承自 1.9.30-pro）

- **音箱主动推送与定时语音提醒**。升级语音网关为双队列隔离与 25 秒长轮询，支持 `announce@1` 能力门控、后台异步播报与两段式回执，避免播报阻塞唤醒词修改或误判网关离线。定时任务调度引入数据库原子领取与 60 秒精准定时器，个人提醒到点自动播报至音箱；离线、忙碌、过期或超时自动降级至原有多渠道通知（紧急提醒始终音箱与手机双推）。
- **室内跨房传话与远程广播**。支持按房间、按家庭成员称呼别名、向其他房间或全屋发起语音传话与广播（不误触发微信群或 Telegram 群发）；支持延时与定时跨房传话（`__aura_intercom__ / announce_to_speakers`）。新增成员管理「称呼别名」配置及跨房传话审计记录表。
- **HA 媒体音箱广播通道（实验性功能）**。在「设置 → 管家与语音 → 语音模块」新增「HA 音箱广播（HomePod 等媒体设备）」面板，直接复用 Aura Grid 已配置的语音引擎预合成 MP3 并提供局域网 HTTP 直链，无需在 Home Assistant 安装 edge-tts 插件。支持白名单开关、所属房间绑定、昼夜音量（08–21 点 / 21–08 点）、夜间勿扰时段（23:30–07:00）与播后自动恢复原音量及播放状态。自动识别并置顶通过 Music Assistant 同步的实体（「MA 推荐」标识），使用标准 `announce: true` 播报并获得最佳兼容与恢复体验。
- **普通成员 App 广播权限与发起人前缀**。新增家庭成员 `allowAppIntercom` 权限（默认开启），普通成员可通过手机 App、网页与企业微信发起全屋或单房广播，管理员可随时在「成员与账号安全」面板单独关闭；远程广播自动播报发起人称呼前缀（如“爸爸喊话”），访客临时票据仍严格拦截。

### 体验优化与修复（继承自 1.9.30-pro）

- **HA 广播异步非阻塞下发**。因 Music Assistant `play_media(announce: true)` 会在播完前阻塞约 15–26 秒，日常广播改为后台非阻塞下发（RPC 超时放宽至 45 秒），并加入代际号与重叠/在途快照保护，显著降低 AI 管家回复延迟并消除误超时；控制台试听仍保留同步等待以准确返回报错提示。
- **原生 HA 解码兼容性友好提示**。针对原生 Apple TV / HomePod 集成解码器不兼容部分云端 TTS MP3 音频流的问题，自动翻译报错并引导改用带「MA 推荐」标识的同类音箱实体。
- **房间作用域优先与同房排除兜底**。明确中英文提示词与工具描述优先级，只要句中指明具体房间（如“在客厅发出测试广播”），无论从手机、网页、企微还是音箱发起，一律仅向指定房间广播；对尚未绑定区域的 HA 音箱，在 `others` 场景按发起房间名自动兜底排除，避免同房回声。
- **夜间免打扰与隐私边界**。23:30–07:00 夜间免打扰统一在 AG Pro 端判断（个人自设提醒不受限制，跨房/全屋广播自动过滤开启勿扰的音箱，全部勿扰时先询问确认）；专属音箱跨房传话失败仅补发该音箱绑定成员本人手机，共享公共音箱不误打扰他人。
- **其他修复与文档**。完善 `Voice_bridge` 联动保活与重连稳定性，并在仓库 `docs/` 新增完整开发归档与面向家庭用户的《音箱语音提醒与全屋广播用户使用手册》。同时包含 1.9.29-pro 中的 HA Ingress 静态资源路径自动补全与 AIGC 合规校验增强。

### 升级提示

从 `1.9.28-pro` / `1.9.29-pro` 直接升级至此版本时，包含家庭成员 `aliases`、`allowAppIntercom`、音箱位置/传话权限字段及 `SpeakerIntercomAudit` 审计表相关的 SQLite 结构更新；启动时会自动执行在线数据库备份（校验通过后自动轮转保留最新 5 份）并平滑同步 Schema，无需手动迁移。从 `1.9.30-pro` 升级至 `1.9.31-pro` 无新增数据库 Schema 迁移。历史未配置 `JWT_SECRET` 的 Docker Compose 实例仍可无缝向下兼容启动。升级前仍建议确认数据盘留有充足可用空间。

容器镜像支持 `linux/amd64` 和 `linux/arm64`。Docker 与 Home Assistant 加载项均可使用版本标签 `v1.9.31-pro`，加载项使用对应的无 `v` 标签（`1.9.31-pro`）。GHCR 与阿里云 ACR 的 `latest` 已同步至本版。

双架构清单摘要 `sha256:439a131649b0cdd22015046b57190d6cdbefa75e9379a49e208da766bc8ddab9`。

## 1.9.30-pro (2026-12-28)

Aura Grid Pro 1.9.30 是自 1.9.28-pro / 1.9.29-pro 以来的重要功能升级版本，新增音箱主动推送、定时语音提醒、室内跨房传话、远程全屋与单房广播以及 Home Assistant 媒体音箱（HomePod / Music Assistant）广播通道，并完善了普通成员广播权限与房间路由精度。

### 功能升级

- **音箱主动推送与定时语音提醒**。升级语音网关为双队列隔离与 25 秒长轮询，支持 `announce@1` 能力门控、后台异步播报与两段式回执，避免播报阻塞唤醒词修改或误判网关离线。定时任务调度引入数据库原子领取与 60 秒精准定时器，个人提醒到点自动播报至音箱；离线、忙碌、过期或超时自动降级至原有多渠道通知（紧急提醒始终音箱与手机双推）。
- **室内跨房传话与远程广播**。支持按房间、按家庭成员称呼别名、向其他房间或全屋发起语音传话与广播（不误触发微信群或 Telegram 群发）；支持延时与定时跨房传话（`__aura_intercom__ / announce_to_speakers`）。新增成员管理「称呼别名」配置及跨房传话审计记录表。
- **HA 媒体音箱广播通道（实验性功能）**。在「设置 → 管家与语音 → 语音模块」新增「HA 音箱广播（HomePod 等媒体设备）」面板，直接复用 Aura Grid 已配置的语音引擎预合成 MP3 并提供局域网 HTTP 直链，无需在 Home Assistant 安装 edge-tts 插件。支持白名单开关、所属房间绑定、昼夜音量（08–21 点 / 21–08 点）、夜间勿扰时段（23:30–07:00）与播后自动恢复原音量及播放状态。自动识别并置顶通过 Music Assistant 同步的实体（「MA 推荐」标识），使用标准 `announce: true` 播报并获得最佳兼容与恢复体验。
- **普通成员 App 广播权限与发起人前缀**。新增家庭成员 `allowAppIntercom` 权限（默认开启），普通成员可通过手机 App、网页与企业微信发起全屋或单房广播，管理员可随时在「成员与账号安全」面板单独关闭；远程广播自动播报发起人称呼前缀（如“爸爸喊话”），访客临时票据仍严格拦截。

### 体验优化与修复

- **HA 广播异步非阻塞下发**。因 Music Assistant `play_media(announce: true)` 会在播完前阻塞约 15–26 秒，日常广播改为后台非阻塞下发（RPC 超时放宽至 45 秒），并加入代际号与重叠/在途快照保护，显著降低 AI 管家回复延迟并消除误超时；控制台试听仍保留同步等待以准确返回报错提示。
- **原生 HA 解码兼容性友好提示**。针对原生 Apple TV / HomePod 集成解码器不兼容部分云端 TTS MP3 音频流的问题，自动翻译报错并引导改用带「MA 推荐」标识的同类音箱实体。
- **房间作用域优先与同房排除兜底**。明确中英文提示词与工具描述优先级，只要句中指明具体房间（如“在客厅发出测试广播”），无论从手机、网页、企微还是音箱发起，一律仅向指定房间广播；对尚未绑定区域的 HA 音箱，在 `others` 场景按发起房间名自动兜底排除，避免同房回声。
- **夜间免打扰与隐私边界**。23:30–07:00 夜间免打扰统一在 AG Pro 端判断（个人自设提醒不受限制，跨房/全屋广播自动过滤开启勿扰的音箱，全部勿扰时先询问确认）；专属音箱跨房传话失败仅补发该音箱绑定成员本人手机，共享公共音箱不误打扰他人。
- **其他修复与文档**。完善 `Voice_bridge` 联动保活与重连稳定性，并在仓库 `docs/` 新增完整开发归档与面向家庭用户的《音箱语音提醒与全屋广播用户使用手册》。同时包含 1.9.29-pro 中的 HA Ingress 静态资源路径自动补全与 AIGC 合规校验增强。

### 升级提示

此版本包含家庭成员 `aliases`、`allowAppIntercom`、音箱位置/传话权限字段及 `SpeakerIntercomAudit` 审计表相关的 SQLite 结构更新。启动时会自动执行在线数据库备份并平滑同步 Schema，无需手动迁移；历史未配置 `JWT_SECRET` 的 Docker Compose 实例仍可无缝向下兼容启动。升级前仍建议确认数据盘留有充足可用空间。

容器镜像支持 `linux/amd64` 和 `linux/arm64`。Docker 与 Home Assistant 加载项均可使用版本标签 `v1.9.30-pro`，加载项使用对应的无 `v` 标签（`1.9.30-pro`）。GHCR 与阿里云 ACR 的 `latest` 已同步至本版。

双架构清单摘要 `sha256:c4035a320af407bd9f9f98cec00a8f36a8a01836fd315c975c96ead8e69a1035`。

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
