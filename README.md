# Prezentacja Quarto – Analiza danych Gapminder (1952–2007)

Prezentacja przygotowana w ramach **Zajęć 9 (ćwiczenie 45.12)** z kursu *Programowanie w R* w formacie **Quarto RevealJS**.

## Zawartość repozytorium

- `prezentacja.qmd` – plik źródłowy prezentacji (18 slajdów)
- `prezentacja.html` – wyrenderowana, samodzielna prezentacja HTML (`embed-resources: true`)
- `index.html` – przekierowanie do `prezentacja.html` na potrzeby GitHub Pages
- Podgląd online: <https://keslid.github.io/prezentacja/>
- `references.bib` – bibliografia w formacie BibTeX
- `styles.css` – arkusz stylów dla motywów RevealJS
- `fig/swiat_rozwoj.jpg` – ilustracja użyta na slajdzie wprowadzającym

## Elementy zawarte w prezentacji

- Nagłówek YAML z konfiguracją `revealjs`, motywem `simple`, numeracją slajdów i `embed-resources: true`
- Globalne opcje wykonania (`execute`) oraz nadpisanie `#| echo: true`
- Kod R w tekście (*inline R code*)
- Tabele Markdown, `knitr::kable()` oraz stylowane tabele `kableExtra` (`kable_paper`, `kable_classic`)
- Wykresy `ggplot2`, wykres bazowy R (`plot()`), interaktywny wykres `plotly` oraz wykresy obok siebie (`layout-ncol: 2`)
- Obrazy lokalne z folderu `fig/` i układy dwukolumnowe (`::: columns`)
- Bloki wyróżnione (*callouty*: `note`, `tip`, `warning`, `important`) z polskimi tytułami
- Bibliografia i cytowania (`@gapminder`, `@ggplot2`, `@plotly`, `@kableExtra`, `@rosling2018`)

## Jak wyrenderować lokalnie

```bash
quarto render prezentacja.qmd
```
