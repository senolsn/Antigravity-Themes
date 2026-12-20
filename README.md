# Antigravity City Themes — Amsterdam & Kyoto

**Türkçe** | [English](#english)

Antigravity için hazırlanmış, gece atmosferinden ilham alan iki özel koyu tema eklentisi: **Amsterdam Gece Kanalı** ve **Kyoto Yağmurlu Gece**.

---

## Temalar

### 1. Amsterdam Gece Kanalı (`amsterdam-night-theme`)

Gece yarısı yağmurlu Amsterdam kanallarından ilham alan; sıcak sokak lambası kehribarı, yumuşak tuğla-lale vurguları ve ressamane gece duvar kağıdıyla tasarlanmış koyu tema.

![Amsterdam Gece Kanalı Önizleme](amsterdam-night-theme/assets/amsterdam-home.jpg)

| Rol | Renk Kodu |
| :--- | :--- |
| Arka Plan (`background`) | `#0D1119` |
| Metin (`foreground`) | `#EDE8DF` |
| Ana Vurgu (`primary`) | `#E8A64A` |
| Kod Vurgusu (`codeForeground`) | `#F0B6A8` |
| Kart Yüzeyi (`card`) | `#151B26` |
| Bağlantı (`link`) | `#F4BE6E` |

---

### 2. Kyoto Yağmurlu Gece (`kyoto-rain-theme`)

Gece yarısı Kyoto tapınaklarından ilham alan; sıcak kehribar fener vurguları, yumuşak sakura tonları ve yağmurlu gece duvar kağıdıyla tasarlanmış koyu tema.

![Kyoto Yağmurlu Gece Önizleme](kyoto-rain-theme/assets/kyoto-home.jpg)

| Rol | Renk Kodu |
| :--- | :--- |
| Arka Plan (`background`) | `#0E1117` |
| Metin (`foreground`) | `#ECE7DF` |
| Ana Vurgu (`primary`) | `#E8A44C` |
| Kod Vurgusu (`codeForeground`) | `#F2B8C6` |
| Kart Yüzeyi (`card`) | `#161B24` |
| Bağlantı (`link`) | `#F4BA6A` |

---

## Kurulum (Windows PowerShell)

1. Depoyu bilgisayarınıza klonlayın veya ZIP olarak indirin:
   ```powershell
   git clone https://github.com/senolsn/Antigravity-Themes.git
   cd Antigravity-Themes
   ```

2. İstediğiniz tema klasörünü (veya her ikisini) Antigravity eklenti dizinine kopyalayın:
   ```powershell
   Copy-Item -Path ".\amsterdam-night-theme" -Destination "$env:USERPROFILE\.gemini\config\plugins\amsterdam-night-theme" -Recurse -Force
   Copy-Item -Path ".\kyoto-rain-theme" -Destination "$env:USERPROFILE\.gemini\config\plugins\kyoto-rain-theme" -Recurse -Force
   ```

3. Antigravity uygulamasında **Settings > Appearance > Preset** (veya **Plugins > Themes**) menüsüne gidip **Amsterdam Gece Kanalı** veya **Kyoto Yağmurlu Gece** temasını seçin.

---

## Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.

---

<a id="english"></a>

# Antigravity City Themes — Amsterdam & Kyoto

[Türkçe](#antigravity-city-themes--amsterdam--kyoto) | **English**

A curated collection of two atmospheric dark UI theme plugins for Antigravity: **Amsterdam Midnight Canal** and **Kyoto Midnight Rain**.

---

## Themes

### 1. Amsterdam Midnight Canal (`amsterdam-night-theme`)

Inspired by rainy midnight canals in Amsterdam, featuring warm streetlamp amber accents, soft brick-tulip highlights, and atmospheric night wallpapers.

| Token | Hex |
| :--- | :--- |
| `background` | `#0D1119` |
| `foreground` | `#EDE8DF` |
| `primary` | `#E8A64A` |
| `codeForeground` | `#F0B6A8` |
| `card` | `#151B26` |
| `link` | `#F4BE6E` |

### 2. Kyoto Midnight Rain (`kyoto-rain-theme`)

Inspired by midnight temples in Kyoto, combining warm amber lantern accents, soft sakura hues, and rainy night wallpapers with an animated SVG chat column overlay.

| Token | Hex |
| :--- | :--- |
| `background` | `#0E1117` |
| `foreground` | `#ECE7DF` |
| `primary` | `#E8A44C` |
| `codeForeground` | `#F2B8C6` |
| `card` | `#161B24` |
| `link` | `#F4BA6A` |

---

## Installation

### Windows (PowerShell)

```powershell
git clone https://github.com/senolsn/Antigravity-Themes.git
cd Antigravity-Themes
Copy-Item -Path ".\amsterdam-night-theme" -Destination "$env:USERPROFILE\.gemini\config\plugins\amsterdam-night-theme" -Recurse -Force
Copy-Item -Path ".\kyoto-rain-theme" -Destination "$env:USERPROFILE\.gemini\config\plugins\kyoto-rain-theme" -Recurse -Force
```

### macOS / Linux

```bash
git clone https://github.com/senolsn/Antigravity-Themes.git
cd Antigravity-Themes
cp -r ./amsterdam-night-theme ~/.gemini/config/plugins/
cp -r ./kyoto-rain-theme ~/.gemini/config/plugins/
```

Then open **Settings > Appearance > Preset** (or **Plugins > Themes**) in Antigravity and apply **Amsterdam Gece Kanalı** or **Kyoto Yağmurlu Gece**.

---

## License

Licensed under the [MIT License](LICENSE).
