# no-three-in-line-articles

Публичный архив препринтов, версий математических статей (LaTeX `.tex` и скомпилированные `.pdf`) и ссылок на публикации в рамках исследовательского проекта по задаче **no-three-in-line** (задача Дьюдени о размещении точек на целочисленной решётке $n \times n$ без трёх коллинеарных точек).

Public archive of versioned mathematical preprints and articles (LaTeX `.tex` sources and compiled `.pdf` files) together with links to arXiv and journal publications for the **no-three-in-line** research project.

---

## Назначение репозитория / Purpose

- Хранение открытых препринтов и черновиков статей в формате LaTeX (`.tex`) вместе с готовыми к чтению скомпилированными `.pdf`.
- Прозрачное версионирование редакций каждой статьи (`v1/`, `v2/`, …) с журналом изменений.
- Фиксация библиографических ссылок на arXiv, препринт-серверы и рецензируемые журналы по мере публикации.
- **Связанный репозиторий (интерактивная игра, карта Фламменкампа и популярные материалы):** [alexzah-droid/no-3-inline-problem](https://github.com/alexzah-droid/no-3-inline-problem).

---

## Структура папок / Repository Structure

Каждая статья размещается в отдельной директории `<paper-slug>/` с подпапками по версиям:

```text
no-three-in-line-articles/
├── README.md
├── LICENSE
├── .gitignore
└── <paper-slug>/
    ├── README.md          # Аннотация, история версий, ссылки на публикации
    ├── v1/                # Первая версия (.tex, .pdf, рисунки/таблицы)
    └── v2/                # Последующие редакции (.tex, .pdf, ...)
```

Each paper lives in its own `<paper-slug>/` directory containing a dedicated `README.md` (abstract, version history table, publication links) and immutable version subdirectories `v1/`, `v2/`, etc.

---

## Список препринтов / Preprints

| Папка / Folder | Название / Title | Версия / Version | Статус / Status | Публикации / Links |
| :--- | :--- | :---: | :--- | :--- |
| [`crystal-75-e026/`](./crystal-75-e026/) | Чистый кристалл из 148 точек ($2n - 2$) на решётке $75 \times 75$ / An Independent $148$-Point ($2n - 2$) Pure Crystal on the $75 \times 75$ Grid | `v1` | Черновик в работе / Draft in preparation (Dec 2026) | — |

---

## Сборка LaTeX / Building from Source

В репозитории хранятся как исходники `.tex`, так и скомпилированные `.pdf`. Все временные артефакты сборки (`.aux`, `.log`, `.out`, `.toc` и т. д.) исключены через `.gitignore`.

Both `.tex` sources and compiled `.pdf` files are tracked in Git. All intermediate LaTeX build artifacts (`.aux`, `.log`, `.out`, `.toc`, etc.) are ignored via `.gitignore`.

---

## Лицензия / License

Материалы репозитория распространяются по лицензии [MIT](./LICENSE), если в директории конкретной статьи не указано иное.
