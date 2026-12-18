<!-- neoru:ea-update:start -->
> **Update v3.0** is in Early Access until Jan 17, 2027: [details and live demo](https://neoru-droid.com/en/games/dawn-of-war-4/) (stable v2.4 below remains free).
>
> **Обновление v3.0** в раннем доступе до 17.01.2027: [подробности и видео-демо на сайте](https://neoru-droid.com/games/dawn-of-war-4/) (стабильная v2.4 ниже доступна бесплатно).
<!-- neoru:ea-update:end -->

<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.com/en/games/dawn-of-war-4/)

# Warhammer 40,000: Dawn of War IV - Imperium Cogitator v2.4 & Cheat Engine Table (.CT v3.0)

Single-player battlefield overlay and sandbox tool (`winhttp.dll`), plus free standalone Cheat Engine tables (`.CT v3.0`: Plain and 4-skin LuaUI Auspicator, updated for `1.0.8+7153.120364` / Steam BuildID `27447005`, branch `2026_12_delivery_patch2`). Open the overlay with `F1`, `F2`, `Insert`, or gamepad `L3 + R3` (`Alt+0` resets all active options). If the game runs in Exclusive Fullscreen, pressing `F1` automatically switches it to Borderless Window so the overlay renders cleanly.

**[Video demo, screenshots & v3.0 showcase page](https://neoru-droid.com/en/games/dawn-of-war-4/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest) · Optional support & Early Access: [Boosty](https://boosty.to/cd_tixo/posts/87d2e320-f915-4a81-8a54-4648a2ed4ea5)

Included open packages:
- **English (`DawnOfWar4-Cogitator-v2.4.zip`)**: English-only v2.4 build.
- **Bilingual (`DawnOfWar4-Cogitator-RU-v2.4.zip`)**: Russian and English v2.4 build with live language toggle.
- **Plain Cheat Engine Table (`DawnOfWar4_v3.0.CT`)**: clean Lua-free table with editable Float income multiplier, fixed for Cheat Engine `7.4 / 7.5 / 7.6+` and the Ork Campaign Waaagh resource crash.
- **LuaUI Cheat Engine Table EN (`DawnOfWar4_LuaUI_v3.0.CT`) & RU (`DawnOfWar4_RU_v3.0.CT` / `DawnOfWar4-CheatTable-RU-v3.0.zip`)**: Auspicator deck with 4 embedded native faction skins (Imperium, Orks, Necrons, Mechanicus), side dock mode, and 74-squad Drop Bay.

![Imperium Cogitator v2.4 over a live battlefield](docs/screenshots/v20_battle_en.png)

## Features

- **Resources & Army**: add `+2,500` Requisition, `+2,500` Power, `+100` Command Points, and `+1,000` Necron Dominion / Waaagh!, auto-refill resources, raise army cap (`+50 / +100 / 9999`), increase army rank by `+1`, and capture all map points.
- **Combat, Balance & AI**: full-squad god mode (keeps every model alive while recruitment keeps working), replenish squads to 100%, revive heroes, army damage and armor multipliers (`1.0x` to `10.0x`), one-hit kill, instant build and recruit, no ability or stratagem cooldowns, reveal fog of war, freeze enemy AI, and AI vs AI spectator mode (inherits the match AI difficulty from `VeryEasy` to `VeryHard`).
- **Drop Bay & Camera**: strike force presets for Space Marines, Necrons, Orks, and Mechanicus, searchable squad spawner across 5 factions (`x1 / x3 / x5` waves), teleport and convert squad, tactical camera zoom up to `3.0x` and FOV `45..85`, free look, no map bounds, hide HUD and photo mode, battle speed (`0.25x..4x`), save backup, and Army Painter root unlock.
- **Faction Frames**: Imperium Forged Reliquary and Necron Tomb Monolith switch automatically to match your faction in battle.
- **Free `.CT v3.0` Update (`1.0.8+7153.120364` / BuildID `27447005`, CE `7.4 / 7.5 / 7.6+`)**: updated resource AOB signatures for the `2026_12_delivery_patch2` Steam patch, fixed script activation on Cheat Engine `7.5/7.6+` and the Ork Campaign crash on Waaagh resources, added an editable Float income multiplier to the plain table, and upgraded the LuaUI Auspicator to 4 embedded native faction skins (`43/43` verified live in Cheat Engine `7.6`).

## Screenshots

| Imperium Reliquary (Battlefield) | Necron Tomb Monolith (Auto-Skin) |
| :---: | :---: |
| ![Imperium Reliquary overlay in battle](docs/screenshots/v20_battle_en.png) | ![Necron Tomb Monolith auto-skin in battle](docs/screenshots/v20_necron_en.png) |

| Drop Bay Squad Spawner | Cheat Engine .CT v3.0 LuaUI (4 Native Skins) |
| :---: | :---: |
| ![Drop Bay squad spawner across 5 factions](docs/screenshots/v20_dropbay_en.png) | ![Cheat Engine .CT v3.0 LuaUI](docs/screenshots/ce_live_en.png) |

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

### Cheat Engine Tables (.CT v3.0)
Open `DawnOfWar4_v3.0.CT` (Plain, no Lua UI), `DawnOfWar4_LuaUI_v3.0.CT` (English LuaUI), or `DawnOfWar4_RU_v3.0.CT` (Russian LuaUI) in Cheat Engine `7.4+ / 7.5+ / 7.6+` while unpaused in single-player battle and attach to `DawnOfWar4.exe`.

## VirusTotal & SHA-256

| File | Result | SHA-256 | Report |
| :--- | :---: | :--- | :--- |
| `DawnOfWar4-Cogitator-v2.4.zip` (English) | 0 / 67 | `cdc97938fc79e7f25aa4e3d7eb161541ba275f4fbd37ab9e38782a46ac3c6bae` | [Open](https://www.virustotal.com/gui/file/cdc97938fc79e7f25aa4e3d7eb161541ba275f4fbd37ab9e38782a46ac3c6bae) |
| `DawnOfWar4-Cogitator-RU-v2.4.zip` (Bilingual) | 0 / 67 | `15967148ae97b15a2ff0b53210749cd29bcbc1d1b8ccc4f1a7351707c3ba15b3` | [Open](https://www.virustotal.com/gui/file/15967148ae97b15a2ff0b53210749cd29bcbc1d1b8ccc4f1a7351707c3ba15b3) |
| `DawnOfWar4_v3.0.CT` (Plain EN) | 0 / 61 | `8e9c1fde52d6a9b3c80d8f8cdecd662288d765b595cb237ce8cfbf7422d9676d` | [Open](https://www.virustotal.com/gui/file/8e9c1fde52d6a9b3c80d8f8cdecd662288d765b595cb237ce8cfbf7422d9676d) |
| `DawnOfWar4_LuaUI_v3.0.CT` (LuaUI EN) | 0 / 51 | `2f521ac3f17a109480f3cb628487f99f179b7d237cea01cc3930d4a9f3d8b26d` | [Open](https://www.virustotal.com/gui/file/2f521ac3f17a109480f3cb628487f99f179b7d237cea01cc3930d4a9f3d8b26d) |
| `DawnOfWar4_RU_v3.0.CT` (LuaUI RU) | 0 / 60 | `faeacfbd7c3dc590b20ea2cf331aeaa9be40d9b962087ffb6fe3eb8f2240d0fc` | [Open](https://www.virustotal.com/gui/file/faeacfbd7c3dc590b20ea2cf331aeaa9be40d9b962087ffb6fe3eb8f2240d0fc) |
| `DawnOfWar4-CheatTable-RU-v3.0.zip` | 0 / 64 | `7ea7662adac9f78857093cc1887daf29c809d656ecc5b6e6e223a656ce2921fa` | [Open](https://www.virustotal.com/gui/file/7ea7662adac9f78857093cc1887daf29c809d656ecc5b6e6e223a656ce2921fa) |

## Links

- [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest)
- [Game page with demo video and screenshots](https://neoru-droid.com/en/games/dawn-of-war-4/)
- [Boosty (optional voluntary support & Early Access)](https://boosty.to/cd_tixo)

Author: **neoru-droid**
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# Warhammer 40,000: Dawn of War IV - Когитатор Империума v2.4 и таблица Cheat Engine (.CT v3.0)

Сделал боевой когитатор и песочницу (`winhttp.dll`) для одиночной кампании и схваток, плюс бесплатный комплект таблиц Cheat Engine `.CT v3.0` (плоская таблица и визуальный пульт Ауспикатора с 4 нативными скинами, обновлено под патч `1.0.8+7153.120364`, Steam BuildID `27447005`). Открывается по `F1`, `F2`, `Insert` или `L3 + R3` на геймпаде (`Alt+0` сбрасывает все включённые пункты). Если игра запущена в эксклюзивном полном экране, при первом нажатии `F1` она сама переключится в режим «Окно без рамки», чтобы оверлей был виден поверх игры.

**[Видео-демо, скриншоты и подробности v3.0 на витрине](https://neoru-droid.com/games/dawn-of-war-4/)**

Зеркало: [GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/87d2e320-f915-4a81-8a54-4648a2ed4ea5) · [Telegram @neoru_droid](https://t.me/neoru_droid)

![Когитатор Империума v2.4 в бою](docs/screenshots/v20_battle_ru.png)

## Что умеет Когитатор (открытая v2.4) и таблица .CT v3.0

- **Ресурсы и армия:** `+2 500` Влияния, `+2 500` Энергии, `+100` Очков командования, `+1 000` Господства Некронов / Waaagh!, автопополнение ресурсов, расширение лимита армии (`+50 / +100 / 9999`), повышение ранга армии на `+1` и захват всех точек карты.
- **Бой, баланс и ИИ:** бессмертие всего отряда (враги продолжают атаковать, все бойцы живы, найм не ломается), пополнение отрядов до 100%, воскрешение героев, множители урона и брони (`1.0x..10.0x`), убийство с удара, мгновенная стройка и найм, отсутствие перезарядки умений и стратагем, снятие тумана войны, заморозка вражеского ИИ и режим зрителя «ИИ против ИИ» (подхватывает сложность боя от Очень лёгкой до Очень высокой).
- **Десант и камера:** готовые ударные группы для Космодесанта, Некронов, Орков и Механикус, каталог отрядов 5 фракций с волнами `x1 / x3 / x5`, телепорт и перехват отрядов, тактическая камера `3.0x` и FOV `45..85`, свободный наклон, снятие границ карты, скрытие HUD и фоторежим, скорость боя `0.25x..4x`, бэкап сейвов и разблокировка корня схем орденов.
- **Бесплатная таблица Cheat Engine (`.CT v3.0`, патч `1.0.8+7153.120364` / BuildID `27447005`, проверено 43/43 в CE 7.6):** обновил AOB-сигнатуры ресурсов под патч `2026_12_delivery_patch2`, починил активацию скриптов в Cheat Engine `7.5/7.6+` и закрыл вылет в кампании Орков на ресурсах Waaagh, добавил редактируемое поле множителя дохода в плоскую таблицу и обновил визуальный Lua-пульт до 4 нативных скинов фракций (Империум, Орки, Некроны, Механикус) с десантом 74 отрядов.

## Скриншоты

| Когитатор Империума (Бой) | Обелиск Некронов (Авто-тема) |
| :---: | :---: |
| ![Когитатор Империума - вкладка боя](docs/screenshots/v20_battle_ru.png) | ![Обелиск Некронов в бою](docs/screenshots/v20_necron_ru.png) |

| Десант (ударные группы) | Таблица Cheat Engine .CT v3.0 (4 скина) |
| :---: | :---: |
| ![Десант - ударные группы](docs/screenshots/v20_dropbay_ru.png) | ![Таблица Cheat Engine v3.0 в работе](docs/screenshots/ce_live.png) |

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

### Таблица Cheat Engine (.CT v3.0)
Открой `DawnOfWar4_RU_v3.0.CT` (из `DawnOfWar4-CheatTable-RU-v3.0.zip`) в Cheat Engine `7.4+ / 7.5+ / 7.6+` в одиночном бою (не на паузе), разреши запуск встроенного Lua-скрипта таблицы - пульт сам подключится к `DawnOfWar4.exe`.

## Ссылки

- [Скачать в GitHub Releases](https://github.com/neoru-droid/dawn-of-war-4-mod-ru/releases/latest)
- [Страница игры с видео-демо и скриншотами](https://neoru-droid.com/games/dawn-of-war-4/)
- [Telegram @neoru_droid - обновления и фиксы под патчи](https://t.me/neoru_droid)
- [Поддержать проект на Boosty](https://boosty.to/cd_tixo)

Автор: **neoru-droid**
