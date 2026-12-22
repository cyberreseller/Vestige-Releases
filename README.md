# Vestige Personal

**Windows 10 / 11 x64 · Українська та English · v0.30.0 Beta**

Знайдіть забуті реєстрації та розсилки за заголовками листів зі своєї пошти. Vestige аналізує заголовки локально на вашому ПК (без власних серверів і телеметрії). Ви самі вирішуєте, які знахідки додати до «Моїх акаунтів» і від яких розсилок відписатися.

**[Завантажити Vestige-Setup.exe](https://github.com/cyberreseller/Vestige-Releases/releases/latest/download/Vestige-Setup.exe)**  ·  [Версії та контрольні суми](https://github.com/cyberreseller/Vestige-Releases/releases/latest)  ·  [Privacy](PRIVACY.md)

## Як почати

### Варіант 1 · Прямий вхід через Gmail (рекомендовано)

1. Завантажте **Vestige-Setup.exe** і запустіть його. Встановлення для поточного користувача не потребує прав адміністратора. Потрібен Microsoft Edge WebView2 Runtime (зазвичай уже є у Windows 10/11).
2. Відкрийте Vestige, перейдіть у **Пошук → Увійти через Google** та виберіть свій акаунт Gmail.
3. **Попередження Google під час бети:** оскільки публічна бета ще не проходила формальну верифікацію Google (ліміт до 100 користувачів), браузер покаже екран *«Цей додаток не перевірено Google» / «Google hasn’t verified this app»*. Натисніть **Додатково (Advanced) → Перейти до Vestige Personal** і підтвердьте доступ лише для читання (`gmail.readonly`).
4. Vestige запитує лише метадані та 11 заголовків листів (`format=METADATA`), без тексту листів і вкладень. Після сканування перегляньте результати в **Акаунти** та **Розсилки**.

### Варіант 2 · Офлайн-імпорт MBOX (без входу)

1. Експортуйте пошту (наприклад, через [Google Takeout](https://takeout.google.com/) — виберіть лише «Пошта») і розпакуйте `.mbox` локально на своєму ПК. Не завантажуйте архів у GitHub.
2. У Vestige відкрийте **Пошук → Використати MBOX-файл** і виберіть файл `.mbox`.
3. Офлайн-імпорт не потребує інтернету й не надсилає запитів на відписку.

![Результати локального пошуку акаунтів](screens/accounts.png)

## Розсилки

Vestige знаходить активні розсилки, прибирає дублікати між основним доменом і поштовим піддоменом (наприклад, `example.com` та `mail.example.com`) і підтримує підтверджену відписку в один клік (RFC 8058) для листів із Gmail.

![Розсилки з тестового архіву](screens/newsletters.png)

Знімки екрана зроблено на синтетичній пошті.

## Перевірка та оновлення

Інсталятор без цифрового підпису, тому Windows SmartScreen може показати попередження про невідомого видавця. Звірте SHA-256 із файлом `Vestige-Setup.exe.sha256` у релізі:

~~~powershell
Get-FileHash .\Vestige-Setup.exe -Algorithm SHA256
~~~

Для оновлення закрийте Vestige й запустіть новий інсталятор поверх. Видалення програми зберігає локальні дані на ПК. [Як видалити дані та відкликати доступ](PRIVACY.md).

## English

[Download for Windows](https://github.com/cyberreseller/Vestige-Releases/releases/latest/download/Vestige-Setup.exe). Run the unsigned per-user installer after checking its SHA-256 checksum.

- **Direct Gmail sign-in:** Open **Find accounts → Sign in with Google**. Because this is an unverified public beta (up to 100 users), Google will display *"Google hasn’t verified this app"* — click **Advanced → Go to Vestige Personal** and grant read-only access (`gmail.readonly`, headers/metadata only).
- **Offline MBOX import:** Open **Find accounts → Use a mailbox file** and choose an extracted `.mbox` file (works 100% offline; unsubscribe actions require Gmail).

## Feedback

[Report a bug](https://github.com/cyberreseller/Vestige-Releases/issues/new) using synthetic examples only. Never attach mailbox exports, credentials, vault files, or personal screenshots. [Report security concerns privately](https://github.com/cyberreseller/Vestige-Releases/security/advisories/new).

This repository hosts downloads and documentation only. The app source is private. GitHub-generated source archives contain the documentation, not the Windows installer.
