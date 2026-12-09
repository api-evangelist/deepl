# DeepL

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

DeepL is an AI-powered translation service that delivers high-quality machine translation between dozens of languages, with support for context-aware translation, document translation, glossaries, and rephrasing/improvement via DeepL Write. The DeepL API is offered in Pro and Free tiers and exposes endpoints for text translation, document translation, glossaries, language metadata, usage, and write/rephrase.

**Areas:** Artificial Intelligence · Deep Learning · Glossary · Localization · Machine Learning · Machine Translation · Translation · Real-Time

## DeepL on APIs.io

Everything profiled for DeepL is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/deepl/](https://apis.io/providers/deepl/)** — or go straight to one of the APIs or properties below.

### APIs (17)

- [DeepL Voice API](https://apis.io/apis/deepl/deepl-voice-api/) — The DeepL Voice API provides real-time speech transcription and translation. A POST to /v3/voice/realtime issues an ephemeral token and WebSocket streaming…
- [DeepL Admin API](https://apis.io/apis/deepl/deepl-adminapi-api/) — Endpoints for organization administrators to manage API keys and retrieve usage analytics.
- [DeepL Correct Text API](https://apis.io/apis/deepl/deepl-correcttext-api/) — The `correct` endpoint fixes spelling and grammar errors without broader rephrasing. Use it when you want a minimal-change correction pass rather than the…
- [DeepL Manage Glossaries API](https://apis.io/apis/deepl/deepl-manageglossaries-api/) — Please note that this is the spec for the (old) v2 glossary endpoint. We recommend users switch to the newer v3 glossary endpoints, which support…
- [DeepL Manage Multilingual Glossaries API](https://apis.io/apis/deepl/deepl-managemultilingualglossaries-api/) — The *glossary* functions allow you to create, inspect, edit and delete glossaries. Glossaries created with the glossary function can be used in translate…
- [DeepL Manage Spoken Terms API](https://apis.io/apis/deepl/deepl-managespokenterms-api/) — The *Spoken Terms* functions allow you to create, inspect, edit and delete Spoken Terms collections. Spoken Terms improve speech recognition in the Voice…
- [DeepL Meta Information API](https://apis.io/apis/deepl/deepl-metainformation-api/) — Information about API usage and value ranges
- [DeepL Quality Evaluation API](https://apis.io/apis/deepl/deepl-qualityevaluation-api/) — **Beta.** Retrieve a quality evaluation report for a document DeepL has translated. Reports are requested with `enable_quality_evaluation` on `POST…
- [DeepL Rephrase Text API](https://apis.io/apis/deepl/deepl-rephrasetext-api/) — The `rephrase` endpoint is used to make corrections and adjustments to texts based on style or tone.
- [DeepL Style Rules API](https://apis.io/apis/deepl/deepl-style-rules-api/) — The Style Rules API from DeepL — 5 operation(s) for style rules.
- [DeepL Translate Documents API](https://apis.io/apis/deepl/deepl-translatedocuments-api/) — The document translation API allows you to translate whole documents and supports the following file types and extensions: * `docx` - Microsoft Word…
- [DeepL Translate Text API](https://apis.io/apis/deepl/deepl-translatetext-api/) — The text-translation API currently consists of a single endpoint, `translate`, which is described below.
- [DeepL Translation Memories API](https://apis.io/apis/deepl/deepl-translationmemories-api/) — The translation memory endpoints allow you to manage your account's translation memories, used to store and reuse previously created translations. You can…
- [DeepL Voice API](https://apis.io/apis/deepl/deepl-voiceapi-api/) — The Voice API provides real-time voice transcription and translation services. Use a two-step flow: first request a streaming URL via REST, then establish a…
- [DeepL Voice Translate Job API](https://apis.io/apis/deepl/deepl-voicetranslatejob-api/) — **Alpha.** Async voice translation jobs. This API may change without notice.
- [DeepL Manage Style Profiles API](https://apis.io/apis/deepl/deepl-managestyleprofiles-api/) — The style profile endpoints allow you to create, inspect, edit and delete style profiles. A style profile bundles glossaries, style rule lists and…
- [DeepL Example Documents API](https://apis.io/apis/deepl/deepl-exampledocuments-api/) — The example document endpoints allow you to manage your account's example documents. An example document is a document written in the language you translate…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [DeepL Voice API - WebSocket Streaming](https://apis.io/asyncapis/deepl/deepl-voice-api-asyncapi/)

#### Event channels (1)

Individual events and webhooks the provider emits.

- [/v1/voice/realtime/connect?token={token}](https://apis.io/channels/deepl/v1-voice-realtime-connect-token-token/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [deepl](https://apis.io/servers/deepl/deepl/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [DeepL Agentic Access](https://apis.io/agentic-access/deepl/deepl-agentic-access/)

#### JSON Schema (9)

The data models the API reads and writes.

- [ConfiguredRules](https://apis.io/schemas/deepl/deepl-configured-rules/)
- [DeepL Glossary](https://apis.io/schemas/deepl/deepl-glossary/)
- [StyleProfile](https://apis.io/schemas/deepl/deepl-style-profile/)
- [DeepL Translation](https://apis.io/schemas/deepl/deepl-translation/)
- [TranslationMemoryJob](https://apis.io/schemas/deepl/deepl-translation-memory-job/)
- [UsageResponse](https://apis.io/schemas/deepl/deepl-usage-response/)
- [VoiceSession](https://apis.io/schemas/deepl/deepl-voice-session/)
- [VoiceSourceMediaContentType](https://apis.io/schemas/deepl/deepl-voice-source-media-content-type/)
- [VoiceTargetMediaContentType](https://apis.io/schemas/deepl/deepl-voice-target-media-content-type/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Deepl Context](https://apis.io/jsonld/deepl/deepl-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [DeepL Vocabulary](https://apis.io/vocabularies/deepl/deepl-vocabulary/)

#### Collections (15)

Postman and Open Collection request collections.

- [DeepL Translation Documents API](https://apis.io/collections/deepl/open-deepl-documents-api/)
- [DeepL Translation Documents Glossaries API](https://apis.io/collections/deepl/open-deepl-glossaries-api/)
- [DeepL Translation Documents Languages API](https://apis.io/collections/deepl/open-deepl-languages-api/)
- [DeepL Translation Documents Translate API](https://apis.io/collections/deepl/open-deepl-translate-api/)
- [DeepL Translation API](https://apis.io/collections/deepl/open-deepl-translation-api/)
- [DeepL Translation Documents Usage API](https://apis.io/collections/deepl/open-deepl-usage-api/)
- [DeepL Translation Documents Voice API](https://apis.io/collections/deepl/open-deepl-voice-api/)
- [DeepL Translation Documents Write API](https://apis.io/collections/deepl/open-deepl-write-api/)
- [DeepL Translation Documents API](https://apis.io/collections/deepl/postman-deepl-documents-api/)
- [DeepL Translation Documents Glossaries API](https://apis.io/collections/deepl/postman-deepl-glossaries-api/)
- [DeepL Translation Documents Languages API](https://apis.io/collections/deepl/postman-deepl-languages-api/)
- [DeepL Translation Documents Translate API](https://apis.io/collections/deepl/postman-deepl-translate-api/)
- [DeepL Translation Documents Usage API](https://apis.io/collections/deepl/postman-deepl-usage-api/)
- [DeepL Translation Documents Voice API](https://apis.io/collections/deepl/postman-deepl-voice-api/)
- [DeepL Translation Documents Write API](https://apis.io/collections/deepl/postman-deepl-write-api/)

#### Overlays (15)

OpenAPI overlays, including conversational phrasing for each operation.

- [DeepL Adminapi Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-adminapi-api-phrasing-overlay/)
- [DeepL Correcttext Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-correcttext-api-phrasing-overlay/)
- [DeepL Manageglossaries Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-manageglossaries-api-phrasing-overlay/)
- [DeepL Managemultilingualglossaries Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-managemultilingualglossaries-api-phrasing-overlay/)
- [DeepL Managespokenterms Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-managespokenterms-api-phrasing-overlay/)
- [DeepL Metainformation Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-metainformation-api-phrasing-overlay/)
- [DeepL Qualityevaluation Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-qualityevaluation-api-phrasing-overlay/)
- [DeepL Rephrasetext Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-rephrasetext-api-phrasing-overlay/)
- [DeepL Style Rules Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-style-rules-api-phrasing-overlay/)
- [DeepL Translatedocuments Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-translatedocuments-api-phrasing-overlay/)
- [DeepL Translatetext Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-translatetext-api-phrasing-overlay/)
- [DeepL Translationmemories Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-translationmemories-api-phrasing-overlay/)
- [DeepL Voice Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-voice-api-phrasing-overlay/)
- [DeepL Voiceapi Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-voiceapi-api-phrasing-overlay/)
- [DeepL Voicetranslatejob Api Phrasing Overlay](https://apis.io/overlays/deepl/deepl-voicetranslatejob-api-phrasing-overlay/)

#### Governance rules (4)

Spectral rulesets for the provider's contracts.

- [DeepL — asyncapi rules](https://apis.io/rules/deepl/deepl-asyncapi-spectral-rules/)
- [DeepL — jsonschema rules](https://apis.io/rules/deepl/deepl-jsonschema-spectral-rules/)
- [DeepL API Rules](https://apis.io/rules/deepl/deepl-rules/)
- [DeepL — translation api rules](https://apis.io/rules/deepl/deepl-translation-api-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [DeepL Authentication](https://apis.io/security/deepl/deepl-authentication/)
- [DeepL Domain Security](https://apis.io/security/deepl/deepl-domain-security/)
- [DeepL Trust Center](https://apis.io/security/deepl/deepl-trust-center/)
- [DeepL Vulnerability Disclosure](https://apis.io/security/deepl/deepl-vulnerability-disclosure/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [DeepL Plans Pricing](https://apis.io/plans/deepl/deepl-plans-pricing/)
- [DeepL Price Estimates](https://apis.io/plans/deepl/deepl-price-estimates/)

#### Rate limits (1)

Published request limits.

- [DeepL Rate Limits](https://apis.io/rate-limits/deepl/deepl-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [DeepL Finops](https://apis.io/finops/deepl/deepl-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.deepl.com/)
- [Documentation](https://developers.deepl.com/docs)
- [Getting started](https://developers.deepl.com/docs/getting-started/quickstart)
- [API reference](https://developers.deepl.com/api-reference/translate/request-translation)
- [Pricing](https://www.deepl.com/pro)
- [Sign up](https://www.deepl.com/en/signup?cta=checkout&is_api=true&productId=api-developer)
- [Support](https://support.deepl.com/hc/en-us)
- [Blog](https://www.deepl.com/en/blog/rss.xml)
- [Security](https://dee.pl/vuln-policy)
- [Compliance](https://deepl.safebase.us/)
- [Terms of service](https://www.deepl.com/pro-license)
- [Privacy policy](https://www.deepl.com/privacy)
- [GitHub](https://github.com/DeepL)

## API Evangelist rating

**Kin Score 61.5** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 76.4 |
| Contract governance | 27.3 |
| Operational transparency | 16.7 |
| Developer ergonomics | 48.8 |
| Access clarity | 83.0 |

**Agent readiness 36.1** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | platform (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 32.7** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/deepl/](https://apis.io/providers/deepl/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for DeepL: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/deepl/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
