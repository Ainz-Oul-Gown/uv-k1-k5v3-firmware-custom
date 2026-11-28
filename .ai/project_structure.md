# Структура проекта `uv-k1-k5v3-firmware-custom`

## Назначение
Форк прошивки F4HWN (v5.3.1) для трансиверов Quansheng UV-K5 (v3) / UV-K1 на базе PY32F071xB (118 КБ Flash / 16 КБ RAM) с полной русской локализацией, растровыми шрифтами CP1251 и сборкой через Docker / ARM GCC.

## Ключевые директории и файлы
- `App/` — прикладной код прошивки, UI, локализация и растровые шрифты.
- `Core/`, `Drivers/`, `Middlewares/` — низкоуровневая инициализация MCU (`Core/py32f071xb.ld`) и драйверы USB/ADC/GPIO.
- `CMakeLists.txt`, `CMakePresets.json` — конфигурация сборки (`Basic`, `Bandscope`, `Broadcast`, `RescueOps`, `Game`, `Fusion`, `Custom`), включает `-finput-charset=utf-8 -fexec-charset=cp1251`.
- `Dockerfile`, `compile-with-docker.sh` — Docker-образ с `arm-gnu-toolchain-13.3.rel1` и скрипт сборки (результаты кладутся в `build/<Preset>/`).
- `archive/` — архив эталонных `.bin` сборок F4HWN и стоковых прошивок Quansheng.
- `.github/workflows/main.yml` — CI-сборка всех пресетов (`./compile-with-docker.sh All`) с выгрузкой `build/*/*.bin` и `build/*/*.hex` в артефакт `Russian-Firmware`.
- `.ai/project_structure.md` — документация структуры проекта для ИИ-агентов.
