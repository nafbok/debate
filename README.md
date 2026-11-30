# Основы дебатов

Учебная страница нашей группы: из чего состоит дебат, три взаимосвязи, карта веток с примерами и типы неправильных аргументов.

Сайт состоит из одного файла `index.html`. Сборка и зависимости не нужны, шрифты подгружаются из Google Fonts.

## Как опубликовать на GitHub Pages

### Вариант 1: через сайт GitHub (без командной строки)

1. Зайдите на github.com и нажмите **New repository**.
2. Назовите репозиторий, например `debate`, выберите **Public** и нажмите **Create repository**.
3. На странице репозитория нажмите **uploading an existing file** и перетащите файлы `index.html`, `README.md` и `.nojekyll`.
   Файл `.nojekyll` скрытый: если система его не показывает, его можно пропустить, сайт будет работать и без него.
4. Нажмите **Commit changes**.
5. Откройте **Settings → Pages**.
6. В разделе **Build and deployment** выберите **Source: Deploy from a branch**, ветку **main** и папку **/ (root)**, затем нажмите **Save**.
7. Через 1–2 минуты сайт появится по адресу:
   `https://<ваш-логин>.github.io/debate/`

### Вариант 2: через командную строку

```bash
cd debate-site
git init
git add .
git commit -m "Основы дебатов"
git branch -M main
git remote add origin https://github.com/<ваш-логин>/debate.git
git push -u origin main
```

Затем включите Pages, как в шагах 5–6 первого варианта.

## Как обновить страницу

Замените `index.html` в репозитории новой версией (Add file → Upload files или `git push`). Сайт обновится сам через 1–2 минуты.
