# Universitat Pompeu Fabra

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

Universitat Pompeu Fabra (UPF) is a public research university in Barcelona, Catalonia, Spain, founded in 1990 and ranked #266 in the QS World University Rankings 2025. UPF operates no developer portal and publishes no OpenAPI, AsyncAPI or SDK of its own; a re-profile on 2026-09-01 probed every candidate host and found none. What it does operate, verified live, is the UPF Digital Repository (e-Repositori) at repositori.upf.edu — self-hosted on UPF's own domain running DSpace 7.6.8, whose REST/HAL API answers at /server/api with 67 link relations over 78 communities, 1,022 collections and 43,503 discoverable objects, and whose OAI-PMH 2.0 endpoint answers verb=Identify at repositori-api.upf.edu with 13 metadata formats and 100 sets. The repository, the host and the content are UPF's; the API contract is the DSpace project's generic open-source one and is deliberately not saved here. The same host runs a real Shibboleth SP — the REST API returns WWW-Authenticate: shibboleth with a Shibboleth.sso/Login location — and UPF's own SAML 2.0 Identity Provider is registered in eduGAIN through RedIRIS SIR, the Spanish national research and education federation, as entityID https://www.rediris.es/sir/upfidp with shibmd:Scope upf.edu, Sirtfi asserted and the REFEDS Research and Scholarship entity category. UPF is a Crossref member (member 14960, DOI prefix 10.31009, 1,593 DOIs) and holds ROR 04n0g0b29; it has no DataCite client of its own. The "UPF en Xifres 2.0" linked open data portal that the June 2026 profile was built around — a CKAN action API and a Virtuoso SPARQL endpoint at data.upf.edu — no longer exists: data.upf.edu returns an authoritative NXDOMAIN from UPF's own nameservers, and both entries have been removed. Most other UPF software is published by research groups, above all the Music Technology Group on GitHub, rather than as institutional APIs.

**Areas:** University · Higher Education · Education · Public Research University · Spain · Catalonia · Barcelona · Institutional Repository · Research Data · Identity Federation · OAI-PMH · DSpace

## Universitat Pompeu Fabra on APIs.io

Everything profiled for Universitat Pompeu Fabra is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/universitat-pompeu-fabra/](https://apis.io/providers/universitat-pompeu-fabra/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [UPF Digital Repository REST API (DSpace 7)](https://apis.io/apis/universitat-pompeu-fabra/repository-rest/) — e-Repositori (Repositori digital de la UPF) is UPF's open-access institutional repository, self-hosted on UPF's own domain. Probed 2026-09-01: GET…
- [UPF Digital Repository OAI-PMH Endpoint](https://apis.io/apis/universitat-pompeu-fabra/repository-oai/) — OAI-PMH 2.0 metadata harvesting endpoint for e-Repositori, on UPF's own host. Probed 2026-09-01: verb=Identify returns HTTP 200 text/xml with repositoryName…
- [UPF SAML 2.0 Identity Provider (RedIRIS SIR / eduGAIN)](https://apis.io/apis/universitat-pompeu-fabra/identity-federation/) — UPF's institutional single sign-on, registered in eduGAIN through RedIRIS SIR, the Spanish national research and education federation. entityID…
- [Crossref Membership (member 14960, prefix 10.31009)](https://apis.io/apis/universitat-pompeu-fabra/crossref-member/) — UPF is a Crossref member and registers DOIs under its own prefix. Probed 2026-09-01: GET https://api.crossref.org/members/14960 returns HTTP 200 with…
- [ROR Registration (04n0g0b29)](https://apis.io/apis/universitat-pompeu-fabra/ror/) — UPF's entry in the Research Organization Registry. Probed 2026-09-01: GET https://api.ror.org/v2/organizations/04n0g0b29 returns HTTP 200 application/json…
- [Guies BibTIC (Springshare LibGuides tenant)](https://apis.io/apis/universitat-pompeu-fabra/libguides/) — guiesbibtic.upf.edu is UPF Library/CRAI's guides platform and the host of its generative-AI guidance for students and staff. It is not UPF-operated…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Universitat Pompeu Fabra Context](https://apis.io/jsonld/universitat-pompeu-fabra/universitat-pompeu-fabra-context/)

#### Security (1)

Authentication, trust centre, and vulnerability disclosure.

- [Universitat Pompeu Fabra Domain Security](https://apis.io/security/universitat-pompeu-fabra/universitat-pompeu-fabra-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Universitat Pompeu Fabra Plans Pricing](https://apis.io/plans/universitat-pompeu-fabra/universitat-pompeu-fabra-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Universitat Pompeu Fabra Rate Limits](https://apis.io/rate-limits/universitat-pompeu-fabra/universitat-pompeu-fabra-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Universitat Pompeu Fabra Finops](https://apis.io/finops/universitat-pompeu-fabra/universitat-pompeu-fabra-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.upf.edu/en/home)
- [Documentation](https://repositori-api.upf.edu/oai/request?verb=Identify)
- [API reference](https://repositori.upf.edu/server/api)

## API Evangelist rating

**Kin Score 19.7** — emerging · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 71.4 |
| Contract quality | 16.8 |
| Contract governance | 4.5 |
| Operational transparency | 9.5 |
| Developer ergonomics | 28.6 |
| Access clarity | 4.3 |

**Agent readiness 3.1** — human-only

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | — |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 18.6** — Education & Research

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/universitat-pompeu-fabra/](https://apis.io/providers/universitat-pompeu-fabra/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Universitat Pompeu Fabra: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/universitat-pompeu-fabra/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
