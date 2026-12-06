# 03. Технологии: расчёты, 3D, API, PDF/видео/озвучка, ИИ (исследование)

Дата среды: 06.12.2026. Цены и лицензии — на момент поиска; перед бюджетом сверять по ссылкам. Пометка [непод.] — догадка или знание без источника в этом поиске. Пометка [проверить] — источник противоречив или страница не открылась.

## §0. Вывод и рекомендуемый стек

- Расчёт позиций: **astronomy-engine (MIT)** для Солнца, Луны, планет, фаз, эклипсов — лицензия позволяет закрытый SaaS. Точные дома и аянамши по Swiss Ephemeris в закрытом SaaS — только по **Professional License (700 CHF, 6 лет)** или через сторонний API.
- **Swiss Ephemeris, kerykeion, sweph (npm) — AGPL/GPL**: в закрытом коммерческом SaaS без открытия кода не использовать. Альтернатива — не встраивать библиотеку, а вызывать внешний API (Kerykeion сам это рекомендует).
- Самый быстрый путь к MVP: собственный бэкенд-расчёт через платный API (Astrologer API, $9–40/мес по тарифам RapidAPI) + свой слой UI; позже — свой движок на Swiss Ephemeris по Professional License.
- 3D: **Three.js (MIT) + React Three Fiber + drei (MIT [непод.])**, WebGL2 по умолчанию, WebGPU как опция. Сфера зодиака, планеты, дома — процедурная геометрия, bloom и звёздное поле через постобработку.
- Примеры 3D-астрологии с открытым кодом **не найдены** — делать свою карту с нуля.
- PDF: серверный headless Chromium (Puppeteer или Playwright) для вёрстки, либо @react-pdf/renderer (легче по весу); WeasyPrint — BSD-3 при HTML/CSS.
- Видео из 3D: headless Chrome + ffmpeg на сервере (своя инфраструктура) либо Remotion (от $25/место/мес или $0.01/рендер, минимум $100/мес).
- Озвучка: Yandex SpeechKit (~1.3 ₽ за 1000 символов по v1). SaluteSpeech для новых клиентов с 15.07.2026 пакеты не продаёт — не закладывать.
- ИИ: GigaChat Lite/Pro или YandexGPT Lite/Pro — только для текста по структурированным данным расчёта, сами цифры карты LLM не считает.
- Встраивание: iframe + JS-загрузчик с ключом домена (проверка на сервере); готовой схемы «ключ по домену» в GetCourse/Tilda не найдено.

## §1. Расчётные движки и лицензии

| Движок / библиотека | Лицензия | Что даёт | Закрытый SaaS | Источник |
|---|---|---|---|---|
| Swiss Ephemeris (Astrodienst) | Выбор: AGPL либо Professional License | Высокоточные эфемериды, дома, аянамши | AGPL — нельзя (весь проект под AGPL). Professional: 700 CHF, 6 лет, неограниченное число проектов | [swephinfo_e](https://www.astro.com/swisseph/swephinfo_e.htm), [цена](https://www.astro.com/swisseph/swephprice_e.htm), [контракт (сниппет)](https://www.astro.com/swisseph/secont_e.pdf?nhor=276) |
| Swiss Ephemeris: условия для API/веб | — | По сниппету контракта: сторонний пользователь API нуждается в собственной лицензии; раскрыть личности API-пользователей [проверить по полному PDF] | — | [контракт (сниппет)](https://www.astro.com/swisseph/secont_e.pdf?nhor=276); полный PDF «Professional license English 2026-09» на сайте упомянут, не открыт |
| Moshier (встроенная модель SE) | Часть SE (AGPL/Professional) | Аналитическая теория на базе DE404, 3000 до н.э. — 3000 н.э.; заявлено ~0.1" для планет, ~3" для Луны | как SE | [swephinfo_e](https://www.astro.com/swisseph/swephinfo_e.htm) |
| JPL DE440/DE441 | Публичные данные NASA/JPL | Эфемериды; SE на сайте указан как основанный на DE441 с мая 2026, но в тексте же упоминается DE430/431 [проверить] | Данные публичные | [swephinfo_e](https://www.astro.com/swisseph/swephinfo_e.htm) |
| pyswisseph | AGPL (обёртка над SE) [непод.] | Python-биндинг SE | Нельзя без Professional | [сводка поиска](https://pypi.org/project/kerykeion/4.12.1) (указан как AGPL-обёртка) |
| Kerykeion (Python) | AGPL-3.0 | Натальные карты, SVG, JSON | Нельзя; README: «если используете в проекте — откройте код»; для закрытого — рекомендует платный Astrologer API | [README](https://raw.githubusercontent.com/SeaCortex/kerykeion/main/README.md), [PyPI](https://pypi.org/project/kerykeion/4.12.1) |
| sweph (npm, Node) | Текущая: AGPL-3.0-or-later OR LGPL-3.0-or-later; до 2.10.0 — GPL-2.0 | Биндинг SE для Node | LGPL/AGPL — проверить; с Professional License любая версия под LGPL-3.0 | [npm sweph](https://npmjs.com/package/sweph), [GitHub](https://github.com/timotejroiko/sweph) |
| swisseph-wasm (разные пакеты) | Разные: sweph-wasm — AGPL-3.0-or-later; @fusionstrings/swisseph-wasm — MIT-обёртка над SE (GPL/коммерческая) | WASM-сборка SE для браузера | Обёртка MIT не снимает лицензию SE — только Professional | [jsDelivr sweph-wasm](https://www.jsdelivr.com/package/npm/sweph-wasm), [docs.rs](https://docs.rs/crate/swisseph-wasm/latest) |
| astronomy-engine (JS/TS, также C#/Python) | MIT | Солнце, Луна, планеты, фазы Луны, эклипсы, восходы/заходы; браузер и Node | Да | [npm](https://npmjs.com/package/astronomy-engine), [README (unpkg)](https://unpkg.com/astronomy-engine@2.1.19/README.md) |
| Flatlib, Immanuel | [непод.] (flatlib — MIT, immanuel — MIT) | Python-астрология поверх SE/эфемерид | Проверять зависимость от SE | не проверено в этом поиске |
| Astrolog | [непод.] freeware/открытый код, GPL-подобная | Консольная программа | Не встраивать | не проверено |
| openephem | MIT (по сводке) | Python-эфемериды; критикует обёртки над pyswisseph | Да | [сводка поиска](https://pypi.org/project/kerykeion/4.12.1) (упоминается) |

Ключевой вывод по лицензиям: из перечисленного в закрытый SaaS без выкупа лицензии безопасно идут **astronomy-engine (MIT)** и **внешние API**. Swiss Ephemeris (точность, дома, аянамши) — либо Professional License 700 CHF, либо внешний API.

## §2. Готовые астрологические API (конкуренты и поставщики)

| Название | Что отдаёт | Системы | Цена | Лимиты | Ссылка |
|---|---|---|---|---|---|
| Astrologer API (Kerykeion) | SVG-колесо (6 тем, split/transparent) + JSON; AI-контекст XML | Тропическая; сидерическая (48 аянамш заявлено); 22 системы домов [проверить] | RapidAPI: Pro $9/мес, Ultra $18/мес, Mega $40/мес; есть free-тариф | 5 000 / 50 000 / 1 000 000 запросов в месяц | [kerykeion.net](https://kerykeion.net/astrologer-api), [RapidAPI-тарифы (сводка)](https://www.kerykeion.net/content/docs/astrologer-api) |
| AstrologyAPI.com | JSON-расчёты: натал, синастрия, композит; ежедневные гороскопы JSON; PDF-отчёты (Natal ₹100, Professional ₹60) | Индийская астрология (кундли, панчанг, KP, Varshaphal, Lalkitab); западная (натал) | Индийская ₹1 500/мес; западная ₹2 999/мес; гороскопы ₹3 500/мес | Кредитная модель, фиксированных квот не указано; 150 бесплатных кредитов | [astrologyapi.com/pricing](https://astrologyapi.com/pricing) |
| DivineAPI | Natal Wheel Chart (SVG/base64), JSON | Западная; ведическая [проверить] | Western Nova $39/мес (1M запросов); Western Atlas $79/мес (2.5M) | 1M / 2.5M запросов | [Capterra](https://www.capterra.com/p/10048682/DivineAPI/), [natal wheel](https://developers.divineapi.com/divine-api/natal-wheel-chart-natal) |
| RoxyAPI | Астрология и 12 доменов, 164+ эндпоинтов; Human Design bodygraph (POST /human-design/bodygraph) | Западная, Human Design | Страница тарифов не получена | Один ключ на все домены | [Human Design API](https://roxyapi.com/products/human-design-api), [сравнение](https://roxyapi.com/blogs/astrology-api-pricing-comparison-multi-domain) (вендорский материал) |
| Prokerala Astrology API | — | — | Страница 404 при открытии | — | [не найдено] |
| FreeAstrologyAPI | — | — | Не найдено в поиске | — | [не найдено] |
| Astrodienst (API) | — | — | Не найдено | — | [не найдено] |
| Human Design: hd-platform (OpenHumanDesignMCP) | Bodygraph, тип | Human Design | 100 бесплатных вызовов/мес (developer preview) | 100/мес | [landing](https://hd-platform.pages.dev/landing-api) |
| Bodygraph Chart API (SaaSworthy) | Human Design chart | Human Design | от $41.66/мес, данные 2022 г. [устар.] | — | [SaaSworthy](https://dev.saasworthy.com/product/bodygraph-chart/pricing) |
| Apify natal chart actor | Натальная карта | Западная | $5 за 1 000 карт (pay-per-use) | pay-per-use | [Apify](https://apify.com/mangudai/astrology-natal-chart) |
| Vedic (RapidAPI vedicrishi) | Ведический расчёт | Ведическая | Pro $49.99/мес, 100 000 запросов; сверх — $0.003/запрос | 100 000 | [RapidAPI](https://rapidapi.com/tr/vedicrishi/api/advanced-astrology-and-horoscope/pricing) |

Комментарий: большинство API по сути продают JSON; SVG-колесо есть у Astrologer API и DivineAPI — это главный конкурентный стандарт для «карты по API». Сайты астрологов могут покупать «виджет карты» поверх JSON, а не у нас SVG.

## §3. 3D-визуализация в браузере

### 3.1 Инструменты

| Инструмент | Лицензия | Плюсы для проекта | Минусы | Источник |
|---|---|---|---|---|
| Three.js | MIT (проверено по LICENSE) | Стандарт де-факто; WebGL2 + WebGPU-рендерер; огромная экосистема | Низкоуровневый, всё писать руками | [LICENSE](https://raw.githubusercontent.com/mrdoob/three.js/dev/LICENSE) |
| React Three Fiber + drei | MIT [непод.] | Декларативно в React; drei — готовые абстракции (Stars, Text, Html, OrbitControls) | Нужна React-инфраструктура | [drei](https://github.com/pmndrs/drei) (не открыт в поиске) |
| Babylon.js | Apache 2.0 [непод.] | Полноценный движок, WebGPU; редактор Inspector | Больше по весу | [сводка](https://best-of-web.builder.io/library/BabylonJS/Babylon.js) |
| PlayCanvas | Движок open source, редактор проприетарный (по сводке); лицензия движка MIT [непод.] | Облачный редактор, оптимизация под мобайл | Привязка к редактору | [сравнение](https://cloud.needle.tools/compare/needle-vs-playcanvas-vs-r3f) |
| Spline | Коммерческий SaaS: Hobby $15, Pro $30, Max $70 за место/мес (по трекерам, ноябрь 2026) | Быстрый дизайн 3D, веб-экспорт | Watermark-free web embeds — Pro; self-host только Enterprise | [pricing](https://spline.design/pricing), [трекер](https://comparetiers.com/tools/spline) (цены у трекеров расходятся) |
| Blender → glTF | GPL (Blender); выходной glTF — без ограничений [непод.] | Запечённые модели (кристаллы, Земля, знаки) | Нужен художник, не для динамики карты | не проверено |

### 3.2 WebGPU (статус 2026)

- Chrome и Edge — поддержка (версии по сводке: 113+, Android — Chrome 121) [проверить версию]; Firefox — Windows с 141, macOS на Apple Silicon с 145 [по сводке]; Safari — с версии 26 (macOS, iOS, iPadOS). Источник: [web.dev](https://web.dev/blog/webgpu-supported-major-browsers).
- Январь 2026 — «Baseline»; пробелы: Linux Firefox и iPhone старше A12 — нужен WebGL2. Источник: [utsubo](https://www.utsubo.com/blog/webgpu-threejs-migration-guide), [vr.org](https://vr.org/articles/webgpu-baseline-2026-three-js-webxr-default).
- WebGPU-рендерер Three.js откатывается на WebGL2 автоматически; compute-шейдеры не работают на WebGL2-фолбэке. Источник: [discourse](https://discourse.threejs.org/t/r3f-webgpu-webgl2-fallback-tree-shaking/87188).
- Мобильная производительность: данных по звёздному полю и bloom на телефонах не найдено — тестировать [непод.].

### 3.3 Примеры небесной сферы / солнечной системы (open source)

Примеры **натальной 3D-карты (колесо зодиака с домами) с открытым кодом не найдены.** Найдены:
- [sanderblue/solar-system-threejs](https://www.github.com/sanderblue/solar-system-threejs) — Apache-2.0, ~362 звезды, в масштабе (тег astrology встречается).
- [dumitrux/solar-system-threejs](https://github.com/dumitrux/solar-system-threejs) — учебная интерактивная демка, живая страница: https://dumitrux.github.io/solar-system-threejs
- [mamedul/solar-3d](https://awesome.ecosyste.ms/projects/github.com%2Fmamedul%2Fsolar-3d) — PWA на Three.js, MIT (по сводке).
- [Spacekit](https://github.com/typpo/spacekit/wiki) — библиотека интерактивной космической визуализации.
- [jsorrery](https://github.com/chris-hs-chung/jsorrery) — WebGL-орерий.

## §4. Встраивание у чужих сайтов

- Стандарт виджетов: iframe либо script-загрузчик, который создаёт iframe/контейнер. Пример — Tilda: виджет вставляется как HTML-блок с кодом скрипта (GetCourse-виджеты так же). Источник: [сводка по GetCourse/Tilda](https://getcourse.ru/blog/496936), [Tilda help](https://help.tilda.cc/).
- Лицензирование по домену: в найденных источниках **схема «ключ по домену» у GetCourse/Tilda не описана** (не найдено). Ключи Tilda API относятся к подключению WordPress, а не к лицензии виджета. Источник: [WordPress Tilda plugin](https://wordpress.org/plugins/tilda-publishing/).
- Рекомендация [непод.]: JS-загрузчик `<script src=...data-key=...>`; сервер проверяет заголовок Origin/Referer и ключ, отдаёт iframe или JSON; для WordPress — отдельный плагин-обёртка; для Tilda/GetCourse — HTML-блок.

## §5. PDF, видео, озвучка

### 5.1 PDF

| Вариант | Лицензия | Заметка | Источник |
|---|---|---|---|
| Puppeteer | MIT [непод.] | Chromium; тяжёлый (~100 МБ по анекдоту) | [сравнение](https://dev.to/iurii_rogulia/pdf-generation-on-the-server-puppeteer-vs-react-pdfrenderer-a-production-comparison-44cg) |
| Playwright | MIT (по одному источнику) | Chromium/WebKit; PDF только в Chromium | [stackshare](https://www.stackshare.io/stackups/playwright-vs-puppeteer) |
| @react-pdf/renderer | MIT [непод.] | Без браузера, ~2 МБ (анекдот) | [сравнение](https://dev.to/iurii_rogulia/pdf-generation-on-the-server-puppeteer-vs-react-pdfrenderer-a-production-comparison-44cg) |
| WeasyPrint | BSD-3 | HTML/CSS → PDF/A | [DEV](https://dev.to/michal_szymanowski/how-to-generate-pdfs-in-2025-26gi) |

### 5.2 Видео из 3D

- Remotion: бесплатно до 3 человек; Creators $25/место/мес; Automators $0.01/рендер (шаги 1000, минимум $100/мес); Enterprise от $500/мес. Источник: [pricing](https://www.remotion.dev/docs/license/pricing.md), [FAQ](https://www.remotion.dev/docs/license/faq).
- Headless Chrome + ffmpeg на своём сервере — без лицензии, нужна инфраструктура [непод.].
- WebCodecs + ffmpeg.wasm, CCapture — не проверялись в этом поиске.

### 5.3 TTS

| Сервис | Тариф | Стоимость 1000 символов | Статус | Источник |
|---|---|---|---|---|
| Yandex SpeechKit (API v1) | 1 320 ₽ / 1 млн символов | ~1.32 ₽ | Актуально [проверить на странице] | [Yandex Cloud pricing](https://yandex.cloud/ru/docs/speechkit/pricing) |
| Yandex SpeechKit (API v3) | 0.16 ₽ за 250-символьный юнит | ~0.64 ₽ [расчёт по юнитам] | Актуально [проверить] | [SpeechKit pricing](https://yandex.cloud/en/docs/speechkit/pricing) |
| SaluteSpeech (физлица) | 1 000 ₽ за 1 млн символов | ~1 ₽ | **С 15.07.2026 продажа новых пакетов прекращена** | [tariffs физлица](https://developers.sber.ru/docs/ru/salutespeech/tariffs/individual-tariffs) |
| SaluteSpeech (юрлица) | 0.000186 ₽/символ | ~0.19 ₽ | **С 15.07.2026 для новых клиентов недоступно** | [tariffs юрлица](https://developers.sber.ru/docs/ru/salutespeech/tariffs/legal-tariffs) |
| ElevenLabs API | $0.08 за 1000 символов (v4/v3/Multilingual v2); $0.04 (Turbo/Flash) по снимку Nov 2026 | ~$0.08 | Источники расходятся ($0.10 в другом снимке) | [Wireflow](https://www.wireflow.ai/blog/elevenlabs-api-pricing), [ModelsLab](https://modelslab.com/elevenlabs-api-pricing) |

Оценка стоимости минуты: при ~900–1000 символах/мин [непод.] — Yandex v1 около 1.2–1.3 ₽/мин; ElevenLabs около $0.08/мин [расчёт]. Русский в ElevenLabs — в Multilingual v2/v3 [непод.]; подтверждать на elevenlabs.io/pricing/api.

## §6. ИИ-толкование

### 6.1 Модели из РФ

| Модель | Тариф (за 1000 токенов) | Источник |
|---|---|---|
| GigaChat (юрлица, с 01.02.2026) | Lite 0.065 ₽; Pro 0.5 ₽; Max 0.65 ₽ (с НДС) | [legal tariffs](https://developers.sber.ru/docs/ru/gigachat/tariffs/legal-tariffs) |
| GigaChat (физлица) | Бесплатно или пакеты; цены для физлиц в поиске не найдены; в одной версии — изменения с 01.09.2026 | [individual tariffs](https://developers.sber.ru/docs/ru/gigachat/tariffs/individual-tariffs) |
| YandexGPT Lite / Pro | Синхронно 0.20 ₽ / 1.20 ₽; асинхронно вдвое дешевле; 5.1 Pro — 0.40 ₽ (акция, срок [непод.]) | [Yandex Cloud pricing](https://yandex.cloud/en/docs/foundation-models/pricing) |
| Китайские модели через агрегаторы | Не найдено | не найдено |

### 6.2 Риски «галлюцинаций»

- Peer-reviewed исследования точности LLM в астрологии в поиске **не найдены**.
- Задокументированный сбой — арифметика: LLM не считает позиции; вендорский тест фиксирует дрейф около 5.8° у Луны (вендор заинтересован). Источник: [RoxyAPI blog](https://roxyapi.com/blogs/ai-chatbot-hallucinates-birth-charts-grounding).
- Длинные диалоги: модель теряет переменные из начала разговора (мнение автора в обзоре). [TechRadar/AOL — обзоры]
- Человеческие астрологы: исследование Clearer Thinking (152 астролога) — низкое согласие астрологов, какая карта кому принадлежит. Источник: [Clearer Thinking](https://www.clearerthinking.org/post/can-astrologers-use-astrological-charts-to-understand-people-s-character-and-lives-our-new-study-pu).
- Вывод для продукта: карта считается детерминированно (движок), LLM получает структурированный JSON и пишет текст с ограничением «не выдумывать позиции»; дисклеймер о развлекательном характере.

### 6.3 Готовые базы толкований

Лицензированных баз толкований (планеты в знаках/домах, аспекты) в поиске **не найдено**. Вариант [непод.]: собственный корпус толкований, сохранять в БД; при использовании чужих текстов — проверять авторское право.

## §7. Лунный календарь и лунный месяц

- Astronomy-engine (MIT): фазы Луны, эклипсы, восходы/заходы; точность — по сводке в пределах ±1 угловой минуты. Источник: [README](https://unpkg.com/astronomy-engine@2.1.19/README.md), [npm](https://npmjs.com/package/astronomy-engine).
- SunCalc (Vladimir Agafonkin, mourner/suncalc): функция getMoonIllumination даёт fraction (0–1) и phase (0–1). Лицензия по сводке — BSD, точный текст не проверен. Источник: [github mourner/suncalc](https://github.com/mourner/suncalc), [suncalc3](https://npmjs.com/package/suncalc3).
- Лунный день (возраст Луны) = phase × 29.53 суток [непод.; формула общеизвестна, в источниках не подтверждена].
- Транзиты Луны по знакам и аспекты — считать по эфемериде (astronomy-engine даёт долготы); дома — только при наличии SE или API.
- Шаблон «на текущий лунный месяц» — собирается из фаз и транзитов на 29–30 суток [непод.].

## §8. Источники

- [swephinfo_e (Swiss Ephemeris)](https://www.astro.com/swisseph/swephinfo_e.htm)
- [Swiss Ephemeris Professional License price](https://www.astro.com/swisseph/swephprice_e.htm)
- [Swiss Ephemeris contract (сниппет)](https://www.astro.com/swisseph/secont_e.pdf?nhor=276)
- [Kerykeion README](https://raw.githubusercontent.com/SeaCortex/kerykeion/main/README.md), [PyPI kerykeion 4.12.1](https://pypi.org/project/kerykeion/4.12.1)
- [npm sweph](https://npmjs.com/package/sweph), [GitHub sweph](https://github.com/timotejroiko/sweph), [sweph-wasm jsDelivr](https://www.jsdelivr.com/package/npm/sweph-wasm), [docs.rs swisseph-wasm](https://docs.rs/crate/swisseph-wasm/latest)
- [astronomy-engine npm](https://npmjs.com/package/astronomy-engine), [astronomy-engine README](https://unpkg.com/astronomy-engine@2.1.19/README.md)
- [Astrologer API (Kerykeion)](https://kerykeion.net/astrologer-api), [RapidAPI Astrologer](https://www.kerykeion.net/content/docs/astrologer-api)
- [AstrologyAPI.com pricing](https://astrologyapi.com/pricing)
- [DivineAPI Capterra](https://www.capterra.com/p/10048682/DivineAPI/), [DivineAPI natal wheel](https://developers.divineapi.com/divine-api/natal-wheel-chart-natal)
- [RoxyAPI Human Design](https://roxyapi.com/products/human-design-api), [RoxyAPI pricing comparison](https://roxyapi.com/blogs/astrology-api-pricing-comparison-multi-domain)
- [hd-platform](https://hd-platform.pages.dev/landing-api), [Bodygraph SaaSworthy](https://dev.saasworthy.com/product/bodygraph-chart/pricing), [Apify natal chart](https://apify.com/mangudai/astrology-natal-chart), [RapidAPI Vedic](https://rapidapi.com/tr/vedicrishi/api/advanced-astrology-and-horoscope/pricing)
- [Three.js LICENSE](https://raw.githubusercontent.com/mrdoob/three.js/dev/LICENSE), [drei](https://github.com/pmndrs/drei), [Babylon.js](https://best-of-web.builder.io/library/BabylonJS/Babylon.js), [PlayCanvas vs R3F](https://cloud.needle.tools/compare/needle-vs-playcanvas-vs-r3f)
- [Spline pricing](https://spline.design/pricing), [Spline trackers](https://comparetiers.com/tools/spline)
- [web.dev WebGPU](https://web.dev/blog/webgpu-supported-major-browsers), [utsubo WebGPU migration](https://www.utsubo.com/blog/webgpu-threejs-migration-guide), [vr.org WebGPU baseline](https://vr.org/articles/webgpu-baseline-2026-three-js-webxr-default), [three.js WebGPU discourse](https://discourse.threejs.org/t/r3f-webgpu-webgl2-fallback-tree-shaking/87188)
- [sanderblue/solar-system-threejs](https://www.github.com/sanderblue/solar-system-threejs), [dumitrux/solar-system-threejs](https://github.com/dumitrux/solar-system-threejs), [Spacekit](https://github.com/typpo/spacekit/wiki), [jsorrery](https://github.com/chris-hs-chung/jsorrery)
- [GetCourse blog](https://getcourse.ru/blog/496936), [Tilda help](https://help.tilda.cc/), [Tilda WordPress plugin](https://wordpress.org/plugins/tilda-publishing/)
- [PDF comparison (DEV)](https://dev.to/iurii_rogulia/pdf-generation-on-the-server-puppeteer-vs-react-pdfrenderer-a-production-comparison-44cg), [WeasyPrint/PDF 2026 (DEV)](https://dev.to/michal_szymanowski/how-to-generate-pdfs-in-2025-26gi), [Playwright vs Puppeteer](https://www.stackshare.io/stackups/playwright-vs-puppeteer)
- [Remotion pricing](https://www.remotion.dev/docs/license/pricing.md), [Remotion FAQ](https://www.remotion.dev/docs/license/faq)
- [Yandex SpeechKit pricing (ru)](https://yandex.cloud/ru/docs/speechkit/pricing), [SpeechKit pricing (en)](https://yandex.cloud/en/docs/speechkit/pricing)
- [SaluteSpeech физлица](https://developers.sber.ru/docs/ru/salutespeech/tariffs/individual-tariffs), [SaluteSpeech юрлица](https://developers.sber.ru/docs/ru/salutespeech/tariffs/legal-tariffs)
- [ElevenLabs (Wireflow)](https://www.wireflow.ai/blog/elevenlabs-api-pricing), [ElevenLabs (ModelsLab)](https://modelslab.com/elevenlabs-api-pricing)
- [GigaChat legal tariffs](https://developers.sber.ru/docs/ru/gigachat/tariffs/legal-tariffs), [GigaChat individual tariffs](https://developers.sber.ru/docs/ru/gigachat/tariffs/individual-tariffs)
- [Yandex Foundation Models pricing](https://yandex.cloud/en/docs/foundation-models/pricing)
- [RoxyAPI AI hallucination blog](https://roxyapi.com/blogs/ai-chatbot-hallucinates-birth-charts-grounding), [Clearer Thinking study](https://www.clearerthinking.org/post/can-astrologers-use-astrological-charts-to-understand-people-s-character-and-lives-our-new-study-pu)
- [mourner/suncalc](https://github.com/mourner/suncalc), [suncalc3](https://npmjs.com/package/suncalc3)

## Не найдено / не закрыто

- Prokerala, FreeAstrologyAPI, Astrodienst API — цены и условия не получены.
- Лицензионный текст полного PDF Swiss Ephemeris (условия для веб-сервисов и API) — не открыт.
- Лицензии drei, Babylon.js, Puppeteer, flatlib, immanuel — не сверены по LICENSE.
- Готовые базы толкований и лицензии на них; китайские модели через агрегаторы; WebCodecs/ffmpeg.wasm; производительность на телефонах.
- Схема лицензирования виджетов по домену в GetCourse/Tilda.
- Примеров натальной 3D-карты с открытым кодом не найдено.
