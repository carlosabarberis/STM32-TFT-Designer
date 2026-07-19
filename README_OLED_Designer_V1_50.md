# STM32 OLED Designer 128×64 V1.5.0

**A visual UI design tool for 128×64 monochrome OLED displays on STM32 microcontrollers — designed for STM32CubeIDE projects.**

by Carlos Barberis | © 2026 Carlos Barberis. All rights reserved.

---

## What It Does

STM32 OLED Designer lets you build multi-screen graphical user interfaces for 128×64 I²C OLED displays visually, then exports ready-to-compile C code that drops directly into your STM32CubeIDE project. Design your screens, export, flash — no hand-coding pixel coordinates or repetitive draw calls.

Built specifically for **STM32 microcontrollers + STM32CubeIDE** using the accompanying `ssd1309` / `oled_gfx` / `oled_widgets` / `oled_plot` driver layer written for STM32 HAL.

---

## Supported Controllers

| Controller | Notes |
|---|---|
| SSD1306 | Default, most widely available 128×64 I²C OLED module |
| SSD1309 | Compatible command set, works with same driver |
| SH1106 | 132 internal columns; 2-pixel column offset applied automatically |

Controller selection is a compile-time define in your CubeIDE project — not a setting in the designer. All three controllers share the same generated code.

---

## Widget Types

Text Labels · Dynamic Text / Label Value (live readouts with no-flicker incremental updates) · Progress Bar / Bar Meter (horizontal or vertical) · **Segmented Bar Meter** *(new in V1.5.0)* · **Linear Analog Meter** *(new in V1.5.0 — ruler-style pointer with tick divisions and digital readout)* · Plot / Mini Scrolling Graph · Rectangle / Frame · Circle / Ellipse · Horizontal Line · Vertical Line · Import Image (1-bit bitmap)

---

## Key Features

- **Visual 128×64 monochrome canvas** — what you see is what appears on the physical OLED
- **View Options overlays** — toggle Widget Bounds, Update Areas, Grid, and Column Guides to aid layout without affecting generated code
- **No-flicker live updates** — Dynamic Text and Bar Meter widgets update only their own region, not the full screen
- **Analog instrument widgets** *(new in V1.5.0)* — Segmented Bar Meter and Linear Analog Meter, both freely designed and previewed in Lite mode, export requires Pro
- **Multi-screen projects** — design as many screens as your project needs (Pro)
- **Edit menu** — copy, paste, duplicate widgets with keyboard shortcuts
- **Layout tools** — AutoFit, Smart Fit Screen, Fit All, Find Off-Screen, Center Text in Rectangle, Duplicate
- **C code export** — `ui_oled_screens.c/.h` ready to drop into `Core/Src` and `Core/Inc`
- **Runs on Windows and macOS** (including Apple Silicon)
- **One-time purchase** — no subscription, no annual renewal

---

## Lite vs. Pro

| | Lite (Free) | Pro |
|---|---|---|
| All widget types — design & preview | ✅ | ✅ |
| Standard widget C code export | ✅ | ✅ |
| Segmented Bar Meter / Linear Analog Meter — design & preview | ✅ | ✅ |
| Segmented Bar Meter / Linear Analog Meter — C code export | ❌ | ✅ |
| All layout tools | ✅ | ✅ |
| Edit menu (copy/paste/duplicate) | ✅ | ✅ |
| Number of project screens | 1 | Unlimited |
| **Price** | **Free** | **$35.00** |

The Lite version is a fully functional tool for single-screen projects and evaluation. The two analog meter widgets introduced in V1.5.0 can be added, configured, and previewed in Lite with no restriction — only exporting `ui_oled_screens.c/.h` for a project that contains one of them requires a Pro license. Check **License → License Status** at any time to see your current mode.

---

## Screenshots

### Designer Canvas — STM32 OLED Designer V1.5.0

The designer running on macOS in Pro mode, showing the File / License / Help / Edit menu bar, the Project / Add Widgets panel with the Segmented Bar Meter and Linear Analog Meter buttons, and the Properties / Code panel with the full set of meter properties.

### Running on Real Hardware

Five screens from the same project running on an STM32F4xx board driving a 2.4" SSD1309 I²C OLED module: splash logo, live measurements (ADC/voltage/current), widget demo (progress bars, circles), and two scrolling ADC plot screens.

### Analog Meter Widgets in Action *(new in V1.5.0)*

Segmented Bar Meter and Linear Analog Meter widgets exported and running on the same STM32F4xx / SSD1309 hardware: a horizontal Linear Analog Meter with Min-Max scale labels and a digital readout, a vertical Linear Analog Meter, a Segmented Bar Meter paired with a vertical meter on one screen, two stacked horizontal meters bound to raw counts and scaled voltage, and a Segmented Bar Meter mixed with a standard Progress Bar. See the full **User Manual** for all five photos.

---

## Getting Started

1. **Download** the installer for your platform from the link below
2. **Install** — Windows: run the Inno Setup installer · macOS: open the .dmg and drag to Applications
3. **Try Lite** — starts in Lite mode immediately, no registration required
4. **Design** — add widgets, configure properties, arrange screens
5. **Export** — File → Export ui_oled_screens.c/.h
6. **Integrate** — copy the generated files and the driver layer into your STM32CubeIDE project

See the full **[User Manual](STM32%20OLED%20Designer%20128x64%20-%20User%20Manual%20V1.5.0.pdf)** for complete integration instructions, the main.c usage example, widget-by-widget property reference, and troubleshooting.

---

## Download

**[➜ Download on Gumroad](https://gumroad.com/bartektechnologies)**  
*(Lite: free · Pro: $35.00 · Bundle with TFT Designer: $75.00)*

---

## Upgrading to Pro

Purchase a Pro license key at the link above. Once you have your key:

1. Open the application → **License → Enter License Key...**
2. Enter your registered email and license key
3. Click OK — Pro mode activates immediately, no restart needed

---

## Also Available

**[STM32 TFT Designer](https://github.com/bartektechnologies/STM32-TFT-Designer)** — the companion tool for ILI9341, ST7796, ST7789, and ST7735 color SPI TFT displays with resistive and capacitive touch support. ($49.00 · Bundle both for $75.00)

---

## Contact

Questions, license purchases, or support: **carlos@bartek.com**

---

*STM32 OLED Designer is not affiliated with or endorsed by STMicroelectronics. STM32 and STM32CubeIDE are trademarks of STMicroelectronics.*
