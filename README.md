# Follow Launcher for Meta Quest 3

[**Download Preview 0.22.0 · APK**](https://github.com/haz1ness/FollowLauncher/releases/download/v0.22.0/FollowLauncher-Preview-0.22.0.apk) · [Русский](#русский) · [Release notes](https://github.com/haz1ness/FollowLauncher/releases) · [Report an issue](https://github.com/haz1ness/FollowLauncher/issues)

**Keep an Android app in sight as you turn your head. Give each VR game its own graphics settings and see how it runs.** Follow Launcher combines floating AR windows, a game profile editor and a live performance monitor in one free Quest 3 launcher.

## AR windows that follow you

Miss the floating app mode from earlier Quest software? **Follow** recreates that experience inside the launcher using OpenXR passthrough. Open a video, look across the room and the player stays in view. Pin the window when you want it to stay put. You can still see the room around it.

| Choose an app in Follow | Adjust its position, size and opacity |
|:---:|:---:|
| [![Floating app library](follow.png)](follow.png) | [![Follow window controls](window.png)](window.png) |

- **Watch and browse side by side.** Keep a video open next to a browser. Swap the two windows or switch to a mini player.
- **Control the app.** Hold a tile and choose **Follow + · Controls**. With Shizuku you can tap, scroll and type a search using the floating keyboard. Regular Follow is view-only.
- **Make it fit.** Rotate a single window to portrait, adjust the distance or dim it when the pointer moves away. The launcher remembers placement for each app and orientation.

Follow runs in its own mixed reality space. It does not place Android apps over an unrelated VR game. App compatibility varies, and protected video may appear blank.

## Tune each game, then check the result

Want sharper text in a cockpit or smoother motion in a rhythm game? Hold the game tile, open **Graphics optimization** and pick a profile. Launch that game from Follow Launcher to apply its settings through Shizuku. Other games keep their own profiles.

| Five presets | Custom profile |
|:---:|:---:|
| [![Power saver, Performance, Balanced, HD and HD+](profiles.png)](profiles.png) | [![Render scale, refresh rate, FFR, CPU and GPU](custom.png)](custom.png) |

Start with **Balanced**. Try **Performance** for a 90 Hz display target, **HD** or **HD+** for finer detail, or **Power saver** for a lighter workload. Save a custom setup as a template for other games.

- Adjust render scale from **70% to 200%**, select **72, 80, 90 or 120 Hz**, and vary peripheral detail with fixed foveated rendering (FFR).
- Leave CPU and GPU on Auto for normal play. Manual levels 0–4 are available separately for short tests, with a warning before saving. Higher settings can increase heat and battery use. Games and firmware can override requests.

### What changed after tuning?

Try the same scene twice, first on **Balanced**, then on **HD**. Check **FPS** against the display refresh rate. If the view looks sharper but the frame rate dips, try a lower render scale. The built-in [performance panel](monitor.png) also shows load, temperature, memory and battery. Compare two FPS logs in CSV format or review your last session.

### Custom monitoring · Preview 0.24.0

> A look at the new controls. The 0.22.0 APK linked above has the earlier monitor.

<img align="right" width="325" src="game-monitor.png" alt="Game sample with an FPS graph, CPU and GPU load, temperature and battery">

1. Connect **Shizuku**, hold a VR game tile and choose **Play with monitor**.
2. Select **Minimize** to put the launcher away while it keeps sampling in the background.
3. Reopen Follow Launcher from Navigator to see the last available game sample and its time. Use **⚙** to edit the panel without restarting the game.

The monitor uses the launcher window. It does not need a permanent overlay in the game.

<br clear="all">

| Design | Metrics |
|:---:|:---:|
| [![Panel colors, transparency and Follow size](monitor-design.png)](monitor-design.png) | [![Custom set of metrics and optional FPS graph](monitor-metrics.png)](monitor-metrics.png) |

Open **Clock → Performance → Panel appearance**. Choose a preset or build your own panel from **16 metrics** and an optional FPS graph. Set the background transparency from 0 to 100%, pick separate accent and background colors, or use your theme. In Follow you can also choose a corner and a size.

The images use sample data. The graph holds up to 45 readings. **≈** marks an estimate, including per-eye resolution calculated from render scale. **—** means a reading is unavailable. Follow reports window updates. CPU and GPU load refer to the headset as a whole.

## A library built around your habits

[![Amber theme with custom app icons and tabs](library.png)](library.png)

- **Organize in batches.** Select several tiles and add them to a tab or folder. Pin favorites to the bottom, create website shortcuts and choose a startup tab.
- **See what's running.** Open Running to switch apps or close a stuck app with confirmation. Force stop requires Shizuku.
- **Change the whole interface.** Seven themes style the wallpaper, tiles, menus, buttons and Follow windows together. Save three custom looks. Pick your own colors, icon size, corner radius and artwork, or use one of 160 built-in icons.

<details>
<summary>Settings and themes · Настройки и темы</summary>

| Settings | Themes |
|:---:|:---:|
| [![Settings](settings.png)](settings.png) | [![Theme picker](themes.png)](themes.png) |

</details>

## Get started

1. Download **FollowLauncher-Preview-0.22.0.apk** from [Releases](https://github.com/haz1ness/FollowLauncher/releases) and install it on Quest 3. With USB debugging already authorized, use `adb install -r FollowLauncher-Preview-0.22.0.apk`. The two GitHub archives contain project documentation and images.
2. Open **Follow Launcher Preview**. Pick **Settings → Language** for English or Russian. For interactive Follow +, graphics profiles and VR monitoring, set up Shizuku from Settings on the headset.
3. Check **Settings → About → Check for updates**. Install future Preview builds over the existing app. Back up your settings in **Files and system** first.

## Русский

[**Скачать Preview 0.22.0 · APK**](https://github.com/haz1ness/FollowLauncher/releases/download/v0.22.0/FollowLauncher-Preview-0.22.0.apk) · [Все выпуски](https://github.com/haz1ness/FollowLauncher/releases) · [Сообщить об ошибке](https://github.com/haz1ness/FollowLauncher/issues)

**Помнишь AR-режим приложений в старых прошивках Quest?** В Follow Launcher можно снова открыть видео поверх реальной комнаты и повернуть голову, не потеряв окно из виду. А для VR-игр можно отдельно настроить графику и сразу увидеть, как изменились FPS, нагрузка и нагрев.

### Окно перед глазами

- Открой ролик в **Follow**. Окно следует за поворотом головы. Хочешь оставить его на одном месте — закрепи. Рядом можно открыть браузер, поменять окна местами или свернуть видео в мини-плеер.
- Для управления удерживай плитку → **Follow + · Управление** → **Запустить через Shizuku**. Подтверди картинку кнопкой «Вижу». Теперь можно нажимать на кнопки, прокручивать страницы и вводить запросы с виртуальной клавиатуры.
- Поверни одиночное окно вертикально, измени размер, расстояние и прозрачность. Лаунчер запомнит положение для каждого приложения и ориентации.

Это собственный AR-режим лаунчера с обзором комнаты через камеры Quest. Он работает в отдельном пространстве. Открыть такое окно поверх другой VR-игры нельзя. Обычный Follow служит для просмотра. Совместимость зависит от приложения, защищённое видео может не отображаться.

[Окно Follow](follow.png) · [Настройки окна](window.png)

### Свой режим производительности для каждой игры

Удерживай плитку игры → **Оптимизация графики**. Начни с «Баланса». Для ритм-игры попробуй «Производительность» с частотой экрана 90 Гц. Для мелких надписей в кабине симулятора попробуй HD или HD+. Для меньшей нагрузки есть «Экономия». Профиль применяется через Shizuku при запуске игры из лаунчера.

В своём профиле можно менять масштаб рендера от **70 до 200%**, частоту экрана **72, 80, 90 или 120 Гц** и детализацию по краям кадра (FFR). Удачные настройки можно сохранить как шаблон. Для коротких тестов доступны отдельные уровни CPU и GPU от 0 до 4 с предупреждением. Для обычной игры оставь «Авто». Ручные уровни могут увеличить нагрев и расход заряда. Игра или прошивка могут переопределить параметры.

[Профили](profiles.png) · [Ручная настройка](custom.png) · [Монитор](monitor.png)

### Как проверить результат

Пройди один и тот же участок на «Балансе» и в HD. Сравни FPS игры с частотой экрана. Если изображение стало чётче, но появились просадки, попробуй уменьшить масштаб рендера. Встроенный монитор показывает нагрузку, нагрев, память и заряд. После игры можно открыть последний отчёт или сравнить два CSV-файла с FPS.

### Настройка мониторинга · Preview 0.24.0

> Здесь показана новая версия монитора. В APK 0.22.0 по ссылке выше доступна предыдущая версия.

1. Подключи **Shizuku**, удерживай плитку VR-игры и выбери **«Играть с монитором»**.
2. Нажми **«Свернуть»**, чтобы убрать окно лаунчера. Замеры продолжатся в фоне.
3. Открой Follow Launcher через Navigator. У последнего доступного замера из игры указано время. Нажми **⚙**, чтобы изменить вид панели без перезапуска игры.

[![Замер из игры, график FPS, нагрузка, температуры и заряд](game-monitor.png)](game-monitor.png)

В разделе **«Часы → Производительность → Вид панели»** можно выбрать готовый режим или собрать свой из **16 показателей** и графика FPS. Прозрачность фона регулируется от 0 до 100%. Для фона и акцента можно выбрать свои цвета или оставить цвета темы. В Follow настраиваются также размер и угол размещения панели.

[Оформление](monitor-design.png) · [Выбор показателей](monitor-metrics.png)

На снимках пример с тестовыми данными. График вмещает до 45 замеров. Знак **≈** означает оценку, в том числе для разрешения на глаз по масштабу рендера. Прочерк означает, что свежих данных нет. В Follow измеряется частота обновления окна. Нагрузка CPU и GPU относится ко всему шлему.

### Библиотека под себя

Выдели сразу несколько приложений и перенеси ярлыки на вкладку или в папку. Закрепи любимые приложения внизу, добавь сайты и выбери стартовую вкладку. На вкладке «Запущенные» можно переключиться на приложение или принудительно закрыть его через Shizuku с подтверждением.

Семь готовых тем меняют фон, плитки, кнопки, меню и окно Follow. Есть три места для своих тем, палитра, 160 значков, настройка размера иконок и скругления. Можно поставить свою картинку или включить загрузку обложек игр.

[Библиотека](library.png) · [Темы](themes.png) · [Настройки](settings.png)

### Установка и обновления

1. Установи APK на Quest 3. Если уже пользуешься Preview, сохрани резервную копию в «Файлы и система» и установи обновление поверх старой версии.
2. Выбери **Settings → Language → Русский**. Личные названия вкладок и ярлыков сохранятся. Для расширенных функций открой настройки Shizuku прямо на шлеме.
3. Новые версии проверяй в **Настройки → О приложении → Проверить обновления**.

---

**Screenshots · Скриншоты.** Android UI tests use sample apps and simulated readings. Снимки получены в тестах интерфейса. Приложения и показания демонстрационные.

**Privacy · Данные.** Optional artwork lookup sends package names to the catalog. Update checks contact GitHub. При включённом поиске обложек в каталог отправляются имена пакетов. Проверка обновлений обращается к GitHub.

**Support development · Поддержать разработку** — [Tribute](https://web.tribute.tg/d/WTG) · [Telegram](https://t.me/tribute/app?startapp=dWTG). All features are free. Все функции доступны бесплатно.
