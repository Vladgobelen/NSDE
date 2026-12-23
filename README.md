# NSDE

Лёгкая, событийно-ориентированная среда рабочего стола для X11 на Rust, созданная для минимального потребления ресурсов в простое и полной кастомизации через Lua.

## Ключевые принципы

* **Только события:** никаких фоновых циклов опроса — отрисовка происходит исключительно при реальных изменениях в X11, D-Bus или таймерах виджетов.
* **Строгое разделение слоёв:** `nswm` управляет окнами, `nsbridge` собирает состояние системы и иконки, `nspanel` отрисовывает интерфейс, `NSkbd` управляет раскладкой и вводом, а вся логика декораций и виджетов вынесена в изолированный Lua-слой.
* **Поддержка реальных приложений:** корректное определение и сохранение правил для нативных программ, Wine/Proton (`.exe` через `/proc/<pid>/maps`) и портативных `.AppImage` (через FUSE-демон и `.DirIcon`).

## Состав проекта

* [nstk](https://github.com/Vladgobelen/nstk) — собственный GUI-тулкит на Rust (`tiny-skia` + `x11rb`): поля, якоря, скругления, слайдеры и вложенные всплывающие меню.
* [nswm](https://github.com/Vladgobelen/nswm) — оконный менеджер для X11 с поддержкой EWMH, сохранения геометрии окон, режима `borderless` и Lua-декораций.
* [nsbridge](https://github.com/Vladgobelen/nsbridge) — фоновый мост между X11/D-Bus и панелью: группировка окон, системный трей, раскладка клавиатуры и кеширование иконок.
* [nspanel](https://github.com/Vladgobelen/nspanel) — модульная панель задач с динамическим расположением виджетов по краям экрана и поддержкой popup-меню.
* [NSkbd](https://github.com/Vladgobelen/NSkbd) — демон управления раскладкой клавиатуры по окнам, конвертации набранного текста через `uinput` и проверки орфографии.
* [ns-widgets-lua](https://github.com/Vladgobelen/ns-widgets-lua) — набор Lua-виджетов для панели (`app_menu` с разделами, список окон, трей, громкость, раскладка).
* [nswm-widgets-lua](https://github.com/Vladgobelen/nswm-widgets-lua) — Lua-виджеты оконного менеджера (рамки, заголовок с выбором стороны кнопок, контекстное меню, диалоги настроек).

## Сборка и запуск

Клонируйте основной репозиторий со всеми субмодулями:

```bash
git clone --recursive https://github.com/Vladgobelen/NSDE.git
cd NSDE
```

Соберите компоненты в `release`-режиме, установите виджеты и запустите сессию:

```bash
for dir in nswm nsbridge nspanel NSkbd; do
    (cd "$dir" && cargo build --release)
done

(cd ns-widgets-lua && ./install.sh)
mkdir -p ~/.config/nswm && git clone https://github.com/Vladgobelen/nswm-widgets-lua.git ~/.config/nswm/widgets

DISPLAY=:0 ./nswm/target/release/nswm &
DISPLAY=:0 ./nsbridge/target/release/nsbridge &
DISPLAY=:0 ./nspanel/target/release/nspanel &
DISPLAY=:0 ./NSkbd/target/release/NSKeyboardLayoutSwitcher &
```
