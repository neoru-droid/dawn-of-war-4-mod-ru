<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.github.io/en/games/dawn-of-war-4/)

# Warhammer 40,000: Dawn of War IV - Imperium Cogitator v2.4 & Cheat Engine Table (.CT v2.1)

Single-player battlefield overlay and sandbox tool (`winhttp.dll`) updated for `7087.119646` (`2026_12_delivery_patch1`), plus standalone Lua-UI Cheat Engine tables (`.CT v2.1`). Open the overlay with `F1`, `F2`, `Insert`, or gamepad `L3 + R3` (`Alt+0` resets all active options). If the game runs in Exclusive Fullscreen, pressing `F1` automatically switches it to Borderless Window so the overlay renders cleanly. All builds and updates are open to everyone; support on [Boosty](https://boosty.to/cd_tixo) is completely voluntary.

**[Video demo, screenshots & download on the Showcase](https://neoru-droid.github.io/en/games/dawn-of-war-4/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest) · Optional support & patch alerts: [Boosty](https://boosty.to/cd_tixo/posts/87d2e320-f915-4a81-8a54-4648a2ed4ea5)

Included packages:
- **English (`DawnOfWar4-Cogitator-v2.4.zip`)**: English-only build.
- **Bilingual (`DawnOfWar4-Cogitator-RU-v2.4.zip`)**: Russian and English build with live language toggle.
- **Cheat Engine Table EN (`DawnOfWar4_v2.1.CT`) & RU (`DawnOfWar4_RU_v2.1.CT` / `DawnOfWar4-CheatTable-RU-v2.1.zip`)**: Lua-UI Auspicator tables with dual Imperium/Necron tactile skins and 74-squad Drop Bay for Cheat Engine `7.4+` / `7.5+` / `7.6+`.

![Imperium Cogitator v2.4 over a live battlefield](docs/screenshots/v20_battle_en.png)

## Features

- **Resources & Army**: add `+2,500` Requisition, `+2,500` Power, `+100` Command Points, and `+1,000` Necron Dominion / Waaagh!, auto-refill resources, raise army cap (`+50 / +100 / 9999`), increase army rank by `+1`, and capture all map points.
- **Combat, Balance & AI**: full-squad god mode (keeps every model alive while recruitment keeps working), replenish squads to 100%, revive heroes, army damage and armor multipliers (`1.0x` to `10.0x`), one-hit kill, instant build and recruit, no ability or stratagem cooldowns, reveal fog of war, freeze enemy AI, and AI vs AI spectator mode (inherits the match AI difficulty from `VeryEasy` to `VeryHard`).
- **Drop Bay & Camera**: strike force presets for Space Marines, Necrons, Orks, and Mechanicus, searchable squad spawner across 5 factions (`x1 / x3 / x5` waves), teleport and convert squad, tactical camera zoom up to `3.0x` and FOV `45..85`, free look, no map bounds, hide HUD and photo mode, battle speed (`0.25x..4x`), save backup, and Army Painter root unlock.
- **Faction Frames**: Imperium Forged Reliquary and Necron Tomb Monolith switch automatically to match your faction in battle.
- **v2.4 & .CT v2.1 Update (`7087.119646`)**: updated active unit selection reading to `LocalSelectionState` after the Steam patch so teleport and convert continue to work on selected squads, added direct Showcase and voluntary support buttons in the RU build's info tile, upgraded `.CT` to `v2.1` with dual embedded skins, Cheat Engine `7.4+` assembly fixes, DPI-safe UI text scaling, and Spawner coexistence while Battle Speed `2x` is active.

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
2. Download `DawnOfWar4-Cogitator-v2.4.zip` (English) or `DawnOfWar4-Cogitator-RU-v2.4.zip` (Russian and English) from [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest).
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

### Cheat Engine Table (.CT v2.1)
Open `DawnOfWar4_v2.1.CT` (English) or `DawnOfWar4_RU_v2.1.CT` (Russian) in Cheat Engine `7.4+`, attach to `DawnOfWar4.exe` while unpaused in single-player battle, and allow the table Lua script for the Auspicator control deck.

## VirusTotal & SHA-256

| File | Result | SHA-256 | Report |
| :--- | :---: | :--- | :--- |
| `DawnOfWar4-Cogitator-v2.4.zip` (English) | 0 / 67 | `cdc97938fc79e7f25aa4e3d7eb161541ba275f4fbd37ab9e38782a46ac3c6bae` | [Open](https://www.virustotal.com/gui/file/cdc97938fc79e7f25aa4e3d7eb161541ba275f4fbd37ab9e38782a46ac3c6bae) |
| `DawnOfWar4-Cogitator-RU-v2.4.zip` (Bilingual) | 0 / 67 | `15967148ae97b15a2ff0b53210749cd29bcbc1d1b8ccc4f1a7351707c3ba15b3` | [Open](https://www.virustotal.com/gui/file/15967148ae97b15a2ff0b53210749cd29bcbc1d1b8ccc4f1a7351707c3ba15b3) |
| `DawnOfWar4_RU_v2.1.CT` | 0 / 59 | `cdce1d9917f9529eea283f6f2d784b3727c9867f3434ced053c3ab20402d7e17` | [Open](https://www.virustotal.com/gui/file/cdce1d9917f9529eea283f6f2d784b3727c9867f3434ced053c3ab20402d7e17) |
| `DawnOfWar4_v2.1.CT` | 0 / 57 | `3509f3a8aa41a513d99d86c1aae3d4116e9b1723637b2f359fbb095ffae66feb` | [Open](https://www.virustotal.com/gui/file/3509f3a8aa41a513d99d86c1aae3d4116e9b1723637b2f359fbb095ffae66feb) |
| `DawnOfWar4-CheatTable-RU-v2.1.zip` | 0 / 64 | `4a0c36ed408297071ce3228b0b1c603438b249eccdb88ef0718300e50139ccef` | [Open](https://www.virustotal.com/gui/file/4a0c36ed408297071ce3228b0b1c603438b249eccdb88ef0718300e50139ccef) |

## Links

- [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest)
- [Game page with demo video and screenshots](https://neoru-droid.github.io/en/games/dawn-of-war-4/)
- [Boosty (optional voluntary support)](https://boosty.to/cd_tixo)

Author: **neoru-droid**
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# Warhammer 40,000: Dawn of War IV - Когитатор Империума v2.4 и таблица Cheat Engine (.CT v2.1)

Сделал боевой когитатор и песочницу (`winhttp.dll`) для одиночной кампании и схваток (обновлено под патч `7087.119646`), плюс отдельную таблицу Cheat Engine `.CT v2.1` с визуальным пультом Ауспикатора. Открывается по `F1`, `F2`, `Insert` или `L3 + R3` на геймпаде (`Alt+0` сбрасывает все включённые пункты). Если игра запущена в эксклюзивном полном экране, при первом нажатии `F1` она сама переключится в режим «Окно без рамки», чтобы оверлей был виден поверх игры. Все сборки и обновления открыты сразу для всех, поддержка на [Boosty](https://boosty.to/cd_tixo) полностью добровольная.

**[Видео-демо, скриншоты и файлы на витрине](https://neoru-droid.github.io/games/dawn-of-war-4/)**

Зеркало: [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/87d2e320-f915-4a81-8a54-4648a2ed4ea5) · [Telegram @neoru_droid](https://t.me/neoru_droid)

![Когитатор Империума v2.4 в бою](docs/screenshots/v20_battle_ru.png)

## Что умеет Когитатор

- **Ресурсы и армия:** `+2 500` Влияния, `+2 500` Энергии, `+100` Очков командования, `+1 000` Господства Некронов / Waaagh!, автопополнение ресурсов, расширение лимита армии (`+50 / +100 / 9999`), повышение ранга армии на `+1` и захват всех точек карты.
- **Бой, баланс и ИИ:** бессмертие всего отряда (враги продолжают атаковать, все бойцы живы, найм не ломается), пополнение отрядов до 100%, воскрешение героев, множители урона и брони (`1.0x..10.0x`), убийство с удара, мгновенная стройка и найм, отсутствие перезарядки умений и стратагем, снятие тумана войны, заморозка вражеского ИИ и режим зрителя «ИИ против ИИ» (подхватывает сложность боя от Очень лёгкой до Очень высокой).
- **Десант и камера:** готовые ударные группы для Космодесанта, Некронов, Орков и Механикус, каталог отрядов 5 фракций с волнами `x1 / x3 / x5`, телепорт и перехват отрядов, тактическая камера `3.0x` и FOV `45..85`, свободный наклон, снятие границ карты, скрытие HUD и фоторежим, скорость боя `0.25x..4x`, бэкап сейвов и разблокировка корня схем орденов.
- **Фракционные рамы:** Когитатор Империума и Обелиск Некронов переключаются сами под твою фракцию в бою.
- **Что обновил в v2.4 и .CT v2.1 (под патч 7087.119646):** перевёл чтение выбранных юнитов на новую структуру `LocalSelectionState` после обновления игры (телепорт и перехват отряда снова срабатывают без сбоев), добавил во вкладку «Камера / О моде» быстрые кнопки `GitHub`, `Витрина` и `Донат`, а также обновил таблицу `.CT` до `v2.1`: двойной визуальный пульт со скинами Империума и Некронов, совместимость с Cheat Engine `7.4+`, корректный масштаб шрифтов при DPI Windows и совместная работа десанта 74 отрядов со скоростью боя `2x`.
- **Таблица Cheat Engine (`DawnOfWar4_RU_v2.1.CT`):** Lua-пульт с множителями дохода (`1x..INF`, только игрок), быстрыми выдачами ресурсов, 7 боевыми директивами (`Num 1..7`) и орбитальным десантом 74 отрядов всех 5 фракций.

## Скриншоты

| Когитатор Империума (Бой) | Обелиск Некронов (Авто-тема) |
| :---: | :---: |
| ![Когитатор Империума - вкладка боя](docs/screenshots/v20_battle_ru.png) | ![Обелиск Некронов в бою](docs/screenshots/v20_necron_ru.png) |

| Десант (ударные группы) | Каталог отрядов 5 фракций |
| :---: | :---: |
| ![Десант - ударные группы](docs/screenshots/v20_dropbay_ru.png) | ![Каталог отрядов с поиском](docs/screenshots/v20_catalog_ru.png) |

| Тактическая камера 3.0x и фоторежим | Таблица Cheat Engine v2.1 |
| :---: | :---: |
| ![Тактическая камера 3.0x](docs/screenshots/v20_camera_ru.png) | ![Таблица Cheat Engine v2.1 в работе](docs/screenshots/ce_live.png) |

## Установка и удаление

### Windows
1. Закрой игру.
2. Скачай `DawnOfWar4-Cogitator-RU-v2.4.zip` из [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest).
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

### Таблица Cheat Engine (.CT v2.1)
Открой `DawnOfWar4_RU_v2.1.CT` в Cheat Engine `7.4+` в одиночном бою (не на паузе), разреши запуск встроенного Lua-скрипта таблицы — пульт сам подключится к `DawnOfWar4.exe`.

## Ссылки

- [Скачать в GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest)
- [Страница игры с видео-демо и скриншотами](https://neoru-droid.github.io/games/dawn-of-war-4/)
- [Telegram @neoru_droid - обновления и фиксы под патчи](https://t.me/neoru_droid)
- [Поддержать проект на Boosty (добровольно)](https://boosty.to/cd_tixo)

Автор: **neoru-droid**
