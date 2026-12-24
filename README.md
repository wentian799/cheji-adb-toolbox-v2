# 车机工具 V1.2 · WebUSB 直连版

基于 gj.qianxian.tech 逆向整理的离线车机工具箱，独立仓库，与旧 `cheji-adb-toolbox` 项目互不影响。

## 功能

- **设备连接**：WebUSB（ya-webadb）直连车机，连接后可在页面内直接执行 Shell、推送安装本地 APK、按直链下载安装、管理已装应用（启动 / 停止 / 卸载）。
- **应用商店**：19 个车机应用目录（必装 / 精品 / 其他），已连接时一键直连安装，未连接时生成 ADB Shell 命令。
- **桌面配置（settings 直写）**：按原车 App `com.qianxian.mycar` 4.2.0 的真实实现，用 `settings get/put global key_app_list` 直接写入首屏配置，条目为 `{id,label,packagename,isEdit}`（最多 20 项）；应用名用 `pm list packages -3` + `pm dump` 现场读取，**不需要安装任何 helper 组件，也不涉及平台签名**。写入后自动回读校验并重启桌面插件。
- **备选：helper 广播方案**：内嵌 `com.qianxian.mycar.res`（`sharedUserId=android.uid.systemui`），仅在 settings 方式无效时尝试，需与车机桌面插件同签名。
- **增强壁纸**：本地裁剪缩放 1920×1080，直连推送并调用主题服务应用；未连接时生成命令。
- **经典壁纸**：原站服务端合成链路说明与离线可行性分析。
- **系统命令**：设备信息只读查询、快捷命令。

## 使用

1. 用 Chrome / Edge 浏览器打开本 Pages 页面（WebUSB 仅在 HTTPS 或 localhost 可用）。
2. OTG 数据线连接车机 USB，车机开启 USB 调试并在授权弹窗确认。
3. 进入「设备连接」→ 连接设备，成功后其余页面的「直连」按钮即可下发命令。
4. 未连接设备时，各页面仍会生成可粘贴到 ADB Shell 的手动命令。

## 目录

- `index.html`：单文件工具（目录数据、helper 内嵌包、ya-webadb 库均已内联，无外部构建依赖）。

## 说明

- 仅供个人学习研究；所有操作请在已开启 ADB 的自有车机上进行。
- 经典壁纸 overlay APK 的打包与签名需电脑端工具完成，纯网页无法离线复刻。
