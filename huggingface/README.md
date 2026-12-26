---
language:
- en
- es
license: mit
task_categories:
- text-classification
tags:
- llm
- ai-directory
- conversational-ai
- geography
- multimodal
- android
pretty_name: Global LLM Atlas — public conversational AI access
size_categories:
- n<1K
---

# Global LLM Atlas — dataset card

**Source of truth:** https://github.com/Renzo-BD/global-llm-atlas

**Interactive atlas:** https://renzo-bd.github.io/global-llm-atlas/

This directory is **not** a benchmark, leaderboard or dataset of model weights. It is a curated index of **public conversational AI access points**. It separates country/project associations from operator location, and distinguishes service usability evidence from HTTP reachability.

## Current snapshot

Version **0.13.0** (2026-12-26) includes 109 access points, 108 unique services, 43 UNVERIFIED entries and 50 country associations. Android metadata includes 41 native or regional app listings, two unique PWA services and two integrated services.

December 26: Talk by Theus added as UNVERIFIED with PWA evidence; Theus Chat URL corrected; Lumen added to the Peru watchlist; provider and Android evidence refreshed. The unavailable You.com Play record is archived in the dated review. See `reports/curation-v0.13.0-2026-12-26.md`.

December 9: OpenRouter Chat Playground added as UNVERIFIED; provider, Android and Peru evidence refreshed; 107 previous web access points audited. See `reports/curation-v0.12.0-2026-12-09.md`.

December 4: Ai2 Playground and Muse added as UNVERIFIED entries, official Muse Android listing added, and RIMAI documented in the Peru watchlist. See `reports/curation-v0.11.0-2026-12-04.md`.

November 9: YachAIbot added after one successful anonymous Spanish conversation; Fanar and Poe added as source-reviewed candidates with official Android listings. Branding, exports and map coverage repaired. See `reports/curation-v0.9.0-2026-11-09.md`.

Historical Peru follow-up: Jeimy access issues remain unresolved. Yachay/QuBERT research leads are tracked separately in `data/research-peru.json` and excluded from public-chat metrics. Copuchat represents the regional LatamGPT service. No additional official native Android apps were verified. See `reports/peru-research-2026-10-22.md`.

Peru deep review, October 27: Theus added as an UNVERIFIED multi-model platform; the separate research watchlist grows to 12 records. CatIA currently shows temporary restricted access. See `reports/peru-deep-review-2026-10-27.md`.

October 27: Typhoon Playground, Duck.ai and Chanua added as UNVERIFIED candidates; Thailand newly represented. Duck.ai Android access is integrated through the DuckDuckGo browser. Jeimy presentation reachability improved, but conversation remains unconfirmed. See `reports/curation-v0.6.0-2026-10-27.md`.

October 23: only eustella (Austria) was added, with its official Google Play listing. Other discovery leads remain excluded at curator request. See `reports/curation-v0.5.0-2026-10-23.md`.

## Files for a future Hugging Face dataset repository

Copy `data/llms.csv`, `data/llms.json`, `data/android.csv` and `data/android.json` from the canonical GitHub repository. If desired, host the CSV as `data/train.csv` only for compatibility with generic viewers; **these are catalog records, not training examples**. Do not imply that model outputs were collected.

## Field interpretation

- `id`: stable Atlas identifier, not a model ID.
- `url`: tracked public entry URL, not guaranteed active.
- `country` / `iso2`: evidence-backed association, not necessarily corporate domicile.
- `operator_country`: legal/operating jurisdiction where supported.
- `status`: ACTIVE, LIMITED, UNVERIFIED, INACTIVE or DISCONTINUED, using human review.
- `capability_*`: a blank or null means **not independently verified**, not unsupported.
- `duplicate_of`: intentional cross-list duplicate relationship.
- Android distribution is maintained as **independent** metadata.

## Limitations

The atlas is incomplete and geographically uneven. Free tiers, access, branding, language support and regional restrictions can change rapidly. Forty-three candidate records were unverified at the 2026-12-26 snapshot; do not treat them as confirmed free-to-use services or proof of proprietary base models. No legal/model-owner claims should be inferred solely from country association.

## Responsible use and updates

Before analysis, filter status and confidence as appropriate; check verification timestamps and official links. Send corrections or new evidence through GitHub Issues: https://github.com/Renzo-BD/global-llm-atlas/issues/new/choose.

**License:** MIT for the repository's original contents. Third-party product names and websites remain their respective owners' property.

## Citation

See `CITATION.cff` in the source repository for citation metadata.

## Publication status

**Prepared for upload; not yet published to Hugging Face.** A Hugging Face account and dataset-repository creation are required.
