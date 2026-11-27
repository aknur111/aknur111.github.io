# Личная страница — Акнур Салемкан

Статический сайт: один `index.html` и папка `img`. Ничего собирать не нужно, работает как есть.

## Вариант 1 — адрес aknur111.github.io (рекомендую)

1. На GitHub создайте публичный репозиторий с именем ровно **`aknur111.github.io`** (имя пользователя + `.github.io`).
2. Загрузите туда содержимое этой папки: `index.html` и папку `img`.
3. Через 1–2 минуты сайт откроется по адресу **https://aknur111.github.io**

Через терминал, находясь в этой папке:

```bash
git init -b main && git add . && git commit -m "Личная страница" && git remote add origin https://github.com/aknur111/aknur111.github.io.git && git push -u origin main
```

## Вариант 2 — адрес aknur111.github.io/about

1. Создайте публичный репозиторий с любым именем, например `about`.
2. Загрузите туда `index.html` и папку `img`.
3. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, папка **/ (root)** → Save.
4. Сайт появится по адресу https://aknur111.github.io/about

## Обновить страницу позже

Замените `index.html` (и файлы в `img`, если меняете фото) и сделайте новый коммит:

```bash
git add . && git commit -m "Обновление" && git push
```

## Свой домен

Если купите домен (например, aknur.dev): Settings → Pages → Custom domain, вписать домен, затем у регистратора добавить записи:

- `A` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- или `CNAME` → `aknur111.github.io` для поддомена вида `www`

## Что внутри

- `index.html` — вся страница: разметка, стили и скрипты в одном файле
- `img/portrait.jpg` — портрет в шапке
- `img/g1…g4.jpg` — фото с Astana Hub, Women's Hack Day, Freedom AI, хакатона
- `img/l1…l5.jpg` — фото во втором ряду галереи
- `img/logo/*.png` — логотипы компаний

Шрифты (Rubik, Nunito, Caveat, JetBrains Mono) подгружаются с Google Fonts, интернет для этого нужен. Без него страница откроется системным шрифтом.
