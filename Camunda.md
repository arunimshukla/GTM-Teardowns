# Camunda Public Surface Review

> **Lead finding.** Camunda calls Harmoney’s drop from **four days to 17 minutes** a **90×** improvement. Four calendar days divided by 17 minutes gives about **339 to one**. The case study gives no separate basis for 90×. [Read the finding](#1-headline-customer-results-do-not-recompute-from-their-case-studies).

## Project Summary

| Field | Detail |
|:--|:--|
| Subject | [Camunda](https://camunda.com/) |
| Type | Public website positioning, product evidence, and machine-readable surface review |
| Reviewer | Arunim Shukla |
| Date of review | 22 November 2026 |
| Access | Public pages, documents, and page source. No forms were submitted or accounts created. |

## Contents

1. [Project Summary](#project-summary)
2. [Executive Summary](#executive-summary)
3. [Scope](#scope)
4. [Maturity Evaluation](#maturity-evaluation)
5. [Summary of Findings](#summary-of-findings)
6. [Detailed Findings](#detailed-findings)
7. [Consolidated Programme](#consolidated-programme)
8. [Appendix A: Severity and Effort Definitions](#appendix-a-severity-and-effort-definitions)
9. [Appendix B: Sources](#appendix-b-sources)
10. [Appendix C: Confidence and Limitations](#appendix-c-confidence-and-limitations)

## Executive Summary

Camunda gives enterprise evaluators named customer stories, public product documentation, and a trust centre with a dated audit-document inventory. The public data processing agreement names AI sub-processors. The commercial pages make some of that evidence harder to use.

Three headline customer results do not follow from the figures in their sources. Two homepage statistics have no source identified in the crawl. Two others appear to draw from a 2023 account of a single Atlassian support bot, without the customer or deployment scope on the homepage. The AI customer tiles also mix results from different kinds of automation.

The first changes are to reconcile the customer figures, link the proof points and standardise the analyst citations. A shared claims register would give the homepage, case studies and `llms.txt` the same source for each metric. Buyers also need a feature-level map of AI data processing and a pricing grid that explains how agent capabilities and model costs vary by plan.

## Scope

The 22 November 2026 review fetched all 2,734 addresses in Camunda’s [sitemap](https://camunda.com/sitemap.xml), of which 2,732 returned HTTP 200. It checked the [marketing site](https://camunda.com/), its [facts file](https://camunda.com/llms.txt), the [trust centre](https://trust.camunda.com/), the [legal centre](https://legal.camunda.com/) and linked [product documentation](https://docs.camunda.io/docs/components/agentic-orchestration/camunda-provided-llm/). The review used a claims ledger, rendered 24 core templates on desktop and seven at phone width, and rechecked the findings on the same day.

The intended buyer is an enterprise architect, automation lead or CIO evaluating process orchestration. Developers evaluate capabilities, while security, procurement and finance need evidence for approval. The review compares Camunda’s public claims with its own supporting material.

## Maturity Evaluation

| Category | Rating | Comment |
|:--|:--|:--|
| Evidence and proof | Moderate | Named customer stories publish before and after values. Several homepage figures omit their scope or fail to reconcile with the linked evidence. |
| Positioning clarity | Moderate | Agentic orchestration leads the site. Several proof tiles describe conventional workflow automation or lead to listings. |
| Commercial evaluation | Weak | Documentation describes plan-specific LLM budgets and the production transition. The feature comparison omits both. |
| Procurement evidence | Moderate | The DPA names providers and locations. Buyers must piece together which features use them. |
| Machine readability | Moderate | All 32 links in `llms.txt` returned HTTP 200 during the review. Some company pages and event templates carry incomplete or misleading metadata. |

## Summary of Findings

| ID | Title | Type | Severity |
|:--|:--|:--|:--|
| 1 | [Headline customer results do not recompute from their case studies](#1-headline-customer-results-do-not-recompute-from-their-case-studies) | Evidence | 🔴 High |
| 2 | [Homepage headline statistics lack sources and customer scope](#2-homepage-headline-statistics-lack-sources-and-customer-scope) | Evidence | 🔴 High |
| 3 | [The AI customer tiles mix agent and workflow automation results](#3-the-ai-customer-tiles-mix-agent-and-workflow-automation-results) | Positioning | 🟠 Medium |
| 4 | [Analyst recognition is cited differently across pages](#4-analyst-recognition-is-cited-differently-across-pages) | Competitive framing | 🟠 Medium |
| 5 | [AI documents leave feature-level processing locations unclear](#5-ai-documents-leave-feature-level-processing-locations-unclear) | Procurement evidence | 🟠 Medium |
| 6 | [The pricing comparison omits agentic capabilities and LLM costs](#6-the-pricing-comparison-omits-agentic-capabilities-and-llm-costs) | Commercial evaluation | 🟠 Medium |
| 7 | [Past event pages still invite registration](#7-past-event-pages-still-invite-registration) | Conversion path | 🟢 Low |
| 8 | [Company pages have incomplete titles and some canonicals point elsewhere](#8-company-pages-have-incomplete-titles-and-some-canonicals-point-elsewhere) | Machine readability | 🟢 Low |

## Detailed Findings

### 1. Headline customer results do not recompute from their case studies

| Severity | Effort to fix | Type | Target |
|:---:|:---:|:---:|:---:|
| **🔴 High** | 🟢 Low | Evidence | [Homepage](https://camunda.com/), [Harmoney case study](https://camunda.com/case-studies/harmoney/), [Halkbank case study](https://camunda.com/case-studies/halkbank-turkiye/) and [Atlassian article](https://camunda.com/blog/2023/01/atlassian-camunda-hyperautomation/) |

**Description**

Harmoney’s case study and the homepage cite 90× faster loan decisions. Four calendar days are 5,760 minutes, giving a baseline-to-result ratio of about 339 to one at 17 minutes. Four eight-hour working days would give about 113 to one. The case study supplies no other denominator.

Halkbank’s 54-to-nine-second change is an 83.3% reduction in time. At a fixed amount of work per order, the implied rate is six times the old rate, a 500% increase. The case study limits the result to orders fully processed by OCR and AI. The homepage described transfers as 600% faster.

Camunda’s 2023 Atlassian article gives a 93% reduction in ticket turnaround in some cases and cites a change from 45–60 minutes to two minutes. Those published values imply a 95.6–96.7% reduction. The homepage’s cycle-time claim leaves out the customer and the scope.

**Recommendations**

1. Publish the before and after values, the cohort and the measurement window beside each customer result. Reconcile any percentage or multiplier with those inputs.
2. Use one claims register to populate the homepage, case studies and `llms.txt`.

### 2. Homepage headline statistics lack sources and customer scope

| Severity | Effort to fix | Type | Target |
|:---:|:---:|:---:|:---:|
| **🔴 High** | 🟠 Medium | Evidence | [Homepage](https://camunda.com/), [platform overview](https://camunda.com/platform/) and [Atlassian article](https://camunda.com/blog/2023/01/atlassian-camunda-hyperautomation/) |

**Description**

The four statistics under the homepage hero had no link or footnote. The crawl found the claims about 12 of 15 leading global banks and 12× faster time to market only on the homepage and platform overview, with no supporting source identified. The other two figures resemble results Camunda attributed to Atlassian’s Suzie support bot in 2023. That article describes almost 30× return on automation spend and a 93% cut in ticket turnaround in some cases. The homepage framed them more broadly as ROI on tech spend and cycle-time reduction. Its three review excerpts also lacked links and dates.

An enterprise evaluator has to reconstruct the scope of the two Atlassian figures and has no public route from the other two tiles to their evidence.

**Recommendations**

1. Link each statistic to the customer result, benchmark or dataset that supports it. Give the sample and measurement window on the page.
2. Restore Atlassian’s deployment scope and add source links and dates to the review excerpts. Remove any headline figure whose basis cannot be published.

### 3. The AI customer tiles mix agent and workflow automation results

| Severity | Effort to fix | Type | Target |
|:---:|:---:|:---:|:---:|
| **🟠 Medium** | 🟢 Low | Positioning | [Homepage](https://camunda.com/), [case-study index](https://camunda.com/case-studies/) and [facts file](https://camunda.com/llms.txt) |

**Description**

Under the homepage heading about moving AI from pilot to production, the Goldman Sachs tile led to the case-study index and its dedicated customer page described microservices automation. The Norfolk & Dedham case study presented AI as a future aim. The Intuit tile redirected to the customer listing.

The Harmoney case study gives decision time for the end-to-end origination flow and separately attributes a 20–30% reduction in drop-off among applicants who failed standard checks to BankBot. The facts file attributes the four-day-to-17-minute change to agentic orchestration. The case study gives no date for when decision time reached 17 minutes or a separate timing result for BankBot.

**Recommendations**

1. Label each result by the workflow or agent it measures. Use agent deployments with documented results under the AI-specific heading.
2. Link the Goldman Sachs and Intuit tiles to evidence for their respective claims. Use Harmoney’s separately scoped results in the case study, homepage and `llms.txt`.

### 4. Analyst recognition is cited differently across pages

| Severity | Effort to fix | Type | Target |
|:---:|:---:|:---:|:---:|
| **🟠 Medium** | 🟢 Low | Competitive framing | [Analyst page](https://camunda.com/what-analysts-say/), [homepage](https://camunda.com/), [About](https://camunda.com/about/) and [facts file](https://camunda.com/llms.txt) |

**Description**

Camunda’s analyst page cited a Visionary placement in Gartner’s 2026 Magic Quadrant for Business Orchestration and Automation Technologies, a Leader placement in Forrester’s Q3 2026 Wave for Adaptive Process Orchestration Software, and a Leader placement in the 2026 IDC MarketScape for Worldwide Agentic AI Platforms. The homepage gave a shortened Gartner citation, described Forrester recognition without its Leader placement and omitted IDC. The facts file’s key facts listed only IDC. About used a singular category-leadership claim without tying it to a named placement.

**Recommendations**

1. Carry the report name, year, placement and source link across the homepage, About page and `llms.txt`.
2. Use precise placement language for each report and review citation wording against the relevant analyst permissions.

### 5. AI documents leave feature-level processing locations unclear

| Severity | Effort to fix | Type | Target |
|:---:|:---:|:---:|:---:|
| **🟠 Medium** | 🟠 Medium | Procurement evidence | [Legal centre](https://legal.camunda.com/), [trust centre](https://trust.camunda.com/) and [Camunda-provided LLM docs](https://docs.camunda.io/docs/components/agentic-orchestration/camunda-provided-llm/) |

**Description**

Annex 2 of the reviewed DPA, version 2.7, lists AWS Bedrock for inference in the EU, OpenRouter for routing in various EU locations and Anthropic PBC for generative AI processing with a US data-hosting location. The terms for Camunda-provided LLM specify OpenRouter and EU processing. The product docs list Anthropic Claude models as choices. A model name alone does not establish who receives the data or where it is processed. The general AI usage terms leave out provider and location details, and the trust-centre sub-processor download requires access. Both AI amendments displayed an unfilled company-name field.

An enterprise privacy reviewer can see the providers in the DPA but has to ask which features use each provider and where the data is processed. The public documents do not establish whether a particular customer’s workflow sends personal data outside the EU.

**Recommendations**

1. Publish a table that maps each AI feature to its providers and processing locations. Link it from the DPA, AI terms, trust centre and product docs.
2. Populate the company-name field in the applicable agreement template.

### 6. The pricing comparison omits agentic capabilities and LLM costs

| Severity | Effort to fix | Type | Target |
|:---:|:---:|:---:|:---:|
| **🟠 Medium** | 🟢 Low | Commercial evaluation | [Pricing](https://camunda.com/pricing/) and [Camunda-provided LLM docs](https://docs.camunda.io/docs/components/agentic-orchestration/camunda-provided-llm/) |

**Description**

The pricing comparison covered 30 rows across Development, Production (Self-Managed) and SaaS. It gave no rows for AI agents, the AI Agent connector, ProcessOS, Camunda Hub, MCP, A2A, Copilot or the Camunda-provided LLM. The SaaS card referred generally to agentic process orchestration. Product docs describe different evaluation budgets for SaaS Trial and Enterprise and direct production users to a customer-managed model provider with its own billing and quotas.

A finance lead building a total-cost estimate has to leave the pricing page to learn where inference costs and quotas are managed.

**Recommendations**

1. Add the agentic capabilities to the plan comparison and identify which plans include each feature.
2. Explain the evaluation budget and customer-managed inference costs beside the grid, with a link to the setup docs.

### 7. Past event pages still invite registration

| Severity | Effort to fix | Type | Target |
|:---:|:---:|:---:|:---:|
| **🟢 Low** | 🟢 Low | Conversion path | [CamundaCon 2019](https://camunda.com/events/camundacon-2019/) and the event template |

**Description**

Of 587 event pages with a `startDate` in their markup, 531 had dates before the review and still carried registration text in the server HTML. The rendered CamundaCon 2019 page showed two registration buttons with `[object Object]` as their link value. That link value occurred on 32 event pages. Three rendered past-event pages lacked a past-event label and still used `EventScheduled` in structured data.

**Recommendations**

1. Show a past-event state after the event closes. Replace registration with recordings or other follow-up material when available.
2. Correct the registration link field and check that the rendered call to action and event metadata reflect the event’s dates.

### 8. Company pages have incomplete titles and some canonicals point elsewhere

| Severity | Effort to fix | Type | Target |
|:---:|:---:|:---:|:---:|
| **🟢 Low** | 🟢 Low | Machine readability | [About](https://camunda.com/about/), [Customers](https://camunda.com/about/customers/), [Press](https://camunda.com/about/press/) and the [Münchener Hyp case study](https://camunda.com/case-studies/munchener-hyp/) |

**Description**

Ten pages, including About, Customers and Press, used `| Camunda` as their title in both server HTML and the rendered page. The crawl found 715 of 2,732 live sitemap pages with no meta description. The Münchener Hyp case study named `/case-study/muenchenerhyp/` as its canonical, and that address redirected back to the live case study. The German BPMN reference page pointed canonically to `/resource/auto-draft/`. Eleven posts declared an off-site canonical, including Camunda’s Series B announcement, which pointed to a personal blog.

Generic titles give readers little context in search results or link previews. A canonical that redirects back or points elsewhere gives search systems conflicting or unexpected signals about the preferred source.

**Recommendations**

1. Give core pages descriptive titles and review the missing descriptions on key entry pages.
2. Resolve canonical and redirect conflicts, confirm that off-site canonicals are intentional, and add title and canonical checks to the release process.

## Consolidated Programme

| Workstream | Findings | Description |
|:--|:--|:--|
| Make customer claims traceable | 1, 2, 3 | Reconcile the figures and label the evidence by customer, workflow and measurement scope. Feed the same values into tiles, case studies and `llms.txt`. |
| Standardise analyst citations | 4 | Use the full report name, year, placement and source link across the public site. |
| Map AI data processing | 5 | Publish and cross-link the feature, provider and processing location for each AI capability. |
| Put agent capabilities and costs in pricing | 6 | Add plan-level feature rows and explain how evaluation budgets and production inference are handled. |
| Correct shared templates | 7, 8 | Fix past-event calls to action, missing title text and canonical targets. |

## Appendix A: Severity and Effort Definitions

Severity and effort follow [METHODOLOGY.md](./METHODOLOGY.md). Two findings are high impact, four medium and two low. Low effort covers copy, link or configuration changes generally measured in hours. Medium effort covers work generally measured in days, including a reusable claims or procurement reference.

## Appendix B: Sources

| Findings | Sources |
|:--|:--|
| 1 | [Homepage](https://camunda.com/), [facts file](https://camunda.com/llms.txt), [Harmoney case study](https://camunda.com/case-studies/harmoney/), [Halkbank case study](https://camunda.com/case-studies/halkbank-turkiye/) and [Atlassian article](https://camunda.com/blog/2023/01/atlassian-camunda-hyperautomation/) |
| 2 | [Homepage](https://camunda.com/), [platform overview](https://camunda.com/platform/), [Atlassian article](https://camunda.com/blog/2023/01/atlassian-camunda-hyperautomation/) and [sitemap](https://camunda.com/sitemap.xml) |
| 3 | [Homepage](https://camunda.com/), [case-study index](https://camunda.com/case-studies/), [Goldman Sachs customer page](https://camunda.com/about/customers/goldman-sachs/), [Norfolk & Dedham case study](https://camunda.com/case-studies/norfolk-and-dedham-group/), [customer listing](https://camunda.com/about/customers/), [Harmoney case study](https://camunda.com/case-studies/harmoney/) and [facts file](https://camunda.com/llms.txt) |
| 4 | [Analyst page](https://camunda.com/what-analysts-say/), [homepage](https://camunda.com/), [About](https://camunda.com/about/) and [facts file](https://camunda.com/llms.txt) |
| 5 | [Legal centre and AI terms](https://legal.camunda.com/), [DPA v2.7, Annex 2](https://camunda.pactsafe.io/versions/6acfb411f56bc711e0a6b7b4.pdf), [Camunda-provided LLM docs](https://docs.camunda.io/docs/components/agentic-orchestration/camunda-provided-llm/) and [trust centre](https://trust.camunda.com/) |
| 6 | [Pricing comparison](https://camunda.com/pricing/) and [Camunda-provided LLM docs](https://docs.camunda.io/docs/components/agentic-orchestration/camunda-provided-llm/) |
| 7 | [CamundaCon 2019](https://camunda.com/events/camundacon-2019/) and [sitemap](https://camunda.com/sitemap.xml) |
| 8 | [About](https://camunda.com/about/), [Customers](https://camunda.com/about/customers/), [Press](https://camunda.com/about/press/), [Münchener Hyp case study](https://camunda.com/case-studies/munchener-hyp/), [German BPMN reference](https://camunda.com/resource/bpmn-spickzettel/) and [Series B announcement](https://camunda.com/blog/2021/03/camunda-closes-100-million-series-b-funding-round-to-automate-any-process-anywhere/) |

## Appendix C: Confidence and Limitations

The observations describe public copy, links, markup and documents checked on 22 November 2026. The review checked arithmetic against the published inputs. Customer outcomes, deployed configurations, contract terms for individual customers and effects on conversion require separate evidence.

The review browser was geolocated to the US. EU consent behaviour, gated trust-centre documents, forms and analyst citation policies were outside the verified scope. The documentation review used the site’s machine-readable files and a rendered product documentation page. Legal compliance was outside scope.

The corrections process is documented in [METHODOLOGY.md](./METHODOLOGY.md).
