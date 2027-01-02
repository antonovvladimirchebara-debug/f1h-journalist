# PROJECT_MAP — f1h-journalist

> Карта проекта Synth Labs. Читать перед любыми правками.

## Обзор

- **Название:** Synth Labs | ИИ и технологии
- **Репозиторий:** `antonovvladimirchebara-debug/f1h-journalist`
- **Назначение:** статическая SEO-витрина и тизеры канала (Telegram / MAX / VK)
- **Стек:** HTML, CSS, небольшой JS (тема + Яндекс.Метрика)
- **Публикация:** GitHub Pages — `https://antonovvladimirchebara-debug.github.io/f1h-journalist/`
- **Выходные артефакты:** `index.html`, статьи `*/**/index.html`, `README.md`, `sitemap.xml`, `robots.txt`

## Архитектура

```
f1h-journalist/
├── index.html                          # витрина
├── ai/ces-2027/index.html
├── ai/qwen-audio-4-alibaba/index.html
├── ai/anthropic-openai-privacy-karp/index.html
├── ai/blood-ai-agents-language/index.html
├── security/iphone-d0wnp0ur-plaud-whatsapp-privacy/index.html
├── robotics/1x-neo/index.html
├── biotech/semaglutide-uc-berkeley/index.html
├── assets/css/style.css
├── assets/img/, assets/svg/
├── README.md                           # входящие ссылки на витрину с UTM
├── sitemap.xml
├── robots.txt
└── PROJECT_MAP.md
```

Страницы статей лежат на глубине `/<category>/<slug>/`. Сниппет Метрики и трекер целей встроены одинаково в каждую HTML-страницу, поэтому относительная глубина путей на работу целей не влияет: слушатель делегирован на `document`, путь страницы берётся из `location.pathname`.

## Компоненты

### Яндекс.Метрика

- Счётчик: `116826619`
- На каждой HTML-странице стандартный async-сниппет `https://mc.yandex.ru/metrika/tag.js`
- Параметры: `clickmap: true`, `trackLinks: true`, `accurateTrackBounce: true`, `webvisor: false`
- Пиксель: `<noscript><div><img src="https://mc.yandex.ru/watch/116826619" ...>`

### Цели кликов (одинаковый инлайн-скрипт на каждой HTML-странице)

Делегированный `click` без inline `onclick`. Исходящие TG / MAX / VK без UTM.

| Цель | Условие |
|------|---------|
| `click_telegram` | `href` содержит `t.me/F1H_journalist` |
| `click_max` | `href` содержит `max.ru/channel_SynthLabs` |
| `click_vk` | `href` содержит `vk.ru/journalistpro` (также `vk.ru/` для CTA на пост/клип) |
| `click_related` | ссылка внутри `.related-posts, [data-related], .related, .related-grid, .related-card` |

Блок «Читайте также» из PR #8: `<section class="related wrap">`, сетка `.related-grid`, карточки `a.related-card`.

`placement`: `footer`, иначе `header` (`header`/`nav`), иначе `cta`.

Вызов: `ym(116826619, 'reachGoal', goal, { page: location.pathname, placement: placement })`.

### UTM

- Исходящие ссылки сайта на TG / MAX / VK — без UTM.
- Входящие ссылки README на GitHub Pages: `?utm_source=github&utm_medium=readme&utm_campaign=<slug>`
- Главная: `utm_campaign=home`
- Canonical на всех HTML — без query-параметров.

### Тема

Инлайн-скрипт читает `localStorage.theme` и ставит `data-theme`. Кнопка `#themeToggle` переключает светлую/тёмную тему.

## Хронология

- `0da96b9` — полная пересборка витрины (#1)
- `e4cea4d` — точная ссылка MAX (#2)
- `dd2adf8` — бренд Synth Labs (#3)
- `1e061aa` — убраны сторонние ссылки и X (#4)
- `3457979` — Google Search Console (#5)
- `fc3d9be` — кнопка VK (#6)
- `257f97b` — тизер Qwen-Audio-4 (#7)
- `3d8dbd1` — SEO-правки, блок «Читайте также» (#8)
- `1b5f91a` / `93e375e` — тизер Blood (#9)
- `1dd2381` — счётчик Метрики `116826619`, цели кликов, UTM в README
- `05a0108` — Яндекс.Метрика 116826619, цели кликов и UTM в README (#10)
- `083a400` — SEO-тизер новогоднего аудита приватности: d0wnp0ur, Plaud и WhatsApp для Mac (issue-09)

## Текущее состояние

- [x] Витрина и 7 статей
- [x] CTA Telegram / MAX / VK без UTM
- [x] Блок «Читайте также» на 4 статьях из PR #8
- [x] Canonical без query
- [x] Счётчик Метрики на всех HTML
- [x] Цели `click_telegram`, `click_max`, `click_vk`, `click_related`
- [x] UTM на входящих ссылках README
- [x] Тизер `security/iphone-d0wnp0ur-plaud-whatsapp-privacy/` (issue-09)
- [ ] Статьи Blood и Anthropic/OpenAI пока без блока «Читайте также»

## Сборка и деплой

Статический сайт, сборка не нужна. Локальный просмотр:

```bash
python3 -m http.server 8080
```

Деплой: push в `main` → GitHub Pages.

Проверка Метрики и целей:

```bash
python3 -m http.server 8080
# открыть http://127.0.0.1:8080/ и вложенную статью
```

## Паттерны

- Одинаковый инлайн-сниппет Метрики и целей на всех HTML-страницах — работает на `/` и на `/<category>/<slug>/`.
- Делегированный обработчик кликов вместо `onclick`.
- Canonical всегда абсолютный URL GitHub Pages без query.
- UTM только на входящих ссылках из README, не на исходящих в мессенджеры.

## Антипаттерны

- Не включать Webvisor (`webvisor` строго `false`).
- Не вешать UTM на исходящие `t.me` / `max.ru` / `vk.ru`.
- Не добавлять сторонние внешние ссылки кроме `mc.yandex.ru` и уже существующих TG / MAX / VK.
- Не использовать inline `onclick` для целей.
- Не ставить query-параметры в `<link rel="canonical">`.

## Словарь

- **Витрина** — главная `index.html` на GitHub Pages.
- **Тизер** — короткая SEO-статья со ссылкой на полный пост в каналах.
- **Читайте также** — блок перелинковки `section.related` с карточками `.related-card`.
- **placement** — зона клика для цели Метрики: `header`, `cta` или `footer`.
- **Synth Labs** — бренд канала и витрины.

## Зависимости

Внешних npm/pip пакетов нет. Счётчик грузит `https://mc.yandex.ru/metrika/tag.js`.
