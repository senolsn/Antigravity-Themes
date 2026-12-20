<div align="center">

<a id="turkce"></a>

# 🌙 Antigravity City Themes

### ✨ Amsterdam Gece Kanalı & Kyoto Yağmurlu Gece ✨

<p>
  <img src="https://img.shields.io/badge/Antigravity-UI%20Themes-E8A64A?style=for-the-badge&logoColor=140F0A" alt="Antigravity UI Themes" />
  <img src="https://img.shields.io/badge/Mode-Dark-0D1119?style=for-the-badge&labelColor=151B26" alt="Dark Mode" />
  <img src="https://img.shields.io/badge/Themes-2-F2B8C6?style=for-the-badge&labelColor=151B26" alt="2 Themes" />
  <img src="https://img.shields.io/badge/License-MIT-7FC8A9?style=for-the-badge&labelColor=151B26" alt="MIT License" />
</p>

<!-- Dil Değiştirme (Switch Button) - Türkçe Aktif -->
<p>
  <a href="#turkce"><img src="https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%B7%20T%C3%BCrk%C3%A7e-AKT%C4%B0F-E8A64A?style=for-the-badge&labelColor=151B26" alt="Türkçe Aktif" /></a><a href="#english"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-Switch-1F2937?style=for-the-badge&labelColor=0D1119" alt="Switch to English" /></a>
</p>

<p>
  Gece atmosferinden, yağmurlu sokak lambalarından ve sakin şehir ışıklarından ilham alan<br/>
  <strong>Antigravity</strong> için hazırlanmış iki özel koyu tema eklentisi. 🌧️🏮
</p>

</div>

---

## 🎨 Temalar

### 🌷 1. Amsterdam Gece Kanalı (`amsterdam-night-theme`)

> Gece yarısı yağmurlu Amsterdam kanallarından ilham alan; sıcak sokak lambası kehribarı, yumuşak tuğla-lale vurguları ve ressamane gece duvar kağıdıyla tasarlanmış koyu tema.

<p align="center">
  <img src="amsterdam-night-theme/assets/amsterdam-home.jpg" alt="Amsterdam Gece Kanalı Önizleme" width="100%" />
</p>

| 🎯 Rol | 🏷️ Token | 🎨 Renk |
| :--- | :--- | :--- |
| Arka Plan | `background` | ![#0D1119](https://img.shields.io/badge/-%230D1119-0D1119?style=flat-square) `#0D1119` |
| Metin | `foreground` | ![#EDE8DF](https://img.shields.io/badge/-%23EDE8DF-EDE8DF?style=flat-square) `#EDE8DF` |
| Ana Vurgu | `primary` | ![#E8A64A](https://img.shields.io/badge/-%23E8A64A-E8A64A?style=flat-square) `#E8A64A` |
| Kod Vurgusu | `codeForeground` | ![#F0B6A8](https://img.shields.io/badge/-%23F0B6A8-F0B6A8?style=flat-square) `#F0B6A8` |
| Kart Yüzeyi | `card` | ![#151B26](https://img.shields.io/badge/-%23151B26-151B26?style=flat-square) `#151B26` |
| Bağlantı | `link` | ![#F4BE6E](https://img.shields.io/badge/-%23F4BE6E-F4BE6E?style=flat-square) `#F4BE6E` |

---

### 🏮 2. Kyoto Yağmurlu Gece (`kyoto-rain-theme`)

> Gece yarısı Kyoto tapınaklarından ilham alan; sıcak kehribar fener vurguları, yumuşak sakura tonları ve CSS animasyonlu yağmur, su birikintisi, fener ve yaprak SVG katmanına sahip koyu tema.

<p align="center">
  <img src="kyoto-rain-theme/assets/kyoto-home.jpg" alt="Kyoto Yağmurlu Gece Önizleme" width="100%" />
</p>

| 🎯 Rol | 🏷️ Token | 🎨 Renk |
| :--- | :--- | :--- |
| Arka Plan | `background` | ![#0E1117](https://img.shields.io/badge/-%230E1117-0E1117?style=flat-square) `#0E1117` |
| Metin | `foreground` | ![#ECE7DF](https://img.shields.io/badge/-%23ECE7DF-ECE7DF?style=flat-square) `#ECE7DF` |
| Ana Vurgu | `primary` | ![#E8A44C](https://img.shields.io/badge/-%23E8A44C-E8A44C?style=flat-square) `#E8A44C` |
| Kod Vurgusu | `codeForeground` | ![#F2B8C6](https://img.shields.io/badge/-%23F2B8C6-F2B8C6?style=flat-square) `#F2B8C6` |
| Kart Yüzeyi | `card` | ![#161B24](https://img.shields.io/badge/-%23161B24-161B24?style=flat-square) `#161B24` |
| Bağlantı | `link` | ![#F4BA6A](https://img.shields.io/badge/-%23F4BA6A-F4BA6A?style=flat-square) `#F4BA6A` |

---

## 🚀 Kurulum

### 🪟 Windows (PowerShell)

1. Depoyu bilgisayarınıza klonlayın:
   ```powershell
   git clone https://github.com/senolsn/Antigravity-Themes.git
   Set-Location Antigravity-Themes
   ```

2. İstediğiniz tema klasörünü (veya her ikisini) Antigravity eklenti dizinine kopyalayın:
   ```powershell
   Copy-Item -Path ".\amsterdam-night-theme" -Destination "$env:USERPROFILE\.gemini\config\plugins\amsterdam-night-theme" -Recurse -Force
   Copy-Item -Path ".\kyoto-rain-theme" -Destination "$env:USERPROFILE\.gemini\config\plugins\kyoto-rain-theme" -Recurse -Force
   ```

3. Antigravity uygulamasında **Settings > Appearance > Preset** (veya **Plugins > Themes**) menüsüne gidip **Amsterdam Gece Kanalı** veya **Kyoto Yağmurlu Gece** temasını seçin. ✨

---

## 📁 Depo Yapısı

```text
Antigravity-Themes/
├── amsterdam-night-theme/
│   ├── plugin.json
│   ├── assets/
│   │   ├── amsterdam-home.jpg
│   │   └── amsterdam-chat-column.svg
│   └── themes/
│       └── amsterdam-midnight-canal.json
├── kyoto-rain-theme/
│   ├── plugin.json
│   ├── assets/
│   │   ├── kyoto-home.jpg
│   │   └── kyoto-chat-column.svg
│   └── themes/
│       └── kyoto-midnight-rain.json
├── LICENSE
└── README.md
```

## 📜 Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.

<br/>

---

<br/>

<div align="center">

<a id="english"></a>

# 🌙 Antigravity City Themes

### ✨ Amsterdam Midnight Canal & Kyoto Midnight Rain ✨

<!-- Language Switch Button - English Active -->
<p>
  <a href="#turkce"><img src="https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%B7%20T%C3%BCrk%C3%A7e-Ge%C3%A7-1F2937?style=for-the-badge&labelColor=0D1119" alt="Türkçeye Geç" /></a><a href="#english"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-ACTIVE-E8A64A?style=for-the-badge&labelColor=151B26" alt="English Active" /></a>
</p>

<p>
  A curated collection of two atmospheric dark UI theme plugins for <strong>Antigravity</strong>,<br/>
  inspired by rainy midnight canals, warm streetlamps, and glowing temple lanterns. 🌧️🏮
</p>

</div>

---

## 🎨 Themes

### 🌷 1. Amsterdam Midnight Canal (`amsterdam-night-theme`)

> Inspired by rainy midnight canals in Amsterdam, featuring warm streetlamp amber accents, soft brick-tulip highlights, and painterly night wallpapers.

<p align="center">
  <img src="amsterdam-night-theme/assets/amsterdam-home.jpg" alt="Amsterdam Midnight Canal Preview" width="100%" />
</p>

| 🎯 Role | 🏷️ Token | 🎨 Color |
| :--- | :--- | :--- |
| Background | `background` | ![#0D1119](https://img.shields.io/badge/-%230D1119-0D1119?style=flat-square) `#0D1119` |
| Foreground | `foreground` | ![#EDE8DF](https://img.shields.io/badge/-%23EDE8DF-EDE8DF?style=flat-square) `#EDE8DF` |
| Primary Accent | `primary` | ![#E8A64A](https://img.shields.io/badge/-%23E8A64A-E8A64A?style=flat-square) `#E8A64A` |
| Inline Code | `codeForeground` | ![#F0B6A8](https://img.shields.io/badge/-%23F0B6A8-F0B6A8?style=flat-square) `#F0B6A8` |
| Card Surface | `card` | ![#151B26](https://img.shields.io/badge/-%23151B26-151B26?style=flat-square) `#151B26` |
| Link | `link` | ![#F4BE6E](https://img.shields.io/badge/-%23F4BE6E-F4BE6E?style=flat-square) `#F4BE6E` |

---

### 🏮 2. Kyoto Midnight Rain (`kyoto-rain-theme`)

> Inspired by midnight temples in Kyoto, combining warm amber lantern accents, soft sakura hues, and rainy night wallpapers with an animated CSS SVG chat column overlay.

<p align="center">
  <img src="kyoto-rain-theme/assets/kyoto-home.jpg" alt="Kyoto Midnight Rain Preview" width="100%" />
</p>

| 🎯 Role | 🏷️ Token | 🎨 Color |
| :--- | :--- | :--- |
| Background | `background` | ![#0E1117](https://img.shields.io/badge/-%230E1117-0E1117?style=flat-square) `#0E1117` |
| Foreground | `foreground` | ![#ECE7DF](https://img.shields.io/badge/-%23ECE7DF-ECE7DF?style=flat-square) `#ECE7DF` |
| Primary Accent | `primary` | ![#E8A44C](https://img.shields.io/badge/-%23E8A44C-E8A44C?style=flat-square) `#E8A44C` |
| Inline Code | `codeForeground` | ![#F2B8C6](https://img.shields.io/badge/-%23F2B8C6-F2B8C6?style=flat-square) `#F2B8C6` |
| Card Surface | `card` | ![#161B24](https://img.shields.io/badge/-%23161B24-161B24?style=flat-square) `#161B24` |
| Link | `link` | ![#F4BA6A](https://img.shields.io/badge/-%23F4BA6A-F4BA6A?style=flat-square) `#F4BA6A` |

---

## 🚀 Installation

### 🪟 Windows (PowerShell)

```powershell
git clone https://github.com/senolsn/Antigravity-Themes.git
Set-Location Antigravity-Themes
Copy-Item -Path ".\amsterdam-night-theme" -Destination "$env:USERPROFILE\.gemini\config\plugins\amsterdam-night-theme" -Recurse -Force
Copy-Item -Path ".\kyoto-rain-theme" -Destination "$env:USERPROFILE\.gemini\config\plugins\kyoto-rain-theme" -Recurse -Force
```

### 🐧 macOS / Linux

```bash
git clone https://github.com/senolsn/Antigravity-Themes.git
cd Antigravity-Themes
cp -r ./amsterdam-night-theme ~/.gemini/config/plugins/
cp -r ./kyoto-rain-theme ~/.gemini/config/plugins/
```

Then open **Settings > Appearance > Preset** (or **Plugins > Themes**) in Antigravity and apply **Amsterdam Gece Kanalı** or **Kyoto Yağmurlu Gece**. ✨

---

## 📜 License

Licensed under the [MIT License](LICENSE).
