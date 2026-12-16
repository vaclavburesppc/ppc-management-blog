# ppc-management-blog

Články blogu https://ppc-management.cz/blog/ (týdenní PPC zprávy).
Web si nové a změněné články stahuje automaticky (každých 30 minut) podle `index.json`.

## Formát
- `index.json` – `{"posts":[{"slug":"...","updated":"ISO datum"}]}`; změna `updated` = web si článek znovu stáhne.
- `posts/<slug>.json` – slug, title, seo_title (≤60 znaků), description (140–160 znaků), perex, date, updated, week,
  tags (google-ads, sklik, meta, performance-max, microsoft-ads, mereni, ai, e-commerce, tipy), keywords, status,
  body (HTML; boxy `div.bsum`, `p.bimpact`, `div.btip`; H2 s atributem id), faq [{q,a}], sources [{title,url}].
- Článek s datem v budoucnosti se zobrazí až v daný čas.
