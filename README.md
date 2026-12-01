# Панем — фанатский сайт по «Голодным играм»

Статичный сайт: один файл `index.html` и папка `images`. Сборка и сервер не нужны.

## Публикация на GitHub Pages
1. Создай репозиторий (например, `panem`) на github.com → New repository → Public.
2. Add file → Upload files → перетащи всё содержимое этой папки (index.html, images, README.md) → Commit changes.
3. Settings → Pages → Source: Deploy from a branch → Branch: main, папка / (root) → Save.
4. Через 1–3 минуты сайт откроется по адресу https://ИМЯ.github.io/panem/

## Свой домен
1. Settings → Pages → Custom domain → впиши домен (например, panem-fan.ru) → Save.
2. У регистратора домена в DNS добавь:
   - четыре A-записи для `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - CNAME-запись для `www` → ИМЯ.github.io
3. Когда проверка DNS пройдёт, включи Enforce HTTPS (может появиться в течение суток).

Неофициальный фанатский проект. «Голодные игры» — собственность Сьюзен Коллинз и Lionsgate.
