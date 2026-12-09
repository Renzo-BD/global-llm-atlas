# Global LLM Atlas review — 9 December 2026

Version **0.12.0** includes **108 access points, 107 unique services and 50 country associations**: **64 ACTIVE, 2 LIMITED and 42 UNVERIFIED** entries. Android retains **46 metadata records**: **42 native/regional listings**, two integrated services and one unique PWA service represented by two cross-list records. The Peru watchlist retains **16 records**.

## Added access point

**OpenRouter Chat Playground (United States)** is an existing service newly cataloged here as **UNVERIFIED**. Official pricing explicitly includes web chat in the Free plan with a 50-request daily limit. The official free-models guide explains selecting free models in the web playground; free variants do not require purchasing credits. English support is evident from the live interface. The browser rendered an unauthenticated chat landing page with Sign in/Sign up, without a composer. No login, model selection or conversation was completed. Model-specific limits, free capacity and access from Peru remain untested.

- [Chat entry](https://openrouter.ai/chat) · [Pricing](https://openrouter.ai/pricing) · [Free chat guide](https://openrouter.ai/docs/cookbook/get-started/free-models-router-playground) · [Free model collection](https://openrouter.ai/collections/free-models/)
- [Operator legal document](https://openrouter.ai/terms-of-service-enterprise) supports the US association. This is a multi-model platform, not a newly trained US foundation model.
- [Compatible apps](https://openrouter.ai/works-with-openrouter) include third-party Android clients. No attributable publisher-owned Android app or installed PWA was verified, so no Android record was added.

## Existing provider evidence

| Entry | Evidence and scope |
|---|---|
| Muse from Meta | [Meta's December 7 EU announcement](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/) extends rollout to EU adults 18+, including Android and web, with free use and optional subscriptions. US/UK evidence is preserved. Peru access and conversations remain untested. |
| Muse Android | [Official Google Play listing](https://play.google.com/store/apps/details?gl=US&id=com.facebook.aura) remains Muse from Meta by Meta Platforms, Inc.; listing shows December 5 update. Date refreshed for source review only, not installation or signature validation. |
| Muse Ember 1.1 | [Research publication dated December 8](https://research.meta.ai/blog/muse-ember-1-1) and [developer blog dated December 7](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1) document Muse Code / Meta Model API promotion through December 15. Their different publication dates are retained. No claim that consumer Muse uses this model. |
| Gemini, Google AI Studio and Search | [Nano Banana 3 announced December 8](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/). Google lists consumer Gemini/Search rollout with age/product conditions; AI Studio requires a paid key or eligible Pro/Ultra entitlement. No image-generation test, free Studio entitlement or AI Mode availability test was completed. |
| Qwen | [Official Qwen4-35B-A3B model card](https://huggingface.co/Qwen/Qwen4-35B-A3B) and [December 4 Hugging Face integration post](https://huggingface.co/blog/qwen4) document released Apache-2.0 weights. The model card adds a December 7 MTP-module update while keeping main weights unchanged. Free selection in Qwen chat remains unverified. |
| MiniMax | [Official M4 research page](https://www.minimax.io/blog/m4) describes API/Code access and says weights will follow safety evaluations. A completed weight release and free consumer selection were not established. |
| ChatGPT | [Official release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) add email for dots on December 8 for specified paid plans and Composer predictions for eligible Pro users on December 4. These product changes create no additional free chat entry. |

The above are provider statements and current source reviews. Existing lifecycle states, feature flags and historical conversation dates are preserved where no new independent conversation or feature test was performed.

## Peru follow-up

- **Jeimy:** [publisher homepage](https://jeimy.ai/) continues to describe a limited S/0 Colibrí plan. `/app` returned 200. The page's examples and screenshots do not establish a successful live conversation, independent model training or a native Android app.
- **Theus:** [current pricing](https://theus.pe/precios/) documents limited, card-free Free use with five-hour and seven-day windows. Desktop/CLI downloads are separate from Android. No authenticated conversation was tested.
- **CatIA:** [tracked entry](https://catalogoia.servicios.gob.pe/catia) redirects to an authorized-access restriction page. Source review confirms the restriction; a 200 response does not indicate an open chat.
- **RIMAI:** [MediaLab UNMSM article](https://medialab.unmsm.edu.pe/articulos/rimai-asistente-conversacional-con-inteligencia-artificial-para-informacion-electoral-en-quechua/) still describes electoral communication support. Public chat, foundation-model identity and Android distribution remain unverified. It stays in the separate watchlist.
- Searches included Peruvian government and university sources, including UNI, PUCP, U. de Lima and Cayetano. This pass did not establish another qualifying entry; it is not an exhaustive absence claim.

## Deferred and out-of-scope leads

**Karnak Chat (Egypt)** has [official AIC web and Android links](https://www.aic.gov.eg/news/43/) and an attributable [MCIT Egypt Google Play listing](https://play.google.com/store/apps/details?id=com.aic.karnak). The browser reached its English beta sign-in page with Google/Apple/Microsoft options. No account was created or accessed. The AIC announcement's explicit free offer concerns model weights on Hugging Face; a current meaningful free hosted-chat tier and English conversation were not established from the primary sources reviewed. Deferred pending those checks, with the Android evidence documented here outside the counted metadata.

API promotions, downloadable models, speech/embedding systems and local-only applications were not counted as additional public chat services. Previous curator exclusions from the October 23 batch remain in effect.

## Complete transport audit

All **107 pre-existing web access points** received a GET with redirects, TLS verification, a Mozilla user agent, a 12-second request timeout and up to 2 KiB read. Results: **93 HTTP 200**, **10 HTTP 403**, **1 HTTP 503**, **1 HTTP 404** and **2 timeouts**. These are transport observations, not semantic availability or conversation tests. A timeout is recorded without an invented HTTP status. Final redirect queries and fragments are omitted.

| ID | Result | Requested URL | Redirect destination |
|---|---|---|---|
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
| cn-xiaomi-mimo-studio | 200 | https://aistudio.xiaomimimo.com/ | https://mimo.mi.com/studio/ |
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
| sa-humain-chat | TimeoutError | https://chat.humain.ai/ | — |
| se-lovable | 403 | https://lovable.dev/ | — |
| lt-hostinger-ai-builder | 200 | https://www.hostinger.com/ai-builder | https://www.hostinger.com/ai-builder/1 |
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
| gb-gb1 | 200 | https://gb1.ai/ | https://locailabs.com/gb1 |
| us-arcee-chat | 200 | https://chat.arcee.ai/ | — |
| in-indus | 200 | https://indus.sarvam.ai/ | https://indus.sarvam.ai/login |
| cn-longcat | 200 | https://longcat.ai/ | — |
| cn-stepfun | 200 | https://chat.stepfun.com/chats/new | — |
| pl-bielik-chat | TimeoutError | https://chat.bielik.ai/ | — |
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
| us-poe | 403 | https://poe.com/ | https://poe.com/login |
| pe-promperu-planifica | 200 | https://www.peru.travel/es | — |
| us-google-search-ai-mode | 200 | https://www.google.com/ai | https://www.google.com/webhp |
| us-ai2-playground | 200 | https://playground.allenai.org/ | — |
| us-meta-muse | 200 | https://muse.ai/ | — |

## Validation and limitations

Validation covers service/Android JSON schemas, consistent versions and release dates, CSV parity, IDs and duplicate targets, Android references, all country coordinates and JavaScript syntax. The release date identifies the catalog update. Most services retain historical conversation dates, and no new conversation is claimed in this pass. No APKs were installed. Country association is not proof of original national foundation-model training.
