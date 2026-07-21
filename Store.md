> [🇨🇳 中文](Store-zh-CN) | [🇺🇸 English](Store)

[Home](Home) · [Troubleshooting](Troubleshooting) · [Changelog](Changelog)

---

# Skin Store

The built-in skin store lets you download and install community skins directly from the card editor.

---

## How It Works

1. **Browse** — Open the card editor → click the **Store** button (shopping cart icon)
2. **Download** — Click **Download** on any skin
3. **Install** — The card fetches the skin package from the CDN and installs it via the [`skins-pro-hass`](https://github.com/ha-china/skins-pro-hass) integration
4. **Apply** — Select the downloaded skin from the skin dropdown in the card editor

---

## Prerequisites

### Required: `skins-pro-hass` Integration

The skin store requires the companion integration:

1. Install via HACS: Add `https://github.com/ha-china/skins-pro-hass` as a custom repository (category: Integration)
2. Or manually copy `skins-pro-hass/custom_components/skins_pro_hass/` to your HA `custom_components/` folder
3. Restart Home Assistant

> **If you only use the built-in modern skin**, you don't need the integration. The store is only required for downloading additional skins.

### Network Access

Your HA instance needs internet access to reach the CDN where skin packages are hosted.

---

## Manual Installation

If the store doesn't work (network restrictions, no integration, etc.), you can install skins manually:

1. **Get the skin files** — Either:
   - Clone the `skin-assets` branch: `git clone -b skin-assets https://github.com/ha-china/Skins-Pro.git`
   - Or download from a community member's repository

2. **Copy to HA:**
   ```
   <HA config>/www/skins-pro/<skin-name>/
     ├── theme.css
     ├── strings.json
     ├── avatar.jpg
     ├── background.jpg
     ├── room-*.jpg
     ├── icon-*.jpg
     └── ... (all files from the skin directory)
   ```

3. **Register the skin** — In the card editor, add the skin name to `downloaded_skins`:
   ```json
   "downloaded_skins": ["<skin-name>"]
   ```

4. **Select** — The skin now appears in the skin dropdown. Select it and hard refresh.

---

## Skin Store Mechanics

### CDN Hosting

Skin packages are built and uploaded to a CDN by the CI pipeline. Each skin package contains:
- Compiled CSS (`theme.css`)
- Processed images (resized, compressed)
- Metadata (`strings.json`)

### Versioning

Each skin in the store has a `version` field in its `strings.json`. When a new version is available, the store shows a "New version" badge. The update is downloaded and replaces the old version.

### Community Submissions

Community skins are submitted via PR. Once merged, CI:
1. Builds the skin (process images, generate CSS)
2. Uploads the package to CDN
3. Makes it available in the store

See [Contributing a Skin](Contributing-a-Skin) for submission guidelines.

---

## Available Skins

The store offers 60+ community-created skins beyond the built-in **modern** skin. Click a thumbnail to view the full preview.

### 🎮 Game & Anime

| Skin | Preview |
|---|---|
| **animal-crossing** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/animal-crossing.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/animal-crossing.png) |
| **black-myth-wukong** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/black-myth-wukong.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/black-myth-wukong.png) |
| **cs-go** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/cs-go.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/cs-go.png) |
| **deltaforce** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/deltaforce.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/deltaforce.png) |
| **dota-2** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/dota-2.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/dota-2.png) |
| **genshin** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/genshin.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/genshin.png) |
| **golden-spatula** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/golden-spatula.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/golden-spatula.png) |
| **gta-6** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/gta-6.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/gta-6.png) |
| **gundam** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/gundam.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/gundam.png) |
| **hearthstone** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/hearthstone.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/hearthstone.png) |
| **honor-of-kings** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/honor-of-kings.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/honor-of-kings.png) |
| **league-of-legends** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/league-of-legends.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/league-of-legends.png) |
| **legend-of-zelda** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/legend-of-zelda.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/legend-of-zelda.png) |
| **maplestory** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/maplestory.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/maplestory.png) |
| **need-for-speed** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/need-for-speed.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/need-for-speed.png) |
| **plants-vs-zombies** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/plants-vs-zombies.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/plants-vs-zombies.png) |
| **pocket-monsters** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/pocket-monsters.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/pocket-monsters.png) |
| **spirited-away** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/spirited-away.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/spirited-away.png) |
| **stardew-valley** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/stardew-valley.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/stardew-valley.png) |
| **street-fighter-6** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/street-fighter-6.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/street-fighter-6.png) |
| **teyvat-assets** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/teyvat-assets.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/teyvat-assets.png) |
| **tom-and-jerry** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/tom-and-jerry.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/tom-and-jerry.png) |
| **ultraman** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/ultraman.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/ultraman.png) |
| **valorant** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/valorant.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/valorant.png) |
| **wall-e** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/wall-e.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/wall-e.png) |
| **witcher-3** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/witcher-3.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/witcher-3.png) |
| **world-cup-championship-night** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/world-cup-championship-night.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/world-cup-championship-night.png) |

### 🎨 Art & Design

| Skin | Preview |
|---|---|
| **blue-and-white-porcelain** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/blue-and-white-porcelain.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/blue-and-white-porcelain.png) |
| **chinese-ink-wash-painting** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/chinese-ink-wash-painting.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/chinese-ink-wash-painting.png) |
| **oil-painting-classic** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/oil-painting-classic.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/oil-painting-classic.png) |
| **paper-ink-morning** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/paper-ink-morning.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/paper-ink-morning.png) |
| **starry-night** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/starry-night.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/starry-night.png) |
| **xuan-bamboo-shadow** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/xuan-bamboo-shadow.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/xuan-bamboo-shadow.png) |

### 🏠 Smart Home & Minimal

| Skin | Preview |
|---|---|
| **free-layout** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/free-layout.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/free-layout.png) |
| **glass-smart-home** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/glass-smart-home.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/glass-smart-home.png) |
| **ios-27-light** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/ios-27-light.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/ios-27-light.png) |
| **plush-3d** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/plush-3d.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/plush-3d.png) |
| **prism-tide** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/prism-tide.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/prism-tide.png) |
| **quiet-luxury** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/quiet-luxury.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/quiet-luxury.png) |
| **red-smart-home** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/red-smart-home.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/red-smart-home.png) |
| **retro-luxury** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/retro-luxury.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/retro-luxury.png) |
| **smarto-minimal** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/smarto-minimal.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/smarto-minimal.png) |
| **soft-home** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/soft-home.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/soft-home.png) |
| **suzhou-moon-garden** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/suzhou-moon-garden.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/suzhou-moon-garden.png) |
| **warm-glass** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/warm-glass.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/warm-glass.png) |

### 🎬 Movie & TV

| Skin | Preview |
|---|---|
| **chinese-odyssey-cinderella** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/chinese-odyssey-cinderella.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/chinese-odyssey-cinderella.png) |
| **chinese-odyssey-pandora** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/chinese-odyssey-pandora.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/chinese-odyssey-pandora.png) |
| **fantasy-westward-journey** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/fantasy-westward-journey.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/fantasy-westward-journey.png) |
| **farewell-my-concubine** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/farewell-my-concubine.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/farewell-my-concubine.png) |
| **forrest-gump** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/forrest-gump.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/forrest-gump.png) |
| **hongse-youhuo** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/hongse-youhuo.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/hongse-youhuo.png) |
| **iron-man** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/iron-man.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/iron-man.png) |
| **nezha-demon-child** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/nezha-demon-child.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/nezha-demon-child.png) |
| **peacekeeper-elite** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/peacekeeper-elite.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/peacekeeper-elite.png) |
| **resident-evil** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/resident-evil.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/resident-evil.png) |
| **romance-three-kingdoms** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/romance-three-kingdoms.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/romance-three-kingdoms.png) |

### 🌙 Dark & Ambiance

| Skin | Preview |
|---|---|
| **amblyopia-dark** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/amblyopia-dark.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/amblyopia-dark.png) |
| **claude-quiet** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/claude-quiet.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/claude-quiet.png) |
| **grok** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/grok.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/grok.png) |
| **red-dead-redemption-2** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/red-dead-redemption-2.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/red-dead-redemption-2.png) |

### 🎲 Card & Board

| Skin | Preview |
|---|---|
| **doudizhu** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/doudizhu.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/doudizhu.png) |
| **happy-match** | [![thumbnail](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/thumbnails/happy-match.jpg)](https://github.com/ha-china/Skins-Pro/raw/screenshot-assets/happy-match.png) |