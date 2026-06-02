# Retell Community Dashboard

Weekly snapshot of what builders in the Retell community are working on, asking about, and getting stuck on. Sourced from public Discourse activity at [community.retellai.com](https://community.retellai.com).

## Latest dashboard

👉 **[View live](https://caio-camargo.github.io/retell-community-dashboard/)**

## What's in it

- **Key-phrase word cloud** — vendor / concept / event / country terms, sized by frequency in this week's support posts
- **30-day theme distribution** — colored by community solved-rate
- **8-week trend strip** — top themes over time
- **This week's top 3 Office Hours topic candidates** — auto-derived from recurring patterns and engagement
- **Top engaged threads** — what the community is actively reading
- **Who's building what** — industries / use cases / user types (LLM-tagged from posts that disclose context)
- **Country signal** — geographic demand patterns

## Methodology

- Source: Discourse Support Help category (id=6) via the public API
- Theme tagger: 28-category taxonomy, hand-validated against the corpus
- Industry / use-case / user-type tags: LLM pass against a controlled vocabulary; only tags explicit disclosure
- Refresh cadence: weekly (Sundays)

## Caveats

- The "who's building what" panel is a **biased sample** — only ~25% of support posts disclose any industry/use-case context. Reported numbers reflect *posters who disclosed*, not the full Retell user base. Treat as directional signal.
- "Solved rate" measures posts where the OP marked an accepted answer. True resolution rate is higher (many posts get answered but never marked).
- The dashboard is a single self-contained HTML file. Refreshed weekly from a local pipeline.

## Source pipeline

Not in this repo — the data pipeline lives separately and pushes only the rendered HTML + word cloud image here. Each week's dashboard is a static snapshot.
