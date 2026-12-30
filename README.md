# Efirra

Программа для эфиров и записи на Windows: всё, что умеет OBS, плюс общий чат площадок, свои алерты, помощь ИИ и моды. [English below](#english)

**[Скачать установщик](https://github.com/Baamich/Efirra-releases/releases/latest/download/EfirraSetup.exe)** · [Все версии](https://github.com/Baamich/Efirra-releases/releases) · [Моды](https://github.com/Baamich/Efirra-mods)

![Efirra во время эфира: сцены, кадр, площадки, микшер и статистика](images/ru/on-air.webp)

## Зачем ещё одна программа для эфиров

- **Бережно к компьютеру.** Кадр от захвата до кодировщика не покидает видеокарту, страницы в неактивных сценах засыпают, а сама программа занимает 43 МБ против 588 МБ у OBS.
- **Всё нужное уже внутри.** Несколько площадок сразу, общий чат, алерты, защита личного в кадре, виртуальный микрофон с фильтрами — без плагинов и отдельных программ.
- **Переезд из OBS за пару минут.** Импорт сцен, источников, фильтров, переходов, браузерных панелей и настроек. Окно импорта заранее показывает, что не перенесётся и почему.
- **Выглядит так, как хочешь.** Тринадцать готовых стилей, а свой собирается в настройках, словами через ИИ или приходит модом.
- **Пульты как у OBS.** Stream Deck, Streamer.bot, Touch Portal и свои программы подключаются по протоколу obs-websocket 5, как к OBS.

## Сравнение с OBS

Замер 22 декабря 2026, Efirra 0.11.3 и OBS 33.0.3 на одном ноутбуке (Intel i5-10500H, RTX 3050 Laptop, монитор 1080p 120 Гц). Обе программы с чистыми настройками, кадр 1920×1080 60 к/с, запись NVENC 6000 кбит/с, одна и та же сцена. Процессор — вся программа вместе с её браузером, в процентах от всех ядер, как в диспетчере задач.

| Сцена | Процессор, Efirra / OBS | Своя память, Efirra / OBS |
|---|---|---|
| Открыта, ничего не пишется | 0,5% / 0,5% | 349 / 188 МБ |
| Запись: экран и надпись | 0,7% / 0,9% | 599 / 502 МБ |
| Обычный стрим: экран, надпись, 3 виджета | 1,1% / 1,0% | **792 / 866 МБ** |
| 8 виджетов с непрерывной анимацией | 9,5% / 9,6% | **956 / 1096 МБ** |
| Те же 8 виджетов, но не в эфире | 0,9% / 1,1% | **784 / 856 МБ** |
| Размер программы | **43 / 588 МБ** | |

- По процессору программы вровень. Без виджетов OBS берёт меньше памяти: интерфейс Efirra — это страница, и ей нужен свой браузер. С виджетами меньше памяти уже у Efirra.
- Видеокарта на обычной сцене занята одинаково, около 30%. На сцене с анимацией у Efirra меньше: 27% против 31%.
- За время замера ни одна из программ не потеряла кадров.
- Виджеты в сценах, которых нет в эфире, у Efirra засыпают и почти ничего не тратят.
- Страницы рисуют ровно 60 кадров в секунду, как нужно эфиру, даже на мониторе 120 Гц и выше.
- Разница в десятые доли процента — в пределах разброса между замерами: одна и та же сборка от прогона к прогону даёт ±0,3%, а на сцене с анимацией до ±0,5%.
- Цифры одного компьютера. На видеокартах AMD и Intel они могут отличаться.

## Что умеет

**Эфир и запись**
- Twitch, YouTube, VK Видео Live и свой сервер — одновременно; каждую площадку можно запустить и остановить отдельно. Другие площадки, например Kick, подключаются как свой сервер: адрес и ключ.
- Вход через площадку вместо копирования ключа. Ключи хранятся в защищённом хранилище Windows. Все входы — на одной вкладке «Подключения».
- Панель **Об эфире**: название, категория и метки сразу на Twitch и VK Видео Live, без их сайтов. В поиске категории видны обложка и сколько человек её сейчас смотрит.
- **Уведомления о начале эфира**: кадр, название и ссылки уходят в твой Telegram и на сервер Discord. Через твоего бота и вебхук, без нашего сервера.
- Свои кодировщики NVENC, AMF и Windows, без FFmpeg. Автобитрейт при плохой сети, задержка эфира. После обрыва связи или сбоя видеокарты Efirra продолжает тот же эфир, и задержка не отсчитывается заново.
- Перезапуск без нового эфира: площадки остаются на связи, зрители видят заставку. Задержка эфира меняется на ходу.
- Запись в MKV или MP4, HEVC, частями, отдельные дорожки каналов, метки. Запись, оборванная сбоем, сохраняется до места обрыва. **Efirra Moment** — последние минуты экрана по одной клавише.
- Проверка перед эфиром: ключи, сеть, микрофон, звук и диск за полминуты.

**Сцены и источники**
- Один источник «Захват» для игры без внедрения в процесс, окна и монитора; звук программы в микшере сам идёт за захватом; камера (закрыл глазик, и она выключилась совсем), картинки и GIF, слайд-шоу, видео и списки видео, страницы, текст, чат в кадре.
- Группы, сцена в сцене, режим студии, мультивью (лишние сцены убираются правой кнопкой), переходы, в том числе роликом с прозрачностью.
- Виртуальная камера для Discord и Zoom: показывает эфир или свою сцену, например только веб-камеру на весь кадр.
- Эффекты: хромакей, маски, скругление и рамка, таблицы цвета, задержка картинки. Обрезка прямо в кадре с зажатым Alt.
- Вкладки браузера [Vervalivo](https://github.com/Baamich/vervalivo) как источники: страница с твоими входами в кадре и её звук отдельным каналом.

![Конструктор алертов: слои, варианты по сумме, подписи](images/ru/panel-alerts.webp)

**Алерты и оверлеи**
- Свой алерт без браузера: картинки, ролики, звуки и подписи слоями, появление и уход, печать по буквам, градиент, контур и тень текста, варианты по сумме, сохранение в файл.
- Запуск клавишей, по таймеру, из Streamer.bot и скриптов.
- **Конструктор событий**: фоллов, подписка, рейд, биты, Hype Train и другие события Twitch и VK запускают алерт, звук, сцену или скрипт. Можно указать, от какой суммы.
- **Конструктор наград**: награды за баллы канала Twitch и VK и команды чата вроде `!огонь` запускают алерт, звук, сцену или скрипт.
- «Показывать мне»: алерт виден и стримеру поверх игры, а игра не теряет мышь и клавиши.
- Панель **Оверлеи**: все страницы и алерты всех сцен в одном месте — обновить застрявший виджет, не переключая сцену.

![Конструктор событий: правило «рейд от 10 зрителей»](images/ru/panel-events.webp)

**Чат**
- Общий чат Twitch, YouTube и VK Видео Live в одной панели и в кадре, со смайлами. Можно разделить: сверху события (подписки, рейды, биты, награды), снизу зрители.
- Команды в чате без Streamer.bot: скрипт отвечает на `!тг` ссылкой прямо в чат VK или Twitch. Одно сообщение во все чаты сразу — из панели «Об эфире».
- Страницы-виджеты получают общий чат и громкость канала микшера: свой чат в кадре и полоски под музыку без отдельных программ.

**Звук**
- Микшер со своей громкостью на каждой сцене, шумодав, компрессор, эквалайзер, приглушение музыки голосом, плагины VST3.
- Отдельные миксы для эфира, наушников и виртуального микрофона. **Efirra Mic** держит голос с фильтрами в Discord, даже когда окно Efirra закрыто.
- Звуковая панель: звуки в эфир по кнопке и клавише.

![Защита личного: окна почты и мессенджеров закрываются в кадре](images/ru/settings-privacy.webp)

**Защита и удобство**
- Защита личного: окно почты, мессенджера или менеджера паролей в кадре закрывается мозаикой или размытием.
- Горячие клавиши, работающие из игры, панели поверх игры и связки таких окон, профили.
- Вкладка «Программы»: боты и мостики запускаются вместе с Efirra без окна консоли и закрываются вместе с ней.
- Настройки раскладываются в несколько колонок, окно настроек тянется за угол.
- Документация прямо в программе (F1) на русском и английском, с картинками.

**ИИ-помощник**
- Подключи Claude, Codex, Cursor или другую программу с ИИ и проси словами: «сделай сцену "Перерыв" и приглуши там музыку», «сделай стиль как у старого приёмника». Одна просьба отменяется одним действием.
- Помощник читает документацию программы и объясняет, как что-то сделать.
- Галочками решаешь, что ему можно и когда он спрашивает. Ключей, адресов страниц, путей к файлам и чата зрителей он не видит. Выключен, пока не включишь.

![Стили: готовые и свой](images/ru/settings-style.webp)

**Свой вид**
- Готовые стили от «Аппаратной» с зелёной подсветкой до «Классики 98», «Радиолы» и «Манги».
- Свой стиль целиком: цвета каждой части, форма кнопок и панелей, размеры, зазоры, узор фона, любой шрифт Windows. Программа предупредит, если что-то плохо видно.
- Стиль умещается в короткий текст: отправь другу, дай любому чату с ИИ или опубликуй модом.

**Автоматизация и моды**
- Скрипты на Lua в песочнице: без файлов, сети и ключа эфира, только с разрешения человека.
- [Каталог модов](https://github.com/Baamich/Efirra-mods): скрипты, языки, полные стили, алерты, эффекты, награды и панели от других людей. Свой мод можно отправить в каталог прямо из программы. Опасный мод владелец может отозвать, и программа удалит его сама.

![Импорт из OBS: что перенесётся и что нет](images/ru/obs-import.webp)

## Установка

1. Скачайте и запустите `EfirraSetup.exe`. Права администратора не нужны.
2. Выберите папку и версию, по умолчанию стоит последняя.
3. Дальше обновления приходят сами: программа предлагает их при запуске и проверяет подпись каждого.

Установщик без цифровой подписи Windows, поэтому SmartScreen может показать предупреждение. Чтобы продолжить, нажмите «Подробнее» и «Выполнить в любом случае».

Подписи нет и пока не будет. Сертификат для частного лица стоит около 170 € в год и продлевается каждый год, а Efirra бесплатная и денег не приносит: такая подписка не окупается. К тому же даже с ней SmartScreen ещё долго предупреждает новую программу, пока не накопится «репутация». Подлинность обновлений проверяется своей подписью, о ней ниже.

**Требования:** Windows 10 или 11, 64 бита. Видеокарта NVIDIA, AMD или Intel для кодирования (без неё — на процессоре). Microsoft Edge WebView2 установщик поставит сам, если его нет.

## Что сейчас происходит

Efirra развивается быстро: новая версия выходит раз в несколько дней, список изменений — в «Справка → Что нового» и в [выпусках](https://github.com/Baamich/Efirra-releases/releases). Сейчас в работе:

- название и категория эфира для YouTube (Twitch и VK уже есть);
- больше проверки на видеокартах AMD и Intel.

Это ранняя версия. Основная проверка идёт на Windows 10 с видеокартой NVIDIA. Если что-то не работает, приложите файл из «Справка → Открыть папку с логами» к [issue](https://github.com/Baamich/Efirra-releases/issues).

## Приватность и безопасность

Полный список того, куда и зачем ходит программа, где лежат ключи и что пишется в журналы, — в документации: «Справка → Документация → Вывод и защита → Приватность и сеть». Коротко:

- **Телеметрии, рекламы и своего сервера нет.** Сама программа только проверяет обновления на GitHub при запуске. Всё остальное включаете вы: площадки, чат, моды, сайты ваших страниц, уведомления в Telegram и Discord. Подбор битрейта и проверка перед эфиром по кнопке отправляют нули на `speed.cloudflare.com`.
- **Ключи эфира и входы на площадки** — только в хранилище Windows (Диспетчер учётных данных, записи `Efirra/…`) и идут напрямую на площадки. В профилях и настройках их нет.
- **Журналы** лежат в папке `data` рядом с программой, без ключей, токенов и заголовков окон, и сами никуда не отправляются.
- **Обновления подписаны** ключом ed25519, который хранится у разработчика, а не на GitHub. Программа проверяет подпись описания выпуска, а затем сумму SHA-256 скачанного архива: подменённый файл не установится.
- **Галочку «Проверен» и отметку «Официальный»** у модов подтверждает отдельная подпись разработчика: подделать её в каталоге нельзя, даже получив доступ к репозиторию модов.
- **Скрипты модов** работают в песочнице Lua без файлов, сети и ключей, только с разрешениями, которые вы дали. Время каждого вызова ограничено и внутри `pcall` и сопрограмм, память — 32 МБ, слишком дорогие шаблоны строк не запускаются.
- **Панели модов** открываются в своём браузере, без ваших входов на сайты. Работает только код самой страницы (ни чужих скриптов, ни `eval`), сеть — только `https`, а `127.0.0.1` и устройства домашней сети им недоступны.

## Почему исходный код закрыт

Efirra делает один человек, в неё вложены месяцы работы. Если открыть код, программу можно за вечер пересобрать под другим именем. Лицензия может это запретить, но сама копии не найдёт, а мне хочется тратить время на программу, а не на их поиск. Поэтому код закрыт. Сама Efirra при этом бесплатная.

Закрытой программе верят меньше, и это понятно. Вот что можно проверить без исходников:

- **Куда ходит программа.** Адреса перечислены в документации, в разделе «Приватность и сеть». Уведомления о начале эфира в Telegram и Discord — по желанию: вы сами подключаете своего бота или свой канал, и сообщение уходит с вашего компьютера прямо туда (`api.telegram.org`, `discord.com`). Разработчику оно не приходит. Сверить можно любым монитором сети. Учтите, что WebView2, браузер Microsoft, на котором работает окно программы, может обращаться к серверам Microsoft сам.
- **Где лежат ключи.** Записи `Efirra/…` видны в Диспетчере учётных данных Windows, а журналы — обычные текстовые файлы, их можно открыть и прочитать.
- **Моды.** Их код открыт: он лежит в [репозитории модов](https://github.com/Baamich/Efirra-mods).

Остались сомнения — спросите в [Issues](https://github.com/Baamich/Efirra-releases/issues).

## Лицензии

Efirra — закрытая программа, здесь только готовые сборки. FFmpeg в программе нет с версии 0.4.0; выпуски 0.3.1 и раньше раздавались с ним под LGPL, его исходники лежат в тех выпусках (`ffmpeg-source-*.zip`). Сторонние компоненты и их лицензии перечислены в `THIRD_PARTY.txt` рядом с программой, исходный файл под MPL-2.0 — в папке `mpl-sources` архива. Efirra не связан с OBS Project, Twitch, YouTube, Kick, VK, Discord, Elgato, VB-Audio и другими упомянутыми компаниями.

---

## English

A streaming and recording app for Windows: everything OBS does, plus a shared chat for all platforms, built-in alerts, help from an AI and mods.

**[Download the installer](https://github.com/Baamich/Efirra-releases/releases/latest/download/EfirraSetup.exe)** · [All versions](https://github.com/Baamich/Efirra-releases/releases) · [Mods](https://github.com/Baamich/Efirra-mods)

![Efirra on air: scenes, preview, platforms, mixer and stats](images/en/on-air.webp)

### Why another streaming app

- **Easy on your computer.** The frame stays on the GPU from capture to encoder, pages in inactive scenes go to sleep, and the app itself takes 43 MB against 588 MB for OBS.
- **Everything you need is built in.** Several platforms at once, a shared chat, alerts, privacy protection in the frame, a virtual microphone with filters — no plugins or extra apps.
- **Move from OBS in a couple of minutes.** Scenes, sources, filters, transitions, browser docks and settings are imported. The import window shows in advance what will not carry over and why.
- **Looks the way you want.** Thirteen ready styles, and your own comes from the settings, from an AI in plain words, or from a mod.
- **Remotes like OBS.** Stream Deck, Streamer.bot, Touch Portal and your own programs connect over obs-websocket 5, just as to OBS.

### Compared with OBS

Measured on 22 December 2026, Efirra 0.11.3 and OBS 33.0.3 on the same laptop (Intel i5-10500H, RTX 3050 Laptop, 1080p 120 Hz monitor). Both apps with clean settings, a 1920×1080 60 fps frame, NVENC recording at 6000 kbps, the same scene. CPU is the whole app with its browser, as a share of all cores, like in Task Manager.

| Scene | CPU, Efirra / OBS | Private memory, Efirra / OBS |
|---|---|---|
| Open, nothing recorded | 0.5% / 0.5% | 349 / 188 MB |
| Recording: screen and a caption | 0.7% / 0.9% | 599 / 502 MB |
| Typical stream: screen, caption, 3 widgets | 1.1% / 1.0% | **792 / 866 MB** |
| 8 widgets with constant animation | 9.5% / 9.6% | **956 / 1096 MB** |
| The same 8 widgets, not on air | 0.9% / 1.1% | **784 / 856 MB** |
| App size | **43 / 588 MB** | |

- CPU use is on a par. Without widgets OBS takes less memory: the Efirra interface is a page and needs its own browser. With widgets Efirra takes less.
- The graphics card is equally busy on a typical scene, about 30%. On the animated one Efirra uses less: 27% against 31%.
- Neither app dropped a frame during the measurement.
- Widgets in scenes that are not on air go to sleep in Efirra and cost almost nothing.
- Pages draw exactly 60 frames per second, as the stream needs, even on a 120 Hz or faster monitor.
- Differences of a few tenths of a percent are within run-to-run spread: the same build varies by ±0.3%, and up to ±0.5% on the animated scene.
- These are numbers from one computer. AMD and Intel graphics cards may differ.

### Features

**Streaming and recording**
- Twitch, YouTube, VK Video Live and your own server at the same time; each platform starts and stops on its own. Other platforms, such as Kick, connect as your own server: an address and a key.
- Sign in with the platform instead of copying the key. Keys are kept in the protected Windows store. All sign-ins live on one Connections tab.
- The **Stream info** panel: title, category and tags on Twitch and VK Video Live at once, without their sites. Category search shows the cover and how many people are watching it now.
- **Stream start notifications**: a frame, the title and links go to your Telegram and your Discord server. They use your own bot and webhook, with no server of ours.
- Its own NVENC, AMF and Windows encoders, no FFmpeg. Automatic bitrate on a bad network, stream delay. After a lost connection or a GPU reset Efirra continues the same stream, and the delay does not start over.
- Restart without a new stream: the platforms stay connected while viewers see a slate. The stream delay can be changed on air.
- Recording to MKV or MP4, HEVC, split files, separate channel tracks, markers. A recording cut off by a crash is kept up to that point. **Efirra Moment** saves the last minutes of the screen with one key.
- A pre-stream check: keys, network, microphone, sound and disk in half a minute.

**Scenes and sources**
- One Capture source for a game without injection, a window or a monitor; the sound of the app in the mixer follows the capture; camera (close its eye icon and it switches off completely), images and GIFs, slideshows, videos and playlists, pages, text, chat in the frame.
- Groups, scene in a scene, studio mode, multiview (right-click removes scenes you do not need), transitions including a stinger with transparency.
- A virtual camera for Discord and Zoom: it shows the stream or a scene of its own, say just the webcam on the whole frame.
- Effects: chroma key, masks, rounded corners and borders, color tables, picture delay. Cropping right in the frame with Alt held.
- Tabs of the [Vervalivo](https://github.com/Baamich/vervalivo) browser as sources: a page with your sign-ins in the frame and its sound as a channel of its own.

![The alert builder: layers, amount variants, captions](images/en/panel-alerts.webp)

**Alerts and overlays**
- A built-in alert without a browser: pictures, clips, sounds and captions as layers, entrance and exit, typewriter text, gradient, outline and shadow, variants by amount, saving to a file.
- Triggered by a hotkey, a timer, Streamer.bot and scripts.
- **Event builder**: follows, subs, raids, bits, Hype Train and other Twitch and VK events start an alert, a sound, a scene or a script. You can set the smallest amount.
- **Reward builder**: Twitch and VK channel point rewards and chat commands like `!fire` start an alert, a sound, a scene or a script.
- "Show me": the alert is also shown to the streamer on top of the game, and the game keeps the mouse and keys.
- The **Overlays** panel: every page and alert of every scene in one place — refresh a stuck widget without switching scenes.

![Event builder: a rule for a raid of 10 viewers or more](images/en/panel-events.webp)

**Chat**
- A shared chat of Twitch, YouTube and VK Video Live in one panel and in the frame, with emotes. It can be split: events (subs, raids, bits, rewards) on top, viewers below.
- Chat commands without Streamer.bot: a script answers `!tg` with a link right in the VK or Twitch chat. One message to every chat at once from the Stream info panel.
- Widget pages get the shared chat and a mixer channel's volume: your own chat in the frame and music bars without extra programs.

**Sound**
- A mixer with its own volume on every scene, noise suppression, compressor, equalizer, music ducking under your voice, VST3 plugins.
- Separate mixes for the stream, headphones and the virtual microphone. **Efirra Mic** keeps your filtered voice in Discord even when the Efirra window is closed.
- A soundboard: sounds on stream by a button or a hotkey.

![Privacy protection: mail and messenger windows are covered in the frame](images/en/settings-privacy.webp)

**Protection and comfort**
- Privacy protection: a mail, messenger or password manager window in the frame is covered with a mosaic or blur.
- Hotkeys that work from games, panels on top of the game and linked panel windows, profiles.
- The Programs tab: bots and bridges start with Efirra without a console window and close with it.
- Settings flow into several columns, and the settings window resizes from its corner.
- Documentation inside the app (F1) in English and Russian, with pictures.

**AI assistant**
- Connect Claude, Codex, Cursor or another AI app and ask in plain words: "make a Break scene and turn the music down there", "make a style like an old radio". One request is undone with one action.
- The assistant reads the documentation of the app and explains how to do things.
- Checkboxes decide what it may do and when it asks. It never sees keys, page addresses, file paths or the viewers' chat. It is off until you turn it on.

![Styles: ready ones and your own](images/en/settings-style.webp)

**Your own look**
- Ready styles, from Control room with its green light to Classic 98, Radiogram and Manga.
- A whole style of your own: the color of every part, the shape of buttons and panels, sizes, gaps, background pattern, any Windows font. The app warns you when something is hard to read.
- A style fits into a short text: send it to a friend, give it to any AI chat or publish it as a mod.

**Automation and mods**
- Lua scripts in a sandbox: no files, network or stream key, and only with the person's permission.
- [Mod catalog](https://github.com/Baamich/Efirra-mods): scripts, languages, full styles, alerts, effects, rewards and panels by other people. You can send your own mod to the catalog right from the app. The owner can revoke a dangerous mod, and the app removes it by itself.

![OBS import: what carries over and what does not](images/en/obs-import.webp)

### Install

1. Run `EfirraSetup.exe`. No administrator rights are needed.
2. Choose a folder and a version. The latest one is selected by default.
3. Updates are offered at launch, and each one has its signature checked.

The installer has no Windows code signature, so SmartScreen may show a warning. To continue, choose "More info" and "Run anyway".

There is no signature, and there will not be one for now. A certificate for a private person costs about €170 a year and has to be renewed every year, while Efirra is free and earns nothing: such a subscription does not pay off. Even with one, SmartScreen keeps warning about a new app until it builds up "reputation". Updates are checked with a signature of their own, see below.

**Requirements:** 64-bit Windows 10 or 11. An NVIDIA, AMD or Intel graphics card for encoding (without one, the CPU encodes). The installer adds Microsoft Edge WebView2 if it is missing.

### What is happening now

Efirra moves fast: a new version comes out every few days, and the changes are in Help → What's new and in the [releases](https://github.com/Baamich/Efirra-releases/releases). In progress now:

- stream title and category for YouTube (Twitch and VK are already there);
- more testing on AMD and Intel graphics cards.

This is an early version, tested mainly on Windows 10 with an NVIDIA graphics card. If something does not work, attach the file from Help → Open logs folder to an [issue](https://github.com/Baamich/Efirra-releases/issues).

### Privacy and security

The full list of where the app connects and why, where keys are kept and what goes into the logs is in the documentation: Help → Documentation → Output and protection → Privacy and network. In short:

- **No telemetry, no ads and no server of our own.** On its own the app only checks GitHub for updates at startup. Everything else is turned on by you: platforms, chat, mods, the sites of your pages, notifications in Telegram and Discord. Find a bitrate and Pre-stream check send zeros to `speed.cloudflare.com`, only on the button.
- **Stream keys and platform sign-ins** stay in the Windows store (Credential Manager, entries `Efirra/…`) and go straight to the platforms. They are not in profiles or settings.
- **Logs** stay in the `data` folder next to the program, without keys, tokens or window titles, and are never sent anywhere by themselves.
- **Updates are signed** with an ed25519 key that the developer keeps, not GitHub. The app checks the signature of the release description and then the SHA-256 of the downloaded archive: a swapped file will not install.
- **The Checked and Official marks** of mods are confirmed by a separate signature of the developer: they cannot be faked in the catalog, even with access to the mods repository.
- **Mod scripts** run in a Lua sandbox with no files, network or keys, and only with the permissions you gave. Each call's time is limited inside `pcall` and coroutines too, memory is capped at 32 MB, and string patterns that are too expensive do not run.
- **Mod panels** open in their own browser, without your site sign-ins. Only the page's own code runs (no scripts from elsewhere, no `eval`), the network is `https` only, and `127.0.0.1` and home network devices are closed to them.

### Why the source code is closed

Efirra is made by one person, and months of work have gone into it. With the code open, the app could be rebuilt under another name in an evening. A license can forbid that, but it will not find the copies, and I would rather spend my time on the app than on looking for them. So the code is closed. Efirra itself is free.

A closed app is harder to trust, and that is fair. Here is what you can check without the source:

- **Where the app connects.** The addresses are listed in the documentation, under Privacy and network. Stream start notifications for Telegram and Discord are optional: you connect your own bot or your own channel, and the message goes from your computer straight there (`api.telegram.org`, `discord.com`). The developer does not receive it. You can compare the list with any network monitor. Keep in mind that WebView2, the Microsoft browser the app window runs on, may contact Microsoft servers on its own.
- **Where keys are kept.** The `Efirra/…` entries are visible in Windows Credential Manager, and the logs are plain text files you can open and read.
- **Mods.** Their code is open: it is in the [mods repository](https://github.com/Baamich/Efirra-mods).

Still have doubts? Ask in [Issues](https://github.com/Baamich/Efirra-releases/issues).

### Licenses

Efirra is closed-source; this repository holds builds only. FFmpeg has not been part of the app since version 0.4.0; releases 0.3.1 and earlier shipped it under the LGPL, and its source is attached to those releases (`ffmpeg-source-*.zip`). Third-party components and their licenses are listed in `THIRD_PARTY.txt` next to the program, and the source file under MPL-2.0 is in the `mpl-sources` folder of the archive. Efirra is not affiliated with the OBS Project, Twitch, YouTube, Kick, VK, Discord, Elgato, VB-Audio or other companies mentioned here.
