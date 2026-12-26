# Global LLM Atlas review — 26 December 2026

Version **0.13.0** includes **109 access points, 108 unique services and 50 country associations**: **64 ACTIVE, 2 LIMITED and 43 UNVERIFIED** entries. Android has **46 records**: **41 native/regional listings**, two integrated services, and two unique PWAs represented by three records. Peru provenance/research watchlist: **17 records**.

## Peru: service, access and provenance

**Talk by Theus** joins as UNVERIFIED: Spanish consumer service, limited free tier, required account. [Official product evidence](https://theus.pe/talk/) distinguishes it from Theus Chat. Browser reached its sign-in page; no login or prompt completed. [Install guide](https://talk.theus.pe/instalar/) rendered browser-install instructions. The guest-trial page marks native app stores as coming soon, so only PWA metadata is added. Installation on Android was not tested.

**Lumen** enters the separate watchlist as the publisher-described model serving Talk. Its base, training origin and independent evidence remain unknown; it is not counted as another chat service or verified Peruvian foundation model.

**Theus Chat** now uses [the direct chat URL](https://chat.theus.pe/chat/), verified in the browser. The account screen links a separate [three-message guest trial](https://theus.pe/prueba/). Its terms notice was observed; no prompt submitted. The full chat requires registration. Existing UNVERIFIED status is retained.

**Jeimy** continues to advertise limited free Colibrí at its [homepage](https://jeimy.ai/); /app returned 200. Model training and current conversation remain unverified. **CatIA** again redirects to [restricted access](https://catalogoia.servicios.gob.pe/catia). Current search did not establish another open national foundation model. Courses and deployment projects were not treated as trained-model releases.

## Provider updates

| Entry | Source-backed change and limit |
|---|---|
| Claude | [December 21 Opus/Sonnet 5.6 announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6): Sonnet becomes Free default; both models on paid plans. No account test. |
| Gemini / AI Studio / AI Mode | [Helium, December 18](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/): free consumer use via automatic routing; AI Mode model access specified for Pro/Ultra. [Gemini agent, December 14](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/) starts free in US/CA/AU/KR. Peru access to the Agent tab not established. |
| ChatGPT | [Official release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes): staged GPT-6.3 Astra paid rollout December 11; Live 1.2 December 18 differentiates audio-only Free/Go from paid mobile camera/screen access. Unified Chat/Work and paid sound features recorded as product changes. |
| DeepSeek | [Official changelog](https://api-docs.deepseek.com/updates/): Flash 1214 across web/app/API December 14; December 25 image search is an API update. No inferred consumer image-search test. |
| Kimi | [Launch blog](https://www.kimi.com/en/blog/kimi-k3-2-flash) and [December 25 update](https://www.kimi.com/en/product-updates/weekly-update-2026-12-22): K3.2 Flash rollout across products; API and weights still described as forthcoming. Free model selection not verified. |
| Mistral | [Mistral 5 Nano/Flash, December 17](https://mistral.ai/news/mistral-5/): preview weights/API and paid Vibe access. No free consumer entitlement inferred. |
| Muse | [Brazil announcement](https://about.fb.com/br/news/2026/12/muse-o-agente-pessoal-de-ia-da-meta-chega-ao-brasil/) records December 3 launch and December 16 Portuguese voice/avatar update. No Peru rollout evidence established. The prior [Ember 1.1 developer promotion](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1) ended December 15 by schedule. |

Announcements supplement existing records and do not count as extra public services. Existing feature flags and historical conversation dates are retained absent new independent tests.

## Android review and correction

Official product/publisher pairings were re-reviewed for [ChatGPT](https://play.google.com/store/apps/details?id=com.openai.chatgpt), [Claude](https://play.google.com/store/apps/details?id=com.anthropic.claude), [Gemini](https://play.google.com/store/apps/details?id=com.google.android.apps.bard), [DeepSeek](https://play.google.com/store/apps/details?id=com.deepseek.chat), [Mistral](https://play.google.com/store/apps/details?id=ai.mistral.chat), [Muse](https://play.google.com/store/apps/details?gl=US&id=com.facebook.aura), and the [Kimi download page](https://www.kimi.com/en/products/download). Dates record source review, not APK installation, security audit or regional entitlement.

The previous You.com [Google Play URL](https://play.google.com/store/apps/details?id=com.you.browser) returned HTTP 404; the browser displayed “Not Found.” The publisher's [mobile-download route](https://you.com/download-mobile) led to sign-in and did not establish a current replacement. This distribution is excluded from current Android metadata pending new official evidence. No claim is made that existing installations stopped working, that all regional stores removed it, or that the web service closed. Historical metadata is preserved below:

```json
{
  "id": "us-you-com",
  "status": "native",
  "distribution": "google-play",
  "url": "https://play.google.com/store/apps/details?id=com.you.browser",
  "verified": "2026-09-15"
}
```

## Other discovery decisions

- [Seznam AI](https://o-seznam.cz/napoveda/seznam-ai/nejcastejsi-dotazy/) documents free use with weekly limits, but English/Spanish conversation was not established. Deferred.
- [Alem.ai](https://www.gov.kz/org/mfa-ankara/press/news/details/1208738?lang=en) is documented as an AI center/ecosystem. That is not evidence of a qualifying public chat endpoint.
- Previously deferred unstable services and October 23 curator exclusions remain excluded. Geographic discovery is incomplete.

## Complete transport audit

All **108 prior web URLs** and **46 prior Android URLs** received GET requests with TLS validation, redirects, a Mozilla user agent, a 12-second timeout and up to 2 KiB read. Web results: **93 HTTP 200**, **10 HTTP 403**, **2 HTTP 503**, **1 HTTP 404**, **2 timeouts**. Android results: **45 HTTP 200**, **1 HTTP 404**. These are transport observations. Login/restriction pages may return 200; failures do not automatically change service lifecycle states. Redirect query strings/fragments are omitted below.

### Web access points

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
| cl-copuchat | TimeoutError | https://copuchat.latamgpt.org/ | — |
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
| ma-chatyfai | 200 | https://chatyfai.com/en/chat | https://chatyfai.com/ |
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
| gb-gb1 | 200 | https://gb1.ai/ | https://locailabs.com/gb1 |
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
| si-alma | 503 | https://www.slovenia.info/en/ | https://www.slovenia.info/en |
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
| us-openrouter-chat | 200 | https://openrouter.ai/chat | — |

### Android URLs

| ID | Result | Requested URL | Redirect destination |
|---|---|---|---|
| at-comfyai | 200 | https://play.google.com/store/apps/details?id=de.comfyai | — |
| br-maritaca | 200 | https://play.google.com/store/apps/details?id=com.maritaca.app | — |
| bg-bggpt | 200 | https://play.google.com/store/apps/details?id=com.insait.bggpt | — |
| cn-deepseek | 200 | https://play.google.com/store/apps/details?id=com.deepseek.chat | — |
| cn-ernie | 200 | https://ernie.baidu.com/ | — |
| cn-kimi-ai | 200 | https://www.kimi.com/en/products/download | — |
| cn-manus | 200 | https://play.google.com/store/apps/details?id=tech.butterfly.app | — |
| cn-minimax | 200 | https://chat.minimax.io/download | https://code.minimax.io/about |
| cn-qwen | 200 | https://play.google.com/store/apps/details?id=com.tongyi.intl | — |
| es-luzia | 200 | https://play.google.com/store/apps/details?id=co.thewordlab.luzia | — |
| fr-le-chat | 200 | https://play.google.com/store/apps/details?id=ai.mistral.chat | — |
| jp-felo | 200 | https://play.google.com/store/apps/details?id=ai.felo.search | — |
| ru-alice-yandex | 200 | https://play.google.com/store/apps/details?id=com.yandex.aliceapp | — |
| ru-gigachat | 200 | https://www.rustore.ru/catalog/app/com.sdkit.search.app | — |
| ch-lumo | 200 | https://play.google.com/store/apps/details?id=me.proton.android.lumo | — |
| us-chatgpt | 200 | https://play.google.com/store/apps/details?id=com.openai.chatgpt | — |
| us-claude | 200 | https://play.google.com/store/apps/details?id=com.anthropic.claude | — |
| us-gemini | 200 | https://play.google.com/store/apps/details?id=com.google.android.apps.bard | — |
| us-grok | 200 | https://play.google.com/store/apps/details?id=ai.x.grok | — |
| us-meta-ai | 200 | https://play.google.com/store/apps/details?id=com.facebook.stella | — |
| us-notebooklm | 200 | https://play.google.com/store/apps/details?id=com.google.android.apps.labs.language.tailwind | — |
| us-perplexity | 200 | https://play.google.com/store/apps/details?id=ai.perplexity.app.android | — |
| us-pi | 200 | https://play.google.com/store/apps/details?id=ai.inflection.pi | — |
| us-venice | 200 | https://play.google.com/store/apps/details?id=com.ai.venice | — |
| us-you-com | 404 | https://play.google.com/store/apps/details?id=com.you.browser | — |
| de-textcortex | 200 | https://app.textcortex.com/c | — |
| us-textcortex | 200 | https://app.textcortex.com/user/dashboard/chat | — |
| kr-wrtn | 200 | https://play.google.com/store/apps/details?id=com.wrtn.app | — |
| my-ilmuchat | 200 | https://play.google.com/store/apps/details?id=com.ytlailabs.ilmu.chat | — |
| sa-humain-chat | 200 | https://play.google.com/store/apps/details?id=ai.humain.chat | — |
| se-lovable | 200 | https://play.google.com/store/apps/details?id=dev.lovable.build | — |
| il-base44 | 200 | https://play.google.com/store/apps/details?id=com.base44.android | — |
| uy-zapia | 200 | https://play.google.com/store/apps/details?id=com.brainlogic.zapia | — |
| gb-gb1 | 200 | https://play.google.com/store/apps/details?id=com.locai.mobile | — |
| in-indus | 200 | https://play.google.com/store/apps/details?id=ai.sarvam.indus | — |
| cn-stepfun | 200 | https://play.google.com/store/apps/details?id=cn.yuewen.ywapp | — |
| cn-longcat | 200 | https://github.com/meituan-longcat/LongCat-Flash-Omni#app | — |
| ch-mate | 200 | https://play.google.com/store/apps/details?id=com.swisswise.mate | — |
| ch-euria | 200 | https://play.google.com/store/apps/details?id=com.infomaniak.euria | — |
| at-eustella | 200 | https://play.google.com/store/apps/details?id=com.eustella | — |
| us-duck-ai | 200 | https://play.google.com/store/apps/details?id=com.duckduckgo.mobile.android | — |
| et-addisgpt | 200 | https://play.google.com/store/apps/details?id=com.addisgpt.app | — |
| qa-fanar | 200 | https://play.google.com/store/apps/details?id=com.fanarmobile | — |
| us-poe | 200 | https://play.google.com/store/apps/details?id=com.poe.android | — |
| us-google-search-ai-mode | 200 | https://play.google.com/store/apps/details?id=com.google.android.googlequicksearchbox | — |
| us-meta-muse | 200 | https://play.google.com/store/apps/details?gl=US&id=com.facebook.aura | — |

## Validation

Checks cover JSON schemas, JSON/CSV parity, release metadata, IDs and duplicate targets, Android references, country-map coverage and JavaScript syntax. Dates identify source/interface review where no conversation was repeated. No account created, new successful conversation or APK installation is claimed in this pass.
