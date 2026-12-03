# Шелл 1.0.34 — панель видеокарты не находится у игрока и администратора, 2026-12-03

Номер пункта — общий со списком `docs/SHELL_CHANGES.md`. Ссылки — на `15b7f49` (влитый 1.0.34; дерево совпадает с `v1.0.34-beta.2`). Проверено на ПК-17 клуба.

102. **Панель NVIDIA не видна игроку и не открывается у администратора: шелл ищет пакет в HKCU игрока, а там его нет**
     [проверено в клубе и по коду]. P0 для D-127, шелл.
    - **Что видно в клубе.** ПК-17, гибрид, RTX 2070 SUPER, `1.0.34-beta.2` (= `15b7f49`), 03.12. Игрок `polvon` в
      сеансе: в «Компьютер и настройки» карточки «Видеокарта» нет (в демо-режиме она есть). Уход на «Игры» и обратно не
      помогает. Сервер разрешил (`ShellFeatures { … GpuPanel = True … }` в журнале агента).
    - **Почему.** Агент панель находит: `WindowsGpuPanelHost.FindPackage` (`src/ClubShell.Agent/Policy/GpuPanels.cs`)
      смотрит `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Appx\AppxAllUserStore\<SID player>`, и там есть
      `NVIDIACorp.NVIDIAControlPanel_8.1.969.0_x64__56jybvy8sckqj` (`Get-AppxPackage -AllUsers` тоже: player — Installed).
      Но шелл фильтрует ответ агента своей проверкой: `pc_gpu_panels` → `for_players(installed_here(), …)`, а
      `installed_here()` → `native::registered_packages()` (`apps/shell/src-tauri/src/commands/pc/gpu_panel.rs:452`)
      читает `HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\CurrentVersion\AppModel\Repository\Packages`.
      У `player` этого ключа нет вовсе (куст `<SID>_Classes` загружен, `Repository\Packages` отсутствует, 0 пакетов):
      профиль киоска создаётся заново на каждый сеанс, Explorer в нём не запускается, и Windows эту ветку не заполняет.
      Итог: пустой список → карточки нет. Кнопка администратора («Панель NVIDIA») видна — её список берётся у агента
      (`sys_gpu_panels`), — но запуск идёт через `open_panel` → `gpu_panel::resolve_here(vendor)` с той же проверкой HKCU;
      пакета «нет», классического `Program Files\NVIDIA Corporation\Control Panel Client\nvcplui.exe` у DCH-драйвера
      тоже нет → `not_found("graphics panel")` → «Панель NVIDIA не установлена».
    - **Что изменить.** Не решать «установлено» по `HKCU\…\AppModel\Repository\Packages`. Либо доверять ответу агента
      (`GpuPanelState.installed` — он уже проверяет регистрацию пакета для учётки киоска), либо спрашивать Windows API
      (`PackageManager.FindPackagesForUser("", family)` / `GetPackagesByPackageFamily`) из сеанса игрока. Запуск пакета —
      `IApplicationActivationManager::ActivateApplication("NVIDIACorp.NVIDIAControlPanel_56jybvy8sckqj!NVIDIACorp.NVIDIAControlPanel")`
      без предварительной проверки HKCU; если активация в свежем профиле киоска падает (у нас вне шелла не стартовали ни
      `explorer.exe shell:AppsFolder\…`, ни `nvcplui.exe` из `WindowsApps` напрямую — 0xC0070002), нужен запуск, который
      работает без Explorer (например, повторная регистрация пакета для пользователя `Add-AppxPackage -Register` агентом
      при создании профиля киоска, после чего AppModel-ветка появляется). Ошибку «не установлена» показывать только когда
      и агент говорит `installed=false`.
    - **Как проверить.** Гибрид с NVIDIA (DCH-драйвер, панель из Store), свежий профиль `player`: войти игроком →
      карточка «Видеокарта» есть, «Открыть NVIDIA Control Panel» открывает панель поверх шелла; без сеанса
      Ctrl+Alt+Shift+F12 → ПИН → «Панель NVIDIA» — тоже открывает. После сброса профиля (следующий сеанс) — то же.
