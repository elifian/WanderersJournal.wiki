# Файлы данных

Все папки, которые Wanderer's Journal читает из датапаков и ресурспаков, и страницы, где описан каждый формат. `<ns>` здесь означает неймспейс пака.

```mermaid
flowchart LR
    D["Файлы датапака"] -->|"запуск сервера, /reload"| S["Сервер: тайлы, бестиарий, находки, слухи, метки блоков, стили линий"]
    R["Файлы ресурспака"] -->|"перезагрузка ресурсов"| C["Клиент: текстуры тайлов, типы меток, штриховки, вкладки, шрифты, бумага"]
    S -->|"рассылается игрокам"| J["Что игрок видит в дневнике"]
    C --> J
```

## Датапак (`data/<ns>/wanderers_journal/`)

`/reload` заменяет всё разом. Сломанный файл пропускается с предупреждением в логе.

| Папка | Что внутри | Страница |
| --- | --- | --- |
| `biome_tiles/` | Каким тайлом рисуется биом, с холмами и пиками | [Тайлы биомов](Biome-Tiles-ru) |
| `tile_triggers/` | Тайлы по блокам на поверхности чанка | [Тайлы биомов](Biome-Tiles-ru#триггеры-тайлов) |
| `structure_tiles/` | Тайлы частей строений | [Тайлы биомов](Biome-Tiles-ru#тайлы-строений) |
| `bestiary/` | Скрытие существ, ареал, дроп, опасность | [Данные бестиария](Bestiary-Data-ru) |
| `finds/` | Находки | [Данные находок](Finds-Data-ru) |
| `rumors/` | Слухи и их триггеры | [Данные слухов](Rumours-Data-ru) |
| `block_markers/` | Правила меток блоков | [Метки блоков](Block-Markers-ru) |
| `stroke_styles/` | Стили линий пера | [Облик дневника](Journal-Look-ru#стили-линий) |

Теги, которые читает мод:

| Тег | Во встроенном теге | Зачем |
| --- | --- | --- |
| `#wanderers_journal:water` (биомы) | `#c:is_ocean`, `#c:is_river`, впадины Hybrid Aquatic | Вода при сканировании поверхности |
| `#wanderers_journal:shore` (биомы) | `#c:is_beach`, `#c:is_stony_shores`, `hybrid_aquatic:tide_pools` | Берег при сканировании поверхности |
| `#wanderers_journal:ink/<colour>` (предметы) | `#c:dyes/<colour>` | Чернила этого цвета |
| `#wanderers_journal:ink/prismatic` (предметы) | `wanderers_journal:multi_dye` | Призматические чернила |
| `#wanderers_journal:journal_compasses` (предметы) | `minecraft:compass` | Крепится к дневнику |

## Ресурспак (`assets/<ns>/wanderers_journal/`)

| Папка или файл | Что внутри | Страница |
| --- | --- | --- |
| `tiles/<tile>.json` | Текстуры, сшивка, берега, группы тайла | [Текстуры тайлов](Tile-Textures-ru) |
| `markers/` | Типы меток | [Облик дневника](Journal-Look-ru#типы-меток) |
| `hatches/` | Штриховки глав бестиария и находок | [Облик дневника](Journal-Look-ru#штриховки-глав) |
| `tab_shapes/` | Формы вкладок | [Облик дневника](Journal-Look-ru#формы-вкладок) |
| `typefaces/` | Шрифты на выбор | [Облик дневника](Journal-Look-ru#шрифты) |
| `notice_icons/<slot>.json` (только неймспейс `wanderers_journal`) | Значки уведомлений | [Облик дневника](Journal-Look-ru#значки-уведомлений) |
| `pen_palette.json` (только неймспейс `wanderers_journal`) | Цвета пера | [Облик дневника](Journal-Look-ru#палитра-пера) |
| `backdrops/` | Мотивы бумаги по измерениям | [Бумага карты](Map-Paper-ru#мотивы) |
| `notes/<language>.json` | Рукописные заметки | [Бумага карты](Map-Paper-ru#заметки) |
| `note_contexts/` | Где действуют заметки `near` | [Бумага карты](Map-Paper-ru#контексты-заметок) |

Обычные текстуры: листы тайлов обычно в `textures/tiles/`, бумага в `textures/gui/journal/parchment/`, обрывки в `textures/gui/journal/scrap/`, шрифт пера в `assets/wanderers_journal/font/quill.json`.

Таблица тайлов Antique Atlas (`migration/aa_tiles.json`) читается из jar мода, датапак её не меняет.

См. также: [Тайлы биомов](Biome-Tiles-ru), [Текстуры тайлов](Tile-Textures-ru)
