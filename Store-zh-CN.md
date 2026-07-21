> [🇨🇳 中文](Store-zh-CN) | [🇺🇸 English](Store)

[Home](Home-zh-CN) · [Troubleshooting](Troubleshooting-zh-CN) · [Changelog](Changelog-zh-CN)

---

# 皮肤商店

内置皮肤商店让你可以直接从卡片编辑器下载和安装社区皮肤。

---

## 工作原理

1. **浏览** — 打开卡片编辑器 → 点击**商店**按钮（购物车图标）
2. **下载** — 点击任意皮肤上的**下载**按钮
3. **安装** — 卡片从 CDN 获取皮肤包并通过 [`skins-pro-hass`](https://github.com/ha-china/skins-pro-hass) 集成进行安装
4. **应用** — 从卡片编辑器的皮肤下拉菜单选择已下载的皮肤

---

## 前置条件

### 必需：`skins-pro-hass` 集成

皮肤商店需要配套集成：

1. 通过 HACS 安装：将 `https://github.com/ha-china/skins-pro-hass` 添加为自定义仓库（类别：Integration）
2. 或手动将 `skins-pro-hass/custom_components/skins_pro_hass/` 复制到你的 HA `custom_components/` 文件夹
3. 重启 Home Assistant

> **如果你只使用内置的 modern 皮肤**，则不需要该集成。商店仅用于下载额外的皮肤。

### 网络访问

你的 HA 实例需要互联网访问才能连接到托管皮肤包的 CDN。

---

## 手动安装

如果商店无法使用（网络限制、没有集成等），你可以手动安装皮肤：

1. **获取皮肤文件** — 以下方式任选：
   - 克隆 `skin-assets` 分支：`git clone -b skin-assets https://github.com/ha-china/Skins-Pro.git`
   - 或从社区成员的仓库下载

2. **复制到 HA：**
   ```
   <HA 配置>/www/skins-pro/<皮肤名称>/
     ├── theme.css
     ├── strings.json
     ├── avatar.jpg
     ├── background.jpg
     ├── room-*.jpg
     ├── icon-*.jpg
     └── ...（皮肤目录中的所有文件）
   ```

3. **注册皮肤** — 在卡片编辑器中，将皮肤名称添加到 `downloaded_skins`：
   ```json
   "downloaded_skins": ["<皮肤名称>"]
   ```

4. **选择** — 皮肤现在出现在皮肤下拉菜单中。选择它并强制刷新。

---

## 皮肤商店机制

### CDN 托管

皮肤包由 CI 流水线构建并上传到 CDN。每个皮肤包包含：
- 编译后的 CSS（`theme.css`）
- 处理后的图片（已调整大小、压缩）
- 元数据（`strings.json`）

### 版本管理

商店中的每个皮肤在其 `strings.json` 中都有一个 `version` 字段。当新版本可用时，商店会显示"新版本"徽章。更新会被下载并替换旧版本。

### 社区提交

社区皮肤通过 PR 提交。合并后，CI 会：
1. 构建皮肤（处理图片、生成 CSS）
2. 将包上传到 CDN
3. 使其在商店中可用

提交指南见[贡献皮肤](Contributing-a-Skin)。

---

## 可用皮肤

商店提供 60+ 个社区创建的皮肤（除内置的 **modern** 皮肤外）。点击缩略图查看完整预览。

### 🎮 游戏与动漫

| 皮肤 | 预览 |
|---|---|
| **animal-crossing** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/animal-crossing.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/animal-crossing.png) |
| **black-myth-wukong** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/black-myth-wukong.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/black-myth-wukong.png) |
| **cs-go** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/cs-go.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/cs-go.png) |
| **deltaforce** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/deltaforce.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/deltaforce.png) |
| **dota-2** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/dota-2.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/dota-2.png) |
| **genshin** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/genshin.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/genshin.png) |
| **golden-spatula** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/golden-spatula.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/golden-spatula.png) |
| **gta-6** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/gta-6.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/gta-6.png) |
| **gundam** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/gundam.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/gundam.png) |
| **hearthstone** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/hearthstone.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/hearthstone.png) |
| **honor-of-kings** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/honor-of-kings.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/honor-of-kings.png) |
| **league-of-legends** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/league-of-legends.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/league-of-legends.png) |
| **legend-of-zelda** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/legend-of-zelda.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/legend-of-zelda.png) |
| **maplestory** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/maplestory.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/maplestory.png) |
| **need-for-speed** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/need-for-speed.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/need-for-speed.png) |
| **plants-vs-zombies** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/plants-vs-zombies.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/plants-vs-zombies.png) |
| **pocket-monsters** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/pocket-monsters.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/pocket-monsters.png) |
| **spirited-away** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/spirited-away.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/spirited-away.png) |
| **stardew-valley** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/stardew-valley.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/stardew-valley.png) |
| **street-fighter-6** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/street-fighter-6.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/street-fighter-6.png) |
| **teyvat-assets** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/teyvat-assets.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/teyvat-assets.png) |
| **tom-and-jerry** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/tom-and-jerry.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/tom-and-jerry.png) |
| **ultraman** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/ultraman.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/ultraman.png) |
| **valorant** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/valorant.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/valorant.png) |
| **wall-e** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/wall-e.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/wall-e.png) |
| **witcher-3** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/witcher-3.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/witcher-3.png) |
| **world-cup-championship-night** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/world-cup-championship-night.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/world-cup-championship-night.png) |

### 🎨 艺术与设计

| 皮肤 | 预览 |
|---|---|
| **blue-and-white-porcelain** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/blue-and-white-porcelain.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/blue-and-white-porcelain.png) |
| **chinese-ink-wash-painting** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/chinese-ink-wash-painting.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/chinese-ink-wash-painting.png) |
| **oil-painting-classic** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/oil-painting-classic.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/oil-painting-classic.png) |
| **paper-ink-morning** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/paper-ink-morning.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/paper-ink-morning.png) |
| **starry-night** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/starry-night.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/starry-night.png) |
| **xuan-bamboo-shadow** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/xuan-bamboo-shadow.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/xuan-bamboo-shadow.png) |

### 🏠 智能家居与简约

| 皮肤 | 预览 |
|---|---|
| **free-layout** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/free-layout.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/free-layout.png) |
| **glass-smart-home** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/glass-smart-home.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/glass-smart-home.png) |
| **ios-27-light** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/ios-27-light.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/ios-27-light.png) |
| **plush-3d** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/plush-3d.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/plush-3d.png) |
| **prism-tide** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/prism-tide.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/prism-tide.png) |
| **quiet-luxury** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/quiet-luxury.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/quiet-luxury.png) |
| **red-smart-home** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/red-smart-home.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/red-smart-home.png) |
| **retro-luxury** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/retro-luxury.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/retro-luxury.png) |
| **smarto-minimal** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/smarto-minimal.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/smarto-minimal.png) |
| **soft-home** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/soft-home.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/soft-home.png) |
| **suzhou-moon-garden** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/suzhou-moon-garden.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/suzhou-moon-garden.png) |
| **warm-glass** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/warm-glass.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/warm-glass.png) |

### 🎬 电影与电视

| 皮肤 | 预览 |
|---|---|
| **chinese-odyssey-cinderella** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/chinese-odyssey-cinderella.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/chinese-odyssey-cinderella.png) |
| **chinese-odyssey-pandora** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/chinese-odyssey-pandora.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/chinese-odyssey-pandora.png) |
| **fantasy-westward-journey** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/fantasy-westward-journey.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/fantasy-westward-journey.png) |
| **farewell-my-concubine** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/farewell-my-concubine.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/farewell-my-concubine.png) |
| **forrest-gump** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/forrest-gump.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/forrest-gump.png) |
| **hongse-youhuo** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/hongse-youhuo.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/hongse-youhuo.png) |
| **iron-man** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/iron-man.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/iron-man.png) |
| **nezha-demon-child** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/nezha-demon-child.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/nezha-demon-child.png) |
| **peacekeeper-elite** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/peacekeeper-elite.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/peacekeeper-elite.png) |
| **resident-evil** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/resident-evil.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/resident-evil.png) |
| **romance-three-kingdoms** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/romance-three-kingdoms.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/romance-three-kingdoms.png) |

### 🌙 深色与氛围

| 皮肤 | 预览 |
|---|---|
| **amblyopia-dark** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/amblyopia-dark.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/amblyopia-dark.png) |
| **claude-quiet** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/claude-quiet.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/claude-quiet.png) |
| **grok** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/grok.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/grok.png) |
| **red-dead-redemption-2** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/red-dead-redemption-2.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/red-dead-redemption-2.png) |

### 🎲 卡牌与桌游

| 皮肤 | 预览 |
|---|---|
| **doudizhu** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/doudizhu.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/doudizhu.png) |
| **happy-match** | [![缩略图](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/happy-match.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/happy-match.png) |