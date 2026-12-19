# 🎛️ NES PLAYER by MKLIUKANG1 v.1

![Главный экран](screenshots/MAIN.png)
![GM BANK](screenshots/Bank.png)
![ROM Export](screenshots/ROM.png)

**Чиптюн-плеер, MIDI-конвертер и экспортёр NES/Famicom — прямо в браузере.**

Один HTML-файл. Без установки, без сборки, без интернета. Открыл — работает.

[▶ Открыть в браузере](https://mkliukang1.github.io/NES_PLAYER_by_MKLIUKANG1/)

---

## ⚡ Возможности

### 🎵 MIDI → NES
- Загрузка **Standard MIDI File** (format 0/1, SMPTE, tempo-map)
- Автоматический анализ дорожек по ролям: **Мелодия / Бас / Пэд / 5B / Ударные**
- Пул голосов на канал, полифония 1–8, точный Note-Off по высоте
- Voice-stealing, Mute/Solo, транспонирование ±24, арпеджио (Maj/Min/Oct/5th)
- **Канал 10 = 3 источника одновременно:** DMC (бочка/томы) + Noise (снейр/хэты) + 5B (тарелки)

### 🎹 Банк GM 128 + 47
- **128 мелодических программ** в стиле FamiStudio
- **47 ударных клавиш** (35–81) с выбором источника: DMC / Noise / 5B
- Покадровые огибающие **VOL / ARP / PITCH / DUTY** (60/50 Гц) с лупом и релизом
- Рисование огибающих мышью/пальцем, пресеты (ADSR, Tremolo, Pluck, Sweep…)
- Редактор Wave RAM и FDS mod-table
- Экспорт/импорт банка в JSON, localStorage, применение на семейство/группу

### 🔊 Звуковые чипы
| Чип | Голоса |
|---|---|
| **2A03** | 2× Pulse, Triangle, Noise, DMC |
| **MMC5** | +2 Pulse |
| **VRC6** | +2 Pulse, +Saw |
| **VRC7** | +6 FM (OPLL) |
| **FDS** | +1 Wave + Mod |
| **Namco 163** | +1…8 Wave |
| **Sunsoft 5B** | +3 AY |

### 💾 Экспорт
- **.NES ROM** — NROM-256 / VRC6 (m24) / MMC5 (m5) / 5B (m69) / N163 (m19)
- **.NSF** — все 6 расширений через флаг $7B, DPCM от $C000
- **.WAV** — офлайн-рендер 44.1 кГц / стерео / 16-bit
- Огибающие разворачиваются в **покадровые записи регистров**
- VRC7 пишет custom-patch $00–$07 → тембр совпадает с живым звуком
- Проверка драйвера эмулятором 6502

### 🎛️ Живой контроль
- Pitch Bend ±2/±12/±24 st, вибрато, плотность нот
- NTSC 60 / PAL 50, размер буфера, число каналов N163
- Осциллоскоп + бары голосов, раскрашенные по чипам
- Drag & drop MIDI и JSON-банков

---

## 🚀 Как запустить

1. Скачайте `index.html` (или клонируйте репозиторий)
2. Откройте в **Chrome / Firefox / Edge**
3. Нажмите **«ЗВУК»** → **«ДЕМО»** или загрузите свой MIDI

> **Android:** открывайте через меню ⋮ → «Открыть в браузере». Просмотрщики файлов блокируют JavaScript.

---

## 📌 Ограничения v.1

- **.NES — один чип расширения на картридж** (ограничение железа). Остальные чипы доступны в .NSF.
- **VRC7 и FDS — только .NSF** (нет простого картриджного mapper-а).
- **Triangle без аппаратной громкости** — VOL-огибающая работает как гейт.
- Поток ROM/NSF ограничен ~16 КБ.
- В экспорт пакуются встроенные DPCM-сэмплы (kick/snare/tom/clap/rim).

---

## 🛠️ Технологии

- Чистый JavaScript, без зависимостей
- Web Audio API (ScriptProcessor + BufferSource fallback)
- Встроенный эмулятор 6502 для проверки драйвера
- Кириллица собирается в рантайме из ASCII-таблицы → файл работает в любой кодировке

---

## 📜 Лицензия
MIT License

Copyright (c) 2026 MKLIUKANG1

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 🏷️ Tags

`nes` `famicom` `chiptune` `midi` `nsf` `rom` `2a03` `vrc6` `vrc7` `fds` `mmc5` `namco163` `sunsoft5b` `famistudio` `web-audio` `6502` `chipmusic`
