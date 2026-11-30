# Awopo-Ede

Awopo-Ede is a community-driven, interactive platform for mapping the state of African NLP resources across languages, tasks, and regions. The project is designed to make visible what exists, what is missing, and where attention is most needed in the African NLP ecosystem.

## Why this project exists

African languages are often underrepresented in the global NLP landscape. Many datasets, benchmarks, models, and research outputs exist across scattered repositories, papers, and community channels, but they are rarely assembled into one place in a way that makes the real gaps obvious.

This leads to a few problems:

- Researchers duplicate effort because they do not know what already exists.
- Funders and collaborators focus on visible work instead of the most urgent gaps.
- Language communities cannot easily see which languages are untouched, under-resourced, or well attested.
- The field grows unevenly because the map of progress is fragmented and hard to interpret.

Awopo-Ede aims to solve that by turning fragmented resources into an explorable, searchable, and structured view of the African NLP landscape.

## Project vision

The vision is to build an open-source, interactive sandbox for African NLP that helps the community answer questions such as:

- Which African languages already have datasets or benchmarks?
- Which languages remain untouched across key NLP tasks?
- Which tasks are underdeveloped in specific countries or regions?
- Which endangered languages are also resource-poor?
- Where should researchers, funders, and contributors focus next?

This is not only a directory. It is a diagnostic and discovery layer for the field.

## Core concept: a label-based sandbox system

The platform treats resources as a structured system of labels rather than a flat list.

Each language can be evaluated across NLP tasks such as:

- machine translation
- speech recognition
- text-to-speech
- named entity recognition
- sentiment analysis
- language identification
- and more

For each language-task pair, the system assigns a status label such as:

- untouched: no dataset or benchmark exists
- dataset_only: data exists but no benchmark has been run
- benchmark_only: benchmark exists without a corresponding native dataset
- attested: at least one dataset, benchmark, model, or paper was found

> **Disclaimer — presence, not completeness:** “Attested” does **not** mean a language is well-resourced or “done.” It means a minimum of one resource was found — e.g. one or two datasets or papers. Languages carry dialect, domain, register, code-switching, and orthography variation that no single resource can cover. Treat this map as minimum visible presence, never as done.

Additional labels allow users to filter and combine results by:

- geography (country, region, continent)
- endangerment status
- task type
- language family
- community-defined categories

This creates a sandbox where users can search broadly, then narrow down results using labels to find the exact slice of the field they care about.

## Search + filter model

The platform will support both broad search and precise narrowing:

- A general search lets users look for a language, task, model, or dataset name.
- Labels then narrow the result set by status, geography, task, or endangerment.
- The map and list views should reflect the same filtered result set so users can switch between exploration modes without losing context.

This makes the system useful for both:

- people who already know what they are looking for
- people who are exploring the space to discover gaps and opportunities

## Why this matters for African NLP

The goal is not just to catalog resources. The goal is to make the real state of African NLP visible.

By surfacing gaps and coverage patterns, the platform can help:

- researchers avoid duplicated effort
- students discover relevant language resources
- communities identify where data collection is most urgent
- funders direct support to under-served languages and tasks
- the continent build a more evidence-based NLP agenda

## Community-driven and open by design

This project is intended to be a community-owned effort that complements existing work in the ecosystem rather than duplicating it. It should remain open-source and open to contributions from researchers, students, and practitioners.

To keep the taxonomy clean and useful, labels should be controlled and moderated rather than completely free-form. Community contributions can add labels through a guided workflow, while structured core labels remain stable and reliable for the system's dashboard, filters, and insights.

## High-level MVP scope

For the first version, the project can focus on proving the core idea:

- a searchable, interactive view of African NLP resources
- label-driven coverage status across languages and tasks
- map and list toggles using the same filtered data
- basic metadata indexing and source discovery
- community contribution flow for new resources and labels

This should be enough to validate the concept without needing a full, large-scale ingest system from day one.

## Potential data sources

Language metadata should be language-first (languages span borders) and provenance-tracked. Candidates to seed / cross-check against:

- **Glottolog** — language families, Glottocodes, and Agglomerated Endangerment Scale (AES). Actively maintained, CC BY 4.0. <https://glottolog.org> / <https://github.com/glottolog/glottolog-cldf>
- **LinguaMeta (Google Research)** — unified metadata for ~7,500 languages: codes, names, speakers, scripts, countries, varieties. Note: parent repo `google-research/url-nlp` was archived Oct 2026 (read-only) but data remains accessible, CC BY 4.0. Vendor a snapshot rather than depending on it live. Paper: <https://research.google/pubs/linguameta-unified-metadata-for-thousands-of-languages/> , data: <https://github.com/google-research/url-nlp/tree/main/linguameta>
- **languages-of-the-world (`low`)** — community Python aggregator merging ISO 639-3 + UN M49 + LinguaMeta + Glottolog + CLDR + CIA Factbook + Wikidata into one object graph (~7,900 languages, 247 countries, endangerment, scripts, per-country speaker counts). Useful as a living alternative to the archived LinguaMeta repo. Code MIT; bundled data keeps upstream licences (SIL, CC BY 4.0, Unicode v3, CC0, public domain). GitHub: <https://github.com/jnehring/languages-of-the-world> , PyPI: `pip install languages-of-the-world` — e.g. `db.languages.get("yor")`, `db.languages.get("swa").countries`, `db.languages.get("kin").endangerment`.
- **UNESCO + community self-report + research** — for endangerment and variety nuance where global catalogs disagree; community confirmation wins.

## Tech direction

This repo is currently structured as a static frontend prototype to demonstrate the concept visually. The long-term idea is a lightweight backend and database layer that supports:

- live filtering
- metadata indexing
- label-based status calculation
- submissions and moderation
- map/list rendering from the same query source

The MVP should remain light and easy to deploy while still proving the core sandbox mechanism works.

## How ML/AI is used

Simple rules handle the easy jobs (like reading tags from Hugging Face). Smart checks handle the messy human part — keeping labels clean as many people contribute:

1. **Checking new labels.** When someone adds a tag, the system checks two things: does this tag already exist under a different spelling, and does it fit this resource? Clear matches are merged in automatically. Unclear or risky ones are moved to the top of the review list for a person to look at. A truly new tag stays as “waiting” until it is approved or a second person uses it independently — and every human decision helps the system do better next time.
2. **Same name, different spelling.** When you start typing, the system suggests the existing match — so “Yoruba”, “Yorùbá” and “yor” all point to the same language instead of splitting into three separate tags.
3. **Forgiving search.** Search looks at meaning, not just exact words. A broad search like “Yoruba speech data” can still find speech resources even when their titles use different wording, before filters narrow things down.

## Map direction

Resources are free-floating: one resource can cover many languages, and one language can span many countries. So the map never pins a resource to a single dot. It follows a chain:

**resource → languages[] → countries[] → coordinates**

- A resource lists the languages it covers (with hours/share per language where known).
- Each language lists the countries where it is spoken, with a center coordinate per country (seeded from Glottolog / LinguaMeta / `low`, corrected by community stewards).
- The map aggregates whatever flows through that chain for the current filters.

Country shading (current demo) stays for familiarity: shade each country by the share of language × task pairs spoken there that are attested. A multilingual resource lights up every country its languages touch.

The goal (option B) is **language dots**: one dot per language at its main coordinate, sized by hours/resources and colored by status. A 1000-hour Yoruba + Hausa corpus then makes two dots glow instead of shading one country. This is truer to language-first mapping and handles cross-border languages like Fulfulde, Swahili, and Hausa without caging them in one country. v1 keeps country shading; the data model already carries `countries[] + coordinates` so dots can land without re-collecting data.

## Project structure

```bash
.
├── index.html
├── style.css
├── app.js
├── data/
│   └── database.json
├── README.md
└── LICENSE
```

## Local development

You can run the site locally with a simple web server:

```bash
cd awopo-ede.github.io
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Contributing

Contributions are welcome from anyone interested in African NLP, language resources, data visibility, or web-based research tools.

If you want to help:

- add missing language-resource entries
- improve the filtering and labeling logic
- refine the UI for map/list exploration
- suggest better taxonomy or coverage categories
- help shape the platform around the real needs of the African NLP community

## Ethical considerations

- **No language is “done”:** an “attested” label records minimum visible presence, not completeness or quality. Avoid using this map to claim a language is solved or well-resourced.
- **Variation matters:** dialects, domains, registers, code-switching, and orthography choices mean a resource labeled for “Swahili” or “Yoruba” may only cover one variety or domain. Community labels (e.g. `dialect:…`, `domain:news-only`) are the preferred place to record that nuance.
- **Evidence over status:** where possible, show *what kind* of evidence backs a label — dataset link, paper link, model link, benchmark score — so viewers can judge thin vs. strong presence for themselves.
- **Representation:** prioritize stewardship and verification by speakers and language communities, especially for vulnerable and endangered languages. Do not infer speaker needs from map colors alone.
- **Use for prioritization, not ranking:** this map is meant to surface gaps and guide attention and funding toward under-served languages and tasks, not to rank languages or communities.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Summary

Awopo-Ede is a community project to make the African NLP landscape visible, searchable, and actionable. It aims to reveal both what exists and what is still missing, so researchers, communities, and funders can work from evidence instead of scattered fragments.
