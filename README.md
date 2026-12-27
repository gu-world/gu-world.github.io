# Gu World / Храм Неба — вики на MkDocs + Material

Wiki собирается автоматически: правишь markdown-страницы в папке `docs/`,
а MkDocs с темой Material сам строит из них полноценный сайт (навигация, поиск, тёмная/светлая тема).

## Как опубликовать под красивым адресом (организация)

Идея: создать GitHub-**организацию**, а сайт-репозиторий назвать точно как
`<имя-организации>.github.io`. Тогда адрес вики — просто `https://<организация>.github.io/`
без суффикса репозитория.

### 1. Создать организацию

1. На github.com нажми **+** (вверху справа) → **New organization**.
2. Тариф **Free**, имя организации, например: `gu-world` (если занято — любое свободное:
   `guworld-temple`, `hram-neba` и т.п.), почту и подтверждение создания.
3. В настройках организации (Settings → Member privileges / Third-party access) ничего менять не нужно;
   ты владелец — этого достаточно.

> ⚠️ Имя организации должно совпадать с именем репозитория сайта ниже:
> организация `gu-world` → репозиторий `gu-world.github.io` → адрес `https://gu-world.github.io/`.
> Если выбрал другое имя организации (например, `hram-neba`) — репозиторий назови `hram-neba.github.io`,
> а в `mkdocs.yml` поправь `site_url` и `repo_url` на свои.

### 2. Создать репозиторий сайта в организации

1. В организации: **Repositories → New**.
2. Имя: `<имя-организации>.github.io` (например, `gu-world.github.io`), видимость **Public**.
3. **Add file → Upload files** — загрузи всё содержимое этого архива:
   `mkdocs.yml`, `requirements.txt`, папку `docs/` целиком и папку `.github/` целиком
   (важно: `.github/workflows/pages.yml` — именно он собирает сайт).
4. Commit changes в ветку `main`.

### 3. Включить GitHub Pages от Actions

1. В репозитории: **Settings → Pages**.
2. В блоке *Build and deployment / Source* выбери **GitHub Actions** (не «Deploy from a branch»!).
3. Открой вкладку **Actions** — workflow «Deploy MkDocs to GitHub Pages» запустится сам после загрузки файлов.
   Дождись зелёной галочки (1–3 минуты).
4. Готово: сайт на адресе `https://<организация>.github.io/`.

## Как редактировать вики дальше

- Текст страниц — файлы в `docs/` (`index.md`, `lore.md`, `guide.md`, `tips.md`, `faq.md`):
  обычный Markdown (заголовки `#`, списки, **жирный** текст).
- После каждого commit в `main` сайт пересобирается автоматически (вкладка Actions).
- В `mkdocs.yml` — название сайта, тема, навигация и адрес (`site_url`): поправь под свою организацию один раз.

## Локальная проверка (необязательно)

```bash
pip install -r requirements.txt
mkdocs serve   # http://127.0.0.1:8000 — живая предпросмотрка по мере правок
mkdocs build   # собрать статичный сайт в папку site/
```

## Структура

```
mkdocs.yml            — конфиг MkDocs + темы Material
requirements.txt      — зависимость (mkdocs-material)
docs/                 — страницы вики (Markdown)
.github/workflows/    — автодеплой на GitHub Pages при каждом коммите
```
