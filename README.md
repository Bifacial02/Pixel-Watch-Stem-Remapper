<img width="512" height="512" alt="play_store_icon_512" src="https://github.com/user-attachments/assets/a39ede49-bf63-4c96-b8dd-d659826ca7ad" />

EN: 
# Pixel Stem Remapper

Control the secondary button on your Wear OS smartwatch (tested on Pixel Watch 3): launch apps quickly, control media playback (with protection against accidental activation when volume is ≤ 1%), toggle the flashlight, or trigger system actions—all via 1, 2, or 3 presses.

## Download Release Files (2 APKs)
- **`PixelStemRemapper-phone.apk`** — Android smartphone app (includes language selection, configuration for 1×/2×/3× presses, synchronization with the watch, and phone media playback controls).
- **`PixelStemRemapper-watch.apk`** — Wear OS smartwatch app.

**Requirements**: Android 8.0+ smartphone, Wear OS 3.0+ (API 30+) watch; both APKs must be installed for full functionality (language, settings, phone media player control).
**Privacy**: The AccessibilityService is used solely to intercept physical button presses — no screen content is read, and no data is transmitted anywhere.

## What’s new in v0.9.0
- New transparent logo and optimized icons for all screen densities.
- Support for 8 languages: Russian, English, Spanish, German, French, Chinese, Japanese, and Portuguese.
- Language selection screen on the smartphone upon first launch (defaults to the system language), with an additional language-switching button in the corner; the language is automatically synced to the watch.
- Clear, expandable activation instructions using **Bugjaeger** and **ADB**, accessible via the "Instructions" button at the bottom of the phone screen.
- Updated UI text for better clarity and conciseness.

## Fixes and additions in v0.9.1
- Prevention of single-click registration during button hold (for Gemini): Previously, a click was registered the moment the button was pressed (`ACTION_DOWN`). Now, a short click is only registered upon release (`ACTION_UP`). A long hold (defined as ≥ 350 ms by default, or triggered by `repeatCount > 0`, `FLAG_LONG_PRESS`, or `FLAG_CANCELED`) cancels any pending clicks and ensures no click event is fired.
- New global setting: A "Do not trigger single-click when holding (for Gemini)" toggle and a threshold slider (200–700 ms) have been added to the smartphone app (available in all 8 supported languages), the watch app (with threshold options of 280 / 350 / 450 / 550 ms).
- Minor fix: Restored a missing import for `HorizontalDivider` in the phone app's `MainActivity.kt`.

## What’s new in v0.9.2
- A dedicated toggle, "Allow player in Android Auto" (enabled by default), has been added—available on the smartphone (in all 8 supported languages, with a "connected/disconnected" status indicator) and on the watch (Android Auto: On/Off).
- When Android Auto is connected, the volume limit of ≤ 1% is automatically bypassed; this exception does not apply to standard Bluetooth headphones or speakers.
- Android Auto detection is implemented without requiring unnecessary permissions, utilizing UiModeManager.UI_MODE_TYPE_CAR and the official content://androidx.car.app.connection API.

## How to install from GitHub Releases
1. Install `PixelStemRemapper-phone.apk` on your smartphone and select your language upon the first launch.
2. Install `PixelStemRemapper-watch.apk` on your watch using **Wear Installer 2**, **Bugjaeger**, or `adb install`.
3. To activate the button-mapping service on your watch, open the app on your phone and tap **"Instructions"** at the bottom of the screen — you will find step-by-step commands for use with Bugjaeger (from your phone) or ADB (from a PC).

**For feedback: nshiptech@gmail.com**

❤️**Support the project**:
- <https://www.donationalerts.com/r/bifacial_> 
- usdt (TRC20) TMXwzynKYfC58wJyFfMkQtWAHKoe7egcqC
- BTC 14zZAZjv6b3b3ipzNihBCVKPuXuweqnMH8

RU:
# Pixel Stem Remapper 

Управление дополнительной кнопкой на умных часах Wear OS (тестировалось на Pixel Watch 3): быстрый запуск приложений, управление плеером (с защитой от случайного запуска при громкости ≤ 1%), фонарик и системные действия на 1, 2 или 3 нажатия.

## Скачать файлы релиза (2 APK)
- **`PixelStemRemapper-phone.apk`** — приложение для смартфона Android (выбор языка, настройки 1×/2×/3×, синхронизация с часами, управление плеером телефона).
- **`PixelStemRemapper-watch.apk`** — приложение для часов Wear OS.

**Требования**: смартфон Android 8.0+, часы Wear OS 3.0+ (API 30+), для полной работы (язык, настройки, плеер телефона) нужно установить оба APK.
**Приватность**: AccessibilityService используется только для перехвата физической кнопки — содержимое экрана не читается, данные никуда не отправляются

## Что нового в v0.9.0
- Новый прозрачный логотип и оптимизированные иконки для всех плотностей экрана.
- Поддержка 8 языков: Русский, English, Español, Deutsch, Français, 中文, 日本語, Português.
- Экран выбора языка на смартфоне при первом запуске (рекомендует язык системы) + кнопка смены языка в углу экрана; на часы язык синхронизируется автоматически.
- Понятная раскрываемая инструкция активации через **Bugjaeger** и **ADB** по кнопке «Инструкция» внизу экрана телефона.
- Обновлённые формулировки интерфейса без лишнего текста.

## Что исправлено и добавлено в v0.9.1
- Защита от 1× нажатия при удержании кнопки (для Gemini): раньше клик регистрировался сразу в момент нажатия (ACTION_DOWN). Теперь короткое нажатие засчитывается только при отпускании (ACTION_UP), а долгое удержание (по умолчанию ≥ 350 мс, а также repeatCount > 0, FLAG_LONG_PRESS или FLAG_CANCELED) отменяет любые ожидающие клики и полностью пропускается.
- Новая настройка везде: переключатель «Не запускать 1× при удержании (для Gemini)» и ползунок порога 200–700 мс добавлены на смартфон (на всех 8 языках), на часы (280 / 350 / 450 / 550 мс).
- Попутный фикс: возвращён недостающий импорт HorizontalDivider в телефонном MainActivity.kt.

## Что добавлено в v0.9.2
- Отдельный переключатель «Разрешать плеер в Android Auto» (включён по умолчанию) на смартфоне (на всех 8 языках, с отображением статуса подключено / не подключено), на часах (Android Auto: Вкл / Выкл).
- При подключённом Android Auto ограничение громкости ≤ 1% обходится автоматически; на обычные Bluetooth-наушники и колонки это исключение не распространяется.
- Определение Android Auto работает без лишних разрешений через UiModeManager.UI_MODE_TYPE_CAR и официальный content://androidx.car.app.connection.

## Как установить с GitHub Releases
1. Установите `PixelStemRemapper-phone.apk` на смартфон и подтвердите язык при первом запуске.
2. Установите `PixelStemRemapper-watch.apk` на часы через **Wear Installer 2**, **Bugjaeger** или `adb install`.
3. Для активации службы кнопки на часах откройте приложение на телефоне и нажмите **«Инструкция»** внизу экрана — там пошаговые команды для Bugjaeger (с телефона) и ADB (с ПК).

**Для обратной связи: nshiptech@gmail.com**

❤️**Ваша поддержка проекта**: 
- <https://www.donationalerts.com/r/bifacial_> 
- usdt (TRC20) TMXwzynKYfC58wJyFfMkQtWAHKoe7egcqC
- BTC 14zZAZjv6b3b3ipzNihBCVKPuXuweqnMH8


