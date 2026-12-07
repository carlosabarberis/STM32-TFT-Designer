# TFT Designer V2.50 — for STM32 and ESP32

**A visual UI design tool for SPI color TFT displays on STM32 and ESP32.**

by Carlos Barberis · Bartek Technologies | © 2026 Carlos Barberis. All rights reserved.

![TFT Designer output on ILI9341 displays](TFT-ScreenShots/V2.50_hardware.jpg)

## Download

Get the latest installers and the user manual from the **[Releases page](https://github.com/carlosabarberis/STM32-TFT-Designer/releases/latest)**:

- **Windows:** `STM32_TFT_Designer_SetUp_V2_50.exe`
- **macOS:** `TFT_Designer_V2_50.dmg` (signed and notarized)
- **User manual:** `TFT_Designer_User_Manual_V2_50.pdf`

The free Lite version is fully working. Pro is a one-time purchase: [Gumroad](https://carlosbarberis49.gumroad.com) · [bartek.com](https://www.bartek.com/products.html)

## What It Does

Design multi-screen graphical interfaces by placing widgets on a canvas and editing their properties. Save the design as a JSON project, then export it for your firmware target. Use the generated C files in STM32CubeIDE or open the generated ESP32 sketch in Arduino IDE. Your application handles board initialization where required and connects UI events to hardware.

## New in V2.50 — Numeric Keypads

![The three keypad layouts: 4x4, 3x5 and 3x4](TFT-ScreenShots/V2.50_keypads.jpg)

Add a **Numeric Keypad** for voltage setpoints, PWM duty, timer intervals, and other numeric settings.

| Layout | Entry | Generated commit argument |
|---|---|---|
| **4×4** | Decimal and signed entry, with DEL and CLR | `double *` |
| **3×5** | Decimal and signed entry, with DEL | `double *` |
| **3×4** | Nonnegative whole numbers | `uint32_t *` |

All three layouts support **Permanent** and **Modal** modes on STM32 and ESP32. A permanent keypad stays visible on its screen. For a modal keypad, set a regular button’s **Action** to **Open Keypad** and its **Action Target** to the keypad on that screen. ENTER accepts a valid value. ESC cancels the edit. A modal keypad closes after a valid ENTER or ESC.

Set a unique widget name, entry range, initial value, and unit. For decimal layouts, set the number of decimal places. For 3×4, the range and initial fields display whole numbers. The unit is a label. Firmware handles scaling to DAC codes, PWM compare counts, or other application values.

To use separate DAC and PWM setpoints, add two modal keypads and give each its own launcher. After touch processing, read each accepted value through its generated `UI_Take_<name>_committed()` function. For code written against an earlier keypad export, regenerate both UI files and change any 3×4 commit receiver from `double` to `uint32_t`.

## Professional Instrument Widgets

| Instrument | Description |
|---|---|
| **Linear Panel Meter** | Horizontal or vertical graduated scale with moving pointer and numeric readout |
| **Segmented Bar Meter** | Configurable segments, gap, solid or dot fill, and three threshold-based color bands |
| **Analog Panel Meter** | Needle-over-arc meter with colored bands, graduations, and numeric readout |
| **Magnetic Compass** | Heading indicator with cardinal markings, needle, and configurable readout |

The MCU renders these instruments. Bind them to firmware variables for live updates using the generated setters or `UI_UpdateLiveData()`, as applicable. Lite can preview them on the canvas. Instrument export requires Pro.

## Display and Touch Setup

| Display preset | Logical size before rotation |
|---|---|
| ILI9341 | 320×240 |
| ST7796 | 480×320 |
| ILI9488 | 480×320 |
| ST7789 | 240×240, 240×320, 240×280 |
| ST7735 | 128×160, 160×128, 160×80 |

These are Designer presets. Use a driver and pin configuration that match the controller and board. STM32 touch integration depends on the board’s FT6336U or XPT2046 setup. The supplied ESP32 starter workflow uses TFT_eSPI and includes an ILI9488/FT6336U example. Check display rotation and touch alignment on the target board. At the default keypad gap, a 3×5 keypad requires at least 264 logical pixels of height.

## Widget Types

Buttons, momentary buttons, checkboxes, radio buttons, text labels, dynamic text, progress bars, sliders, plots and graphs, linear panel meters, segmented bar meters, analog panel meters, magnetic compass, numeric keypads, rectangles, circles and ellipses, lines, and RGB565 images and logos.

## Key Features

- Visual canvas with drag, resize, copy, paste, and duplicate.
- Live widget properties and generated C preview.
- Alignment and distribution tools, AutoFit, Fit All, and off-screen widget detection.
- JPEG, BMP, and PNG import as embedded RGB565 data.
- Target-specific exports with version and generation information.
- Windows and macOS desktop builds, including Apple Silicon.
- One-time Pro purchase.

## Lite vs. Pro

| Feature | Lite | Pro |
|---|---|---|
| Widget placement and preview, including instruments | Yes | Yes |
| Display presets and layout tools | Yes | Yes |
| Code export | Yes | Yes |
| Professional instrument export | — | Yes |
| Project screens | Logo/main screen plus one project screen | Additional screens |

## Getting Started

1. Install the Designer for your platform. On Windows, run the installer. On macOS, open the DMG and drag the app to Applications. The DMG also contains a **TFT-Designer V2.50 Files** folder with the drivers, runtime source and examples; copy it wherever you keep your projects.
2. Select **STM32** or **ESP32**, then set the display and rotation.
3. Place widgets, set their properties, and save the project JSON.
4. Choose **File → Export ui_screens.c/.h** and select the export folder.
5. Follow the integration workflow for your target.

### STM32CubeIDE

| Destination | Files from the export |
|---|---|
| `Core/Src` | `ui_screens.c`, plus `ui_images.c` for a project with images and `tft_keypad.c` for a project with keypads |
| `Core/Inc` | `ui_screens.h`, `ui_display_config.h`, plus `ui_images.h` for a project with images and `tft_keypad.h` for a project with keypads |

Use the matching graphics runtime and board drivers. Include `tft_instruments.c/.h` for instrument widgets. Keep your CubeMX initialization and application code, then build the firmware in CubeIDE. The ILI9341 all-widgets application example (`FunctionalCodeExamples/main_example_all_widgets_ILI9341_V2.50.c`, installed with the Designer) illustrates how to integrate generated UI calls into an existing project.

### ESP32 Arduino

Open the exported `.ino` from its sketch folder and keep the matching `src` folder beside it. This folder contains the generated UI and exported runtime. Configure TFT_eSPI for your display and check the sketch’s touch settings against your wiring.

When re-exporting into a sketch folder with custom application code, choose **Keep Existing Sketch** when prompted. Check the sketch’s commit handlers if keypad names or layouts changed.

See the [User Manual V2.50](TFT_Designer_User_Manual_V2_50.pdf) for detailed keypad setup, a dual DAC/PWM example, and troubleshooting.

## Pro Licensing

Purchase a Pro license on [Gumroad](https://carlosbarberis49.gumroad.com) or at [bartek.com](https://www.bartek.com/products.html).

To activate Pro, choose **License → Enter License Key...**, enter your registered email and license key, and click **OK**.

## Also Available

STM32 OLED Designer 128×64 is the companion tool for SSD1306, SSD1309, and SH1106 monochrome I²C OLED displays. [STM32 OLED Designer](https://github.com/carlosabarberis/STM32-OLED-Designer)

## Previous Versions

V1.50 and V1.40 remain available on the [Releases page](https://github.com/carlosabarberis/STM32-TFT-Designer/releases). Their notes and manuals are in this repository: [README V1.50](README_TFT_Designer_V1_50.md), [User Manual V1.50](STM32_TFT_Designer_User_Manual_V1_50.pdf), [README V1.40](README_TFT_Designer.md), [User Manual V1.40](STM32_TFT_Designer_User_Manual_V1_40_LitePro.pdf). V2.50 installs side by side with V1.50 on Windows.

## Contact

For questions, licensing, or support, email **carlos@bartek.com**. Video walkthroughs: [YouTube — Carlos the Circuit Guy](https://www.youtube.com/@CarlostheCircuitGuy)

*TFT Designer is an independent product. STM32 and STM32CubeIDE are trademarks of STMicroelectronics. ESP32 is a trademark of Espressif Systems.*
