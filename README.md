# 🌐 Global LLM Atlas

> **Discover conversational AI around the world — country by country, with evidence instead of hype.**

[![Version](https://img.shields.io/badge/version-v0.13.0-blue)](CHANGELOG.md)
![Access points](https://img.shields.io/badge/access%20points-109-2ea44f)
![Unique services](https://img.shields.io/badge/unique%20services-108-56d7c5)
![Countries](https://img.shields.io/badge/country%20associations-50-7b61ff)
![Android apps](https://img.shields.io/badge/verified%20Android%20apps-41-3ddc84)
![Maintenance](https://img.shields.io/badge/check-weekly-orange)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**[🗺️ Explore the interactive atlas](https://renzo-bd.github.io/global-llm-atlas/)** · **[🤖 Explore Android access](https://renzo-bd.github.io/global-llm-atlas/android.html)** · **[📦 JSON](data/llms.json)** · **[📊 CSV](data/llms.csv)** · **[🤝 Contribute](CONTRIBUTING.md)** · **[📣 Share / community launch kit](COMMUNITY-LAUNCH-KIT.md)**

**Global LLM Atlas** is an open, curated and versioned directory of publicly accessible conversational LLM/MLLM services around the world. It combines a reusable dataset, an interactive map and a maintenance workflow designed to distinguish a working AI experience from a merely reachable URL.

**Español:** atlas mundial abierto, curado y versionado de LLM/MLLM y asistentes conversacionales con acceso público. La disponibilidad Android se documenta como una dimensión independiente del estado del acceso web.

## ⭐ Why star this repo?

Star Global LLM Atlas if you want to follow a dataset that aims to answer a deceptively difficult question: **what conversational AI can people actually access around the world?**

- 🌍 **Country-by-country discovery**, including services outside the usual U.S.-centric lists.
- 🔎 **Curated evidence** for status, country association, registration and selected capabilities.
- 🧭 **Interactive world atlas** for browsing rather than digging through a giant link dump.
- 🤖 **Curated Android access**, distinguishing native, regional-store and installable-web/PWA availability.
- 🧱 **Reusable JSON + CSV + JSON Schema** for research, analysis and other projects.
- 🩺 **Lifecycle tracking** with `ACTIVE`, `LIMITED`, `UNVERIFIED`, `INACTIVE` and `DISCONTINUED`.
- 🤖 **Weekly automated checks + human review**: HTTP availability never silently becomes semantic truth.
- 🧾 **Explicit uncertainty and provenance** instead of filling unknown fields with guesses.

> **Know a public conversational AI from a country we are missing?** Contributions with evidence are especially valuable.

## 📍 Current snapshot — v0.13.0 + Android metadata

| Metric | Current dataset |
|---|---:|
| Access points | **109** (including 43 unverified candidates) |
| Unique services | **108** (including 43 unverified candidates) |
| Country/project associations | **50** |
| Verified native/regional Android apps | **41** |
| Installable-web/PWA Android experiences | **2 unique services** |
| Integrated Android access | **2** (Duck.ai in DuckDuckGo and AI Mode in Google) |

The canonical service metadata includes service type, registration, text/image/voice/files/web-search capabilities, operator country, duplicate relationships, country confidence and provenance. A `null` capability means **not independently verified** — never “unsupported” by default.

Android metadata follows the same uncertainty rule. Absence from `data/android.json` means **not independently verified**, not that Android support has been disproven.


### v0.13.0 — December 26 evidence review

**Talk by Theus (Peru)** joins as **UNVERIFIED** after source and sign-in-interface review. Its publisher-documented web installation adds a PWA record. **Theus Chat** now links directly to its chat entry. The separate Peru watchlist grows to **17** with **Lumen**, whose training provenance remains unverified.

Updated announcements cover Claude 5.6, Gemini Helium and its agent, GPT-6.3 Astra / Live 1.2, DeepSeek Flash 1214, Kimi K3.2 Flash, Mistral 5 and Muse in Brazil. Announcements do not constitute independent model or feature tests.

All **108 prior web URLs and 46 prior Android URLs** received transport checks. The previous You.com Play URL returned 404 and displayed Not Found in the browser; its historical record is preserved in the report and excluded from current Android metadata. The snapshot now has **41 native/regional listings**, **2 unique PWAs** and **2 integrated services**. No new successful conversation or APK installation is claimed.

[Read the December 26 review and complete web/Android audit](reports/curation-v0.13.0-2026-12-26.md).

### v0.12.0 — December 9 evidence review

**OpenRouter Chat Playground** joins as **UNVERIFIED**, with publisher-documented free web chat and rate limits. Its English landing page was inspected; no authenticated conversation was completed. Compatible third-party mobile clients are not counted as an official native OpenRouter app.

Updated evidence covers **Muse EU rollout and Ember 1.1**, **Nano Banana 3**, **Qwen4-35B-A3B**, **MiniMax M4** and ChatGPT product changes. Model announcements and developer promotions do not automatically establish free consumer model access. Muse's official Android listing was re-reviewed; the native/regional total stays **42**.

All **107 prior web access points** received transport checks: **93 HTTP 200**, 12 other HTTP responses and two timeouts. Peru follow-ups retain 16 watchlist records. CatIA remains restricted; Jeimy and Theus advertise limited free plans, with current conversation tests pending.

[Read the December 9 evidence review and complete URL audit](reports/curation-v0.12.0-2026-12-09.md).

### v0.11.0 — December 4 evidence review

Two source-backed entries join as **UNVERIFIED**: **Ai2 Playground (Olmo)** and **Muse from Meta**. Ai2's free English playground rendered its composer and consent dialog. Meta documents a free Muse tier and UK rollout, and its official Google Play listing adds one native Android record. Conversation testing and availability from Peru remain pending.

The Peru research/deployment watchlist now has **16 records**, including **RIMAI (PNUD–UNMSM)** for electoral information in Spanish and Quechua. Updated provider notes cover Qwen4-Max, Gemini 4 Neon, GPT-6.2 Work/Codex preview and DeepSeek application APIs. All **105 previous web access points** received a transport check.

[Read the dated evidence review and complete URL audit](reports/curation-v0.11.0-2026-12-04.md).

### v0.10.0 — Peru and Google Search review, November 13

- **Planifica Tu Viaje (PROMPERÚ)** joins as ACTIVE after a Spanish conversation about Arequipa in the official Peru.travel portal. The operator embeds Mindtrip. Official Android access for this deployment remains unverified.
- **Google Search AI Mode** joins as UNVERIFIED after inspection of the Spanish web interface. Google documents Android access through its Google app.
- Updated the Gemini, Google AI Studio, Qwen and ERNIE records with provider announcements. The Peru watchlist adds UNEBOT, bringing it to 15 records.

[Review evidence and the full URL audit](reports/curation-v0.10.0-2026-11-13.md)

### v0.9.0 — maintenance and evidence review, November 9

**103 access points · 102 unique services · 50 country associations · 38 UNVERIFIED candidates · 41 native/regional Android listings.**

- **[YachAIbot (PCM/SGTD)](https://yachaibot.servicios.gob.pe/normativas/), Peru:** added as ACTIVE after one successful anonymous Spanish conversation with document references. Institutional retrieval assistant; no Peruvian foundation-model claim. Related portal tools are not counted separately.
- **[Fanar](https://chat.fanar.qa/), Qatar, and [Poe](https://poe.com/), United States:** added as UNVERIFIED. Official sources establish free access/free points and English support; independent conversations remain untested. Both have attributable Google Play listings. Store review does not establish APK installation or Peruvian availability.
- **Mistral Vibe (formerly Le Chat):** updated name and Android branding, retaining stable ID `fr-le-chat`. Official Mistral evidence now announces Large 4 open weights; consumer model selection remains unverified.
- All **100 pre-existing service URLs** received an automated transport check: 94 HTTP 200 responses, six non-200 responses requiring review. Authentication and restricted-access pages can return 200. Historical conversation dates and lifecycle states are preserved.
- Repaired the missing AddisGPT CSV row that blocked the November 3 Pages deployment; added reproducible CSV generation. Restored six omitted country markers plus Qatar and made Android column placement follow the table headers.

See the [dated review, primary sources and exclusions](reports/curation-v0.9.0-2026-11-09.md) and [complete automated transport report](reports/url-check-2026-11-09.md). Regenerate exports with `python scripts/export_csv.py`, then run `python scripts/validate_data.py`.

### v0.8.0 — worldwide candidate review, November 3

Seven **UNVERIFIED** conversational access points enter the catalog: [Sunflower](https://sunflower.sunbird.ai/) (Uganda), [ASI GovGPT](https://chat.asi.nz/) (New Zealand), [Alma](https://www.slovenia.info/en/) (Slovenia), the [gov.pt assistant](https://www.gov.pt/) (Portugal), [TunAI](https://tunai.tn/) (Tunisia), [Bini](https://www.bina.et/ai) and [AddisGPT](https://app.addisgpt.ai/) (Ethiopia). These represent **six new country associations** and remain unverified until a successful independent conversation test. Sunflower is a locally adapted Qwen-based model; the assistants and multi-model platform do not imply locally trained foundation models. AddisGPT has partial Ethiopia country confidence because Google Play lists a US legal developer.

The [official AddisGPT Android app](https://play.google.com/store/apps/details?id=com.addisgpt.app) brings verified native/regional app listings to **39**. Verification covers publisher/store matching, not APK extraction, installation, account access or availability in Peru. No matching dedicated conversational Android app was verified for the other six candidates. The gov.pt services app was not counted as conversational access, and similarly named Sunbird, Tunai and Alma apps were not attributed to these projects. See each entry's source and Android review metadata.

### v0.7.1 — Peru follow-up, November 2

The [Peru research and deployment watchlist](data/research-peru.json) now has **14 records**. **MAIA**, operated by HacerPerú with PRODUCE, is an operational WhatsApp adviser, and a **PUCP-associated Quechua Collao benchmark** evaluates existing LLMs. Neither establishes a new Peruvian foundation model or a qualifying separate web chat under current Atlas criteria. Jeimy publisher pages now describe Colibrí, Águila and Apu; a successful conversation remains unverified. The main catalog remains **93 access points**, including **29 UNVERIFIED** candidates. See the [November 2 evidence and decisions](reports/peru-followup-2026-11-02.md).

### v0.7.0 — Peru deep review, October 27

**[Theus](https://theus.pe/)** joins as a Peruvian multi-model platform, **UNVERIFIED** pending a successful conversation test. Official pages identify Lima operation and a limited recurring Free plan. This is orchestration of third-party models, not a newly established Peruvian foundation model.

The [Peru research watchlist](data/research-peru.json) grows from 3 to **12 records**, including SipánGPT, KUNTUR, ChasquiAyuda, PeruMedQA, IA-UPCH, OPTIMACO-UNMSM, UTP LLM–LMS integration, Rosettia and LaCima. Model artifacts, adaptations, benchmarks and infrastructure are excluded from public-chat totals. CatIA currently redirects to a temporary authorized-access restriction; Jeimy remains unverified.

See the [detailed Peru findings and evidence](reports/peru-deep-review-2026-10-27.md).

### v0.6.0 — source review, October 27

Three **UNVERIFIED** candidates: **[Typhoon Playground](https://playground.opentyphoon.ai/)** (Thailand), **[Duck.ai](https://duck.ai/)** (United States) and **[Chanua](https://chanua.hsrc.ac.za/)** (South Africa). Thailand is newly represented. Duck.ai is available through the official DuckDuckGo Android browser, classified as integrated access. The native/regional app count stays at 38.

Jeimy's presentation pages were reachable again; a working conversation remains unconfirmed. ChatSUTRA, OpenThai, AfroChat and other leads stay in the follow-up queue where access or criteria remain unresolved. Read the [October 27 evidence and decisions](reports/curation-v0.6.0-2026-10-27.md). No authenticated conversation test is claimed.

### v0.5.0 — eustella only, October 23

**[eustella](https://app.eustella.com/)** (Austria) is the sole addition selected by the curator from the October 23 discovery pass, with its [official Google Play app](https://play.google.com/store/apps/details?id=com.eustella). The publisher offers a permanent usage-limited free plan with registration. Web status remains **UNVERIFIED** pending a successful documented conversation test.

Other leads are excluded following curator-reported instability. I’AM Chat (Mexico) is deferred after the curator reported a temporary closure for scalability improvements; this is not a permanent-shutdown finding. See the [decision and evidence report](reports/curation-v0.5.0-2026-10-23.md).

### v0.4.1 Peru follow-up — October 22

**Jeimy remains UNVERIFIED:** Chrome reproduced a connection-reset error; other retrievals returned presentation content or 403. A working chat and shutdown are both unconfirmed. Publisher pages identify Infinity Group Dev · Jeimy AI, but named founders, legal identity and underlying model provenance remain uncorroborated.

**Yachay SLM and QuBERT** are documented in the [Peru research watchlist](data/research-peru.json), outside public-chat counts. **LatamGPT** is already represented by Copuchat; Peru cooperation is added as provenance. No official native Android app was verified for these projects or Jeimy. Existing MATE/Euria listings are retained.

See the [Peru evidence and Android report](reports/peru-research-2026-10-22.md), including UNI, PUCP, Universidad del Pacífico, Universidad de Lima, Cayetano, UNMSM and UCSP. Snapshot totals remain unchanged.

### v0.4.0 discovery review — October 22

Five new **UNVERIFIED** candidates: **MATE and Euria (Switzerland), NG∞AI (South Africa), Labiba (Canada), and GovGuide Nigeria (Nigeria)**. At the October 22 snapshot, the directory included **24 UNVERIFIED candidates** and two additional country associations. These are newly catalogued services, not claims of newly launched or independently trained national models.

**MATE and Euria** add two official Google Play app records. MATE's advertised free plan is limited to **10 requests per month**; NG∞AI is a free community pilot while online. Successful conversations, current quotas and access from Peru were not tested. Read the [October 22 evidence and deferred-candidate report](reports/curation-v0.4.0-2026-10-22.md).

### v0.3.4 candidate visibility and Android review

At the October 20 snapshot, the interactive atlas displayed **19 UNVERIFIED candidates**, distinct from 64 previously curated entries. The October 20 review adds **GB1, Arcee Chat, Indus, LongCat, StepFun Chat, Bielik Chat and CatIA (PCM)**. These are new directory entries, not necessarily new model launches. Their official-source review does not establish a successful conversation, sustained free access or unrestricted international registration.

Android evidence adds **GB1, Indus and StepFun on Google Play**, plus **LongCat through publisher-provided Android QR/download instructions**. Installation and Peruvian availability were not tested. Obywatel Bielik is a photo-contribution companion and is not counted as Bielik Chat. No official conversational Android app was verified for Arcee or CatIA.

**CatIA** is an institutional Peruvian assistant using DeepSeek through Huawei Cloud, not a Peruvian foundation model. **Kolibri** remains in the review queue pending qualifying public chat. See the [October 20 discovery and Android report](reports/curation-v0.3.4-2026-10-20.md) for evidence, limitations and all seven access links. The [October 16 report](reports/curation-v0.3.2.md) retains previous model updates and the Monolith-1.0 exclusion.

### v0.3.0 expansion

The October 2026 expansion adds verified access points associated with **Egypt, South Korea, Malaysia, Saudi Arabia, Sweden, Lithuania, Israel and Uruguay**, and adds six newly verified official Android apps. Web lifecycle and Android availability remain independently curated.

## 🚀 Use the data

| Resource | Purpose |
|---|---|
| [`data/llms.json`](data/llms.json) | Canonical service source of truth |
| [`data/llms.csv`](data/llms.csv) | Canonical spreadsheet/data-analysis export |
| [`data/schema.json`](data/schema.json) | Canonical JSON Schema validation |
| [`data/android.json`](data/android.json) | Curated Android access metadata keyed by Atlas ID |
| [`data/android.csv`](data/android.csv) | Android metadata spreadsheet export |
| [`data/android-schema.json`](data/android-schema.json) | Android metadata JSON Schema |
| [`data/curation-v0.2.csv`](data/curation-v0.2.csv) | v0.2 semantic-curation matrix |
| [`reports/curation-v0.3.0.md`](reports/curation-v0.3.0.md) | Current v0.3 expansion rationale and evidence |
| [`reports/curation-v0.2.0.md`](reports/curation-v0.2.0.md) | Original v0.2 curation rationale and evidence |
| [`reports/coverage-v0.1.0.md`](reports/coverage-v0.1.0.md) | Original geographic seed report |

Example with Python:

```python
import json
from urllib.request import urlopen

base = "https://raw.githubusercontent.com/Renzo-BD/global-llm-atlas/main/data/"
with urlopen(base + "llms.json") as response:
    atlas = json.load(response)
with urlopen(base + "android.json") as response:
    android = json.load(response)

android_ids = {
    x["id"] for x in android["entries"]
    if x["status"] in {"native", "regional"}
}
apps = [x for x in atlas["entries"] if x["id"] in android_ids and not x["duplicate_of"]]
print(f"Verified Android apps: {len(apps)}")
```

## 🗺️ Interactive atlas

The **[GitHub Pages atlas](https://renzo-bd.github.io/global-llm-atlas/)** provides a responsive world view, live metrics, text search, country/service-type/status filters, registration information, capability indicators, operator-country and duplicate metadata, and direct access links.

The **[Android explorer](https://renzo-bd.github.io/global-llm-atlas/android.html)** provides a dedicated view of verified Android access with filters by country and distribution type plus direct official app/download links.

## 🤖 Android curation model

Android availability is intentionally independent from the web lifecycle status of a service. A service may have an official Android app even if its tracked public web access is limited or inactive.

Current Android states are:

- `native`: official native Android app, normally distributed through Google Play or an official product channel;
- `regional`: official Android app distributed through a regional store or region-specific channel;
- `pwa`: installable mobile web/PWA experience, shown separately and not counted as a native Android app;
- `integrated`: conversational access through an official host app, such as Duck.ai in the DuckDuckGo browser; not counted as a standalone native app;
- `beta`: official beta distribution when independently verified.

Distribution channels are recorded separately (`google-play`, `rustore`, `official-download`, `official-regional`, `web-install`, etc.). Each Android record also carries its own verification date.

## ✅ What qualifies?

An entry should represent a **public conversational AI experience** with its own publicly reachable web interface, free access or a free tier, and usability in English or Spanish under the project's curation criteria.

Repositories-only projects, closed demos, abandoned services and purely private/internal interfaces are outside scope. The initial 0.x series grows conservatively; **v1.0.0 will wait for broader systematic country coverage and normalization.**

## 🧠 Curation model

`country` / `country_es` represents the atlas association supported by the project's evidence. It is not automatically the legal domicile of the operating entity. Where official evidence identifies another jurisdiction, `operator_country` records it separately.

`country_confidence` uses `verified`, `curator-verified`, or `partial`. Uncertainty stays visible rather than being guessed away. Automated reachability is deliberately **non-authoritative**: a successful HTTP response does not prove that a conversational service is usable, and a failed request does not automatically make a service inactive.

## 🔬 Notable findings

- **TextCortex:** two source URLs refer to the same service; the duplicate relationship is preserved rather than hidden. Its Android-access metadata is classified as `pwa`, not native.
- **Kruti:** removed from the current directory at curator request on 2026-10-16. Its former INACTIVE record and evidence are preserved in the [retirement note](reports/retired-kruti-2026-10-16.md).
- **IBM Granite Playground:** `LIMITED` because its public demo has a material usage cap.
- **Dola, Qwen and MiniMax:** project/seed association and operating jurisdiction are kept distinct where official terms support it.
- **Public AI:** association confidence is explicitly `partial` because it is a global multi-model platform.
- **Mistral:** the Android app associated with the existing `fr-le-chat` Atlas ID is now branded **Vibe by Mistral**; the Atlas ID remains stable for continuity.

See the [`v0.3.0 curation report`](reports/curation-v0.3.0.md) for the current expansion evidence trail, and the [`v0.2.0 report`](reports/curation-v0.2.0.md) for the original seed curation.

## 📣 Share and reuse

- [Community launch posts (EN/ES)](COMMUNITY-LAUNCH-KIT.md)
- [Outreach and launch strategy](PROMOTION-PLAN.md)
- [Hugging Face dataset card (prepared for publication)](huggingface/README.md)
- [Submit an AI service from your country](https://github.com/Renzo-BD/global-llm-atlas/issues/new?template=suggest-country-ai.yml)
- [Cite the atlas](CITATION.cff)

## 🤝 Help map the world

The most useful contribution is a service from a **country not yet represented**. Before opening a contribution, check that the service has a real conversational web experience and provide evidence for its country/project association, public/free access, registration requirements and capabilities.

Android corrections are also welcome. Provide an official store/product/download link, distribution channel and the date manually verified.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full rules. Corrections and evidence upgrades are just as welcome as new entries.

If this dataset is useful to your research, project or AI exploration, **⭐ starring the repository helps more people discover it.**

## 🛠️ Maintenance

A weekly GitHub Actions workflow performs basic reachability checks. Suspect results are reported for review rather than directly changing canonical status. Human/semantic review remains required for login walls, regional restrictions, free-tier changes, conversational usability, capability changes, country ambiguity, Android distribution changes and discontinuation.

## 📜 License

MIT — see [`LICENSE`](LICENSE).
