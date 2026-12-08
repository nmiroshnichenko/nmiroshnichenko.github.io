# Сайт-визитка на GitHub Pages

Одностраничный сайт-визитка: имя, фото, пара слов о себе и ссылки.
Бесплатно размещается на GitHub Pages по адресу `имя.github.io`, а редактируется
с телефона или компьютера в визуальном редакторе [Pages CMS](https://pagescms.org) — без программирования.

Пример: https://nmiroshnichenko.github.io/

> Чтобы сделать такой же сайт себе, используйте шаблон **https://github.com/nmiroshnichenko/business-card-template** — в нём эта же инструкция и кнопка **Use this template**.

## Содержание

1. [Как это устроено](#как-это-устроено)
2. [Создать аккаунт GitHub](#1-создать-аккаунт-github)
3. [Создать свой сайт из шаблона](#2-создать-свой-сайт-из-шаблона)
4. [Включить GitHub Pages](#3-включить-github-pages)
5. [Подключить Pages CMS](#4-подключить-pages-cms)
6. [Редактировать сайт](#5-редактировать-сайт)
7. [Пригласить помощника (collaborator)](#6-пригласить-помощника-collaborator)
8. [Свой домен (по желанию)](#7-свой-домен-по-желанию)
9. [Если что-то не работает](#если-что-то-не-работает)
10. [Видео и статьи](#видео-и-статьи)
11. [Файлы проекта](#файлы-проекта)

## Как это устроено

- Весь сайт — это файлы в репозитории (папке) на GitHub.
- Текст и настройки страницы лежат в файле `index.md`. Внешний вид задан в `_layouts/default.html`, его трогать не нужно.
- GitHub Pages сам собирает сайт из репозитория. После каждого сохранения изменения появляются на сайте примерно через минуту.
- Pages CMS — это удобная форма поверх репозитория: поля «Имя», «Фото», «Ссылки» и т. д. Нажали «Сохранить» — Pages CMS записал изменения в репозиторий.

## 1. Создать аккаунт GitHub

1. Откройте https://github.com/signup (с телефона — в Safari или Chrome).
2. Введите email, пароль и **username**. Username станет адресом сайта: `username.github.io`.
   Используйте латиницу, цифры и дефис; лучше коротко и понятно.
3. Подтвердите email кодом из письма.
4. Включите двухфакторную аутентификацию (2FA) — GitHub всё равно попросит.

Вместо пароля можно войти через Google или Apple: кнопки **Continue with Google / Apple** на странице регистрации.

На телефон можно поставить приложение **GitHub** ([iOS](https://apps.apple.com/app/github/id1477376905), [Android](https://play.google.com/store/apps/details?id=com.github.android)) — в нём удобно принимать приглашения и при необходимости править файлы.

Официальная инструкция: [Создание учётной записи на GitHub](https://docs.github.com/ru/get-started/start-your-journey/creating-an-account-on-github).

## 2. Создать свой сайт из шаблона

1. Войдите в свой аккаунт GitHub и откройте шаблон: https://github.com/nmiroshnichenko/business-card-template
2. Нажмите зелёную кнопку **Use this template → Create a new repository**.
3. **Owner** — ваш аккаунт.
4. **Repository name** — строго `ваш-username.github.io` (например, `masha.github.io`).
   Если назвать иначе, адрес будет `username.github.io/название/`.
5. Видимость — **Public** (на бесплатном тарифе GitHub Pages работает только для публичных репозиториев).
6. Нажмите **Create repository**.

Официальная инструкция: [Создание репозитория из шаблона](https://docs.github.com/ru/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template).

## 3. Включить GitHub Pages

Для репозитория с именем `username.github.io` Pages обычно включается сам. Проверьте:

1. В репозитории откройте **Settings → Pages**.
2. **Source**: **Deploy from a branch**.
3. **Branch**: `main`, папка `/ (root)` → **Save**.
4. Через 1–2 минуты вверху страницы появится ссылка на сайт: `https://username.github.io/`.

Официальная инструкция: [Настройка источника публикации](https://docs.github.com/ru/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## 4. Подключить Pages CMS

1. Откройте https://app.pagescms.org и нажмите **Sign in with GitHub**.
2. Нажмите **Install GitHub App** (или откройте https://github.com/apps/pages-cms → **Install**).
3. Выберите свой аккаунт.
4. **Repository access** → **Only select repositories** → выберите `username.github.io`. Давать доступ ко всем репозиториям не нужно.
5. Нажмите **Install**, вернитесь в Pages CMS и обновите страницу — репозиторий появится в списке.

Изменить доступ потом можно здесь: https://github.com/settings/installations → **Pages CMS → Configure**.

> **Белая страница в Pages CMS?** У некоторых провайдеров в России сайты за Cloudflare
> грузятся не полностью. Включите VPN (достаточно для `pagescms.org`) и обновите страницу.
> Сам сайт и GitHub работают без VPN.

На телефоне Pages CMS можно добавить на главный экран: в Safari **Поделиться → На экран «Домой»**. Отдельного приложения в App Store у Pages CMS нет.

Документация Pages CMS: https://pagescms.org/docs/

## 5. Редактировать сайт

### В Pages CMS (рекомендуется)

1. Откройте https://app.pagescms.org → свой репозиторий → **Главная страница**.
2. Заполните поля:
   - **Заголовок вкладки браузера** — что видно на вкладке;
   - **Имя**, **Подзаголовок**;
   - **Фото** — загрузите картинку; если фото нет, показываются **Инициалы**;
   - **Плашка-объявление** — оставьте пустой, чтобы скрыть;
   - **Ссылки** — текст и адрес (`https://...`); порядок можно менять;
   - **Текст страницы** — произвольный текст под ссылками.
3. Нажмите **Save**. Через минуту обновите сайт.

### В приложении GitHub или на github.com

1. Откройте репозиторий → файл `index.md` → **⋯ → Edit file** (на сайте — значок карандаша).
2. Блок между строками `---` вверху — это настройки страницы. Меняйте только текст после двоеточия, сохраняйте отступы и кавычки, иначе сайт не соберётся.
3. Нажмите **Commit changes** → **Commit directly to the `main` branch**.

## 6. Пригласить помощника (collaborator)

Если кто-то помогает вам с сайтом, не передавайте ему пароль и не добавляйте чужие SSH-ключи в свой аккаунт. Пригласите его как соавтора — он будет работать со своего аккаунта:

1. В репозитории: **Settings → Collaborators → Add people**.
2. Введите username помощника на GitHub → **Add to repository**.
3. Помощник получит письмо и уведомление — приглашение нужно принять.
4. Чтобы помощник мог редактировать в Pages CMS, он входит туда со своим аккаунтом. Устанавливать Pages CMS заново не нужно — достаточно вашей установки.

Удалить доступ можно там же, в **Settings → Collaborators**.

Официальная инструкция: [Приглашение участников совместной работы](https://docs.github.com/ru/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-access-to-your-personal-repositories/inviting-collaborators-to-a-personal-repository).

## 7. Свой домен (по желанию)

Вместо `username.github.io` можно использовать свой домен, например `masha.ru` (покупается у регистратора, примерно 200–1000 ₽ в год).

1. В репозитории: **Settings → Pages → Custom domain** → введите домен → **Save**.
2. У регистратора домена добавьте DNS-записи, которые указаны в инструкции ниже.
3. Когда домен заработает, включите **Enforce HTTPS**.

Официальная инструкция: [Настройка личного домена](https://docs.github.com/ru/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Если что-то не работает

- **Сайт не обновился.** Подождите 1–2 минуты и обновите страницу без кеша. Статус сборки виден в репозитории на вкладке **Actions** (или в **Settings → Pages**).
- **Сборка упала (красный крестик).** Почти всегда это ошибка в блоке `---` в `index.md`: лишний или пропавший отступ, двоеточие или кавычка. Сравните с последней рабочей версией (**History** у файла) и верните как было.
- **Pages CMS просит Install GitHub App, хотя оно установлено.** Проверьте, что в https://github.com/settings/installations у Pages CMS в доступе есть нужный репозиторий.
- **Pages CMS — белая страница.** См. примечание про VPN в разделе 4.
- **Адрес `username.github.io/название/` вместо `username.github.io`.** Репозиторий назван не по шаблону `username.github.io`; переименуйте его в **Settings → General → Repository name**.

## Видео и статьи

- 🎥 [Getting started with GitHub Pages for beginners](https://www.youtube.com/watch?v=b2r9Cdvssi0) — короткое видео от GitHub (на английском, можно включить автоперевод субтитров).
- 📄 [Пошаговая инструкция: как сделать бесплатный сайт на GitHub Pages](https://www.reg.ru/blog/poshagovaya-instruktsiya-kak-sdelat-besplatnyj-sajt-na-github-pages/) — статья на русском от Рег.ру.
- 📄 [Быстрый старт GitHub Pages](https://docs.github.com/ru/pages/quickstart) — официальная документация на русском.
- 📄 [Документация Pages CMS](https://pagescms.org/docs/) — на английском; видеоуроков у Pages CMS нет.

## Файлы проекта

| Файл | Что это | Можно править? |
| --- | --- | --- |
| `index.md` | Текст и настройки страницы | Да — через Pages CMS или вручную |
| `_layouts/default.html` | Вёрстка и стили | Только если знаете HTML/CSS |
| `_config.yml` | Настройки Jekyll | Обычно не нужно |
| `.pages.yml` | Поля формы в Pages CMS | Только вместе с `index.md` и `_layouts/default.html` |
| `hosting.html` | Пример дополнительной страницы: сравнение бесплатных хостингов | Можно удалить |
| `README.md` | Эта инструкция (на сайт не публикуется) | Да |
