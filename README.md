# DeepSeek Whalesong · 深度求索·鲸歌

A paired **Dark & Light** custom UI theme plugin for **Google Antigravity App (v2.42.0+)** and **Antigravity CLI (v1.6.1+)**, crafted in the same series as **Gemini Starlight** and **Claude Sunburst** and inspired by the Chinese AI community's beloved moe persona **DeepSeek 娘（蓝色大肥鱼 / 鲸鱼娘女仆）**.

## Visual DNA & Lore

Drawn from the iconic community design (originated from **上善无形**'s OC *溟月* and redesigned with DeepSeek elements by **ZipZipPipe**, documented on Moegirlpedia `DeepSeek娘`):

- **Abyssal Marine Navy & Sunlit Seafoam Porcelain**: Deep pelagic midnight-navy surfaces (`#0B1320`, `#121E30`) for Dark Mode and crisp sunlit coastal porcelain (`#F3F8FD`, `#FFFFFF`) for Light Mode — deliberately distinct from Gemini Starlight's twilight indigo-violet and Claude Sunburst's candlelit espresso-terracotta.
- **Cerulean Hair & Chubby Whale Crest (蓝发鲸尾与“蓝色大肥鱼”)**: Luminous DeepSeek cerulean primary accents (`#52A8FF` / `#1E63CC`), bioluminescent seafoam aqua (`#6CE3E8` / `#0D6B7E`) for inline code & operators, and stylized chubby spouting whale crests inspired by her embroidered apron emblem.
- **Victorian Maid Dress Filigree Gold**: Warm antique gold (`#ECC974` / `#946308`) echoing the wave scroll embroidery and brass buttons of her deep-navy Victorian maid dress, paired with nautical compass arcs and floating pearl bubbles.
- **Sidebar-Safe 2K Home Wallpapers**: Native `2560×1440` (2K QHD) WebP artwork framed inside the sidebar-open safe zone (`x: 258..2302`) so DeepSeek-tan, her whale tail, her compass halo, and the upper-left chubby-whale medallion remain completely uncropped whether the sidebar is expanded or collapsed.
- **WCAG AA+ Verified**: `15.0–16.6:1` body text contrast, `5.6–7.5:1` primary button contrast, `>= 5.7:1` comment contrast, full **Strong Contrast (`*Strong`)** seed support, and all **18 Prism syntax tokens**.

## Package Contents

```text
deepseek-whalesong/
├── plugin.json                             # Antigravity App plugin manifest
├── themes/
│   ├── deepseek-whalesong-dark.json        # App Dark Mode preset (Abyssal Whalesong)
│   └── deepseek-whalesong-light.json       # App Light Mode preset (Sunlit Seafoam)
├── assets/
│   ├── logo.svg                            # 1:1 chubby whale & maid-lace medallion logo
│   ├── home-dark.webp                      # Dark Home wallpaper (2560×1440, 2K QHD)
│   ├── home-light.webp                     # Light Home wallpaper (2560×1440, 2K QHD)
│   ├── chat-dark.svg                       # 60 FPS CSS-animated Dark Chat SVG
│   └── chat-light.svg                      # 60 FPS CSS-animated Light Chat SVG
└── cli-themes/
    ├── deepseek-whalesong-dark.json        # Antigravity CLI Dark color scheme
    └── deepseek-whalesong-light.json       # Antigravity CLI Light color scheme
```

## Installation

### Antigravity App (v2.42.0+)

#### Option A: One-line `agy` CLI install
```bash
agy plugin install https://github.com/wuqs-net/agy-theme-whalesong
```

#### Option B: Clone directly into global plugins folder

**Windows (PowerShell):**
```powershell
git clone https://github.com/wuqs-net/agy-theme-whalesong.git "$HOME\.gemini\config\plugins\deepseek-whalesong"
```

**macOS / Linux:**
```bash
git clone https://github.com/wuqs-net/agy-theme-whalesong.git ~/.gemini/config/plugins/deepseek-whalesong
```

Then open **Plugins > Installed > DeepSeek Whalesong** and click **Apply**.

### Antigravity CLI (`agy` v1.6.1+)

Import directly from GitHub inside `agy`:

```text
/theme import https://github.com/wuqs-net/agy-theme-whalesong/blob/main/cli-themes/deepseek-whalesong-dark.json
/theme import https://github.com/wuqs-net/agy-theme-whalesong/blob/main/cli-themes/deepseek-whalesong-light.json
```

Or copy `cli-themes/deepseek-whalesong-*.json` into `~/.gemini/antigravity-cli/themes/` and run `/theme`.

## Attribution & Disclaimer

- Fan-inspired community theme; **not** an official DeepSeek or Google product or endorsement.
- Character concept reference: community persona **DeepSeek 娘（蓝色大肥鱼 / 鲸鱼娘女仆）**, based on **上善无形**'s original OC *溟月* (CC BY-NC-SA 4.0) and **ZipZipPipe**'s DeepSeek maid redesign (CC BY-NC-SA 4.0), documented on Moegirlpedia. All bundled wallpapers, vector graphics, and palettes in this plugin are freshly generated / handcrafted for non-commercial personal theme customization.
- Code and configuration files are released under the [MIT License](LICENSE).
