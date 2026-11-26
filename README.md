# Сайт «НАЗВАНИЕ» — ремонт квартир в Казани

Статический сайт (одна главная страница). Сборка не нужна.

## Публикация на Cloudflare Pages
1. Загрузите содержимое этой папки в репозиторий GitHub (index.html должен лежать в корне).
2. Cloudflare → Workers & Pages → Create → Pages → Connect to Git → выберите репозиторий.
3. Framework preset: **None**, Build command: *(пусто)*, Build output directory: **/**
4. Save and Deploy.

Можно и без GitHub: Workers & Pages → Create → Pages → **Upload assets** → перетащите эту папку.

## Что заменить
- «НАЗВАНИЕ», телефон `+7 (000) 000-00-00`, `mail@example.ru`, «Казань, адрес» — в index.html.
- Фотографии — в папке `images/` (замените файлы с теми же именами).
