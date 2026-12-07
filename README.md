<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.github.io/en/games/dawn-of-war-4/)

# Warhammer 40,000: Dawn of War IV - Imperium Cogitator v2.3.1 & Cheat Engine Table (.CT)

Single-player battlefield overlay and sandbox tool (`winhttp.dll`) verified on Hotfix 1.0.3 (`7015.119086`), plus a standalone Cheat Engine table (`.CT`). Open with `F1`, `F2`, `Insert`, or gamepad `L3 + R3` (`Alt+0` resets all active options). If the game runs in Exclusive Fullscreen, pressing `F1` automatically switches it to Borderless Window so the overlay renders cleanly. All builds and updates are open to everyone; support on [Boosty](https://boosty.to/cd_tixo) is completely voluntary.

**[Video demo, screenshots & download on the Showcase](https://neoru-droid.github.io/en/games/dawn-of-war-4/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest) · Optional support & patch alerts: [Boosty](https://boosty.to/cd_tixo/posts/87d2e320-f915-4a81-8a54-4648a2ed4ea5)

Included packages:
- **English (`DawnOfWar4-Cogitator-v2.3.1.zip`)**: English-only build.
- **Bilingual (`DawnOfWar4-Cogitator-RU-v2.3.1.zip`)**: Russian and English build with language switch.
- **Cheat Engine Table (`DawnOfWar4_RU_v1.4.1.CT`)**: standalone AOB scripts for Cheat Engine `7.5+`.

![Imperium Cogitator v2.3.1 over a live battlefield](docs/screenshots/v20_battle_en.png)

## Features

- **Resources & Army**: add `+2,500` Requisition, `+2,500` Power, `+100` Command Points, and `+1,000` Necron Dominion / Waaagh!, auto-refill resources, raise army cap (`+50 / +100 / 9999`), increase army rank by `+1`, and capture all map points.
- **Combat, Balance & AI**: full-squad god mode (keeps every model alive while recruitment keeps working), replenish squads to 100%, revive heroes, army damage and armor multipliers (`1.0x` to `10.0x`), one-hit kill, instant build and recruit, no ability or stratagem cooldowns, reveal fog of war, freeze enemy AI, and AI vs AI spectator mode (inherits the match AI difficulty from `VeryEasy` to `VeryHard`).
- **Drop Bay & Camera**: strike force presets for Space Marines, Necrons, Orks, and Mechanicus, searchable squad spawner across 5 factions (`x1 / x3 / x5` waves), teleport and convert squad, tactical camera zoom up to `3.0x` and FOV `45..85`, free look, no map bounds, hide HUD and photo mode, battle speed (`0.25x..4x`), save backup, and Army Painter root unlock.
- **Faction Frames**: Imperium Forged Reliquary and Necron Tomb Monolith switch automatically to match your faction in battle.
- **v2.3 Update**: fixed Necron campaign crashes (stopped Instant Build from interfering with Necron Reanimation, switched resource auto-refill to safe command queue without touching ignored resources or Dominion cap, and removed shared combat buffer races), eliminated post-mission Continue / cutscene / mission-transition crashes (all active options now reset cleanly on battle end, camera profile restores without stacking, and save/load guards cover queued save requests), and kept `F1` working reliably after cutscenes and alt-tabs.

## Screenshots

| Imperium Reliquary (Battlefield) | Necron Tomb Monolith (Auto-Skin) |
| :---: | :---: |
| ![Imperium Reliquary overlay in battle](docs/screenshots/v20_battle_en.png) | ![Necron Tomb Monolith auto-skin in battle](docs/screenshots/v20_necron_en.png) |

| Drop Bay Squad Spawner | Tactical Camera 3.0x & Steam Deck 80% |
| :---: | :---: |
| ![Drop Bay squad spawner across 5 factions](docs/screenshots/v20_dropbay_en.png) | ![Tactical camera and Steam Deck 80% scale](docs/screenshots/v20_deck80_en.png) |

## Install

### Windows
1. Close the game.
2. Download `DawnOfWar4-Cogitator-v2.3.1.zip` (English) or `DawnOfWar4-Cogitator-RU-v2.3.1.zip` (Russian and English) from [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest).
3. Extract `DawnOfWar4\winhttp.dll` next to `DawnOfWar4.exe`.
4. Launch single-player and press `F1`, `F2`, `Insert`, or gamepad `L3 + R3` (`Alt+0` resets all options). Note: Exclusive Fullscreen switches to Borderless automatically on the first `F1` press (or set Borderless Window in Video settings).

### Steam Deck / Linux (Proton)
1. Unpack the archive and run `sh install-steamdeck.sh`.
2. Add to Steam Launch Options:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

### Uninstall
Delete `winhttp.dll` from the `DawnOfWar4` folder. Original game files remain untouched.

### Cheat Engine Table
Open `DawnOfWar4_RU_v1.4.1.CT` in Cheat Engine `7.5+`, attach to `DawnOfWar4.exe` while unpaused, and enable scripts one by one.

## VirusTotal & SHA-256

| File | Result | SHA-256 | Report |
| :--- | :---: | :--- | :--- |
| `DawnOfWar4-Cogitator-v2.3.1.zip` (English) | 0 / 59 | `7cdafe3b693db5d1340cebca97411c510c5a6d01776ad6250ecb40485fd749ca` | [Open](https://www.virustotal.com/gui/file/7cdafe3b693db5d1340cebca97411c510c5a6d01776ad6250ecb40485fd749ca) |
| `DawnOfWar4-Cogitator-RU-v2.3.1.zip` (Bilingual) | 0 / 67 | `0f4cf58b535cdb1950e98196e23257433004ee360bca51f4858935b1bc78c14f` | [Open](https://www.virustotal.com/gui/file/0f4cf58b535cdb1950e98196e23257433004ee360bca51f4858935b1bc78c14f) |
| `DawnOfWar4_RU_v1.4.1.CT` | 0 / 61 | `ae8f9be6b84eb6707b5f9568f37bf39140449795604949e8399aeda915aacd31` | [Open](https://www.virustotal.com/gui/file/ae8f9be6b84eb6707b5f9568f37bf39140449795604949e8399aeda915aacd31) |

## Links

- [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest)
- [Game page with demo video and screenshots](https://neoru-droid.github.io/en/games/dawn-of-war-4/)
- [Boosty (optional voluntary support)](https://boosty.to/cd_tixo)

Author: **neoru-droid**
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# Warhammer 40,000: Dawn of War IV - Когитатор Империума v2.3.1 и таблица Cheat Engine (.CT)

Сделал боевой когитатор и песочницу (`winhttp.dll`) для одиночной кампании и схваток (проверено на патче `7015.119086`, Hotfix 1.0.3), плюс отдельную таблицу Cheat Engine. Открывается по `F1`, `F2`, `Insert` или `L3 + R3` на геймпаде (`Alt+0` сбрасывает все включённые пункты). Если игра запущена в эксклюзивном полном экране, при первом нажатии `F1` она сама переключится в режим «Окно без рамки», чтобы оверлей был виден поверх игры. Все сборки и обновления открыты сразу для всех, поддержка на [Boosty](https://boosty.to/cd_tixo) полностью добровольная.

**[Видео-демо, скриншоты и файлы на витрине](https://neoru-droid.github.io/games/dawn-of-war-4/)**

Зеркало: [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/87d2e320-f915-4a81-8a54-4648a2ed4ea5) · [Telegram @neoru_droid](https://t.me/neoru_droid)

![Когитатор Империума v2.3.1 в бою](docs/screenshots/v20_battle_ru.png)

## Что умеет Когитатор

- **Ресурсы и армия:** `+2 500` Влияния, `+2 500` Энергии, `+100` Очков командования, `+1 000` Господства Некронов / Waaagh!, автопополнение ресурсов, расширение лимита армии (`+50 / +100 / 9999`), повышение ранга армии на `+1` и захват всех точек карты.
- **Бой, баланс и ИИ:** бессмертие всего отряда (живы все бойцы и найм не ломается), пополнение отрядов до 100%, воскрешение героев, множители урона и брони (`1.0x..10.0x`), убийство с удара, мгновенная стройка и найм, отсутствие перезарядки умений и стратагем, снятие тумана войны, заморозка вражеского ИИ и режим зрителя «ИИ против ИИ» (подхватывает сложность боя от Очень лёгкой до Очень высокой).
- **Десант и камера:** готовые ударные группы для Космодесанта, Некронов, Орков и Механикус, каталог отрядов 5 фракций с волнами `x1 / x3 / x5`, телепорт и перехват отрядов, тактическая камера `3.0x` и FOV `45..85`, свободный наклон, снятие границ карты, скрытие HUD и фоторежим, скорость боя `0.25x..4x`, бэкап сейвов и разблокировка корня схем орденов.
- **Фракционные рамы:** Когитатор Империума и Обелиск Некронов переключаются сами под твою фракцию в бою.
- **Что поправлено в v2.3.1:** добавил автопереключение из эксклюзивного полного экрана в «Окно без рамки» при первом нажатии `F1`, перевёл бессмертие `Alt+7` на нативный бафф без отключения агра вражеского ИИ (враги продолжают атаковать, урон гасится, все бойцы живы) и убрал микрофризы в бою за счёт общего кэша юнитов за тик и троттлинга циклов.
- **Таблица Cheat Engine (`DawnOfWar4_RU_v1.4.1.CT`):** Влияние, Энергия, Господство Некронов, Очки командования, автопополнение, лимит армии (`+100` / `9999`), бессмертие (работает на любой фракции и слоте), убийство с удара, мгновенный найм, быстрая постройка зданий, камера `2.0x` и скорость `2x`.

## Скриншоты

| Когитатор Империума (Бой) | Обелиск Некронов (Авто-тема) |
| :---: | :---: |
| ![Когитатор Империума - вкладка боя](docs/screenshots/v20_battle_ru.png) | ![Обелиск Некронов в бою](docs/screenshots/v20_necron_ru.png) |

| Десант (ударные группы) | Каталог отрядов 5 фракций |
| :---: | :---: |
| ![Десант - ударные группы](docs/screenshots/v20_dropbay_ru.png) | ![Каталог отрядов с поиском](docs/screenshots/v20_catalog_ru.png) |

| Тактическая камера 3.0x и фоторежим | Таблица Cheat Engine v1.4.1 |
| :---: | :---: |
| ![Тактическая камера 3.0x](docs/screenshots/v20_camera_ru.png) | ![Таблица Cheat Engine v1.4.1 в работе](docs/screenshots/ce_live.png) |

## Установка и удаление

### Windows
1. Закрой игру.
2. Скачай `DawnOfWar4-Cogitator-RU-v2.3.1.zip` из [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest).
3. Распакуй `DawnOfWar4\winhttp.dll` рядом с `DawnOfWar4.exe`.
4. Запусти одиночную игру и нажми `F1` (`Alt+0` откатывает настройки). Если игра стоит в полноэкранном режиме, при первом нажатии `F1` она сама перейдёт в «Окно без рамки» (либо сразу поставь «Окно без рамки» в настройках графики).

### Steam Deck / Linux (Proton)
1. Распакуй архив и выполни `sh install-steamdeck.sh`.
2. Добавь в параметры запуска Steam:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

### Удаление
Удали `winhttp.dll` из папки `DawnOfWar4`. Файлы самой игры не меняются.

### Таблица Cheat Engine
Открой `DawnOfWar4_RU_v1.4.1.CT` в Cheat Engine `7.5+`, выбери процесс `DawnOfWar4.exe` (игра не на паузе) и включай скрипты по одному.

## Ссылки

- [Скачать в GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest)
- [Страница игры с видео-демо и скриншотами](https://neoru-droid.github.io/games/dawn-of-war-4/)
- [Telegram @neoru_droid - обновления и фиксы под патчи](https://t.me/neoru_droid)
- [Поддержать проект на Boosty (добровольно)](https://boosty.to/cd_tixo)

Автор: **neoru-droid**
