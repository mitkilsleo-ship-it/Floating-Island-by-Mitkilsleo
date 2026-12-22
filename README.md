<div align="center">

<img src=".github/logo.png" alt="Floating Island by Mitkilsleo" width="380">

# 🏝️ Floating Island

**«Динамический остров» для Windows в стиле iOS:<br>музыка с караоке, Discord, виджеты, файлы и гибкая кастомизация**

[![Release](https://img.shields.io/badge/Release-Alpha_v0.4-40d7e8?style=for-the-badge)](https://github.com/mitkilsleo-ship-it/Floating-Island-by-Mitkilsleo/releases/latest)
[![.NET](https://img.shields.io/badge/.NET-нужен-7b5cd6?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com)
![Windows](https://img.shields.io/badge/Windows-548cf0?style=for-the-badge)

[![Telegram](https://img.shields.io/badge/Telegram-канал_проекта-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+uCxfw7O7JdBkMDFi)

### [⬇️ Скачать](https://github.com/mitkilsleo-ship-it/Floating-Island-by-Mitkilsleo/releases/latest) ・ [🚀 Установка](#-быстрый-старт) ・ [🌍 English](#english)

</div>

> [!WARNING]
> **Alpha-версия.** Программа активно разрабатывается, возможны баги. Будем рады отзывам и ⭐

---

<div align="center">
<img src=".github/features.png" alt="Возможности: музыка, Discord, система, файлы, виджеты, стиль" width="720">
</div>

## ✨ Возможности

<details open>
<summary><b>🎵 Музыка и караоке</b></summary>

- **Мини-плеер** включается сам, когда играет музыка, и показывает живой эквалайзер
- **Вкладка «Музыка»:** обложка с размытым фоном, перемотка, переключение треков и отдельная громкость плеера
- **Текст песен** с тайм-кодами из [lrclib.net](https://lrclib.net). Если тайм-кодов нет, показывается обычный текст
- **Караоке под мини-плеером:** кнопка «Aa» включает и выключает текст
- **Подстройка текста** на ± секунды: в настройках или колёсиком мыши над плеером
</details>

<details>
<summary><b>🎧 Discord</b></summary>

Во время голосового общения рядом с островком появляется ваша аватарка.

| Состояние | Как выглядит |
|---|---|
| Вы говорите | Зелёное свечение и лёгкая пульсация |
| Вы молчите | Приглушённая аватарка, серый контур |
| Микрофон выключен | Красный контур |

- **Левый клик** по аватарке: выключить или включить микрофон
- **Правый клик:** поставить свою картинку
- Зелёная подсветка на выбор: только у аватарки или у всего островка
</details>

<details>
<summary><b>📊 Система и сеть</b></summary>

- Загрузка компонентов ПК с прогресс-барами
- Статус Wi-Fi, Bluetooth, VPN и режима полёта
</details>

<details>
<summary><b>📂 Файлы и уведомления</b></summary>

- **File Shelf:** перетащите файл на островок, а позже вытащите в нужную папку или программу
- Уведомление о завершённой загрузке с именем файла
- Уведомление «Запущено» при старте (отключается в настройках)
</details>

<details>
<summary><b>⏱️ Виджеты и быстрые действия</b></summary>

- Погода по геолокации или по названию города
- Таймеры, секундомер, будильники и напоминания с точностью до секунд
- Скриншот и запись экрана в один клик
</details>

<details>
<summary><b>🎨 Кастомизация и анимации</b></summary>

- Пресет **«iOS Dark»**
- Материалы: Glass, Adaptive, Matte, Wood, Gradient
- **Live Blur:** настоящее размытие того, что находится под островком, с настройкой силы
- Пружинные анимации, отскок кнопок, свечение и GIF
</details>

---

## 🖱️ Управление и настройки

- Страницы островка листаются **колёсиком мыши**
- Отдельные кнопки скрывают островок и полностью завершают программу
- Настройки разделены на вкладки: **Общие**, **Вид**, **Виджеты**, **Discord**, **Данные**

---

## 🚀 Быстрый старт

1. Установите **[.NET](https://dotnet.microsoft.com)**.
2. Скачайте архив из **[последнего релиза](https://github.com/mitkilsleo-ship-it/Floating-Island-by-Mitkilsleo/releases/latest)**.
3. Распакуйте его, например на Рабочий стол.
4. Запустите `build.bat` и подождите 15–30 секунд (зависит от скорости диска).
5. Откройте приложение из папки `out`.

---

## ❓ Частые вопросы

<details>
<summary><b>Не работает размытие фона</b></summary>

Нужна Windows 10 версии 2004 или новее. Размытие не действует с материалом Wood и поверх полноэкранных игр.
</details>

<details>
<summary><b>Текст песни отстаёт или спешит</b></summary>

Наведите мышь на мини-плеер или текст и покрутите колёсико, чтобы сдвинуть тайминги.
</details>

---

## 🗑️ Удаление

Для версий новее Alpha v0.1 закройте программу кнопкой в приложении и удалите её папку.

<details>
<summary><b>Удаление старой Alpha v0.1 (PowerShell от имени администратора)</b></summary>

```powershell
$d = Get-CimInstance Win32_SystemDriver | Where-Object PathName -like '*FloatingIsland.sys*'
$d | Select Name, State, PathName
foreach ($x in $d) { sc.exe stop $x.Name; sc.exe delete $x.Name }
```
</details>

---

<a id="english"></a>

## 🌍 English

**An iOS-style Dynamic Island for Windows.**

- 🎵 Mini player, Music tab and synced lyrics from lrclib.net
- 🎧 Discord voice indicator with one-click mute
- 📊 PC load, Wi-Fi, Bluetooth, VPN and airplane mode status
- 📂 File Shelf and download notifications
- ⏱️ Weather, timers, alarms, reminders, screenshots and screen recording
- 🎨 iOS Dark preset, five materials, Live Blur (Windows 10 2004+) and spring animations

### Installation

1. Install **[.NET](https://dotnet.microsoft.com)**.
2. Download the archive from the **[latest release](https://github.com/mitkilsleo-ship-it/Floating-Island-by-Mitkilsleo/releases/latest)** and extract it.
3. Run `build.bat`, wait 15–30 seconds, then launch the app from the `out` folder.

To remove the legacy Alpha v0.1, run the PowerShell command above as Administrator.

Follow project news in our **[Telegram channel](https://t.me/+uCxfw7O7JdBkMDFi)**.

<div align="center">

**Made with 🤍 by Mitkilsleo**

</div>
