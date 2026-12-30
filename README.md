# Pocket AI Voice Assistant 4.0

A little robot from the future that lives on your desk.

BIPS is not just a gadget — it's a little friend you actually want to talk to.
Press the button and speak: it answers with a voice, thinks with free AI models,
remembers what you tell it, and shows its mood on a color screen. Put it on
your desk and watch colleagues stop by, touch it, ask questions, and smile.

No subscription needed. No "upgrade to premium" popups. Connects to
Wi-Fi once and forgets about it. Remembers up to 10 networks, so you can take
it outside on a mobile hotspot. Choose a voice, set a personality — make it
yours.

The case comes in any color — 40+ ready on the shelf, or whatever fits the
person. There is a slim version too: 15 mm thin. Small enough to disappear on a
desk.

---

## What's New in 4.0

Compared to [v1](https://github.com/Vitalymt/Pocket-AI-Voice-Assistant),
[v2](https://github.com/Vitalymt/Pocket-AI-Voice-Assistant-2.0) and
[v3](https://github.com/Vitalymt/Pocket-AI-Voice-Assistant-3.0):

- **Color screen** — 1.54" LCD 240x240 with a face that shows mood (was 1.3" monochrome OLED)
- **Three buttons on top** — volume, talk, volume (v3 had no physical buttons at all)
- **USB-C charging** — any cable, charges while switched off (v3 used magnetic pogo pins)
- **Big battery** — 1800 mAh, about three days of moderate use
- **Slim version** — 15 mm thin, 600 mAh
- **Internet search** — Firecrawl, searches the internet and answers with voice
- **Any color case** — 40+ on the shelf, any color on request
- **Kids mode** — filtered answers

## Specs

- **Brain:** ESP32-S3
- **Board:** LC-S3 WiFi 1.54 TFT
- **Display:** 1.54" LCD, 240x240, color, SPI
- **Audio:** I2S, 1W speaker + microphone
- **Body:** 43x43x23 mm (slim: 15 mm)
- **Battery:** 1800 mAh (slim: 600 mAh)
- **Charging:** USB-C
- **Buttons:** 3 on top — volume down, talk, volume up + power switch
- **Wi-Fi:** 802.11 b/g/n
- **Language:** Russian

## How it works

1. **Press** — press the middle button, the face shows it is listening
2. **Speak** — ask anything
3. **Think** — speech goes to the cloud, AI processes it
4. **Respond** — voice comes out and the face reacts
5. **Search** — ask it to look something up and it tells you what it found
6. **Off** — flip the switch when you are done

## Pinout

```
Display 1.54" LCD (SPI):
DC   → GPIO10
CS   → GPIO13
CLK  → GPIO14
MOSI → GPIO15
RST  → GPIO16
Backlight → GPIO21

Audio (I2S + codec over I2C):
MCLK → GPIO5
WS   → GPIO2
BCLK → GPIO4
DIN  → GPIO3
DOUT → GPIO1
PA enable → GPIO8
Codec SDA → GPIO7
Codec SCL → GPIO6

Buttons:
BOOT (talk) → GPIO0
VOL+ → GPIO40
VOL- → GPIO39

LED: GPIO46

Free expansion pins:
GPIO11, GPIO12, GPIO17 (relay LED), GPIO18, 5V, GND
```

## Firmware

The firmware is based on [Xiaozhi ESP32](https://github.com/78/xiaozhi-esp32) —
an open-source platform for building AI voice assistants on ESP32 hardware.
Without Xiaozhi, the device would not function.

### OTA updates

The device checks for updates on every boot:

```
Boot → downloads ota.json → compares version → if newer → updates
```

## Gallery

<img src="assets/bips-v4.jpg" width="100%"/>

*The face shows mood, time, Wi-Fi and battery at a glance*

<img src="assets/bips-v4-map.jpg" width="100%"/>

*What's where: three buttons on top, power switch and Type-C on the side*

<img src="assets/bips-v4-gallery-2.jpg" width="49%"/> <img src="assets/bips-v4-gallery-3.jpg" width="49%"/>

*Other colors on the shelf — 40+ ready, custom on request*

## Generations

- [v1](https://github.com/Vitalymt/Pocket-AI-Voice-Assistant) — first generation, 0.96" OLED, dual USB-C, physical toggle switch
- [v2](https://github.com/Vitalymt/Pocket-AI-Voice-Assistant-2.0) — transparent case, touch button, 4 LED battery indicator
- [v3](https://github.com/Vitalymt/Pocket-AI-Voice-Assistant-3.0) — 1.3" OLED, magnetic charging, zero physical buttons
- **v4** — you are here. Color 1.54" LCD, three buttons, USB-C, 1800 mAh

## Links

- [Xiaozhi ESP32](https://github.com/78/xiaozhi-esp32) — base firmware (open-source)
- [ESP-IDF](https://github.com/espressif/esp-idf) — build framework

## Contact

- Telegram: [@hitdata](https://t.me/hitdata)

## License

Docs, photos, branding: © Vitaly Mitrofanov. All rights reserved.

The firmware runs on Xiaozhi ESP32 (MIT) and stays open — anyone can
rebuild this device from off-the-shelf parts.
