# Vestige Personal

**Windows 10 / 11 x64 · Українська та English · v0.30.0 Beta**

Знайдіть забуті реєстрації та розсилки за листами зі своєї пошти. Vestige аналізує заголовки листів локально. Ви самі вирішуєте, які знахідки додати до «Моїх акаунтів».

**[Завантажити Vestige-Setup.exe](https://github.com/cyberreseller/Vestige-Releases/releases/latest/download/Vestige-Setup.exe)**  ·  [Версії та контрольні суми](https://github.com/cyberreseller/Vestige-Releases/releases/latest)  ·  [Privacy](PRIVACY.md)

## Як почати

1. Завантажте інсталятор і запустіть його. Встановлення для поточного користувача не потребує прав адміністратора. Потрібен Microsoft Edge WebView2 Runtime.
2. Для Gmail відкрийте [Google Takeout](https://takeout.google.com/), скасуйте вибір усіх продуктів, виберіть лише пошту й створіть експорт. Розпакуйте отриманий архів на власному ПК.
3. У Vestige відкрийте **Пошук → Використати MBOX-файл** і виберіть розпакований файл з розширенням .mbox. Не завантажуйте архів у GitHub.
4. Перегляньте докази у «Деталях». Лист про реєстрацію може залишитися навіть після закриття акаунта.

**Прямий вхід через Google** потребує окремого налаштування клієнта OAuth. Публічна збірка не містить ключів розробника. Імпорт MBOX працює без входу й не надсилає запитів на відписку.

![Результати локального пошуку акаунтів](screens/accounts.png)

## Розсилки

Один сервіс може мати кілька списків. У цій версії Vestige прибирає повторні записи, коли ті самі листи відображалися під основним доменом і поштовим піддоменом.

![Розсилки з тестового архіву](screens/newsletters.png)

Знімки екрана зроблено на синтетичній пошті у версії 0.30.0 (Review 21). Інсталятор містить Review 22.

## Перевірка та оновлення

Інсталятор без цифрового підпису. Windows може показати попередження про невідомого видавця. Звірте SHA-256 із файлом у релізі. У PowerShell у папці завантаження виконайте

~~~powershell
Get-FileHash .\Vestige-Setup.exe -Algorithm SHA256
~~~

Для оновлення закрийте Vestige й запустіть новий інсталятор. Видалення програми залишає локальні дані на ПК. [Як видалити дані](PRIVACY.md).

## English

[Download for Windows](https://github.com/cyberreseller/Vestige-Releases/releases/latest/download/Vestige-Setup.exe). Run the unsigned per-user installer after checking its SHA-256. Open **Find accounts → Use a mailbox file** and choose an extracted MBOX file. The public beta supports local analysis without signing in. Direct Gmail access requires separate OAuth setup. Local imports cannot send unsubscribe requests.

## Feedback

[Report a bug](https://github.com/cyberreseller/Vestige-Releases/issues/new) using synthetic examples only. Never attach mailbox exports, credentials, vault files or personal screenshots. [Report security concerns privately](https://github.com/cyberreseller/Vestige-Releases/security/advisories/new).

This repository hosts downloads and documentation only. The app source is private. GitHub-generated source archives contain the documentation, not the Windows installer.
