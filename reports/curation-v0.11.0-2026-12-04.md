# Global LLM Atlas review — 4 December 2026

Version **0.11.0** includes **107 access points, 106 unique services and 50 country associations**. The catalog contains **64 ACTIVE, 2 LIMITED and 41 UNVERIFIED** entries. Android metadata has **46 records**, representing **42 native/regional app listings**, two integrated services and one unique PWA service with two cross-list records.

This update combines current primary sources, a Chrome inspection of Ai2 Playground and automated transport checks for the 105 previous web entries. The two additions are existing services newly cataloged here. Independent conversation tests remain pending for both additions.

## Added access points

| Service | Reviewed evidence | Access and Android decision |
|---|---|---|
| Ai2 Playground (Olmo), United States | Ai2's Olmo pages link the public English playground. Chrome rendered Olmo 3.1 32B Instruct, a notice describing a free scientific and educational tool, an English composer and an account link. | A mandatory terms/data-consent dialog appeared. It was left unaccepted and no prompt was sent. Marked UNVERIFIED. No attributable official Android distribution was verified. |
| Muse from Meta, United States | Meta documents conversational web access, a free tier and optional paid plans. A November 23 newsroom announcement confirms UK rollout for adults following its earlier US launch. Its web entry shows an account form. | Marked UNVERIFIED pending conversation and regional-access tests. Current US Google Play listing names Muse from Meta by Meta Platforms, Inc., package com.facebook.aura, and links muse.ai in its privacy policy. This supports one native app record. APK installation, signatures and availability in Peru remain untested. |

Ai2 registration is recorded as unknown because an account-free conversation was not attempted. Muse registration is required according to Meta's current setup instructions. Available model names and source descriptions do not establish tested capabilities beyond the catalog's text-chat classification.

Primary sources:

- [Ai2 Playground](https://playground.allenai.org/) · [Olmo](https://allenai.org/olmo) · [Olmo 3 and 3.1 history](https://allenai.org/blog/olmo3)
- [Muse web entry](https://muse.ai/) · [Meta UK announcement](https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/) · [Meta account/setup help](https://www.meta.com/help/superintelligence/1331373868832401/) · [US Google Play listing](https://play.google.com/store/apps/details?gl=US&id=com.facebook.aura)

## Peru findings

**RIMAI** enters the separate research/deployment watchlist, which now has **16 records**. PNUD's November 30 announcement and MediaLab UNMSM's December 1 article describe an assistant for electoral communication teams and territorial staff, supporting Spanish, Quechua Chanka and Quechua Collao. It uses a knowledge base of official electoral materials and has an accompanying glossary. A public conversation endpoint, underlying foundation-model identity and Android distribution remain unverified. [PNUD announcement](https://www.undp.org/es/peru/noticias/rimai-inteligencia-artificial-para-ofrecer-informacion-electoral-en-quechua-chanka-y-quechua-collao) · [MediaLab UNMSM](https://medialab.unmsm.edu.pe/articulos/rimai-asistente-conversacional-con-inteligencia-artificial-para-informacion-electoral-en-quechua/)

**Jeimy** still advertises limited daily free Colibrí with account registration and paid options. Its /app entry returned HTTP 200. **Theus** also returned HTTP 200 and has retrievable pricing and desktop/CLI documentation. Successful current conversations and attributable native Android apps remain pending. **CatIA** again redirected to an authorized-access restriction page. [Jeimy chat](https://jeimy.ai/chat) · [Jeimy terms](https://jeimy.ai/terminos) · [Theus pricing](https://theus.pe/precios/) · [CatIA](https://catalogoia.servicios.gob.pe/catia)

## Updated provider announcements

| Existing entry | Source-backed metadata recorded |
|---|---|
| Qwen | Full Qwen4-Max release on November 16 supersedes the earlier preview stage in the historical notes. Provider lists API and QwenWork/QwenStudio routes. Free consumer model selection remains unverified. [Qwen announcement](https://qwen.ai/blog?id=qwen4-max) |
| Gemini and Google AI Studio | Gemini 4 Neon launch dated November 18, with consumer Pro/Ultra and developer paid-tier availability. The review did not test account entitlements. [Google announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) |
| ChatGPT | GPT-6.2 Astra/Sol preview in Work and Codex documented on November 17. Release notes specify eligible paid plans and distinguish the regular Chat experience. [OpenAI release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) |
| DeepSeek | November 13 release of application APIs recorded. The official changelog places Flash-1017's web/app model update on October 17. Current free quotas were not tested. [DeepSeek changelog](https://api-docs.deepseek.com/updates/) |

## Other leads and limits

- **ChatSUTRA** stays deferred. Its old official download URL now redirects to Numeric's device-company landing page and waitlist. Earlier indexed download descriptions were insufficient to establish current conversational access. [Current redirect](https://www.two.ai/chatsutra/download)
- **Nous Portal** documents free model options and separately billed cloud resources. A qualifying browser chat with a usable free tier was not independently established in this review. [Portal overview](https://portal.nousresearch.com/) · [Cloud help](https://portal.nousresearch.com/cloud)
- **Amazon Ergo**, released December 1, is documented through Bedrock and downloadable weights. A qualifying free public web chat was not established. [AWS announcement](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) · [Model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- The previous curator exclusions from the October 23 discovery batch continue to apply. The review is geographically incomplete and does not establish that other qualifying services are absent.

## Complete transport audit

All **105 pre-existing access points** received an automated GET request, following redirects, with TLS validation, a Mozilla user agent, a 12-second request timeout and up to 2 KiB read. **91 returned HTTP 200**. The other **14** returned ten 403 responses and one each of 503, 520, 404 and 429. Authentication, consent and restriction pages can return 200. Automated results are recorded as transport observations, with lifecycle review pending where applicable. Final redirect query parameters are omitted from the table.

| ID | HTTP | Requested URL | Redirect destination |
|---|---:|---|---|
| de-textcortex | 200 | https://app.textcortex.com/c | — |
| de-privatemode-chat | 200 | https://chat.privatemode.ai/ | — |
| ar-aki-agent | 200 | https://aki.ar/projects?projectId=3672 | — |
| at-comfyai | 200 | https://comfyai.de/app/ | — |
| br-maritaca | 200 | https://chat.maritaca.ai/ | — |
| bg-bggpt | 200 | https://bggpt.ai/ | — |
| ca-cohere | 200 | https://dashboard.cohere.com/playground/chat | https://dashboard.cohere.com/welcome/login |
| ca-chat-jimmy | 200 | https://chatjimmy.ai/ | — |
| ca-augure | 200 | https://chat.augureai.ca/chat | https://chat.augureai.ca/sign-in |
| cl-copuchat | 200 | https://copuchat.latamgpt.org/ | — |
| cn-deepseek | 403 | https://chat.deepseek.com/ | — |
| cn-dola | 200 | https://www.dola.com/chat | — |
| cn-ernie | 200 | https://ernie.baidu.com/ | — |
| cn-kimi-ai | 200 | https://www.kimi.com/chat/history | — |
| cn-manus | 200 | https://manus.im/app | — |
| cn-minimax | 200 | https://www.minimax.io/ | — |
| cn-qwen | 200 | https://chat.qwen.ai/ | — |
| cn-xiaomi-mimo-studio | 200 | https://aistudio.xiaomimimo.com/ | — |
| cn-z-ai | 200 | https://chat.z.ai/ | — |
| cn-tencent-ai-studio | 200 | https://aistudio.tencent.com/ | — |
| cn-tencent-ai-studio-international | 200 | https://aistudio.tencent.ai/ | — |
| ec-yachaq-ai | 200 | https://yachaq.ai/ | — |
| ae-falcon-llm-chat | 200 | https://chat.falconllm.tii.ae/anonymous-chat | — |
| es-luzia | 200 | https://chat.luzia.com/es | — |
| fr-le-chat | 403 | https://chat.mistral.ai/chat | — |
| id-sahabat-ai | 200 | https://chat.sahabat-ai.com/ | — |
| it-crystal | 503 | https://agent.crystal.ai/ | — |
| it-chatminerva | 200 | https://chatminerva.org/ | — |
| jp-felo | 200 | https://felo.ai/es/search | — |
| ma-chatyfai | 200 | https://chatyfai.com/en/chat | — |
| no-bineric-chat | 200 | https://chat.bineric.com/ | — |
| nl-loes | 200 | https://chat.loes.ai/ | — |
| pl-pllum-chat | 200 | https://pllum.clarin-pl.eu/pllum_8x7b | https://pllum.clarin-pl.eu/llama_pllum_70b |
| ru-alice-yandex | 200 | https://alice.yandex.ru/ | — |
| ru-gigachat | 200 | https://giga.chat/ | — |
| sg-sea-lion-playground | 200 | https://playground.sea-lion.ai/chat | https://playground.sea-lion.ai/auth/signin |
| ch-lumo | 200 | https://lumo.proton.me/ | — |
| ch-public-ai | 200 | https://chat.publicai.co/ | — |
| us-chatgpt | 200 | https://chatgpt.com/ | — |
| us-claude | 200 | https://claude.ai/new | — |
| us-copilot | 200 | https://copilot.microsoft.com/ | https://copilot.com/ |
| us-gemini | 200 | https://gemini.google.com/app | — |
| us-google-ai-studio | 200 | https://aistudio.google.com/ | https://aistudio.google.com/welcome |
| us-grok | 200 | https://grok.com/ | — |
| us-ibm-granite-playground | 403 | https://www.ibm.com/granite/playground | — |
| us-laguna | 200 | https://chat.poolside.ai/ | — |
| us-meta-ai | 403 | https://www.meta.ai/ | — |
| us-monkey-code | 200 | https://monkeycode-ai.net/ | — |
| us-morphic | 200 | https://chat.morphic.sh/ | — |
| us-notebooklm | 200 | https://notebooklm.google.com/ | https://notebook.google.com/ |
| us-perplexity | 403 | https://www.perplexity.ai/ | — |
| us-pi | 403 | https://pi.ai/ | — |
| us-textcortex | 200 | https://app.textcortex.com/user/dashboard/chat | — |
| us-venice | 403 | https://venice.ai/chat | — |
| us-you-com | 200 | https://you.com/ | — |
| uz-coreai-chat | 200 | https://chat.coreai.uz/ | — |
| eg-chat-got | 200 | https://chat-got.ai/ | — |
| kr-wrtn | 200 | https://wrtn.ai/ | — |
| my-ilmuchat | 200 | https://www.ilmu.ai/ilmuchat/ | — |
| sa-humain-chat | 520 | https://chat.humain.ai/ | — |
| se-lovable | 403 | https://lovable.dev/ | — |
| lt-hostinger-ai-builder | 200 | https://www.hostinger.com/ai-builder | — |
| il-base44 | 200 | https://base44.com/ | — |
| uy-zapia | 200 | https://zapia.com/ | https://zapia.com/ |
| pk-pakbot | 200 | https://www.pakbot.online/ | — |
| pk-warisha | 200 | https://warishaai.com/ | — |
| bd-moyna | 200 | https://moyna.ai/en | — |
| bd-assistant | 200 | https://assistant.bd/ | — |
| kh-angkorai | 200 | https://www.angkorai.ai/ | — |
| np-guffgpt | 200 | https://guffgpt.com/ | — |
| np-shree | 200 | https://ai.meetshree.com/ | — |
| lk-cladik | 200 | https://cladik.com/ | — |
| pe-jeimy | 200 | https://jeimy.ai/app | — |
| us-liquid-playground | 200 | https://playground.liquid.ai/ | https://playground.liquid.ai/sign-in |
| in-gnani-evon | 404 | https://playground.gnani.ai/ | — |
| us-asta | 200 | https://asta.allen.ai/ | — |
| gb-gb1 | 200 | https://gb1.ai/ | — |
| us-arcee-chat | 200 | https://chat.arcee.ai/ | — |
| in-indus | 200 | https://indus.sarvam.ai/ | https://indus.sarvam.ai/login |
| cn-longcat | 200 | https://longcat.ai/ | — |
| cn-stepfun | 200 | https://chat.stepfun.com/chats/new | — |
| pl-bielik-chat | 200 | https://chat.bielik.ai/ | https://id.speakleash.org.pl/auth/realms/SpeakLeash/protocol/openid-connect/auth |
| pe-catia | 200 | https://catalogoia.servicios.gob.pe/catia | https://catalogoia.servicios.gob.pe/acceso-restringido |
| ch-mate | 200 | https://app.swissmate.ai/ | https://app.swissmate.ai/login |
| ch-euria | 200 | https://euria.infomaniak.com/ | — |
| za-ng-ai | 200 | https://ng-ai.co.za/ | — |
| ca-labiba | 200 | https://www.olabiba.com/ | https://www.olabiba.com/es/ |
| ng-govguide | 200 | https://govguide.ng/chat | — |
| at-eustella | 200 | https://app.eustella.com/ | — |
| th-typhoon | 200 | https://playground.opentyphoon.ai/ | https://playground.opentyphoon.ai/auth/sign-in |
| us-duck-ai | 200 | https://duck.ai/ | — |
| za-chanua | 200 | https://chanua.hsrc.ac.za/ | — |
| pe-theus | 200 | https://theus.pe/ | — |
| ug-sunflower | 200 | https://sunflower.sunbird.ai/ | — |
| nz-asi-govgpt | 403 | https://chat.asi.nz/ | — |
| si-alma | 200 | https://www.slovenia.info/en/ | https://www.slovenia.info/en |
| pt-gov-pt-assistant | 200 | https://www.gov.pt/ | — |
| tn-tunai | 200 | https://tunai.tn/ | — |
| et-bini | 200 | https://www.bina.et/ai | https://bina.et/ai |
| et-addisgpt | 200 | https://app.addisgpt.ai/ | — |
| pe-yachaibot | 200 | https://yachaibot.servicios.gob.pe/normativas/ | — |
| qa-fanar | 200 | https://chat.fanar.qa/ | — |
| us-poe | 403 | https://poe.com/ | — |
| pe-promperu-planifica | 200 | https://www.peru.travel/es | — |
| us-google-search-ai-mode | 429 | https://www.google.com/ai | — |

## Validation

The release was checked against both JSON schemas, exact CSV parity, unique IDs, duplicate references, Android references, map coverage and JavaScript syntax. Historical manual-verification dates reflect earlier evidence where no conversation was retested. The release date identifies this catalog update.
