# ppc-management-blog

Články blogu https://ppc-management.cz/blog/ (týdenní PPC zprávy).
Web si nové a změněné články stahuje automaticky (každých 30 minut) podle `index.json`.

## Formát
- `index.json` – `{"posts":[{"slug":"...","updated":"ISO datum"}]}`; změna `updated` = web si článek znovu stáhne.
- `posts/<slug>.json` – slug, title, seo_title (≤60 znaků), description (140–160 znaků), perex, date, updated, week,
  tags (google-ads, sklik, meta, performance-max, microsoft-ads, mereni, ai, e-commerce, tipy), keywords, status,
  body (HTML; boxy `div.bsum`, `p.bimpact`, `div.btip`; H2 s atributem id), faq [{q,a}], sources [{title,url}].
  Nepovinné: `period` (např. „9.–15. listopadu 2026“) – zobrazí se jako „Přehled za období“; `poradi` (číslo pro řazení v rámci dne).
- Článek s datem v budoucnosti se zobrazí až v daný čas.

## Články uložené přímo na webu (ne v tomto repozitáři)
Tyto články jsou na webu a lze na ně interně odkazovat (`/blog/<slug>/`):

Týdenní PPC zprávy (zpětný archiv, zveřejněno 16. 12. 2026): ppc-zprava-44-2026, ppc-zprava-45-2026, ppc-zprava-46-2026, ppc-zprava-47-2026, ppc-zprava-48-2026, ppc-zprava-49-2026.

Průvodce:
- jak-vybrat-ppc-agenturu – Jak vybrat PPC agenturu
- kolik-stoji-sprava-ppc-kampani – Kolik stojí správa PPC kampaní
- ppc-report-co-ma-obsahovat – PPC report: co má obsahovat
- jak-cist-vysledky-ppc-kampani – CPC, CPA, ROAS, PNO
- google-ads-vs-sklik – Google Ads vs. Sklik
- performance-max-pruvodce – Performance Max průvodce
- consent-mode-v2-mereni-konverzi – Consent Mode v2
- meta-ads-pro-e-shopy-a-sluzby – Meta Ads
- remarketing-google-sklik-meta – Remarketing
- ppc-pro-male-firmy – PPC pro malé firmy
- audit-ppc-uctu-checklist – Audit PPC účtu
- co-je-performance-marketing – Performance marketing
