[![中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3%20%E4%B8%AD%E6%96%87%E7%89%88-%E7%82%B9%E8%BF%99%E9%87%8C-red?style=for-the-badge)](README_CN.md) [![English](https://img.shields.io/badge/EN-English-blue?style=for-the-badge)](README.md)

# BMW NBT Wireless CarPlay — Complete Open-Source Solution

**Bring modern-car CarPlay experience to 2013–2016 BMWs.**

Unlock with the key fob and the head unit quietly gets ready; sit down, press START, and navigation, music and phone are already waiting on the screen. Your iPhone connects the moment you get in — console knob, steering-wheel buttons and the instrument cluster all in sync, just like the car should have shipped from the factory.

For: BMW F-chassis original NBT head units (5-series F18, 3-series F30, X5 F15, etc., 2013–2016). Car-verified, with full tutorials in Chinese and English.

## Two projects, one solution

### 1️⃣ [nbt-carplay-headunit-cn](https://github.com/qq80782636/nbt-carplay-headunit-cn) — Head unit: wired CarPlay, enhanced

The CarPlay core flashed into the head unit (plug in your iPhone and go; pair it with the wireless bridge below to go wireless), deeply customized on top of the upstream project:

- **Chinese navigation on the instrument cluster** — road names finally readable, no more garbled text
- **Fully localized UI** — menus, volume popups, settings pages all translated
- **Custom key mapping** — long-press for home screen, voice button wakes Siri instantly, phone button jumps to recent calls
- **Stubborn bugs fixed** — reverse-camera crashes, audio crackle, volume jumps, each verified on a real car
- One-click installer + beginner-friendly tutorials; three-minute upgrade if you've flashed upstream before

### 2️⃣ [nbt-carplay-wireless-bridge](https://github.com/qq80782636/nbt-carplay-wireless-bridge) — Wireless bridge: cut the cable

**Connected before you even pull your phone out.**

The board powers up the instant you unlock the car; by the time you sit down and press START, CarPlay is already waiting on the screen. No cable, no manual tapping — exactly like factory wireless CarPlay.

- A small dev board (Radxa ZERO 3W) + TF card, flash the image and go; hides invisibly in the armrest or behind the head unit
- **Cold boot ready in ~10 seconds — faster than the head unit itself**; full audio quality with zero added latency
- Bilingual tutorials, one-click writer tool for Windows 7–11

## Car-verified

Daily-driven on a 2017 BMW 5-series (F18) since December 2026: every key mapping and every fix verified repeatedly in real-world use — no paper engineering.

## Credits

Standing on giants' shoulders: [valinet](https://github.com/valinet/nbt-android-auto) did virtually all core work of the original project, and [JayJay3071](https://github.com/JayJay3071/nbt-android-auto) built the integration and installer. This project is the enhanced fork.

---

**If it helps, drop a Star and share it with friends driving older BMWs. Tips welcome: [ko-fi.com/80782636](https://ko-fi.com/80782636)**
