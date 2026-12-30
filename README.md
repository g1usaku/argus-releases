<a id="top"></a>

# ARGUS Desktop

**[Русский](#ru)** · **[English](#en)** · [Скачать / Download](https://github.com/g1usaku/argus-releases/releases/latest)

| Русский | English |
|---|---|
| [Что такое ARGUS](#ru-about) | [What ARGUS is](#en-about) |
| [Что скачать](#ru-download) | [What to download](#en-download) |
| [Требования v0.1.0](#ru-requirements) | [Requirements for v0.1.0](#en-requirements) |
| [Быстрый старт](#ru-start) | [Quick start](#en-start) |
| [Обновления и откат](#ru-updates) | [Updates and rollback](#en-updates) |
| [Об этом репозитории](#ru-repo) | [About this repository](#en-repo) |

---

<a id="ru"></a>

# Русский

> [!IMPORTANT]
> Одного установщика для v0.1.0 недостаточно. Нужна локальная копия **приватного** репозитория ARGUS, то есть доступ к нему.
> Без неё приложение установится и откроется, но остановится на экране «Где лежит ARGUS?», и запустить проверку не получится.

<a id="ru-about"></a>

## Что такое ARGUS

ARGUS — локальный киберполигон на Docker для автоматизированного тестирования безопасности ПО. Вы выбираете проект, ARGUS проверяет его в изолированных контейнерах и сообщает, можно ли выпускать релиз. ARGUS Desktop — окно Windows для этой работы.

**Что это даёт**

- **Локальное выполнение.** Проверки идут на вашем компьютере, в контейнерах Docker.
- **Замкнутый цикл.** Обнаружение → отчёт → патч → ретест. Если для дефекта есть автоматический патч, его можно проверить и применить из окна, а затем запустить проверку снова. Без вашего подтверждения файлы проекта не меняются.
- **Окно вместо терминала.** Запуск, живой лог, отчёты и история прогонов в одном месте. Интерфейс на русском, английском и турецком.
- **Автообновление.** Приложение само находит новую версию и проверяет подпись установщика. Есть [условие](#ru-updates).

Проверяйте только свои проекты или те, на проверку которых у вас есть разрешение.

<a id="ru-download"></a>

## Что скачать

Откройте [последний выпуск](https://github.com/g1usaku/argus-releases/releases/latest) и возьмите **один** файл из раздела Assets:

| Файл | Кому подходит |
|---|---|
| `ARGUS-Desktop_<версия>_x64-setup.exe` | **Рекомендуется.** Обычный установщик (NSIS) |
| `ARGUS-Desktop_<версия>_x64_en-US.msi` | Альтернатива, если вам нужен именно пакет MSI |

Файлы `.sig` и `latest.json` нужны механизму обновления, скачивать их не надо.

> [!NOTE]
> **Предупреждение SmartScreen.** Windows может сообщить о неизвестном издателе: у установщика нет платного сертификата Authenticode.
> Убедитесь, что файл скачан с этой страницы, затем нажмите «Подробнее» → «Выполнить в любом случае».

<a id="ru-requirements"></a>

## Требования v0.1.0

- Windows 10 или 11, 64-разрядная.
- [Docker Desktop](https://www.docker.com/products/docker-desktop/), установленный и **запущенный**.
- **Локальная копия репозитория ARGUS.** Репозиторий приватный, доступ к нему даёт владелец. В установщик v0.1.0 эта копия не входит.
- [Git для Windows](https://git-scm.com/download/win), чтобы получить копию ARGUS и применять патчи из окна.
- Интернет для первого прогона: Docker загружает и собирает образы.

<a id="ru-start"></a>

## Быстрый старт

1. **Получите копию ARGUS.** С учётной записью GitHub, у которой есть доступ к приватному репозиторию, клонируйте его в любую папку, например `C:\ARGUS`.
2. **Запустите Docker Desktop** и дождитесь, пока он будет готов.
3. **Установите и откройте ARGUS Desktop.**
4. **На экране «Где лежит ARGUS?»** нажмите «Выбрать папку ARGUS» и укажите **корень** репозитория. В нём должны быть:

   ```text
   C:\ARGUS\
   ├── scripts\run_demo.ps1
   ├── docker-compose.workers.yml
   └── intake\policy.json
   ```

   Не выбирайте здесь проект, который хотите проверить, и не выбирайте вложенные папки `scripts` или `intake`. Приложение запомнит выбор.
5. **На вкладке «Запуск»** нажмите «Выбрать папку проекта» и укажите проект для проверки. В его корне должен лежать `scope.manifest.json`, формат описан в `intake\README.md` вашей копии ARGUS.
6. **Выберите режим и нажмите «Запустить».** Начните со Standard. Если проект лежит вне `intake`, приложение предложит скопировать его туда, исходная папка не изменится. Первый прогон дольше следующих, потому что собираются образы.
7. **Откройте «Вердикт и отчёты».** Исправьте найденное, при наличии патча нажмите «Проверить патч» и «Применить патч», затем запустите проверку снова.

| Вердикт | Что означает |
|---|---|
| `BLOCK` | Выпускать нельзя: есть серьёзные дефекты или обязательная проверка не завершилась |
| `PRE-PASS` | Блокирующих дефектов нет, но остались замечания или ещё не было глубокого скана |
| `PASS` | Глубокий скан (Deep Scan) прошёл без единой находки |

**Если не получается**

| Что видно | Что сделать |
|---|---|
| «В папке … нет ARGUS» | Выбрана не та папка. Укажите корень репозитория из шага 4 |
| Docker не отвечает | Запустите Docker Desktop и дождитесь его готовности |
| «Нужна папка, в корне которой лежит scope.manifest.json» | Добавьте манифест в корень проверяемого проекта |

<a id="ru-updates"></a>

## Обновления и откат

Приложение ищет новую версию при запуске и по кнопке «Проверить новую версию» на вкладке **«Обновления и откат»**. Установка начинается только после вашего подтверждения.

> [!WARNING]
> **Автообновление работает, только пока этот репозиторий публичный.** Приложение читает `latest.json` без авторизации.
> Когда репозиторий временно закрыт, проверка обновлений завершается ошибкой, даже если у вас есть к нему доступ. Тогда войдите в GitHub, скачайте установщик новой версии из Releases и запустите его вручную.

- **Откат** в v0.1.0 ещё не действует: раздел на вкладке есть, но кнопка отключена.
- **Копия репозитория ARGUS** вместе с приложением не обновляется. Вкладка покажет, есть ли в ней новые коммиты, и команду для обновления.

<a id="ru-repo"></a>

## Об этом репозитории

Здесь только скомпилированные установщики, их подписи и `latest.json`. Исходного кода ARGUS здесь нет, он хранится в приватном репозитории. Архивы «Source code», которые GitHub сам добавляет к каждому выпуску, содержат только файлы этого репозитория.

[К началу](#top)

---

<a id="en"></a>

# English

> [!IMPORTANT]
> The installer alone is not enough for v0.1.0. You also need a local copy of the **private** ARGUS repository, which means you need access to it.
> Without it the application installs and opens, but stops at the "Where is ARGUS?" screen, and you cannot start a check.

<a id="en-about"></a>

## What ARGUS is

ARGUS is a local, Docker-based cyber range for automated software security testing. You choose a project, ARGUS checks it in isolated containers and tells you whether it is ready for release. ARGUS Desktop is the Windows application for this work.

**What you get**

- **Local execution.** Checks run on your own computer, in Docker containers.
- **A closed loop.** Detection → report → patch → retest. When a defect has an automatic patch, you can check it and apply it from the window, then run the check again. Your project files are not changed without your confirmation.
- **A window instead of a terminal.** Start, live log, reports and run history in one place. The interface is available in English, Russian and Turkish.
- **Automatic updates.** The application finds new versions itself and verifies the installer's signature. There is [one condition](#en-updates).

Check only your own projects or projects you have permission to test.

<a id="en-download"></a>

## What to download

Open the [latest release](https://github.com/g1usaku/argus-releases/releases/latest) and take **one** file from Assets:

| File | Who it is for |
|---|---|
| `ARGUS-Desktop_<version>_x64-setup.exe` | **Recommended.** The regular installer (NSIS) |
| `ARGUS-Desktop_<version>_x64_en-US.msi` | The alternative if you specifically need an MSI package |

The `.sig` files and `latest.json` are used by the updater. You do not need to download them.

> [!NOTE]
> **SmartScreen warning.** Windows may report an unknown publisher, because the installer has no paid Authenticode certificate.
> Make sure you downloaded the file from this page, then choose "More info" → "Run anyway".

<a id="en-requirements"></a>

## Requirements for v0.1.0

- Windows 10 or 11, 64-bit.
- [Docker Desktop](https://www.docker.com/products/docker-desktop/), installed and **running**.
- **A local copy of the ARGUS repository.** The repository is private and its owner grants access. The v0.1.0 installer does not include this copy.
- [Git for Windows](https://git-scm.com/download/win), to get the ARGUS copy and to apply patches from the window.
- An internet connection for the first run: Docker downloads and builds images.

<a id="en-start"></a>

## Quick start

1. **Get a copy of ARGUS.** Using a GitHub account with access to the private repository, clone it to any folder, for example `C:\ARGUS`.
2. **Start Docker Desktop** and wait until it is ready.
3. **Install and open ARGUS Desktop.**
4. **On the "Where is ARGUS?" screen**, click "Choose the ARGUS folder" and select the **root** of the repository. It must contain:

   ```text
   C:\ARGUS\
   ├── scripts\run_demo.ps1
   ├── docker-compose.workers.yml
   └── intake\policy.json
   ```

   Do not select the project you want to check here, and do not select the nested `scripts` or `intake` folders. The application remembers your choice.
5. **On the "Scan" tab**, click "Choose the project folder" and select the project to check. Its root must contain `scope.manifest.json`; the format is described in `intake\README.md` in your ARGUS copy.
6. **Choose a mode and click "Start".** Begin with Standard. If the project is outside `intake`, the application offers to copy it there, and the original folder stays unchanged. The first run takes longer than later ones because the images are being built.
7. **Open "Verdict and reports".** Fix what was found. If there is a patch, check it and apply it from the same tab, then run the check again.

| Verdict | Meaning |
|---|---|
| `BLOCK` | Do not release: there are serious defects, or a required check did not finish |
| `PRE-PASS` | No blocking defects, but there are remaining remarks or no deep scan yet |
| `PASS` | The Deep Scan finished without a single finding |

**If something goes wrong**

| What you see | What to do |
|---|---|
| A message that the folder has no ARGUS in it | The wrong folder is selected. Choose the repository root from step 4 |
| Docker is not responding | Start Docker Desktop and wait until it is ready |
| "Choose a folder with scope.manifest.json in its root" | Add the manifest to the root of the project you are checking |

<a id="en-updates"></a>

## Updates and rollback

The application looks for a new version at startup and when you click "Check for a new version" on the **"Updates and rollback"** tab. Installation starts only after you confirm it.

> [!WARNING]
> **Automatic updates work only while this repository is public.** The application reads `latest.json` without authorization.
> While the repository is temporarily private, the update check fails, even if you have access to it. In that case, sign in to GitHub, download the new installer from Releases and run it manually.

- **Rollback** does not work yet in v0.1.0: the tab has a section for it, but the button is disabled.
- **Your copy of the ARGUS repository** is not updated together with the application. The tab shows whether there are new commits for it and the command to update.

<a id="en-repo"></a>

## About this repository

It holds only compiled installers, their signatures and `latest.json`. The ARGUS source code is not here; it is kept in a private repository. The "Source code" archives that GitHub adds to every release contain only the files of this repository.

[Back to top](#top)
