# 📋 PulseForms (`BETA 0.6.0`)

> **Сучасний кросплатформний конструктор та клієнт опитувань на базі Flutter у стилі Material 3 Expressive.**  
> **Modern cross-platform survey builder and client built with Flutter & Material 3 Expressive.**
> **Кросплатформний застосунок (Android .apk та Windows .exe) для створення, проходження й модерації опитувань і форм із хмарною синхронізацією та інтеграцією Discord.**
> **A cross-platform app (Android .apk and Windows .exe) for creating, submitting, and moderating surveys and forms with cloud sync and Discord integration.**

![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Windows-6750A4?style=flat-square)
![Framework](https://img.shields.io/badge/Flutter-3.x-02569B?style=flat-square&logo=flutter)
![Design](https://img.shields.io/badge/UI-Material%203%20Expressive-7E57C2?style=flat-square)
![Version](https://img.shields.io/badge/Release-BETA%200.6.0-orange?style=flat-square)

---

## ✨ Основні можливості / Key Features

* **Форми та опитування / Surveys & Forms: створення й проходження анкет зі збереженням відповідей. / Create and submit forms with response storage.**

* **Статуси та дати перевірки / Review Statuses & Timestamps: плашки «Переглянуто» / «Не переглянуто», відображення дати відправлення й дати перевірки (dd/MM/yyyy HH:mm), а також імені модератора (за прив'язкою до Discord). / Reviewed / Unreviewed status badges, submission and review timestamps (dd/MM/yyyy HH:mm), and reviewer Discord username attribution.**

* **Хмарна синхронізація / Cloud Sync: підтримка збереження JSON-бази (pulseforms_db.json) на Google Диску через розгорнутий Google Apps Script (.../exec). / JSON database (pulseforms_db.json) syncing via Google Drive and deployed Google Apps Script (.../exec).**

* **Інтеграція з Discord / Discord Integration: верифікація ролей і прив'язка профілів через Discord API. / Role verification and profile linking via the Discord API.**

* **Оновлення та кастомізація / Updates & Customization: вбудована перевірка нових релізів із GitHub Releases та гнучке налаштування інтерфейсу (зокрема власний фон і блюр). / Built-in update checker via GitHub Releases and UI customization (including custom wallpaper and blur controls).
* **Material 3 Expressive інтерфейс:** Адаптивні екрани для Android і Windows, гнучка палітра кольорів, світла й темна теми, вбудовані анімовані шпалери та власні фонові зображення/GIF з регулюванням розмиття й затемнення.
* **Локальний режим і хмарна синхронізація:** Можливість працювати локально (для швидкого тестування) або підключити хмарне сховище за посиланням для синхронізації опитувань, відповідей, пароля розробника та налаштувань інтеграцій між клієнтами.
* **Адмін-панель і конструктор опитувань:** Створення та редагування форм безпосередньо в додатку — текстові поля, вибір одного або кількох варіантів, опція «Інше» з власним текстом, підказки (`helperText`), обов'язкові поля та зображення у питаннях.
* **Перегляд і копіювання відповідей:** Зручний перегляд надісланих анкет із можливістю оновити список або швидко скопіювати результати.
* **Інтеграція з Discord та доступ за ролями:** Хмарна прив'язка конфігурації Discord, вибір кількох ролей для доступу до опитувань, автодоступ до параметрів розробника за роллю та автопідстановка даних користувача (нік на сервері, нік у Discord, ім'я) у відповідні поля анкети.
* **Панель розробника та оновлення:** Приховане меню розробника (стандартний пароль `0000` із можливістю зміни та хмарної синхронізації), і контроль стану інтернет-з'єднання.
* **Багатомовність:** Перемикання між **українською (UA)**, **польською (PL)** та **англійською (EN)** мовами.


"В додатку зараз дуже пагато проблем та недороблених функцій все потроху буде виправлятись стежте за оновленнями"
---

## 📦 Завантаження та збірка / Downloads & Build

### Готові файли релізу (вкладка Releases)
* **Android:** `app-release.apk`
* **Windows:** архів із папкою `Release` (усередині `PulseForms.exe` та необхідні бібліотеки)

### Збірка з вихідного коду
```bash
flutter pub get

# Запуск на Windows
flutter run -d windows

# Релізна збірка APK (Android)
flutter build apk --release

# Релізна збірка EXE (Windows)
flutter build windows --release
