# MineGuard v2 — Minecraft Cheat Scanner

Мощный forensic-сканер для screenshare-проверок. База собрана из YouTube-обзоров 2025–2026, HolyCheck/HolyWorld, Echo, Abyss, CheckHacks, Client Guard и open-source детекторов.

## База: 100+ сигнатур

| Категория | Примеры |
|-----------|---------|
| **Ghost** (40+) | Vape V4/Lite, Drip, Dqrkis, Osmium, Silk, System, Rise, Novoline, Krypton, Argon... |
| **Клиенты** (35+) | LiquidBounce, Wurst, Meteor, FDP, Raven, Aoba, BleachHack, Doomsday, ThunderHack... |
| **Meteor-аддоны** | Zinc, Bnana, Radon |
| **Crystal PvP** | Hellion, CatLean, CrystalCore, MaceCore |
| **Макросы** | Oringo, Taunahi, CrystalOptimizer |
| **Моды** | CheatUtils, Freecam, SeedCrackerX, ChestESP, XRay, Baritone |
| **Инжекторы/обход** | Extreme Injector, OP Auto Clicker, Sandboxie, SS Cleaner, hex-droppers |

## 10 методов детекта

1. Запущенные процессы + JVM `-javaagent`
2. `launcher_profiles.json` и папка `mods`
3. **16 лаунчеров** (Lunar, Feather, Prism, TLauncher, CurseForge...)
4. **Логи игры** (`latest.log`) — паттерны из Echo/CheckHacks
5. Реестр (автозагрузка)
6. Windows Prefetch
7. **Обход SS** — hex-named JAR, Sandboxie, SS Cleaner
8. Файловая система
9. Глубокий JAR-анализ (строки внутри)
10. Ключевые слова в конфигах `.minecraft`

## Запуск (Rust — рекомендуется)

### Установка Rust
```powershell
winget install Rustlang.Rustup
# перезапусти PowerShell, затем:
rustup default stable
```

### Сборка и запуск
```powershell
cd C:\Users\nabie\IdeaProjects\minecraft-cheat-scanner
cargo build --release
.\target\release\mineguard.exe
.\target\release\mineguard.exe --quick
.\target\release\mineguard.exe --list-cheats
.\target\release\mineguard.exe --export report.json
```

Запускай **от администратора** для RAM/BAM/USN/Prefetch.

## Запуск (Python — legacy)

```bash
pip install -r requirements.txt
python main.py                  # полное сканирование
python main.py --quick          # без JAR-анализа
python main.py --list-cheats    # вся база по категориям
python main.py --export report.json
```

Запускай **от администратора** для Prefetch и системных артефактов.

## Добавить чит

`data/cheats.json` — добавь объект с полями `name`, `type`, `severity`, `files`, `folders`, `jar_strings`, `processes`.

## Источники сигнатур

- [HolyCheck mods.holyworld.me](https://mods.holyworld.me/) — проверка модов, запрещённый функционал
- YouTube: Vape, Drip Lite, ghost clients 2026
- CheckHacks / Client Guard translation keys
- Abyss AC — hex droppers, Vape deep scan
- AGENTISNUM1 client archive, mcinside.com 2026 list
