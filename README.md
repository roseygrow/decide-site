# Decide — сайт поддержки

Две страницы, которые App Store Connect требует обязательно:

- `index.html` — Support URL
- `privacy.html` — Privacy Policy URL

Репозиторий **публичный** намеренно: GitHub Pages бесплатен только для
публичных репозиториев, а код приложения при этом остаётся в приватном
`decide`. Здесь нет ничего, кроме двух статических страниц.

## Публикация

Settings → Pages → Source: **Deploy from a branch** → Branch: **main**,
папка **/ (root)** → Save.

Через минуту адреса:

```
https://roseygrow.github.io/decide-site/             ← Support URL
https://roseygrow.github.io/decide-site/privacy.html ← Privacy Policy URL
```

## Правки

Исходники этих же страниц лежат в основном репозитории в папке `docs/`.
При изменениях правьте там, потом копируйте сюда — чтобы не разошлись.
