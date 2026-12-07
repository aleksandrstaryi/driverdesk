# DriverDesk — рабочее место дальнобойщика для ETS2 и ATS
# DriverDesk — a trucker's desk for ETS2 and ATS

**Почувствуйте себя настоящим дальнобойщиком в Европе.** DriverDesk превращает рейс в настоящую рабочую неделю: вы следите за временем вождения и отдыха по правилам ЕС, планируете маршрут с учётом запретов движения грузовиков в праздники и выходные в разных странах и решаете, где встать на перерыв и недельный отдых. Каждая смена, каждый час отдыха и каждый рейс — на счету, как у настоящих водителей.

**Feel like a real long-haul trucker in Europe.** DriverDesk turns every job into a real working week: you watch your driving and rest time under EU rules, plan your route around truck driving bans on holidays and weekends in different countries, and decide where to take your break and weekly rest. Every shift, every hour of rest and every trip counts, just like for real drivers.

Плагин для одиночной игры **Euro Truck Simulator 2** и **American Truck Simulator** (Windows; Steam Deck — через Proton).
По одной клавише (**Shift+F9**) поверх игры открывается окно: календарь с реальной датой и праздниками, тахограф (ETS2) или логбук HOS (ATS), запреты движения грузовиков в Европе, путевой журнал с прибылью и расходами и ТО. Клавиша **F9** — маленькое окно тахографа, **Shift+Alt+F9** — инструкция по правилам.

A single-player plugin for **Euro Truck Simulator 2** and **American Truck Simulator** (Windows; Steam Deck through Proton).
One key (**Shift+F9**) opens a window over the game: a calendar with a real date and holidays, a tachograph (ETS2) or an HOS logbook (ATS), truck driving bans in Europe, a trip log with profit and expenses, and maintenance. **F9** opens a small tachograph window, **Shift+Alt+F9** a rules guide.

> **Важно / Note.** Это не мод `.scs`, а плагин `.dll`: его нельзя выложить в Мастерскую Steam, только скачать отсюда. Версия 1.4.4.
> This is a `.dll` plugin, not an `.scs` mod, so it is not on the Steam Workshop. Version 1.4.4.
>
> **Что нового в 1.4.4 / New in 1.4.4:**
> - **Режим по двигателю, как в настоящем тахографе.** Остановились с работающим двигателем (например, на светофоре) — сразу «Иная работа» (молоточки); заглушили двигатель — сразу отдых (кровать). **Insert** переключает молоточки и кровать в обе стороны; поехали, завели или заглушили двигатель — снова по двигателю. Перемотка часов при погрузке и выгрузке в режиме иной работы засчитывается работой, сон, паром и поезд — отдыхом. Вернуть прежний режим (молоточки только по Insert): `other_work_auto = off` в `DriverDesk.ini`. / **Mode by the engine, as on a real tachograph.** Stop with the engine running (at traffic lights, say) and it is "Other work" (hammers) at once; switch the engine off and it is rest (bed) at once. **Insert** switches between hammers and bed both ways; driving off or starting / stopping the engine goes back to the engine rule. The time skip when loading or unloading in other-work mode counts as work; sleep, ferry and train count as rest. To get the old behaviour back (hammers only by Insert): `other_work_auto = off` in `DriverDesk.ini`.
> - **Режим переключается сразу**, без ожидания игровой минуты (Insert работает сразу после остановки). / **The mode switches at once**, without waiting for a game minute (Insert works right after you stop).
> - **Работает с модом освещения Snowy Moon** (и другими модами, которые кладут свой `dxgi.dll` в папку игры: ReShade, OptiScaler) — раньше окна плагина с ними не появлялись. / **Works with the Snowy Moon lighting mod** (and other mods that put their own `dxgi.dll` in the game folder: ReShade, OptiScaler) — before, the plugin windows did not show with them.
> - **Поддержка ReeferDesk 1.4.4** (плагин-пульт рефрижератора). / **Supports ReeferDesk 1.4.4** (the reefer control panel plugin).
>
> **Что нового в 1.4.3 / New in 1.4.3:**
> - **13 языков.** Окна, сообщения и инструкция (Shift+Alt+F9) — на русском, английском, испанском, португальском, немецком, французском, итальянском, польском, чешском, нидерландском, румынском, венгерском и турецком. Язык выбирается сам: при запуске — по языку Windows, потом — по языку игры; если такого языка нет, всё будет по-английски. Инструкция теперь переведена на все 13 языков (раньше — только русский и английский). / **13 languages.** Windows, notices and the guide (Shift+Alt+F9) are in Russian, English, Spanish, Portuguese, German, French, Italian, Polish, Czech, Dutch, Romanian, Hungarian and Turkish. The language is picked automatically: from Windows at start, then from the game; any other language falls back to English. The guide is now translated into all 13 languages (before, only Russian and English).
> - **Поддержка ReeferDesk 1.4.3** (плагин-пульт рефрижератора): оба плагина работают вместе, открытое окно одного закрывает окно другого. / **Supports ReeferDesk 1.4.3** (the reefer control panel plugin): both plugins work together, and opening one plugin's window closes the other's.
>
> **Что нового в 1.4.2 / New in 1.4.2:**
> - **Значок режима меняется сразу.** После нажатия **Insert** молоточки «Иная работа» появляются в окнах сразу, а после выключения (или когда грузовик просто остановился) сразу появляется кровать — раньше значок менялся только через игровую минуту. Сам счёт, как и раньше, начинается через одну игровую минуту (так устроена игра). / **The mode icon changes at once.** After pressing **Insert** the "Other work" hammers show in the windows right away, and after switching it off (or when the truck just stops) the bed shows right away; before, the icon changed only after a game minute. Counting still starts after one game minute (a game limitation).
>
> **Что нового в 1.4.1 / New in 1.4.1:**
> - **Компенсация сокращённого недельного отдыха — только целиком, как по правилам ЕС** (регламент 561/2006, ст. 8.7). Раньше любой отдых сверх 11 ч (или сверх 45 ч) уменьшал долг по частям. Теперь долг снимается, только если компенсация взята одним куском вместе с отдыхом не меньше 9 ч: 11 ч + компенсация, 9 ч + компенсация (тогда этот отдых считается сокращённым) или 45 ч + компенсация. Если долгов несколько, первым гасится самый старый. Спасибо игроку за замечание. / **Compensation for a reduced weekly rest is counted only in one block, as EU rules require** (Regulation 561/2006, Art. 8(7)). Before, any rest longer than 11 h (or 45 h) reduced the debt bit by bit. Now the debt is cleared only when the compensation is taken in one piece attached to a rest of at least 9 h: 11 h + compensation, 9 h + compensation (that rest then counts as reduced) or 45 h + compensation. With several debts, the oldest is cleared first. Thanks to the player who reported it.
>
> **Что нового в 1.4 / New in 1.4:**
> - **«Иная работа» при погрузке и выгрузке.** Игра при погрузке и выгрузке перематывает часы. Раньше плагин считал эту перемотку отдыхом. Теперь, если перед погрузкой или выгрузкой включить режим «Иная работа» (**Insert**, значок молоточков), перемотанное время засчитывается иной работой: рабочая смена идёт, счётчики «сейчас / в смене / за неделю» растут, идущий перерыв или отдых прерывается (в ATS время входит в окно 14 ч и цикл 70 ч). Появляется сообщение «Иная работа: +N мин». Без режима перемотка, как и раньше, считается отдыхом. Перемотка дольше 4 ч (например, сон с забытым режимом) всегда отдых. / **"Other work" when loading and unloading.** The game skips the clock when you load and unload. Before, the plugin counted this skip as rest. Now, if you switch on "Other work" (**Insert**, the hammers icon) before loading or unloading, the skipped time counts as other work: the working shift runs, the "now / this shift / this week" counters grow, a break or rest in progress is interrupted (in ATS the time goes into the 14 h window and the 70 h cycle). A message "Other work: +N min" appears. Without the mode the skip still counts as rest. A skip longer than 4 h (for example, sleep with the mode left on) is always rest.
>
> **Что нового в 1.3.9 / New in 1.3.9:**
> - **Исправлена ошибка в мини-окне тахографа (ETS2):** если до лимита за две недели (90 ч) оставалось меньше, чем до лимита за неделю (56 ч), окно всё равно показывало 56 ч за неделю, 9 ч вождения за смену и 4:30 до перерыва. Теперь «Неделя», «Вождение за смену» (и 10-й час) и «До перерыва» не больше реального остатка по неделе и по двум неделям. **То же в ATS:** «Вождение за смену» и «До перерыва» не больше остатка цикла 70 ч за 8 дней. / **Fixed a bug in the small tachograph window (ETS2):** when less was left of the two-week limit (90 h) than of the weekly limit (56 h), the window still showed 56 h per week, 9 h of driving per shift and 4:30 until the break. Now "Week", "Driving this shift" (and the 10th hour) and "Until break" never show more than what is really left for the week and for the two weeks. **Same in ATS:** "Driving this shift" and "Until break" never show more than what is left of the 70 h / 8 day cycle.
> - **Мини-окно (F9) в виде прибора тахографа:** корпус, светлый ЖК-экран, значок режима (руль, кровать, молоточки), цифры обычным крупным шрифтом. Прежний вид — `mini_look = classic` в `DriverDesk.ini`. / **The small window (F9) looks like a tachograph unit:** a case, a light LCD screen, a mode icon (steering wheel, bed, hammers), digits in a plain large font. The old look is `mini_look = classic` in `DriverDesk.ini`.
>
> **Что нового в 1.3.8 / New in 1.3.8:**
> - **Считается только грузовик.** На легковой машине (DLC Ford в ATS, моды) и на автобусе (DLC автобусов ETS2) вождение, километры и топливо не считаются, а время идёт тахографу как отдых. Список марок и моделей — строка `non_truck` в `DriverDesk.ini`, туда можно дописать свой мод. / **Only the truck counts.** In a car (Ford DLC in ATS, mods) or a bus (ETS2 bus DLC) driving, distance and fuel are not counted and the time goes to the tachograph as rest. The list of brands and models is the `non_truck` line in `DriverDesk.ini`; add your own mod there.
> - **Стартовая дата игры.** При открытом окне **Num+ / Num−** меняют месяц, **Ctrl+Num+ / Ctrl+Num−** — год, с которых идёт календарь профиля (день недели остаётся тем же). Поворотники по-прежнему только листают календарь. Новый профиль по умолчанию начинается 4 мая 2020 (`new_profile_date`). / **Start date of your game.** With the window open, **Num+ / Num-** change the month and **Ctrl+Num+ / Ctrl+Num-** the year the profile calendar runs from (the weekday stays the same). The blinkers still only page through the calendar. A new profile starts on 4 May 2020 by default (`new_profile_date`).
> - **Австрия:** каждую ночь 22:00–05:00 запрет для всех грузовиков; исключения — грузы из списка ниже. / **Austria:** every night 22:00–05:00 a ban for all trucks; exceptions are the cargoes listed below.
> - **Грузы без запретов движения** теперь только: свежие скоропортящиеся продукты, срезанные цветы и цветы в горшках, живой скот, почта и топливо. Опасные грузы ADR больше не исключение. / **Cargoes exempt from driving bans** are now only fresh perishable food, cut and potted flowers, live animals, mail and fuel. ADR dangerous goods are no longer exempt.
> - **Техобслуживание:** убраны строки «Техосмотр» и «Поверка тахографа», остались пункты по пробегу. / **Maintenance:** the "Annual inspection" and "Tachograph calibration" lines are removed; mileage items remain.
> - Исправлен возможный вылет ETS2 при запуске вместе с другими плагинами, которые рисуют поверх игры. / Fixed a possible ETS2 crash on start together with other plugins that draw over the game.
> - Инструкция (Shift+Alt+F9) дополнена: поворотники листают календарь, Num± меняют стартовую дату. / The guide (Shift+Alt+F9) explains the blinkers (paging) and Num± (start date).
>
> **Что нового в 1.3.7 / New in 1.3.7:**
> - **Режим «Иная работа» (молоточки тахографа), клавиша Insert.** Нажмите, пока грузовик стоит и вы загружаетесь, разгружаетесь или оформляете документы: рабочая смена продолжает идти, но это не вождение и не отдых, идущий перерыв или отдых прерывается и не засчитывается (в ATS время входит в окно 14 ч и цикл 70 ч). Режим сам выключается, когда вы поедете, или повторным нажатием Insert; клавишу можно поменять строкой `other_work_key` в `DriverDesk.ini`. / **"Other work" mode (the tachograph hammers), key Insert.** Press it while the truck stands and you load, unload or do paperwork: the working shift keeps running, but this is neither driving nor rest, a break or rest in progress is interrupted and does not count (in ATS the time counts toward the 14 h window and the 70 h cycle). It switches off by itself when you drive, or press Insert again; change the key with `other_work_key` in `DriverDesk.ini`.
> - **Счётчики иной работы:** в мини-окне минуты видны слева от времени «до перерыва», в большом окне — строка «сейчас / в смене / за неделю» (в ATS — «сейчас / в смене»); данные смены и недели сохраняются. / **Other-work counters:** the small window shows the minutes left of "time to break", the main window has a "now / this shift / this week" line (ATS: "now / this shift"); shift and week values are saved.
> - **Переключение из любого режима в любой другой занимает одну игровую минуту** — плагин считает время по игровым минутам, это ограничение игры. / **Switching from any mode to any other takes one game minute** — the plugin counts time in game minutes, this is a limit of the game.
> - **Мини-окно ETS2, четвёртая строка:** остаток вождения за неделю (56 ч), за две недели (90 ч) и время до недельного отдыха, в одну строку; зелёный, оранжевый при остатке меньше часа, красный при превышении. Размер окна не изменился. / **Small window (ETS2), fourth row:** driving time left this week (56 h), over two weeks (90 h) and time to the weekly rest, in one row; green, orange when less than an hour is left, red when exceeded. The window size is unchanged.
> - **Исландия (ETS2, DLC Iceland):** города (Рейкьявик, Акюрейри и др.), название страны на всех языках, праздники: Новый год, Великий четверг, Страстная пятница, Пасха, Пасхальный понедельник, Первый день лета, 1 мая, Вознесение, Троица, Духов день, национальный день 17 июня, День торговли, 24, 25, 26 и 31 декабря. Общих запретов движения для грузовиков в Исландии нет; в сочельник и в канун Нового года выходной с 13:00 (в календаре отмечен весь день). / **Iceland (ETS2, Iceland DLC):** cities (Reykjavik, Akureyri, etc.), the country name in all languages, public holidays: New Year, Maundy Thursday, Good Friday, Easter Sunday, Easter Monday, First Day of Summer, 1 May, Ascension, Whit Sunday, Whit Monday, National Day (17 June), Commerce Day, 24, 25, 26 and 31 December. There are no general truck driving bans in Iceland; on Christmas Eve and New Year's Eve the day off starts at 13:00 (the calendar marks the whole day).
> - **Инструкция (Shift+Alt+F9)** дополнена: раздел «Иная работа», правило одной игровой минуты; внизу большого окна — подпись «Insert — Иная работа». / The **guide (Shift+Alt+F9)** is extended with an "Other work" section and the one-game-minute rule; the main window footer shows "Insert — Other work".
>
> **Что нового в 1.3.6 / New in 1.3.6:**
> - Еженедельный отдых привязан к календарной неделе: второй отдых от 24 часов в ту же неделю (например, после парома) не даёт нарушения и нового долга. / Weekly rest is tied to the calendar week: a second rest of 24+ hours in the same week (for example after a ferry) no longer causes a violation or a new debt.
>
> **Что нового в 1.3.5 / New in 1.3.5:**
> - «До перерыва» больше не показывает времени, чем осталось вождения и рабочей смены: сначала до 9 и 13 часов, затем жёлтым остаток запаса (10-й час, смена до 15 часов). / "Until break" no longer shows more time than is left to drive or left in the working shift: first up to 9 and 13 hours, then the remaining reserve in yellow (10th hour, shift up to 15 hours).
>
> **Что нового в 1.3.3 / New in 1.3.3:**
> - В исключения из запретов движения добавлены 13 рефгрузов моего мода экономики. Без этого мода плагин работает как раньше. / 13 reefer cargoes from my economy mod are now exempt from truck bans. Without that mod the plugin works as before.
>
> **Что нового в 1.3.2 / New in 1.3.2:**
> - Исправлено: не считались время до перерыва 45 минут, вождение за смену и за неделю. / Fixed: time to the 45-minute break, driving per shift and per week were not counting.
> - 144 часа до недельного отдыха не идут, пока после включения или обнуления тахографа грузовик ни разу не поехал. / The 144 h weekly clock does not run until the truck first moves after the tachograph is turned on or reset.
> - Всплывающие сообщения держатся 3,5 секунды вместо 20. / Notices stay on screen for 3.5 seconds instead of 20.
>
> **Что нового в 1.3 / New in 1.3:**
> - **Мини-окно (F9)** теперь с четырьмя строками: до перерыва, вождение за смену, до конца смены, до недельного отдыха. Жёлтый запас («+1:00 — 10-й час», «+2:00 до 15 ч») показывается отдельно; сверху справа мелко — сколько отдыха уже набрано. / **Mini window (F9)** now has four rows: time to the break, driving this shift, shift end, weekly rest. The amber reserve ("+1:00 — 10th hour", "+2:00 to 15 h") is shown separately; the top right shows how much rest you have already taken.
> - **10-й час и смены до 15 ч**: в большом окне счётчики «N из 2» (10-й час, по календарной неделе) и «N из 3» (смена до 15 ч). Правило ETS2: после смены дольше 13 ч отдых засчитывается как 9 ч. / **10th hour and shifts up to 15 h**: counters "N of 2" (10th hour, per calendar week) and "N of 3" (shift up to 15 h). ETS2 rule: after a shift longer than 13 h the rest counts as 9 h.
> - **Блок отдыха** в большом окне: сколько нужно (11 или 9 ч), сколько осталось, счёт идёт и после 11 ч (ATS: перерыв 30 мин, 10 ч, 34 ч). / **Rest block** in the main window: how much is required (11 or 9 h), how much is left (ATS: 30-min break, 10 h, 34 h).
> - **Журнал с финансами**: прибыль за месяц, расходы (топливо по ценам стран/штатов, штрафы, дороги и паромы), остаток и строка по каждому рейсу. Баланс банка и покупки игра плагину не отдаёт. / **Trip log with finances**: monthly profit, expenses (fuel at country/state prices, fines, tolls and ferries), the balance and a line for every trip. The bank balance and purchases are not available to plugins.
> - **Синхронизация между устройствами** (ПК и Steam Deck): данные профиля дублируются в `DriverDesk_data.ini` в папке профиля игры (Steam Cloud) и сливаются при загрузке. Нужна версия 1.3 на каждом устройстве. / **Sync between devices** (PC and Steam Deck): profile data is also kept in `DriverDesk_data.ini` in the game profile folder (Steam Cloud) and merged on load. Version 1.3 is needed on every device.
> - **Инструкция** на экране (**Shift+Alt+F9**): правила ЕС / HOS, цвета, клавиши. / An on-screen **guide** (**Shift+Alt+F9**): EU / HOS rules, colours, keys.
> - **Новые сообщения** за 1 час до конца вождения за смену и до конца рабочей смены; счётчик нарушений за смену, неделю и месяц. / **New notices** 1 hour before the end of driving for the shift and of the working shift; violation counter per shift, week and month.
> - Исправлено: после включения тахографа смена начиналась сразу — теперь с первой минуты вождения. / Fixed: after switching the tachograph on the shift started at once, now it starts with the first minute of driving.
> - **Клавиша тахографа изменена с Alt+F9 на Ctrl+Shift+F9.** Открытое окно закрывает другое. / **The tachograph key changed from Alt+F9 to Ctrl+Shift+F9.** Opening one window closes another.
>
> **Клавиши / Keys:** **Shift+F9** — большое окно / main window; **F9** — мини-окно / mini window; **Insert** — иная работа / other work; **Ctrl+Shift+F9** — тахограф (HOS) вкл/выкл (при включении обнуляется) / tachograph (HOS) on/off (resets when switched on); **Shift+Alt+F9** — инструкция / guide; **Num+ / Num−** — стартовая дата: месяц / start date: month; **Ctrl+Num+ / Ctrl+Num−** — стартовая дата: год / start date: year (поворотники только листают календарь / blinkers only page the calendar).
>
> **Мои моды в Steam / My mods on Steam:** [Euro Truck Simulator 2](https://steamcommunity.com/sharedfiles/filedetails/?id=3824174228) · [American Truck Simulator](https://steamcommunity.com/sharedfiles/filedetails/?id=3826454951)

---

## Скриншоты / Screenshots

> Это пример окна на тестовых данных (рисуется самим плагином), а не снимок из игры. / A sample window with test data rendered by the plugin itself, not an in-game capture.

**ETS2** — календарь с днями запрета (красные рамки), тахограф, запреты в стране и у соседей, строка о грузе, журнал и ТО.

| Русский | English |
|---|---|
| ![ETS2 ru](docs/ets2_ru.png) | ![ETS2 en](docs/ets2_en.png) |

**ATS** — календарь, логбук HOS, журнал и ТО (мили, галлоны).

| Русский | English |
|---|---|
| ![ATS ru](docs/ats_ru.png) | ![ATS en](docs/ats_en.png) |

**Мини-окно тахографа (клавиша F9) / Mini tachograph window (F9)** — слева вверху экрана, в стиле тахографа. / Top-left corner of the screen, tachograph style.

| ETS2, русский | ETS2, English | ATS, English |
|---|---|---|
| ![mini ru](docs/ets2_ru_mini.png) | ![mini en](docs/ets2_en_mini.png) | ![mini ats](docs/ats_en_mini.png) |

**Инструкция (Shift+Alt+F9) / Guide (Shift+Alt+F9)**

| Русский | English |
|---|---|
| ![guide ru](docs/ets2_ru_help.png) | ![guide en](docs/ets2_en_help.png) |

---
## Что умеет / Features

| | ETS2 | ATS |
|---|---|---|
| Календарь, часовой пояс страны/штата, праздники / Calendar, time zone, holidays | ✔ | ✔ |
| Тахограф ЕС 561/2006 / EU tachograph | ✔ | — |
| Логбук HOS (FMCSA) / US HOS logbook | — | ✔ |
| Запреты движения грузовиков, исключения для грузов / Truck bans, cargo exemptions | ✔ | — |
| Путевой журнал, расход топлива / Trip log, fuel | ✔ | ✔ (мили, галлоны) |
| ТО по пробегу / Maintenance by mileage | ✔ | ✔ |
| Мини-окно тахографа (F9) / Mini tachograph window (F9) | ✔ | ✔ |
| Инструкция на экране (Shift+Alt+F9) / On-screen guide | ✔ | ✔ |
| 13 языков (выбор по Windows и игре) / 13 languages (picked from Windows and the game) | ✔ | ✔ |
| Журнал: прибыль, расходы, остаток / Log: profit, expenses, balance | ✔ | ✔ |
| Синхронизация ПК ↔ Steam Deck / PC ↔ Steam Deck sync | ✔ | ✔ |
| Счётчик нарушений за смену, неделю, месяц / Violation counter: shift, week, month | ✔ | ✔ |
| Сообщения на экране (за 60, 30 и 15 минут) / On-screen notices (60, 30 and 15 min) | ✔ | ✔ |

## Календарь / Calendar

**Зачем.** В играх нет настоящего календаря: идут часы и дни недели, но нет числа и месяца. Календарь сопоставляет игровые дни с реальными датами, чтобы вы знали, **какое сегодня число, какой день недели и какой праздник** в стране, где стоит грузовик. Это нужно для запретов движения (они привязаны к воскресеньям, праздникам и летним субботам), для тахографа (неделя считается по календарю) и просто для атмосферы.

**Как работает.** У каждого профиля игры своя дата: при первом запуске она берётся из `new_profile_date` в настройках (по умолчанию 4 мая 2020), потом идёт сама вместе с игровым временем. День недели в календаре всегда совпадает с игрой. Время показывается **по часовому поясу той страны или штата, где сейчас грузовик** (страна определяется по ближайшему городу). Праздники страны — оранжевые числа, красные рамки — дни запрета движения грузовиков (ETS2). **Праздники.** В ETS2 — праздники стран Европы (с названиями, в том числе религиозные, от Пасхи). В ATS — **федеральные праздники США и праздники отдельных штатов**: например, День независимости Техаса и Сан-Хасинто в Техасе, Nevada Day в Неваде, Pioneer Day в Юте, Mardi Gras в Луизиане, César Chávez Day в Калифорнии. Названия — на языке игры (13 языков), в календаре — оранжевые числа и список под сеткой. Если праздник выпадает на выходной, перенос на понедельник/пятницу не учитывается. Месяцы листаются **поворотниками** (левый — назад, правый — вперёд) — это только просмотр. **Стартовая дата** вашей игры (месяц и год, с которых идёт календарь профиля) меняется при открытом окне клавишами **Num+ / Num−** (месяц) и **Ctrl+Num+ / Ctrl+Num−** (год); день недели остаётся тот же. Когда наступает другое время года, на экране появляется сообщение — например, чтобы подключить зимний мод на графику.

**What it is for.** The games have no real calendar: you get the clock and the weekday, but no day of the month. The calendar maps game days to real dates so you know the date, weekday and **public holiday in the country where your truck is**. Bans, the tachograph week and seasons all depend on it. Each profile has its own date; the time follows the **time zone of the country/state you are in**. Months are flipped with the turn signals (viewing only). The **start date** of your game (the month and year the profile calendar runs from) is changed with **Num+ / Num-** (month) and **Ctrl+Num+ / Ctrl+Num-** (year) while the window is open; the weekday stays the same. Holidays: European national holidays in ETS2; US federal and state-specific holidays in ATS (e.g. Texas Independence Day, Nevada Day, Pioneer Day in Utah, Mardi Gras in Louisiana); an observed day off when a holiday falls on a weekend is not modelled.

## Тахограф ЕС (ETS2) / EU tachograph (ETS2)

Упрощённая модель регламента ЕС 561/2006. Плагин считает «вождением» каждую игровую минуту, когда грузовик едет быстрее 1 км/ч, а всё остальное время (стоянка, сон, паром, поезд) — отдыхом.

| Режим / Rule | Лимит / Limit |
|---|---|
| Непрерывное вождение / Continuous driving | 4 ч 30 мин → перерыв 45 мин (или 15 + 30) |
| Дневное вождение / Daily driving | 9 ч, дважды в неделю можно 10 ч |
| Смена (окно) / Shift window | 24 ч минус ежедневный отдых: **13 ч** при отдыхе 11 ч или **15 ч** при сокращённом 9 ч (не более 3 раз между еженедельными); вождение 9/10 ч должно уместиться в смену |
| За неделю / Per week | 56 ч |
| За две недели подряд / Per two weeks | 90 ч |
| Ежедневный отдых / Daily rest | 11 ч (или 3 + 9), сокращённый 9 ч — не более 3 раз между еженедельными отдыхами |
| Еженедельный отдых / Weekly rest | 45 ч или сокращённый 24 ч (после сокращённого — обязательно 45 ч); начать не позже чем через 6 × 24 ч |

**Выключить тахограф** (в ATS — логбук HOS) можно кнопкой **Ctrl+Shift+F9**: счёт и сообщения отключаются, при включении счёт начинается заново; состояние запоминается, клавишу можно поменять в `DriverDesk.ini` (`tachograph_key`). В окне — полосы с остатком времени и подсказки «начать отдых до …». Если прошлый еженедельный отдых был **сокращённым (24 ч)**, плагин пишет «следующий — обязательно полный 45 ч», во время отдыха показывает, **сколько осталось до 45 часов**, а если игрок снова отдохнёт меньше 45 часов, выводит красное предупреждение. **Компенсация:** недобранное до 45 ч время нужно компенсировать **не позднее конца третьей недели** после недели сокращённого отдыха. Плагин считает долг, показывает «осталось H:MM до <срок>» (оранжевым, красным — если срок вышел) и зачитывает излишек отдыха: сверх 45 ч у еженедельного или сверх 11 ч у ежедневного отдыха (компенсацию можно присоединить к любому отдыху от 9 ч). На экране появляются сообщения: за 30 минут до перерыва, при превышении 4:30, за 1 час до конца окна смены, за 15 минут до конца дневной нормы, при превышении нормы, **за 1 час до еженедельного отдыха** (если прошлый был сокращённым — «обязательно 45 часов», иначе «можно 24 или 45 часов»; при долге по компенсации дописывается, сколько осталось), **за 1 час до лимита 56 часов в неделю и 90 часов за две недели** и когда пора на еженедельный отдых. В ATS (HOS) перерыв — за 30 минут, 11 часов вождения и окно 14 часов — за 1 час.

**Версия 1.1:** новые сообщения о перерыве, окне смены, еженедельном отдыхе и лимитах 56/90 часов (см. выше).

**Версия 1.2 — ещё по одному сообщению за 15 минут:** до обязательного перерыва (конец 4:30 вождения), до конца окна смены, до начала еженедельного отдыха и до лимита 56 часов в неделю. В ATS (HOS): до перерыва, до конца 11 часов вождения, до конца окна 14 часов и до конца цикла 70 часов (потом нужен отдых 34 часа). Каждое сообщение показывается один раз за эпизод. / **Version 1.2 — one more warning 15 minutes before:** the required break (end of 4:30 driving), the end of the shift window, the weekly rest and the 56 h weekly limit. ATS (HOS): the break, the end of 11 h driving, the end of the 14 h window and the end of the 70 h cycle (a 34 h restart is needed after it). Each warning is shown once per episode.

### Мини-окно тахографа (F9) / Mini tachograph window (F9)

Маленькое окно **слева вверху** экрана в стиле тахографа (тёмная панель, янтарные цифры). Открывается и закрывается клавишей **F9** (без Shift/Ctrl/Alt; клавишу можно поменять строкой `mini_window` в `DriverDesk.ini`). Показывает три времени:
- **До конца смены** — окно смены: ETS2 13 или 15 ч, ATS 14 ч;
- **До перерыва** — ETS2 до конца 4:30 вождения, ATS до конца 8 ч без перерыва;
- **До недельного отдыха** — ETS2: сколько осталось до конца 144 часов после прошлого еженедельного отдыха; ATS: сколько осталось из 70 часов за 8 дней (потом нужен отдых 34 часа).

**С версии 1.3** строк четыре: до перерыва, вождение за смену (с жёлтым запасом «+1:00», «10-й час»), до конца смены (с запасом «+2:00 до 15 ч») и до недельного отдыха. Зелёные цифры — всё в норме, жёлтые — идёт запас (большие цифры стоят «0:00», отсчитывается запас), **оранжевые** — мало времени до перерыва или недельного отдыха, **красные со знаком «−»** — лимит превышен. Справа вверху мелко — «отдых 0:20 / 0:45» (сколько отдыха набрано и сколько нужно). Справа вверху — «в пути» или «отдых H:MM»; если тахограф выключен (Ctrl+Shift+F9) — «выключен». Подсказка про клавишу F9 есть и в большом окне, внизу.

A small tachograph-style window in the **top-left corner** of the screen (dark panel, amber digits), opened and closed with **F9** (no modifiers; change the `mini_window` line in `DriverDesk.ini`). It shows three times: **time to the end of the shift** (shift window: 13/15 h in ETS2, 14 h in ATS), **time to the break** (end of 4:30 of driving in ETS2, 8 h without a break in ATS) and **time to the weekly rest** (ETS2: what is left of the 144 h after the previous weekly rest; ATS: what is left of the 70 h in 8 days, after which a 34 h restart is needed). Digits turn orange when little time is left (under 1 h for the shift and the weekly rest, under 30 min for the break) and red with a minus sign when the time is over. The top-right shows "driving" or "rest H:MM", or "off" when the tachograph is switched off (Ctrl+Shift+F9). **Since 1.3** it has four rows: break, driving this shift (with an amber reserve "+1:00", "10th hour"), shift end (with a "+2:00 to 15 h" reserve) and weekly rest. Green = normal, amber = a reserve is being used, orange = little time left, red with a minus = limit exceeded.

### Нарушения режима труда и отдыха / Driving and rest time violations

В большом окне, **под показаниями тахографа** (в ATS — под логбуком HOS), три счётчика: нарушения **за смену, за неделю и за месяц** (красные, если больше нуля). Каждое превышение лимита считается **один раз за эпизод**, и только пока вы едете.
- **ETS2:** больше 4:30 без перерыва, превышение дневного вождения, выход за окно смены, больше 56 ч за неделю, больше 90 ч за две недели, еженедельный отдых не начат за 144 часа, снова сокращённый еженедельный отдых подряд, просрочена компенсация.
- **ATS:** больше 8 часов без перерыва, больше 11 часов вождения, выход за окно 14 часов, превышение цикла 70 часов.

Счётчик смены обнуляется новым ежедневным отдыхом (в ATS — отдыхом 10 часов), недельный — со сменой недели, месячный — со сменой месяца в календаре игры. Данные хранятся по профилям в `DriverDesk_data.ini`; при включении тахографа кнопкой Ctrl+Shift+F9 счётчики обнуляются.

Under the tachograph readings (under the HOS logbook in ATS) the main window shows three counters: violations **per shift, per week and per month** (red when above zero). Each exceeded limit is counted **once per episode**, and only while driving. ETS2: more than 4:30 without a break, the daily driving limit, the shift window, 56 h per week, 90 h per two weeks, the weekly rest not started within 144 h, a reduced weekly rest twice in a row, a missed compensation deadline. ATS: more than 8 h without a break, more than 11 h of driving, the 14 h window, the 70 h cycle. The shift counter resets with a new daily rest (10 h off duty in ATS), the weekly one when the week changes, the monthly one when the calendar month changes. The data is stored per profile in `DriverDesk_data.ini`; switching the tachograph on with Ctrl+Shift+F9 resets the counters.

### Иная работа (Insert) и Исландия / Other work (Insert) and Iceland

**Иная работа** — режим «молоточки» тахографа: нажмите **Insert**, пока грузовик стоит и вы загружаетесь, разгружаетесь или оформляете документы. Рабочая смена продолжает идти, но это не вождение и не отдых: идущий перерыв или отдых прерывается и не засчитывается (в ATS время входит в окно 14 ч и цикл 70 ч). В мини-окне минуты видны слева от «До перерыва», в большом окне — строка «сейчас / в смене / за неделю». С версии 1.4.4 режим идёт по двигателю, как в настоящем тахографе: стоите с работающим двигателем — молоточки сразу, заглушили — кровать сразу; **Insert** переключает молоточки и кровать в обе стороны, а когда поедете или заведёте / заглушите двигатель, снова решает двигатель (клавишу можно поменять строкой `other_work_key`, автоматику выключить — `other_work_auto = off` в `DriverDesk.ini`). **Значок режима меняется сразу, а время плагин считает по игровым минутам — это ограничение игры.** В мини-окне ETS2 четвёртая строка показывает остаток вождения за неделю (56 ч), за две недели (90 ч) и время до недельного отдыха.

**Исландия (ETS2, DLC Iceland):** города, праздники (Великий четверг, Первый день лета, 17 июня, День торговли, Рождество и др.); общих запретов движения для грузовиков в Исландии нет.

**Other work** is the tachograph "hammers" mode: press **Insert** while the truck stands when you load, unload or do paperwork. The working shift keeps running, but this time is neither driving nor rest: a break or rest in progress is interrupted and does not count (in ATS the time counts toward the 14 h window and the 70 h cycle). The small window shows the minutes left of "Break in"; the big window has a "now / this shift / this week" line. Since 1.4.4 the mode follows the engine, as on a real tachograph: standing with the engine running gives hammers at once, engine off gives the bed at once; **Insert** switches between hammers and bed both ways, and when you drive off or start / stop the engine the engine decides again (change the key with `other_work_key`, turn the automatic mode off with `other_work_auto = off` in `DriverDesk.ini`). **The mode icon changes at once, while the plugin counts time in game minutes — this is a limit of the game.** In ETS2 the fourth row of the small window shows driving time left this week (56 h), over two weeks (90 h) and time to the weekly rest.

**Iceland (ETS2, Iceland DLC):** cities, public holidays (Maundy Thursday, First Day of Summer, 17 June, Commerce Day, Christmas, etc.); there are no general truck driving bans in Iceland.

## Логбук HOS (ATS) / HOS logbook (ATS)

Американский аналог тахографа (правила FMCSA для грузовиков, перевозящих грузы): **11 часов** вождения за смену, **окно смены 14 часов** (идёт без остановки с первой минуты вождения после отдыха), перерыв **30 минут** после 8 часов вождения, **70 часов за 8 дней**. **10 часов** отдыха сбрасывают смену, **34 часа** — цикл 70/8. Упрощено: в смене считается только вождение; режимы «спальное место» и «личное пользование» не учитываются.

The US counterpart of the tachograph (FMCSA rules for property-carrying drivers): 11 h driving per shift, a 14-hour shift window, a 30-min break after 8 h of driving, 70 h in 8 days; 10 h off duty resets the shift, 34 h resets the cycle. Sleeper-berth split and personal conveyance are not modelled.

## Запреты движения грузовиков (ETS2) / Truck driving bans (ETS2)

**Зачем.** В Европе в воскресенья, праздники, а в ряде стран и по субботам летом тяжёлым грузовикам (> 7,5 т) нельзя ехать — иначе штраф. Плагин показывает это заранее, чтобы вы не встали на границе на сутки.

**Как работает.** По положению грузовика плагин определяет страну и показывает в окне блоки:
- **«Здесь»** — запреты сегодня и завтра, ближайший запрет в ближайшие 14 дней, праздники с названиями («15.08 — Успение: 00:00–22:00»). Идущий сейчас запрет подсвечен красным.
- **«Соседние страны»** — кратко по каждой соседней стране (международный код: D, A, I, F, PL …): запрет сегодня и завтра. Пригодится заранее выбрать маршрут.
- **«Пункт назначения»** — запреты в стране, куда вы везёте груз.
- Календарь отмечает дни запрета красной рамкой; ежедневные ночные запреты (Швейцария, Австрия, Черногория) идут отдельной строкой.
- За **30 минут до начала запрета** приходит сообщение на экран.

Данные есть по **Германии, Австрии, Швейцарии, Франции, Италии, Польше, Чехии, Словакии, Венгрии, Словении, Хорватии, Люксембургу и Черногории**. Для Испании показываются праздники и отдельные участки в особые дни, для Португалии — только ADR, для Лондона — зона LLCS; в Великобритании, Болгарии и Румынии общих запретов нет.

### На какие грузы запрет не распространяется / Cargo exemptions

В большинстве стран запрет **не касается** части грузов. Плагин смотрит, какой груз у вас в рейсе, и **в окне Shift+F9 (в разделе «Запреты движения», в любой стране, в том числе там, где запретов нет, например в Испании) пишет одну строку**: «Груз: Говядина — запрет не действует» (зелёная) или «Груз: Игрушки — запрет действует» (красная). Если груз из списка исключений, **сообщения о запрете не приходят** — вы едете без лишних отвлечений.

Освобождены (в игре около 80 грузов) в первую очередь:
- **скоропортящиеся продукты** — мясо, птица, рыба, молочные продукты и сыры, овощи, фрукты, цветы, вакцины;
- **молоко** (в цистерне и в тенте);
- **живые животные** — скот, свиньи, овцы;
- **опасные грузы (ADR)** — топливо, газы, кислоты и щёлочи, химикаты, взрывчатка, медицинские отходы и т. п.;
- **почта и авиапочта**.

Исключение — **Швейцария**: там запрет действует **для всех грузов без исключений** (нужно особое разрешение), поэтому для неё плагин всегда показывает «запрет для всех грузов».

Список — по правилам стран и отметкам автора, он упрощён: на деле условия зависят от страны, веса груза и пробега.

---

## Путевой журнал и ТО / Trip log and maintenance

- **Журнал:** каждый рейс — груз, откуда и куда, расстояние, доход, штрафы, платные дороги и паромы, расход топлива (л/100 км или миль/галлон) за рейс и за месяц, порожний пробег. В ATS — мили и галлоны США.
- **ТО по пробегу:** масло и фильтры, топливный и воздушный фильтры, тормоза, масло КПП и мостов, годовой техосмотр (в ETS2 ещё поверка тахографа). Счётчик сбрасывается, когда вы ремонтируете износ детали в сервисе.

## Совет: вместе с плагином на ходьбу / Tip: use it together with a walking plugin

**RU.** Для более реалистичной и удобной игры советую ставить DriverDesk вместе с плагином на ходьбу **TM Real Walk** (автор Izuan Bakar, TM Modding Studio; сторонний платный плагин, к DriverDesk отношения не имеет). По описанию автора, в нём есть **сон в любом месте**: режим отдыха в кабине (по умолчанию Shift+R), и можно спать на любой парковке. Поэтому **перерывы и еженедельные отдыхи можно делать там, где вам удобно**, а DriverDesk при этом считает время тахографа и подсказывает, когда пора остановиться и сколько ещё нужно отдохнуть. Плагины работают независимо и не мешают друг другу: клавиши DriverDesk — Shift+F9, F9, Ctrl+Shift+F9 и Shift+Alt+F9, у TM Real Walk — F8, F10 и их сочетания.

**EN.** For a more realistic and more convenient game I recommend using DriverDesk together with the walking plugin **TM Real Walk** (by Izuan Bakar, TM Modding Studio; a third-party paid plugin, not related to DriverDesk). According to its author it includes **sleeping anywhere**: a rest mode in the cab (Shift+R by default) that lets you sleep in any parking spot. So you can take **breaks and weekly rests wherever it suits you**, while DriverDesk tracks the tachograph time and tells you when to stop and how much rest is still needed. The two plugins are independent and do not conflict: DriverDesk uses Shift+F9, F9, Ctrl+Shift+F9 and Shift+Alt+F9, TM Real Walk uses F8, F10 and their combinations.

## Совет: мод на экономику со сроками доставки / Tip: an economy mod with longer delivery deadlines

**RU.** С тахографом (перерывы 45 минут, отдых 11 часов, недельный отдых) в стандартные сроки доставки, которые задали разработчики игры, успевать трудно. Советую поставить мод на экономику, который **добавляет или увеличивает срок доставки** и делает его точнее, например мои моды: [экономика ETS2](https://steamcommunity.com/sharedfiles/filedetails/?id=3823572046) и [экономика ATS](https://steamcommunity.com/sharedfiles/filedetails/?id=3826293113) в Мастерской Steam. Можно взять и любой другой мод с похожим действием.

**EN.** With a tachograph (45-minute breaks, 11 h daily rest, weekly rest) it is hard to make it to the unloading within the standard delivery deadlines set by the game developers. I recommend an economy mod that **adds or lengthens the delivery time** and makes it more accurate, for example my mods: [economy for ETS2](https://steamcommunity.com/sharedfiles/filedetails/?id=3823572046) and [economy for ATS](https://steamcommunity.com/sharedfiles/filedetails/?id=3826293113) on the Steam Workshop. Any other mod that does the same will work too.

## Установка / Installation

1. Скопируйте `DriverDesk.dll` в папку / Copy `DriverDesk.dll` to:
   - ETS2: `…\Euro Truck Simulator 2\bin\win_x64\plugins\`
   - ATS: `…\American Truck Simulator\bin\win_x64\plugins\`

   Если папки `plugins` нет — создайте. Один и тот же файл подходит для обеих игр / The same file works for both games.
2. Запустите игру. Рядом появятся `DriverDesk.ini` (настройки) и `DriverDesk_data.ini` (ваши данные: журнал, тахограф, ТО).
3. Нажмите **Shift+F9** / Press **Shift+F9**.

**Steam Deck:** та же папка `bin/win_x64/plugins`, запуск игры через Proton (не родная Linux-версия).

**Удаление / Uninstall:** удалите три файла `DriverDesk*` из `plugins`.

## Важно / Notes

- Только одиночная игра, **не для TruckersMP**. / Single-player only, **not for TruckersMP**.
- Игра не передаёт плагину погоду и страну: страна определяется по ближайшему городу, у границы возможны ошибки. / The country is taken from the nearest city, so it may be wrong near a border.
- Запреты, праздники, исключения и правила тахографа и HOS **упрощены и ориентировочны**, это не юридическая консультация. / Bans, holidays, exemptions, tachograph and HOS rules are **simplified and approximate**; this is not legal advice.
- DLL не подписана цифровой подписью, антивирус может предупредить о неизвестном файле. / The DLL is not code-signed; an antivirus may warn about it.

## Настройки / Settings (`DriverDesk.ini`)

Клавиши (`open`, `mini_window`, `tachograph_key`, `help_window`), вид мини-окна (`mini_style`), цена топлива (`fuel_price`), размер и положение окна, поправка времени, дата начала для нового профиля — в файле каждая строка с пояснением. / Keys (`open`, `mini_window`, `tachograph_key`, `help_window`), mini window style (`mini_style`), fuel price (`fuel_price`), window size and position, time shift, start date for a new profile — every line is commented.

## Связь с автором / Contact

Сообщения об ошибках и предложения — в разделе [Issues](https://github.com/aleksandrstaryi/driverdesk/issues) этого репозитория или личным сообщением в [Steam](https://steamcommunity.com/id/staryyi/). / Bug reports and suggestions: please use [Issues](https://github.com/aleksandrstaryi/driverdesk/issues) in this repository or send me a message on [Steam](https://steamcommunity.com/id/staryyi/).

## Лицензия / License

© Staryi, все права защищены. Исходный код закрыт; распространять DLL можно только в неизменном виде со ссылкой на эту страницу. Это неофициальный плагин, он не связан с SCS Software. / All rights reserved. The source code is not published; the DLL may be redistributed only unmodified, with a link to this page. Unofficial plugin, not affiliated with SCS Software.
