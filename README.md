# NEON CRYPTO — Futuristic 3D Neon Crypto Portal (Pure HTML/CSS/JS)

> Космос, неон, частицы, 3D‑глубина и богатая интерактивность — без фреймворков и библиотек.

## 🚀 Быстрый старт
1. **Скачайте все файлы** по ссылкам из диалога (структура уже разложена по папкам).
2. Откройте `html/index.html` в браузере.  
   Для корректной работы фонового поиска (fetch локальных страниц) рекомендуем запустить локальный сервер:
   ```bash
   # любой из вариантов
   python3 -m http.server 8080
   # или
   npx serve html -p 8080
   ```
   Затем перейдите на `http://localhost:8080/html/index.html`.

## 🧭 Структура
```
/html      — страницы (index, cryptos, news, charts, portfolio, academy, auth, about, contact, privacy, terms, sitemap, search)
/css       — стили (global, page‑specific, palette, legal, ...)
/js        — логика, анимации, графики, поиск (включая web‑worker)
/db        — SQL‑схема (users, cryptos) + seed
/assets    — медиа (по желанию, не требуется)
```
Ключевые файлы:  
- `css/global.css` — переменные, тема, базовые компоненты, фон‑эффекты.  
- `js/app.js` — звёздный фон (Canvas), параллакс‑слои, плавные переходы страниц, мобильное меню.  
- `js/palette.js` + `css/palette.css` — командная палитра (Ctrl/⌘+K).  
- `js/search.js` + `js/search_worker.js` + `html/search.html` — глобальный поиск (TF‑IDF в Web Worker) + кеш.  
- `js/charts.js` — свечной график на Canvas (SMA/EMA/объёмы, crosshair).  
- `js/cryptos.js` — таблица рынка с сортировкой/фильтром и спарклайнами.  
- `js/portfolio.js` — локальный портфель (LocalStorage) + круговая диаграмма.  
- `js/news.js` — новости/лента/тикер (демо‑данные).  
- `js/academy.js` — модули обучения, квиз и конфетти‑награда.  
- `js/auth.js` — демо‑авторизация (LocalStorage).  
- `db/schema.sql` — таблицы `users`, `cryptos` и примеры данных.

## 💡 UX/горячие клавиши
- **Ctrl/⌘ + K** — командная палитра / быстрый поиск по разделам.  
- Переключение страниц — плавные переходы (page‑transition).  
- Все формы имеют валидацию на клиенте и аккуратные подсказки.

## 🧪 База данных (демо)
В проде используйте сервер и реальную БД. Схема лежит в `/db/schema.sql` (SQLite/PostgreSQL‑friendly).  
В демо‑версии авторизация/портфель/контакты используют LocalStorage.

## 📦 GitHub / деплой
1. Инициализируйте репозиторий в корне проекта:
   ```bash
   git init
   git add .
   git commit -m "NEON CRYPTO initial"
   ```
2. Опубликуйте на GitHub и включите **GitHub Pages** (deploy from `/` или папки `/html`):  
   - Если деплоите из корня, добавьте **index** в корне (или прокиньте редирект на `/html/index.html`).  
   - Либо используйте GitHub Pages для **/html** директории и открывайте `index.html` из неё.

## 🛠️ Настройка под API
Файлы с демо‑данными (`cryptos.js`, `news.js`, `charts.js`) легко адаптировать под настоящий API:
- Замените генераторы/массивы на `fetch()` к вашему endpoint’у (REST/WebSocket).  
- Для `charts.js` подмените `genSeries()` на данные свечей `[{t,o,h,l,c,v}, ...]`.

## ✅ Поддержка браузеров
Современные Chromium/Firefox/Safari. Требуется поддержка ES6, Canvas 2D, Web Workers.
