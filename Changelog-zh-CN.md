> [🇨🇳 中文](Changelog-zh-CN) | [🇺🇸 English](Changelog)

[Home](Home-zh-CN) · [Store](Store-zh-CN) · [Troubleshooting](Troubleshooting-zh-CN)

---

# 更新日志

Skins Pro 发布历史。

---

## v2.4.0 (2026-07-21)

### 功能
- 非管理员用户的 Kiosk 锁定 — 强制全屏，阻止右键菜单和开发者工具快捷键（F12、Ctrl+Shift+I/J/C）
- HA 原生图标解析 — 环境传感器和天气图标现在使用 `<ha-state-icon>` 替代硬编码映射
- 竖屏模式下摄像头存在时的天气 + 环境布局修复

### Bug 修复
- 非管理员点击头像不再退出 Kiosk 模式
- `.env-value` 的 box-shadow 不再溢出到数值前的空白区域
- 深色模式下 `.env-value` 的 box-shadow 现在使用正确的深色模式颜色

### 杂项
- 移除硬编码的 `weatherIcon()` 映射 — 委托给 HA 自身的图标解析
- 移除环境传感器的硬编码 `DEVICE_CLASS_ICONS` 映射
- 版本号提升至 2.4.0

---

## v2.3.0 (2026-07-20)

### 功能
- 添加 purge-history 工作流，用于手动清理历史记录
- 流式尺寸、ResizeObserver、容器查询、安全区域支持
- 双击欢迎区域切换皮肤侧边栏
- 添加 **plush-3d** 奶油绒面社区皮肤
- 添加 **prism-tide** 深色模式支持
- 添加 **free-layout** 霓虹赛博朋克皮肤
- 添加 **paper-ink-morning** 皮肤

### Bug 修复
- 修复 CI：增量构建皮肤，将资源移至分支，保持 master 干净
- 修复：在工作区中保留资产工作树，以便 build-skins.cjs 可以扫描它们
- 修复：仅对已安装且版本不匹配的皮肤显示"新版本"徽章
- 修复：恢复 stateValue 中的两位小数格式
- 修复：处理皮肤工作流中的过期工作树目录和缺失分支
- 修复：处理皮肤工作流中缺失的资产分支
- 修复：在构建前将增量更改叠加到完整资产工作树上
- 修复：支持 alarm_control_panel 的 `entity_component` 状态本地化键
- 修复：plush-3d v1.0.2 更新 strings.json 版本
- 修复：完善苏州月园细节

### 重构
- 从 i18n 中移除所有实体状态翻译键，改用 `hass.localize`
- 从 i18n 中移除剩余的实体状态键（enabled、disabled、areaOccupied、areaEmpty）
- 将硬编码的 i18n 替换为 `hass.localize()` 并移除未使用的键
- 从皮肤元数据（`strings.json` 中的 `dark_mode` 字段）派生深色模式支持

### 文档
- 在 `strings.json` 中记录 `dark_mode` 字段

### CI
- 将 GitHub Actions 升级到最新主要版本（checkout@v7、setup-node@v7、github-script@v9）

---

## v2.2.8 (2026-07-19)

- Bug 修复和性能优化

---

## v2.2.7 (2026-07-19)

- Bug 修复和性能优化

---

## v2.2.6 (2026-07-18)

- Bug 修复和性能优化

---

## v2.2.5 (2026-07-17)

- Bug 修复和性能优化

---

## v2.2.4 (2026-07-17)

- Bug 修复和性能优化

---

## v2.2.3 (2026-07-16)

- Bug 修复和性能优化

---

## v2.2.2 (2026-07-16)

### 功能
- Modern 皮肤深色模式支持
- 自动日落/日出切换
- 点击时钟手动切换

---

## v2.2.1 (2026-07-15)

- 初始稳定版本
- 多皮肤架构
- 内置皮肤商店
- Kiosk 模式
- 设备控制（灯光、开关、空调、媒体等）
- 房间快照
- 场景按钮
- 自动化页面
- 能源仪表盘
- 安全页面
- 环境传感器
- 全局搜索
- 双语（中/英）
- 移动端响应式布局