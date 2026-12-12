# Prime Intellect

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

Prime Intellect is a San Francisco–based startup building an open and decentralized stack for developing and improving AI agents through reinforcement learning. The company combines a 50+ provider GPU compute marketplace (single-node and 1–256 GPU multi-node clusters across H100, H200, B200, and B300), a managed RL post-training service ("Lab") that fine-tunes Qwen3.5, Llama, NVIDIA Nemotron, and OpenAI gpt-oss base models against a 2,500+ environment library (the Environments Hub), secure remote Python sandboxes for agent code execution, OpenAI-compatible inference at api.pinference.ai with LoRA adapter deployments, and an evaluations service that runs against the same environments. Prime Intellect is also the publisher of INTELLECT-3 (100B+ MoE trained with RL), INTELLECT-2 (32B trained via distributed RL), and the SYNTHETIC-2 dataset of four million reasoning traces, and develops the open-source `verifiers` RL library and the `prime-rl` async RL training framework. Everything is exposed via a single bearer-token REST API at api.primeintellect.ai, a `prime` Python CLI/SDK (PyPI: `prime`, lightweight `prime-sandboxes`), and the OpenAI protocol on the inference plane.

**Areas:** Artificial Intelligence · Reinforcement Learning · GPU Compute · Decentralized Compute · Foundation Models · Inference · Sandbox · Training · Environment · Evaluation · LoRA · Open Source

## Prime Intellect on APIs.io

Everything profiled for Prime Intellect is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/prime-intellect/](https://apis.io/providers/prime-intellect/)** — or go straight to one of the APIs or properties below.

### APIs (28)

- [Prime Intellect Sandbox API](https://apis.io/apis/prime-intellect/prime-intellect-sandbox-api/) — Secure remote code-execution sandboxes for AI agents. Create and manage Python-3.11-slim-based sandboxes, expose ports for HTTP services running inside the…
- [Prime Intellect Training API](https://apis.io/apis/prime-intellect/prime-intellect-training-api/) — Hosted reinforcement-learning post-training service ("Lab"). Launch dedicated training runs against a catalog of base models — Qwen3.5 (0.8B through…
- [Prime Intellect Inference API](https://apis.io/apis/prime-intellect/prime-intellect-inference-api/) — OpenAI-compatible inference API for hosted frontier and open models served at api.pinference.ai. Supports streaming chat completions, the full set of OpenAI…
- [Prime Intellect Admin Clusters API](https://apis.io/apis/prime-intellect/prime-intellect-admin-clusters-api/) — The admin-clusters API from Prime Intellect — 4 operation(s) for admin-clusters.
- [Prime Intellect Admin Users API](https://apis.io/apis/prime-intellect/prime-intellect-admin-users-api/) — The admin-users API from Prime Intellect — 1 operation(s) for admin-users.
- [Prime Intellect Availability API](https://apis.io/apis/prime-intellect/prime-intellect-availability-api/) — The Availability API from Prime Intellect — 7 operation(s) for availability.
- [Prime Intellect Billing API](https://apis.io/apis/prime-intellect/prime-intellect-billing-api/) — The Billing API from Prime Intellect — 2 operation(s) for billing.
- [Prime Intellect Disks API](https://apis.io/apis/prime-intellect/prime-intellect-disks-api/) — The Disks API from Prime Intellect — 2 operation(s) for disks.
- [Prime Intellect Evals API](https://apis.io/apis/prime-intellect/prime-intellect-evals-api/) — The evals API from Prime Intellect — 5 operation(s) for evals.
- [Prime Intellect Feedback API](https://apis.io/apis/prime-intellect/prime-intellect-feedback-api/) — The Feedback API from Prime Intellect — 1 operation(s) for feedback.
- [Prime Intellect FRP Plugin API](https://apis.io/apis/prime-intellect/prime-intellect-frp-plugin-api/) — The FRP Plugin API from Prime Intellect — 1 operation(s) for frp plugin.
- [Prime Intellect Hosted Evaluations API](https://apis.io/apis/prime-intellect/prime-intellect-hosted-evaluations-api/) — The hosted-evaluations API from Prime Intellect — 4 operation(s) for hosted-evaluations.
- [Prime Intellect Pods API](https://apis.io/apis/prime-intellect/prime-intellect-pods-api/) — The Pods API from Prime Intellect — 5 operation(s) for pods.
- [Prime Intellect SSH Keys API](https://apis.io/apis/prime-intellect/prime-intellect-ssh-keys-api/) — The SSH Keys API from Prime Intellect — 2 operation(s) for ssh keys.
- [Prime Intellect Template API](https://apis.io/apis/prime-intellect/prime-intellect-template-api/) — The Template API from Prime Intellect — 2 operation(s) for template.
- [Prime Intellect Tunnel API](https://apis.io/apis/prime-intellect/prime-intellect-tunnel-api/) — The Tunnel API from Prime Intellect — 2 operation(s) for tunnel.
- [Prime Intellect API Keys API](https://apis.io/apis/prime-intellect/prime-intellect-api-keys-api/) — The API Keys API from Prime Intellect, for api keys.
- [Prime Intellect Clusters API](https://apis.io/apis/prime-intellect/prime-intellect-clusters-api/) — The clusters API from Prime Intellect, for clusters.
- [Prime Intellect Factory API](https://apis.io/apis/prime-intellect/prime-intellect-factory-api/) — The factory API from Prime Intellect, for factory.
- [Prime Intellect Factory K8s Pools API](https://apis.io/apis/prime-intellect/prime-intellect-factory-k8s-pools-api/) — The factory-k8s-pools API from Prime Intellect, for factory-k8s-pools.
- [Prime Intellect Hub API](https://apis.io/apis/prime-intellect/prime-intellect-hub-api/) — The Hub API from Prime Intellect, for hub.
- [Prime Intellect Metrics API](https://apis.io/apis/prime-intellect/prime-intellect-metrics-api/) — The metrics API from Prime Intellect, for metrics.
- [Prime Intellect Recipes API](https://apis.io/apis/prime-intellect/prime-intellect-recipes-api/) — The Recipes API from Prime Intellect, for recipes.
- [Prime Intellect Slurm Clusters API](https://apis.io/apis/prime-intellect/prime-intellect-slurm-clusters-api/) — The slurm-clusters API from Prime Intellect, for slurm-clusters.
- [Prime Intellect Images API](https://apis.io/apis/prime-intellect/prime-intellect-images-api/) — The Images API from Prime Intellect, for images.
- [Prime Intellect Secrets API](https://apis.io/apis/prime-intellect/prime-intellect-secrets-api/) — The Secrets API from Prime Intellect, for secrets.
- [Prime Intellect Teams API](https://apis.io/apis/prime-intellect/prime-intellect-teams-api/) — The Teams API from Prime Intellect, for teams.
- [Prime Intellect User API](https://apis.io/apis/prime-intellect/prime-intellect-user-api/) — The User API from Prime Intellect, for user.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Prime Intellect Agentic Access](https://apis.io/agentic-access/prime-intellect/prime-intellect-agentic-access/)

#### JSON Schema (32)

The data models the API reads and writes.

- [AddMemberRequest](https://apis.io/schemas/prime-intellect/prime-intellect-add-member-request/)
- [AddPoolMembersRequest](https://apis.io/schemas/prime-intellect/prime-intellect-add-pool-members-request/)
- [Body_request_cluster_node_reboot_api_v1_model_factory_clusters__cluster_id__nodes__node_name__reboot_post](https://apis.io/schemas/prime-intellect/prime-intellect-body-request-cluster-node-reboot-api-v1-model-factory-clusters-cluster-id-nodes-node-name-reboot-post/)
- [ChatCompletionRequest](https://apis.io/schemas/prime-intellect/prime-intellect-chat-completion-request/)
- [ChatCompletionResponse](https://apis.io/schemas/prime-intellect/prime-intellect-chat-completion-response/)
- [ClusterMemberResponse](https://apis.io/schemas/prime-intellect/prime-intellect-cluster-member-response/)
- [ClusterNodeMetricsResponse](https://apis.io/schemas/prime-intellect/prime-intellect-cluster-node-metrics-response/)
- [DeployClusterRequest](https://apis.io/schemas/prime-intellect/prime-intellect-deploy-cluster-request/)
- [Prime Intellect Evaluation](https://apis.io/schemas/prime-intellect/prime-intellect-evaluation/)
- [ExecCredential](https://apis.io/schemas/prime-intellect/prime-intellect-exec-credential/)
- [FactoryNodesResponse](https://apis.io/schemas/prime-intellect/prime-intellect-factory-nodes-response/)
- [FactoryStatusResponse](https://apis.io/schemas/prime-intellect/prime-intellect-factory-status-response/)
- [FactoryUtilizationResponse](https://apis.io/schemas/prime-intellect/prime-intellect-factory-utilization-response/)
- [FactoryWorkloadsResponse](https://apis.io/schemas/prime-intellect/prime-intellect-factory-workloads-response/)
- [GenericPaginationResponse[List[APITokenConfig]]](https://apis.io/schemas/prime-intellect/prime-intellect-generic-pagination-response-list-apitoken-config/)
- [MetricsAccepted](https://apis.io/schemas/prime-intellect/prime-intellect-metrics-accepted/)
- [ModelList](https://apis.io/schemas/prime-intellect/prime-intellect-model-list/)
- [PackageDetail](https://apis.io/schemas/prime-intellect/prime-intellect-package-detail/)
- [PackageResolution](https://apis.io/schemas/prime-intellect/prime-intellect-package-resolution/)
- [Prime Intellect Pod](https://apis.io/schemas/prime-intellect/prime-intellect-pod/)
- [PublicTailscaleCredential](https://apis.io/schemas/prime-intellect/prime-intellect-public-tailscale-credential/)
- [ReleaseCreate](https://apis.io/schemas/prime-intellect/prime-intellect-release-create/)
- [ReleaseDetail](https://apis.io/schemas/prime-intellect/prime-intellect-release-detail/)
- [ReserveK8sPoolRequest](https://apis.io/schemas/prime-intellect/prime-intellect-reserve-k8s-pool-request/)
- [ResizeClusterRequest](https://apis.io/schemas/prime-intellect/prime-intellect-resize-cluster-request/)
- …and 7 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Prime Intellect Context](https://apis.io/jsonld/prime-intellect/prime-intellect-context/)

#### Collections (43)

Postman and Open Collection request collections.

- [Prime Intellect Compute admin-clusters API](https://apis.io/collections/prime-intellect/open-prime-intellect-admin-clusters-api/)
- [Prime Intellect Compute admin-clusters admin-users API](https://apis.io/collections/prime-intellect/open-prime-intellect-admin-users-api/)
- [Prime Intellect Compute admin-clusters Availability API](https://apis.io/collections/prime-intellect/open-prime-intellect-availability-api/)
- [Prime Intellect Compute admin-clusters Billing API](https://apis.io/collections/prime-intellect/open-prime-intellect-billing-api/)
- [Prime Intellect Compute API](https://apis.io/collections/prime-intellect/open-prime-intellect-compute-api/)
- [Prime Intellect Compute admin-clusters Disks API](https://apis.io/collections/prime-intellect/open-prime-intellect-disks-api/)
- [Prime Intellect Compute admin-clusters evals API](https://apis.io/collections/prime-intellect/open-prime-intellect-evals-api/)
- [Prime Intellect Evaluations API](https://apis.io/collections/prime-intellect/open-prime-intellect-evaluations-api/)
- [Prime Intellect Compute admin-clusters Feedback API](https://apis.io/collections/prime-intellect/open-prime-intellect-feedback-api/)
- [Prime Intellect Compute admin-clusters FRP Plugin API](https://apis.io/collections/prime-intellect/open-prime-intellect-frp-plugin-api/)
- [Prime Intellect Compute admin-clusters hosted-evaluations API](https://apis.io/collections/prime-intellect/open-prime-intellect-hosted-evaluations-api/)
- [Prime Intellect Compute admin-clusters Images API](https://apis.io/collections/prime-intellect/open-prime-intellect-images-api/)
- [Prime Intellect Compute admin-clusters Inference API](https://apis.io/collections/prime-intellect/open-prime-intellect-inference-api/)
- [Prime Intellect Platform API](https://apis.io/collections/prime-intellect/open-prime-intellect-platform-api/)
- [Prime Intellect Compute admin-clusters Pods API](https://apis.io/collections/prime-intellect/open-prime-intellect-pods-api/)
- [Prime Intellect Compute admin-clusters Sandbox API](https://apis.io/collections/prime-intellect/open-prime-intellect-sandbox-api/)
- [Prime Intellect Compute admin-clusters Secrets API](https://apis.io/collections/prime-intellect/open-prime-intellect-secrets-api/)
- [Prime Intellect Compute admin-clusters SSH Keys API](https://apis.io/collections/prime-intellect/open-prime-intellect-ssh-keys-api/)
- [Prime Intellect Compute admin-clusters teams API](https://apis.io/collections/prime-intellect/open-prime-intellect-teams-api/)
- [Prime Intellect Compute admin-clusters Template API](https://apis.io/collections/prime-intellect/open-prime-intellect-template-api/)
- [Prime Intellect Compute admin-clusters training API](https://apis.io/collections/prime-intellect/open-prime-intellect-training-api/)
- [Prime Intellect Compute admin-clusters Tunnel API](https://apis.io/collections/prime-intellect/open-prime-intellect-tunnel-api/)
- [Prime Intellect Compute admin-clusters user API](https://apis.io/collections/prime-intellect/open-prime-intellect-user-api/)
- [Prime Intellect Compute admin-clusters API](https://apis.io/collections/prime-intellect/postman-prime-intellect-admin-clusters-api/)
- [Prime Intellect Compute admin-clusters admin-users API](https://apis.io/collections/prime-intellect/postman-prime-intellect-admin-users-api/)
- …and 18 more published on APIs.io

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Prime Intellect — jsonschema rules](https://apis.io/rules/prime-intellect/prime-intellect-jsonschema-spectral-rules/)
- [Prime Intellect API Rules](https://apis.io/rules/prime-intellect/prime-intellect-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Prime Intellect Authentication](https://apis.io/security/prime-intellect/prime-intellect-authentication/)
- [Prime Intellect Domain Security](https://apis.io/security/prime-intellect/prime-intellect-domain-security/)
- [Prime Intellect Trust Center](https://apis.io/security/prime-intellect/prime-intellect-trust-center/)
- [Prime Intellect Vulnerability Disclosure](https://apis.io/security/prime-intellect/prime-intellect-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Prime Intellect Plans Pricing](https://apis.io/plans/prime-intellect/prime-intellect-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Prime Intellect Rate Limits](https://apis.io/rate-limits/prime-intellect/prime-intellect-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Prime Intellect Finops](https://apis.io/finops/prime-intellect/prime-intellect-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.primeintellect.ai)
- [Documentation](https://docs.primeintellect.ai)
- [Getting started](https://docs.primeintellect.ai/hosted-training/getting-started)
- [API reference](https://docs.primeintellect.ai/api-reference/introduction)
- [Pricing](https://docs.primeintellect.ai/hosted-training/models-and-pricing)
- [Changelog](https://www.primeintellect.ai/changelog)
- [Blog](https://www.primeintellect.ai/blog)
- [Security](https://www.primeintellect.ai/security)
- [Compliance](https://trust.primeintellect.ai/)
- [Terms of service](https://www.primeintellect.ai/terms-of-service)
- [Privacy policy](https://www.primeintellect.ai/privacy-policy)

## API Evangelist rating

**Kin Score 50.8** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 78.6 |
| Contract quality | 68.3 |
| Contract governance | 9.8 |
| Operational transparency | 21.4 |
| Developer ergonomics | 70.2 |
| Access clarity | 40.4 |

**Agent readiness 37.6** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | partial |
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
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 20.9** — AI & Biometrics

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/prime-intellect/](https://apis.io/providers/prime-intellect/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Prime Intellect: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/prime-intellect/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
