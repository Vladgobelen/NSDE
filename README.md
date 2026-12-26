# NSDE

Лёгкая, событийно-ориентированная среда рабочего стола для X11, созданная для минимального потребления ресурсов в простое и полной кастомизации через Lua 5.4.

## Ключевые принципы

* **Только события (без поллинга и таймеров):** процессы спят в `poll` с бесконечным таймаутом и просыпаются исключительно по реальным событиям от X11, Unix-сокетов, D-Bus, `inotify`, `timerfd` (граница минуты) и `/dev/input`.
* **Строгое разделение слоёв:** `nstk` предоставляет базовые примитивы UI и изолированный Lua-движок (`_ENV`), `nswm` управляет окнами, `nsbridge` собирает состояние системы и иконки, `nspanel` размещает виджеты, `ns_powerd` управляет питанием и подсветкой, а вся прикладная логика и декорации вынесены в Lua.
* **Поддержка реальных приложений:** корректное определение, иконки и сохранение правил (`~/.config/nswm/rules/`) для нативных программ, Wine/Proton (`.exe` через `/proc/<pid>/maps`), Flatpak и портативных `.AppImage` (через FUSE-демон и `.DirIcon`).

## Состав проекта

* `nstk` (`Vladgobelen/nstk`) — собственный GUI-тулкит на Rust (`x11rb` + `FreeType` + `mlua`): базовый примитив `Field`, слои, якоря, программный рендеринг скруглений и альфы, слайдеры, поля ввода, вложенные `PopupMenu`, `PopupWindow`, `Tooltip` и глобальные хоткеи.
* `nswm` (`Vladgobelen/nswm`) — репарентинг-оконный менеджер для X11 (EWMH/ICCCM) с полосным рендерингом рамок, индивидуальными правилами окон, режимом `borderless` и Lua-декорациями.
* `nsbridge` (`Vladgobelen/nsbridge`) — фоновый демон-мост между X11/D-Bus и панелью: плоский список окон, системный трей (`StatusNotifierItem`), индекс `.desktop`-приложений, раскладка клавиатуры и кэширование иконок (`PNG`, `SVG`, `ICO`, `.exe`).
* `nspanel` (`Vladgobelen/nspanel`) — модульная Dock-панель с поддержкой нескольких экземпляров по краям экрана, центрирования, режима `auto_hide` (через 1px `InputOnly` X11-сенсор) и перетаскивания виджетов.
* `ns_powerd` (`Vladgobelen/ns_powerd`) — системный демон управления подсветкой `/sys/class/backlight`, сном экрана при простое (пробуждение по физическим устройствам `/dev/input/event*`), ограничением частоты CPU и блокировкой сна при работе `mpv`.
* `NSkbd` (`Vladgobelen/NSkbd`) — демон управления раскладкой клавиатуры по окнам, конвертации набранного текста через `uinput` и проверки орфографии.
* `ns-widgets-lua` (`Vladgobelen/ns-widgets-lua`) — набор Lua-виджетов для панели (`app_menu` с разделами, `window_list` с группировкой и закреплением, трей, громкость, раскладка, `brightness` с ночным светом RandR, часы и настройки DE).
* `nswm-widgets-lua` (`Vladgobelen/nswm-widgets-lua`) — Lua-виджеты оконного менеджера (рамки, заголовок с выбором стороны кнопок, контекстное меню окна, тайлинг у краёв/углов, `Alt+Tab` и диалоги правил).

## Сборка и запуск

Клонируйте основной репозиторий со всеми субмодулями:

    git clone --recursive git@github.com:Vladgobelen/NSDE.git
    cd NSDE

Соберите компоненты в `release`-режиме, установите виджеты и запустите сессию:

    for dir in nswm nsbridge nspanel ns_powerd NSkbd; do
        (cd "$dir" && cargo build --release)
    done

    (cd ns-widgets-lua && ./install.sh)
    mkdir -p ~/.config/nswm && git clone git@github.com:Vladgobelen/nswm-widgets-lua.git ~/.config/nswm/widgets

    sudo ./ns_powerd/target/release/ns_powerd &
    DISPLAY=:0 ./nswm/target/release/nswm &
    DISPLAY=:0 ./nsbridge/target/release/nsbridge &
    DISPLAY=:0 ./nspanel/target/release/nspanel &
    DISPLAY=:0 ./NSkbd/target/release/NSKeyboardLayoutSwitcher &
