# Backend Engineer Job Market 2026-12-15: Go · Spring Boot · Quarkus · Kafka · RabbitMQ

**Date:** 15 Dec 2026
**Purpose:** Backend-only market facts for Go, Spring Boot, Quarkus, Kafka and RabbitMQ roles, with extra attention to transaction and messaging skills.
**Coverage:** weekly **Backend Engineer** report. Job-alert window **9 – 15 Dec 2026** (alerts up to 8 Dec were counted in the previous report, so there is no overlap); fresh postings sampled from **9 – 15 Dec 2026**; index data as of **9 – 15 Dec 2026**.
**Builds on:** [backend-job-market-2026-12-08.md](backend-job-market-2026-12-08.md) (previous weekly report) and [backend-job-market-2026-10-30.md](backend-job-market-2026-10-30.md) (series baseline). Backend figures from the older combined reports remain in the baseline's [Earlier data](backend-job-market-2026-10-30.md#earlier-data-21-oct-and-28-oct).

> **How to read the numbers**
> - **Skillenai** = a job-posting index (90-day rolling windows; Backend Engineer page "as of 10 Dec 2026"). It shows how often a skill shows up in postings, not total hiring. Skill pages refresh on different days (Spring Boot and RabbitMQ 9 Dec; event-driven architecture 10 Dec; Quarkus 13 Dec; Go and microservices 14 Dec; Kafka 15 Dec). **New this week:** Spring Boot and event-driven architecture also stopped publishing a demand-share change ("comparable posting coverage is insufficient"), so **no tracked backend skill has a published share change**. Only raw 90-day counts are compared.
> - **The Backend Engineer page refreshed on 10 Dec, two days after the 8 Dec read**, so its share moves cover a short gap and are mostly rounding.
> - **freehire** = a posting aggregator that splits Backend by seniority (updated 15 Dec 2026). It counts a skill if it appears *anywhere* in a posting, including as a nice-to-have, so its percentages are a ceiling.
> - **ITviec counts: refreshed this week** (read 15 Dec 2026), compared against the 8 Dec read.
> - **LinkedIn search snapshot:** not repeated this week. The 13 Nov snapshot (47 cards) stays the latest LinkedIn work-model read.
> - **Fresh-postings sample** = 18 public backend postings first posted **9 – 15 Dec 2026**, found by web search for remote Go / Spring Boot / Quarkus / Kafka / RabbitMQ roles. **This is a small, search-biased sample (n=18), not a census.** All allow remote work because the searches asked for remote (16 fully remote, 2 "in-office or remote"), so it says nothing about the remote share of the market. Excluded: postings first seen before 9 Dec (including re-dated aggregator copies), postings with no publish date, and mass re-published job-board entries whose first date cannot be confirmed.
> - **Job-alert sample** = aggregate counts from a sample of job-alert emails, mostly job titles. No personal data, recruiter names or contacts are included.
> - **Hiring companies** = each employer in the job-alert sample and the fresh sample, classified from its own website or LinkedIn company page (or, where noted, the company's own words in its posting).
> - Anything marked **(est.)** is an estimate or conversion made for this report. VND→USD uses about **26,000 VND/USD** and EUR→USD is not converted; both are approximate.

---

## Top skills at a glance (15 Dec 2026)

**Backend — learn these first**

1. **Java + Spring Boot** for Vietnam and fintech — Java **27.4%** of Backend Engineer postings, unchanged ([Skillenai Backend](https://skillenai.com/data/role/backend-engineer)); Spring Boot **6,802** postings across all roles, up from 6,737 (share change no longer published) ([Skillenai Spring Boot](https://skillenai.com/data/skill/spring-boot)); java **51%** of junior and **52%** of middle Backend postings on freehire; Java named in **6 of 18** fresh postings, Spring / Spring Boot in **3 of 18**, Quarkus in **2 of 18**. ITviec "java" tag **78** (was 85).
2. **REST API design** — api **51%** of junior and **69%** of middle Backend postings, rest **35% / 40%** ([freehire junior](https://freehire.me/insights/roles/backend/junior), [freehire middle](https://freehire.me/insights/roles/backend/middle)); REST, gRPC, GraphQL or OpenAPI named in **10 of 18** fresh postings.
3. **A message broker, Kafka first** — Kafka **19.3%** of Backend Engineer postings (was 19.2%); in the fresh sample **14 of 18** name a broker or queue: **Kafka 13, RabbitMQ 4** (counting "or similar" options and nice-to-haves). **Kafka entered freehire's junior Backend top 40 for the first time (6%)** and rose to 14% of middle postings. **3 of 18** spell out idempotency, retries or duplicate requests.
4. **PostgreSQL + SQL** — PostgreSQL **25.8%** of Backend Engineer postings (was 25.7%); **9 of 18** fresh postings name a relational database, **5 of 18** PostgreSQL by name.
5. **Distributed systems / microservices + Kubernetes** — Kubernetes **32.7%**, distributed systems **25.2%**, microservices **19.7%** of Backend Engineer postings; Kubernetes (incl. EKS) named in **8 of 18** fresh postings (2 as nice-to-have or preferred); distributed systems named in **7 of 18**.

*Python (37.3%), AWS (34.5%) and Go (28.4%) remain higher in the global Backend Engineer list. Go leads Java by 1.0 point (unchanged), and Go is named in 10 of 18 fresh postings this week. They matter for the global remote market; the order above weights Vietnam and the Java/Spring stack.*

---

## What changed this week (8 Dec → 15 Dec 2026)

**Job-alert sample: 14 alerts.** A sample of 14 job-alert emails dated 9 – 15 Dec was counted. **4 were backend-relevant** (two digests from a remote Java backend search set to Ho Chi Minh City, one recommendation digest built from a remote Go + Kafka backend search, and one recommendation digest that carried a backend architect card). The other 10 were QA/test, industrial automation or business-analyst alerts. All were automated digests; none came from a named recruiter, and none of the backend-relevant alerts stated a salary range.

**The five changes worth acting on**

| # | Change | 8 Dec | 15 Dec | Read |
|---|---|---|---|---|
| 1 | **Skillenai now publishes no share change for any tracked backend skill; raw counts split** | Spring Boot +3.2%, EDA +24.1%; others not published | **None published** (Spring Boot and EDA withdrawn too) | Raw 90-day counts **fell** for Kafka 10,496 → **10,054**, Go 19,795 → **19,090**, microservices 13,977 → **13,502** and Quarkus 249 → **246**, and **rose** for Spring Boot 6,737 → **6,802**, RabbitMQ 2,204 → **2,218** and EDA 4,619 → **4,752**. The Backend Engineer title count also fell, 3,198 → **3,139**. This is the first week of falling counts in the series; counts move with index coverage and the windows overlap by most of 90 days, so read it as a year-end dip, not a trend. |
| 2 | **Job-alert sample: product companies replace outsourcing firms as the main poster; Go appears in alert titles for the first time** | 7 of 18 alerts backend-relevant; outsourcing 6 of 12 cards; product 2 of 12; Go in 0 titles | **4 of 14 (29%)**; product **5 of 11 cards (45%)**; outsourcing **2 of 11**; **Go in 2 titles** | The Go titles ("Senior Golang/Java Back End Developer", "Software Engineer (Infrastructure & Platform & Golang)") come from a digest built on a Go + Kafka search, so this is a change in which digests arrived, not proof of a local Go surge. Kafka, RabbitMQ and Quarkus still never appear in alert titles. |
| 3 | **Fresh sample: staffing firms lead, and pay is stated far more often** | Staffing 2 of 14; pay stated 1 of 14; broker in 12 of 14 (Kafka 9, RabbitMQ 3); Go 5; Quarkus 1 | **Staffing 7 of 18**; **pay stated 6 of 18**; broker in **14 of 18 (Kafka 13, RabbitMQ 4)**; **Go 10**; **Quarkus 2** | Recruiter postings tend to print a range, which explains the pay change (all 6 stated ranges come from staffing firms or a job board). Go rose from 5 to 10, partly because more searches surfaced Go roles. All four RabbitMQ postings are Python, TypeScript or PHP, none Java or Go (as last week, when all three were .NET or Node.js). |
| 4 | **freehire: Kafka reaches the junior Backend list; middle distributed systems up** | Junior: kafka not in top 40; middle: kafka 13%, distributed systems 16%, observability 19%, kubernetes 19% | Junior: **kafka 6%**; middle: **kafka 14%**, **distributed systems 18%**, **observability 20%**, **kubernetes 20%** | First time Kafka shows in the junior top 40 in this series. Junior open roles still grew the least (30-day growth +695, was +935). |
| 5 | **Vietnam: ITviec tags shrank again; one Vietnam-remote Go role with a stated net salary** | java 85, backend developer 61, spring boot 35, golang 21, microservices 23, kafka 18 | java **78**, backend developer **53**, spring boot **34**, golang **20**, microservices **23**, kafka **15** | 0 remote on kafka, golang and spring boot first pages for the **sixth read running**. Banks (including one digital bank) post 6 of the 15 kafka-tag cards. In the fresh sample, a remote job board listed a senior Go role for Vietnam at **VND 50,000,000/month net** (≈$1,920, est.). |

**Backend skill shares, 8 Dec → 15 Dec** (Skillenai, Backend Engineer; 3,198 → **3,139** postings; page refreshed 10 Dec, so treat moves under 0.5 points as rounding):

| Skill | 8 Dec | 15 Dec | Skill | 8 Dec | 15 Dec |
|---|---|---|---|---|---|
| Python | 37.2% | 37.3% | TypeScript | 19.6% | 19.7% |
| AWS | 34.4% | 34.5% | Microservices | 19.6% | 19.7% |
| Kubernetes | 32.5% | 32.7% | Kafka | 19.2% | 19.3% |
| Go | 28.4% | 28.4% | SQL | 18.0% | 18.2% |
| Java | 27.4% | 27.4% | Redis | 15.7% | 15.6% |
| PostgreSQL | 25.7% | 25.8% | Observability | 15.3% | **not in top 15** |
| Distributed systems | 25.3% | 25.2% | **Node.js** | not in top 15 | **15.5%** |
| CI/CD | 24.2% | 24.2% | Docker | 23.4% | 23.4% |

No skill moved more than 0.2 points. **Node.js replaced observability** in the top 15 (observability was 15.3% on 8 Dec; Node.js now 15.5%).

**Messaging and stacks, all roles (Skillenai 90-day totals).** Totals move partly because the index changes; no page publishes a share change this week:

| Signal | 8 Dec | 15 Dec | Share change (latest page) |
|---|---|---|---|
| Kafka postings | 10,496 | **10,054** (15 Dec page) | not published |
| RabbitMQ postings | 2,204 (3 Dec page) | **2,218** (9 Dec page) | not published |
| Event-driven architecture | 4,619 (2 Dec page) | **4,752** (10 Dec page) | **not published** (was +24.1%) |
| Microservices | 13,977 | **13,502** (14 Dec page) | not published |
| Go | 19,795 | **19,090** (14 Dec page) | not published |
| Spring Boot | 6,737 (3 Dec page) | **6,802** (9 Dec page) | **not published** (was +3.2%) |
| Quarkus | 249 (6 Dec page) | **246** (13 Dec page) | not published |

**freehire Middle Backend, 8 Dec → 15 Dec** (4,844 → **5,016** postings listing skills): kafka 13% → **14%**, rabbitmq not in top 40 (unchanged), event-driven 12% → 12%, microservices 31% → 31%, spring 32% → 32%, java 52% → 52%, postgresql 22% → **23%**, kubernetes 19% → **20%**, ci-cd 32% → 32%, observability 19% → **20%**, distributed systems 16% → **18%**, redis 9% → 9%, api 69% → 69%, cloud 38% → **39%**, ai 24% → **26%**.

**Job-alert sample (aggregate, 9 – 15 Dec):**
- **4 of 14 alerts (29%) were backend-relevant** (was 39%). They carried **11 backend or backend-adjacent title cards from 11 employers**. One card (an HR/payroll software company's "Intermediate Backend Engineer (Remote, Vietnam)") was already counted last week, so **new openings are 10**.
- Titles (aggregate): JavaEE Developer (EJB, English), Senior Backend / Full-stack Engineer (AI-product), Backend Engineer, Senior Golang/Java Back End Developer, Senior Backend Software Engineer II, Software Engineer (Infrastructure & Platform & Golang), Senior Backend Engineer (TypeScript/Python/C#) - Remote, [HN/HCM/Hybrid] Senior/Principal Backend Engineer, [Australian Bank] Middle Backend Engineer, Solution Architect - Back End (Authentication & Payments), plus the repeated Intermediate Backend Engineer (Remote, Vietnam).
- **Seniority in the 11 cards:** 5 senior (one senior/principal), 2 middle (one repeat), 1 architect, 3 unstated. Last week: 4 senior, 2 middle, 1 middle-to-senior, 1 junior-to-middle, 2 lead, 2 unstated of 12.
- **Remote: 2 titles** explicitly remote (a remote engineering network's "Senior Backend Engineer (TypeScript/Python/C#) - Remote" and the repeated "Remote, Vietnam" card); 1 title explicitly hybrid. Last week 3 remote.
- **Go: 2 titles** (first time in any backend report). **Java: 2 titles** (was 7 of 12 cards). **Kafka, RabbitMQ and Quarkus: zero hits in alert titles.** Domain words in titles: "Australian Bank", "Authentication & Payments", "AI-product".
- **No salary ranges were stated in any backend-relevant alert.**
- **Who posts:** product **5 of 11 cards**, outsourcing 2, consultancy 1, staffing 1, other (a logistics company) 1, unclear 1 (see Hiring companies below).

---

## Hiring companies (job-alert sample 9 – 15 Dec, and fresh-postings sample)

Each company is classified from its own website or its LinkedIn company page (or, where noted, the company's own words in its posting). "–" means the source does not state it. Types: **product** company; **consultancy or agency**; **outsourcing or offshore service**; **staffing or recruiter** posting for an unnamed client; **other** (bank, insurer, retailer, logistics, job board, in-house IT); **unclear** where sources are missing or conflict.

| Company | Sample | Type | Industry | Size | HQ | Roles posted (backend cards / postings) | Source |
|---|---|---|---|---|---|---|---|
| LINE VIETNAM (LY Corporation group) | Alerts | Product company (LINE messaging and related services) | Consumer internet | – | – (Japan, LY Corporation) | Backend Engineer | [LY Corporation](https://www.lycorp.co.jp/en/), [LINE Plus](https://linecorp.com/en/) |
| Axon | Alerts | Product company (public-safety technology: TASER devices, body cameras, cloud evidence software) | Public-safety technology | – (public company) | – (US) | Senior Backend Software Engineer II | [LinkedIn](https://linkedin.com/company/axon-protect-life) |
| GeoComply | Alerts | Product company (geolocation compliance, KYC and anti-fraud) | Compliance / anti-fraud software | – (2+ billion transactions a month, own site) | Canada (Vancouver, own site) | Software Engineer (Infrastructure & Platform & Golang) | [site](https://www.geocomply.com/) |
| ANDPAD VietNam | Alerts | Product company (construction-site management service "ANDPAD") | Construction SaaS | – | Japan (ANDPAD Inc.) | [HN/HCM/Hybrid] Senior/Principal Backend Engineer | [site](https://andpad.co.jp/) |
| Employment Hero | Alerts | Product company (HR, payroll and hiring platform) | HR / payroll software | – | – | Intermediate Backend Engineer (Remote, Vietnam) (repeat from last week) | [about](https://www.employmenthero.com/about-us/) |
| HCLTech Vietnam | Alerts | Outsourcing or offshore service ("global technology company" delivering for clients; the card names an Australian bank client) | IT services | – | – | [Australian Bank] Middle Backend Engineer | [about](https://www.hcltech.com/about-us) |
| Xenia Tech (now Miyagami) | Alerts | Outsourcing or offshore service ("Dedicated Development Teams in Vietnam") | Custom software | – | Vietnam | Senior Backend / Full-stack Engineer (AI-product) | [about](https://xenia.tech/about) |
| CBTW APAC | Alerts | Consultancy or agency ("global technology solutions partner" that designs, builds and operates systems for clients) | Technology consulting | 2,500+ experts, 21 countries (own site) | – | Solution Architect - Back End (Authentication & Payments) | [about](https://cbtw.tech/about) |
| Kake | Alerts | Staffing or recruiter (fully remote contractors placed with client "Partners"; client not named) | Remote engineering talent network | – (30+ countries, own FAQ) | – | Senior Backend Engineer (TypeScript/Python/C#) - Remote | [FAQ](https://kake.co/faq) |
| CEVA Logistics | Alerts | Other (third-party logistics company, part of CMA CGM; in-house IT) | Logistics | – | France (Marseille) | JavaEE Developer (EJB, English) | [facts and figures](https://www.cevalogistics.com/en/who-we-are/about-ceva-logistics/facts-and-figures) |
| "IT Software Development" (as shown on the card) | Alerts | Unclear (the card shows a category name, not an employer) | – | – | – | Senior Golang/Java Back End Developer | – |
| Solidgate | Fresh #10 | Product company (payment orchestration platform) | Payments | 170 employees (Built In profile) | Cyprus (Nicosia, Built In profile) | Lead Backend Engineer (Card Integrations) | [site](https://solidgate.com/) |
| Telnyx | Fresh #11 | Product company (licensed carrier and communications / AI voice infrastructure) | Communications platform | 280 employees (Built In profile) | US (Austin, Built In profile) | Software Engineer, Python (Messaging) | [site](https://www.telnyx.com/) |
| CloudLinux (Imunify360) | Fresh #14 | Product company (operating layer and security suite for hosting providers) | Hosting software / security | – | – | Server Backend Developer for Imunify360 | [site](https://www.cloudlinux.com/) |
| Confluent | Fresh #15 | Product company (data streaming platform built on Apache Kafka) | Data infrastructure | – | – (US) | Software Engineer – Backend (New Grad) | [about](https://www.confluent.io/about/) |
| Xebia | Fresh #9 | Consultancy or agency ("AI-first consulting, software engineering, and training company") | Technology consulting | 5,000 professionals in 17 countries (per its posting) | – | Software Engineer (Scala & Go) | [about](https://www.xebia.com/about-us/) |
| ImagineX Consulting | Fresh #13 | Consultancy or agency (builds software for enterprise clients with forward-deployed teams) | Software engineering services | – | – (US) | PHP Software Engineer (Amazon MQ & STOMP) (6-month contract) | [site](https://www.imaginexconsulting.com/) |
| Agilesoft SpA | Fresh #5 | Consultancy or agency ("Consultora de TI"; custom software, support and IT outsourcing) | IT consulting | – | Chile (teams in Chile and the Dominican Republic) | Desarrollador/a Java Quarkus | [site](https://www.agilesoft.cl/es/), [Get on Board](https://www.getonbrd.com/companies/agilesoft-spa-cl) |
| Software Mind | Fresh #6 | Outsourcing or offshore service ("software house that provides software development services"; "project ramp-up services", per its posting) | Software development services | – | – | Software Engineer - Go (Mid Level) (6-month project) | [site](https://softwaremind.com/) |
| Gain America | Fresh #1 | Staffing or recruiter ("technology staffing partner"; client named only after mutual fit) | IT staffing | – | – (US) | Java / Spring Boot Engineer (contract / contract-to-hire) | [posting](https://gainam.com/java-spring-boot-engineer-remote-us) |
| EPSoft | Fresh #2 | Staffing or recruiter (IT staffing service; the posting is a contract for unnamed "enterprise clients"; the company also sells an automation platform) | IT staffing / automation software | – | – | Sr. Java Developer (Spring Boot, Kafka & Microservices) (contract) | [IT staffing](https://www.epsoftinc.com/it-staffing/) |
| HireNetworks | Fresh #4 | Staffing or recruiter (recruiting and staffing firm; client is a healthcare-technology startup, not named) | Recruiting | – | US (Raleigh-Durham, own site) | Software Engineer - Java / Quarkus | [about](https://hirenetworks.com/what-we-do) |
| Satoshi Solutions | Fresh #7 | Staffing or recruiter (blockchain and Web3 recruitment agency; client not named) | Recruiting (Web3) | – | – (Dubai, per its LinkedIn listing) | Golang Developer | [LinkedIn](https://linkedin.com/company/satoshisolutionsltd), [careers](https://www.careers-page.com/satoshi-solutions) |
| JR Spain (for an unnamed "AI scale-up") | Fresh #8 | Staffing or recruiter ("We're partnered with a fast-growing AI scale-up"; client not named) | Recruiting | – | – (Spain) | Backend Engineer, Go / AWS / Kafka | [posting](https://www.eurojobs.com/jobs/41699519/job-41699519) |
| Big Wave Digital | Fresh #12 | Staffing or recruiter ("confidential search handled by Big Wave Digital"; client not named) | Recruiting | – | – | Senior Software Engineer — TypeScript & Node · Distributed Messaging (Kafka / RabbitMQ) | [posting](https://remotenex.us/remote-jobs/senior-software-engineer-typescript-node-distributed-messaging-kafka-rabbitmq-ai-coding-ag) |
| Supersourcing | Fresh #18 | Staffing or recruiter ("IT staffing, RPO and GCC setup for global companies") | IT staffing | – | – (India) | GoLang Developer | [site](https://supersourcing.com/) |
| ViecRemote (employer not named) | Fresh #17 | Other (remote job board relaying a role; underlying employer not named) | Job board | – | – (Vietnam) | Senior Backend Engineer (Golang) | [site](https://viecremote.com/), [post](https://www.linkedin.com/posts/viecremote_viecremote-remotejobs-golang-activity-7536286061539512320-sPXb) |
| Employer not named (via remotenex) | Fresh #3 | Unclear (aggregator copy names no employer; banking client) | – | – | – | Senior Backend Java Developer (12 months) | [posting](https://remotenex.us/remote-jobs/senior-backend-java-developer-1) |
| Employer not named (via Taskbyte) | Fresh #16 | Unclear (aggregator copy names no employer; teams named "Transfers" and "AML") | – (fintech, per team names) | – | – (hubs in Serbia, Georgia, Kazakhstan) | Software Engineer - Golang Junior / Junior+ | [posting](https://taskbyte.is-great.net/remote-jobs/software-engineer-golang-junior-junior?i=1) |

**Split by type (29 employers):** product **9 (31%)** · staffing or recruiter **8 (28%)** · consultancy or agency **4 (14%)** · outsourcing or offshore **3 (10%)** · unclear **3 (10%)** · other **2 (7%)**.
- *Job-alert sample (11 employers, 11 cards):* product **5** employers / **5 cards (45%)** · outsourcing 2 / 2 · consultancy 1 / 1 · staffing 1 / 1 · other 1 / 1 · unclear 1 / 1.
- *Fresh sample (18 postings):* staffing **7** · product 4 · consultancy 3 · unclear 2 · outsourcing 1 · other 1.

**Week over week (vs [8 Dec](backend-job-market-2026-12-08.md), 21 employers):** product **33% → 31%** · staffing or recruiter **10% → 28%** · consultancy **19% → 14%** · outsourcing or offshore **19% → 10%** · unclear 14% → 10% · other 5% → 7%. In the job-alert sample, outsourcing's share of backend cards fell from **50% (6 of 12) to 18% (2 of 11)**, and product companies rose from 2 of 12 to **5 of 11** cards.

**Read:** with two small samples, the split swings with whichever digests and searches came up, so treat it as descriptive, not a market share. This week the Ho Chi Minh City alerts carried mostly product companies (messaging, public safety, compliance, construction SaaS, HR software) instead of last week's outsourcing firms. In the remote fresh sample, staffing firms became the largest group (7 of 18): US contract roles for Java/Spring Boot and Quarkus, recruiter roles for unnamed Go clients, and a confidential TypeScript/messaging search. Product companies in the fresh sample are payments, communications, hosting software and data streaming. Two fresh-sample employers and one alert employer are marked unclear rather than guessed.

---

## 0. Bottom line

1. **The index no longer publishes any backend share change.** Spring Boot and event-driven architecture joined the others ("comparable posting coverage is insufficient"). Raw 90-day counts fell for Kafka, Go, microservices and Quarkus and rose for Spring Boot, RabbitMQ and EDA; the Backend Engineer title count fell to 3,139.
2. **Spring Boot remains the stack to lead with in Vietnam; Go stays slightly ahead globally.** Java and Spring Boot dominate the ITviec kafka tag (bank and fintech cards), although the "java" tag fell to 78. Go leads Java 28.4% vs 27.4% in the Backend Engineer list (gap 1.0 point, unchanged) and appears in 10 of 18 fresh postings.
3. **Kafka is the broker in this week's postings, and it reached junior lists.** **14 of 18** fresh postings name a broker or queue (Kafka 13, RabbitMQ 4). Kafka entered freehire's junior Backend top 40 (6%). **3 of 18** ask for idempotency, retries or handling duplicate requests in plain words.
4. **Vietnam: local tags shrank again and stay office-first.** ITviec backend tags fell (backend developer 61 → 53, kafka 18 → 15). 0 remote on kafka, golang and spring boot first pages for the sixth read running. Fresh postings explicitly for Vietnam-based engineers: **1 of 18** (a senior Go role via a remote job board); 2 more say "worldwide" or "global".
5. **Pay: stated much more often, mostly by recruiters.** **6 of 18** fresh postings stated pay (was 1 of 14): four US/global annual ranges, one euro range and **VND 50,000,000/month net** for the Vietnam Go role. No backend alert stated a salary.

---

## 1. Most-demanded skills, with frequency signals

### A. Global: Skillenai, "Backend Engineer" title, 3,139 postings, 90 days to 10 Dec 2026
([source](https://skillenai.com/data/role/backend-engineer))

| Skill | Postings | Share | Skill | Postings | Share |
|---|---|---|---|---|---|
| Python | 1,172 | 37.3% | TypeScript | 619 | 19.7% |
| AWS | 1,082 | 34.5% | **Microservices** | **618** | **19.7%** |
| Kubernetes | 1,026 | 32.7% | **Kafka** | **606** | **19.3%** |
| **Go** | **890** | **28.4%** | SQL | 570 | 18.2% |
| **Java** | **861** | **27.4%** | Redis | 490 | 15.6% |
| PostgreSQL | 809 | 25.8% | Node.js | 487 | 15.5% |
| **Distributed systems** | **792** | **25.2%** | | | |
| CI/CD | 759 | 24.2% | | | |
| Docker | 733 | 23.4% | | | |

- **Demand share change:** still not published on the Backend Engineer page (insufficient comparable coverage).
- **Top posters:** GitLab 157, Grafana Labs 73, CLERA 59, Wise 45, Stripe 43, Vinted 39, Spotify 31, Binance 28, Xsolla 23, M-KOPA 20. M-KOPA replaced Verkada in the top 10; the top two are unchanged.
- **Top metros:** Berlin 3.8%, London 3.7%, New York City 3.1%, San Francisco 3.1%, Tel Aviv 1.5%, Bengaluru 1.5%, Paris 0.9%, Amsterdam 0.8%, Oslo 0.8%.

### B. By seniority: freehire, open Backend postings, updated 15 Dec 2026

| Level | Open postings | Skill leaders |
|---|---|---|
| **Junior** | **4,309** (3,937 list skills) | **java 51%**, api 51%, python 41%, rest 35%, sql 31%, git 28%, mysql 25%, php 18%, **spring 18%**, **microservices 18%**, nodejs 17%, cloud 17%, agile 17%, docker 17%, postgresql 15%, ci-cd 15%, mongodb 14%, csharp 14%, ai 13%, aws 11%, kubernetes 11%, redis 7%, unit-testing 7%, **kafka 6%** (new in top 40) |
| **Middle** | **5,161** (5,016 list skills) | api 69%, **java 52%**, rest 40%, cloud 39%, aws 35%, ci-cd 32%, **spring 32%**, **microservices 31%**, ai 26%, docker 26%, sql 26%, git 26%, postgresql 23%, **observability 20%**, python 20%, **kubernetes 20%**, **distributed systems 18%**, mysql 17%, azure 17%, mongodb 16%, nodejs 14%, **kafka 14%**, kotlin 14%, **event-driven 12%**, unit-testing 12%, graphql 10%, **redis 9%** (rabbitmq not in top 40) |

([freehire junior](https://freehire.me/insights/roles/backend/junior), [freehire middle](https://freehire.me/insights/roles/backend/middle), [freehire seniority split](https://freehire.me/insights/roles/backend))

- **The junior-to-middle jump:** Kubernetes **11% → 20%**, microservices **18% → 31%**, CI/CD **15% → 32%**, AWS **11% → 35%**, Kafka **6% → 14%**, observability **not in junior top 40 → 20%**, Spring **18% → 32%**. Same pattern as the last five reports, except Kafka now shows at junior level.
- **Seniority census, 15 Dec:** 47,374 open Backend roles (was 46,677) — Senior 55,742, Lead 6,587, **Middle 5,161**, **Junior 4,309**, Staff 3,015, Intern 2,015, Principal 761, C-level 178 (levels sum above the total, as published). 30-day growth: Senior **+13,846**, Middle **+1,551**, Lead +1,086, Staff +992, **Junior +695**; every level positive, but junior growth slowed again (+935 last week).
- **Competition and speed:** median time a Backend posting stays open **22 days** (unchanged), **28,471** new postings in the last 30 days (was 27,207), and **4.7** page views per open posting a month (was 5).

### C. Fresh postings sample: 18 remote backend postings, 9 – 15 Dec 2026

*Small, search-biased sample (n=18). Use it for what employers write in backend postings right now, not for market shares. Seven of 18 are senior and one is lead (was 6 of 14 senior or above); seven are mid-level; two are junior.*

| # | Role (employer) | Posted | Level | Where | Stack named | Pay stated |
|---|---|---|---|---|---|---|
| 1 | [Java / Spring Boot Engineer (Gain America)](https://gainam.com/java-spring-boot-engineer-remote-us) | 11 Dec | Senior (5+ yr) | Remote, US; contract / contract-to-hire | Java, **Spring Boot**, microservices, AWS, **Kafka** or comparable streaming, REST, containers, observability; financial services clients | **USD 114,400** (per listing) |
| 2 | [Sr. Java Developer – Spring Boot, Kafka & Microservices (EPSoft, via JobLeads)](https://www.jobleads.com/us/job/sr-java-developer-spring-boot-kafka-microservices-epsoft-remote--united-states--e7ebe8a79b657ab22767880dca7853f9c) | 12 Dec | Senior (5+ yr) | Remote, US; contract | Java 8+/17, **Spring Boot**, Spring Cloud, **Kafka** and Kafka Streams, Oracle, SQL Server, NoSQL, REST, microservices, distributed systems | **USD 83,000–165,000** (aggregator listing) |
| 3 | [Senior Backend Java Developer (employer not named, via remotenex)](https://remotenex.us/remote-jobs/senior-backend-java-developer-1) | 15 Dec | Senior (7+ yr) | Remote (location not stated); 12 months | Java, **Spring Boot**, REST, microservices, **Kafka**, event-driven, AWS, SQL, Git, CI/CD, distributed systems, concurrency; preferred Docker, Kubernetes, Terraform, CloudWatch/Splunk/Datadog/Grafana; banking domain | No |
| 4 | [Software Engineer – Java / Quarkus (HireNetworks, via Remotevital)](https://remotevital.unaux.com/remote-jobs/remote-software-engineer-java-quarkus?i=1) | 13 Dec | Mid (3–5+ yr) | Remote, US (Pacific/Mountain preferred) | Java, **Quarkus**, GCP, microservices, incident response, CI/CD test integration, AI tools (Gemini, ChatGPT) | No (equity mentioned) |
| 5 | [Desarrollador/a Java Quarkus (Agilesoft SpA, via ApplyChill)](https://applychill.com/jobs/desarrollador-a-java-quarkus-agilesoft-spa-lncgmhhj) | ~12 Dec ("open 3d") | Mid (3+ yr) | Remote (listed as worldwide; benefits are Dominican Republic) | Java 17+, **Quarkus** / Jakarta EE, REST, OpenAPI, **IBM MQ**, **Kafka**, SOAP, SQL, Docker, Kubernetes/OpenShift, Maven, SonarQube; migrating IBM ACE integrations to microservices | No |
| 6 | [Software Engineer – Go, Mid Level (Software Mind, via JobFlurry)](https://jobflurry.com/us/job/software-engineer-go-mid-level-fully-remote-a563fe455f723bbd/) | ~12 Dec ("3 days ago") | Mid (3+ yr, 2+ Go) | Remote (UTC+4 overlap); 6-month project | **Go**, **Kafka** producers/consumers for an event hub, REST/gRPC, Docker, CI/CD, Google Cloud, PostgreSQL, Redis, metrics/logs/dashboards; nice: Kubernetes, Terraform, Datadog | No |
| 7 | [Golang Developer (Satoshi Solutions, via RocketHunt)](https://rockethunt.ai/en/vacancies/f1f4924c-c1f4-4b43-b44d-4a93b7f2bc56) | 15 Dec | Middle (2+ yr) | Remote, global | **Go**, distributed systems, microservices, APIs; nice: KV storage, time-series databases, AWS, blockchain | **USD 65,000–150,000 + bonus** |
| 8 | [Backend Engineer – Go, AWS, Kafka (JR Spain for an AI scale-up, via Eurojobs)](https://www.eurojobs.com/jobs/41699519/job-41699519) | 9 Dec | Unstated | Remote, Spain / Europe | **Go** or Python, **Kafka**, event-driven microservices, SQL and NoSQL, Docker, Kubernetes, GitHub Actions CI/CD, observability, LLM integration | **EUR 65,000–95,000** + share options |
| 9 | [Software Engineer – Scala & Go (Xebia, via Built In)](https://builtin.com/job/software-engineer-scala-go/13328673) | 14 Dec ("yesterday") | Senior (5+ yr) | Remote, EU (work permit required) | Scala, **Go**, REST, **Kafka**, event-driven, AWS S3 and EKS, CI/CD, testing, distributed systems, Akka, Elasticsearch, Jenkins, New Relic; AI assistants (Claude Code, Copilot, Cursor) | No |
| 10 | [Lead Backend Engineer – Card Integrations (Solidgate, via Built In)](https://builtin.com/job/lead-backend-engineer-card-integrations/13206843) | 12 Dec ("3 days ago") | Lead (5+ yr) | In-office or remote (30 locations) | Distributed systems, **"idempotency, retry mechanisms, and data consistency"**, message brokers; nice: **Go**, PostgreSQL, **Kafka**, AWS SQS, Protobuf; automated CI/CD, metrics, alerts | No |
| 11 | [Software Engineer, Python – Messaging (Telnyx, via Built In)](https://builtin.com/job/software-engineer-python-messaging/13120841) | ~9 Dec ("yesterday" on a 10 Dec copy) | Mid (3+ yr) | In-office or remote (3 locations) | Python, FastAPI, asyncio, PostgreSQL, Redis, ClickHouse, **Kafka and RabbitMQ** (bonus), Kubernetes, Docker, Prometheus/Grafana; **"timeouts, retries and duplicate requests"**; tests, CI/CD, on-call; AI coding agents | No |
| 12 | [Senior Software Engineer — TypeScript & Node, Distributed Messaging (Big Wave Digital, via remotenex)](https://remotenex.us/remote-jobs/senior-software-engineer-typescript-node-distributed-messaging-kafka-rabbitmq-ai-coding-ag) | 13 Dec | Senior (5–15 yr) | Remote, US | TypeScript, Node, React, **Kafka, RabbitMQ** or equivalent, event-driven, **"ordering, idempotency, retries, and what happens when a consumer falls over at volume"**; AI coding agents | **Up to USD 230,000** + equity |
| 13 | [PHP Software Engineer – Amazon MQ & STOMP (ImagineX Consulting)](https://imaginexdigital.applytojob.com/apply/EOxTunwr9d/PHP-Software-Engineer-AmazonMQ-STOMP) | 11 Dec | Senior | Remote, US; 6-month contract | PHP, Amazon MQ (ActiveMQ or **RabbitMQ**), STOMP, pub/sub, queues and topics, **dead-letter queues**, failed deliveries, AWS, CI/CD, monitoring and alerting | No |
| 14 | [Server Backend Developer for Imunify360 (CloudLinux, via remotenex)](https://remotenex.us/remote-jobs/server-backend-developer-for-imunify360-remote-only-europe) | 15 Dec | Mid (3+ yr) | Remote, Europe | Python (asyncio), **RabbitMQ, Kafka** or similar, MongoDB, Redis, Docker, Kubernetes, Linux, load balancing, CI/CD, Git, unit/integration tests, Grafana/Telegraf; nice: **Go**, ClickHouse, Prometheus | No |
| 15 | [Software Engineer – Backend, New Grad (Confluent, via FresherJobss)](https://fresherjobss.com/job/1455/software-engineer-backend-new-grad) | 10 Dec (portal date) | **Junior** (new grad) | Remote, US (text also names Mountain View) | **Java and Go**, **Kafka** broker and consumer protocol, Flink, Schema Registry, Kafka Connect, REST, distributed systems, event-driven | No (salary + equity, no range) |
| 16 | [Software Engineer – Golang Junior / Junior+ (employer not named, via Taskbyte)](https://taskbyte.is-great.net/remote-jobs/software-engineer-golang-junior-junior?i=1) | 13 Dec | **Junior** (1+ yr) | Remote within GMT-0 to GMT+5, or relocation to hubs | **Go**, AWS EKS, PostgreSQL, MongoDB, **Kafka**, Redis; tests; AI tools; teams "Transfers" and "AML" | No |
| 17 | [Senior Backend Engineer – Golang (employer not named, via ViecRemote)](https://www.linkedin.com/posts/viecremote_viecremote-remotejobs-golang-activity-7536286061539512320-sPXb) | ~9 Dec ("6d") | Senior (5+ yr) | **100% remote, Vietnam** | **Go**, AWS, REST, GraphQL, ClickHouse, unit and integration tests, high-availability and high-throughput design | **VND 50,000,000/month net** (≈$1,920, est.) |
| 18 | [GoLang Developer (Supersourcing, via OpenRoles)](https://openroles.work/job/golang-developer-at-supersourcing-ux29) | 12 Dec | Mid | Remote, US | **Go**, PostgreSQL, GCP or AWS, REST, JavaScript | No ("not listed") |

**Counts across the 18 (mentioned anywhere, including nice-to-have and "or similar" options):**

| Skill | Count | Skill | Count |
|---|---|---|---|
| **Any message broker or queue** | **14** | **Go** | **10** (2 as nice-to-have) |
| **Kafka** | **13** | AWS | 10 |
| REST / gRPC / GraphQL / OpenAPI named | 10 | Relational database (any) | 9 |
| CI/CD | 9 | Observability or monitoring tools | 9 |
| Kubernetes / EKS | 8 (2 as nice-to-have or preferred) | Docker / containers | 7 |
| Microservices | 7 | Distributed systems named | 7 |
| Java | 6 | Event-driven architecture named | 6 |
| Tests named | 6 | AI tools mentioned | 6 |
| PostgreSQL | 5 | **RabbitMQ** | **4** |
| Redis | 4 | Streaming / analytics (Kafka Streams, Flink, ClickHouse) | 4 |
| **Spring / Spring Boot** | **3** | Python | 3 |
| **Idempotency / retries / duplicate requests named** | **3** | **Quarkus** | **2** |
| AWS queues (SQS) | 1 | IBM MQ · Amazon MQ | 1 each |
| Schema registry / Connect | 1 | Event sourcing · CQRS · outbox · saga | 0 |

- **Seniority:** Junior 2, Mid 7, Senior 7, Lead 1, unstated 1. Mid-level count rose (5 of 14 → 7 of 18); junior doubled (1 → 2), both Go roles (one paired with Java).
- **Remote:** 18 of 18 allow remote by search design (16 fully remote, 2 in-office or remote). By region: US 7, Europe/EU 3, worldwide or global 2, Vietnam 1, GMT-0 to GMT+5 1, UTC+4 overlap 1, multi-location 2, not stated 1. **1 of 18** is explicitly for Vietnam-based engineers (#17). Last week 1 of 14 (open by time zone).
- **Salary stated: 6 of 18** (was 1 of 14). All six come from staffing firms (#1, #2, #7, #8, #12) or a job board (#17); no product company or consultancy in the sample stated pay.
- **Contracts:** 5 of 18 are fixed-term or contract roles (#1, #2, #3, #6, #13), four of them through staffing firms, consultancies or an outsourcing firm.
- **Kafka far ahead of RabbitMQ (13 vs 4).** Kafka shows up in Java (5 of 6) and Go (7 of 10) postings. All four RabbitMQ postings are Python (#11, #14), TypeScript (#12) or PHP (#13); every one of them also names Kafka or "equivalent" except the PHP role.
- **Transaction and messaging wording in postings:** #10 asks for "a deep understanding of idempotency, retry mechanisms, and data consistency" for card processing; #11 asks for "an understanding of what goes wrong when calling third-party services: timeouts, retries and duplicate requests" and turns delivery receipts into webhooks; #12 lists "ordering, idempotency, retries, and what happens when a consumer falls over at volume" as the most common rejection reason; #13 is about failed deliveries, queue backlogs and dead-letter queues on Amazon MQ. No posting names the transactional outbox, sagas, event sourcing or CQRS this week.
- **Excluded candidates:** a senior payments role on an Indonesian fintech's board that spells out "idempotent requests", "duplicate callbacks and unknown transaction results" and reconciliation (first posted 24 Nov), a senior EV-charging payments role (authorisation, capture, refunds, idempotent APIs; no publish date on the employer's page), an AI neobank's Vietnam-remote Backend Developer listing (all of its board's roles were re-published on 15 Dec, so the first date cannot be confirmed), a compliance-team backend role for a payment platform (about 5 Dec), a Go platform role with retries, idempotency and backpressure ("8 days ago"), the same senior Go + Kafka ad-tech role counted last week (re-dated aggregator copy on 9 Dec), a Java/Kafka staffing role first posted 2 Dec, a junior Java/Spring Boot role (about 1 Dec), and a Quarkus role with no publish date.

### D. Vietnam: ITviec live counts and first-page read, 15 Dec 2026

- **Counts (15 Dec vs 8 Dec):** "java" **78** (85), "backend developer" **53** (61), "spring boot" **34** (35), "golang" **20** (21), "microservices" **23** (23), "kafka" **15** (18); "quarkus" and "rabbitmq" have no tag page (≈0). ([java](https://itviec.com/it-jobs/java), [backend developer](https://itviec.com/it-jobs/backend-developer), [spring boot](https://itviec.com/it-jobs/spring-boot), [golang](https://itviec.com/it-jobs/golang), [microservices](https://itviec.com/it-jobs/microservices), [kafka](https://itviec.com/it-jobs/kafka))
- **Work model, first-page cards:** kafka **13 office / 2 hybrid / 0 remote** (15 cards); golang **16 / 4 / 0**; spring boot **18 / 2 / 0**; java 18 / 2 / 0; backend developer 17 / 3 / 0; microservices **12 / 5 / 3**. Sixth read running with 0 remote on kafka, golang and spring boot. The 3 remote microservices cards are again "Remote, Vietnam" roles from one HR/payroll software company, now about 20 days old.
- **Who posts on the kafka tag:** banks post **6 of 15** cards (three from one bank, two other banks and one digital bank), and an e-wallet one more; most are Java/Spring Boot roles in Hanoi or Ho Chi Minh City.
- **Stated caps on first pages:** one "up to $2000" card (a securities firm's Spring/OOP role, on the backend developer and spring boot tags) and one "up to 28M VND" card (≈$1,080, est.; a full-stack role on the golang tag, and a Java role from the same company on the microservices tag). The "up to $3,200" card seen on 24 Nov and 8 Dec is gone.
- The Ho Chi Minh City job-alert sample (see What changed) is the other local signal: 11 cards, product companies 5, Go in 2 titles, 2 remote titles.

---

## 2. Must-have vs nice-to-have vs differentiator (junior → mid → senior)

*Synthesis from the frequencies above, the 18 fresh postings and the interview sources in §6.*

| Level | Must-have | Nice-to-have | Differentiator |
|---|---|---|---|
| **Junior** | Java + Spring Boot (or Go); REST; SQL + PostgreSQL; Git; unit tests (JUnit/Mockito); Docker basics | A message queue (Kafka first, now in junior postings too); Redis; one cloud (AWS) | A small service that **dedupes events and retries with backoff**, tested |
| **Mid** | Spring Boot or Go in production; PostgreSQL (indexes, transactions); **one broker in depth** (Kafka or RabbitMQ): delivery guarantees, retries, **idempotent handlers**; integration tests (Testcontainers); CI/CD; Docker; one cloud | Kubernetes / EKS; observability; Redis; Quarkus or Jakarta EE; AWS queues (SQS/SNS); streaming (Kafka Streams, Flink, ClickHouse) | **Handling third-party timeouts and duplicate requests safely** (idempotency keys, status checks); knowing what transactional consumers see (`read_committed`, last stable offset) |
| **Senior** | Distributed systems: messaging, retries, timeouts, idempotent at-least-once handlers, transactional outbox, offset-commit strategy under rebalances, the limits of exactly-once, saga, consistency trade-offs; **reconciliation** between systems; observability; performance and concurrency; system design; on-call / incident response | Event sourcing/CQRS; Kafka Streams/Connect/Debezium; schema registries and CDC; K8s operations; OAuth2/OIDC | **Proving money stays correct under retries, unknown outcomes and partial failure** (card payments, debits, ledgers, reconciliation); ADRs and design docs |

*Change from 8 Dec: Kafka moves from mid nice-to-have toward the junior row (freehire junior 6%; a junior Go role and a new-grad role name it); the mid differentiator adds third-party timeouts and duplicate requests (#10, #11, #12); the senior differentiator adds unknown outcomes.*

---

## 3. Messaging, transactions and distributed systems: how often, and how tested

### Frequency signals

| Signal | Number | Source |
|---|---|---|
| Kafka postings (all roles, 90d) | **10,054** (share change not published) | [Skillenai Kafka](https://skillenai.com/data/skill/kafka) |
| RabbitMQ postings (90d) | **2,218** → Kafka is about **4.5×** RabbitMQ (est.; was 4.8×) | [Skillenai RabbitMQ](https://skillenai.com/data/skill/rabbitmq) |
| Event-driven architecture postings (90d) | **4,752** (share change no longer published) | [Skillenai EDA](https://skillenai.com/data/skill/event-driven-architecture) |
| Microservices postings (90d) | **13,502** (share change not published) | [Skillenai microservices](https://skillenai.com/data/skill/microservices) |
| Share of Backend Engineer postings | Distributed systems 25.2%, microservices 19.7%, Kafka 19.3%; observability dropped out of the top 15 | [Skillenai Backend](https://skillenai.com/data/role/backend-engineer) |
| Share of **Middle** Backend postings | observability 20%, distributed systems 18%, **Kafka 14%**, event-driven 12%, redis 9%; RabbitMQ not in top 40 | [freehire middle](https://freehire.me/insights/roles/backend/middle) |
| Share of **Junior** Backend postings | **Kafka 6%** (first time in top 40); RabbitMQ not in top 40; microservices 18%, redis 7% | [freehire junior](https://freehire.me/insights/roles/backend/junior) |
| Top role for each broker | Software Engineer: 40.9% of Kafka postings, 44.0% of RabbitMQ postings; **Backend Engineer 6.0% of Kafka (602) and 11.2% of RabbitMQ (248) postings**; Backend Engineer 6.1% of EDA postings (288) | Skillenai Kafka / RabbitMQ / EDA |
| Roles most likely to require each broker | Kafka: Distributed Systems Engineer 38.5%, **Back-end Engineer 31.7%**, Big Data Engineer 28.9%. RabbitMQ: **Back-end Developer 29.2%**, Integrations Engineer 15.2%, Back-End Engineer 12.0% | Skillenai Kafka / RabbitMQ |
| Top Kafka employers | **Wise 151**, Cisco 128, CrowdStrike 103, **Mastercard 100**, **JPMorgan 76**, Bright Vision 67, Twilio 62, **Visa 59**, Reddit 59, State Street 56 | [Skillenai Kafka](https://skillenai.com/data/skill/kafka) |
| Top EDA employers | **Mastercard 64, Wise 61**, CLERA 40, EPAM 36, Miratech 32, Bright Vision 31, State Street 29, Salesforce 26, CBA 26, **Barclays 25** | [Skillenai EDA](https://skillenai.com/data/skill/event-driven-architecture) |
| Top RabbitMQ employers (9 Dec page) | Miratech 27, Xsolla 27, Encora 19, M-KOPA 18, Klaviyo 18, Bright Vision 17, Toast 16, Wheel 16, CLERA 16, Stone 15 | [Skillenai RabbitMQ](https://skillenai.com/data/skill/rabbitmq) |
| Fresh sample (n=18) | Broker or queue named in **14**: Kafka 13, RabbitMQ 4, IBM MQ 1, Amazon MQ 1, SQS 1; idempotency / retries / duplicate requests named in **3** (#10, #11, #12); dead-letter queues 1 (#13); event sourcing, CQRS, outbox and saga 0 | §1C |
| Vietnam | ITviec "kafka" **15**, "microservices" **23** vs "java" 78 (15 Dec); banks post 6 of 15 kafka-tag cards | ITviec, 15 Dec 2026 |

**Read (interpretation):**
- **Kafka is the broker to lead with** for Java and Go roles: payments and banking firms (Wise, Mastercard, JPMorgan, Visa) lead its employer list, 13 of 18 fresh postings name it, and it now appears in junior Backend postings on freehire. Its raw 90-day count fell this week (10,496 → 10,054), the same direction as Go and microservices, so this is index-wide, not Kafka-specific.
- **RabbitMQ stays the cross-stack broker** (Back-end Developer is the role most likely to name it; Backend Engineer is 11.2% of RabbitMQ postings vs 6.0% of Kafka postings). This week all four RabbitMQ postings are Python, TypeScript or PHP; for two weeks running none is Java or Go.
- **Third-party calls are the transaction theme this week.** Three postings (#10 card payments, #11 SMS delivery, #12 enterprise data exchange) ask in plain words for idempotency, retries, data consistency, and handling of timeouts and duplicate requests. Two excluded payment postings add "unknown transaction results" and "duplicate callbacks". New note: [Timeouts and unknown outcomes: idempotency keys, status checks and duplicate callbacks](../../learning-material/backend-engineering/messaging-and-transactions/Timeouts%20and%20unknown%20outcomes%20-%20idempotency%20keys%2C%20status%20checks%20and%20duplicate%20callbacks.md).
- **Last week's reconciliation theme** continues only in an excluded posting (dated 24 Nov), so it is not counted this week.

### How it's tested in interviews

*Unchanged from the baseline; no new interview-format survey this window. Sources are prep sites and vendor surveys (secondary).*

1. **System design round** (38% of technical tests per [CoderPad 2026](https://coderpad.io/survey-reports/coderpad-state-of-tech-hiring-2026/)): checkout, payment, wallet transfer, subscriptions, notifications. Expected: local transactions, **no 2PC**, **transactional outbox**, **saga** with compensations, **retries with backoff and timeouts**, **idempotent consumers**, **DLQ**, **reconciliation** jobs for "our side vs their side".
2. **Kafka deep-dive:** partitions and ordering; consumer groups and rebalancing; offset commits; idempotent producer and transactions; why exactly-once covers Kafka-to-Kafka only; what `read_committed` consumers see while a transaction is open; consumer lag; schema changes while producers and consumers run different versions; what happens when the dead-letter publish itself fails.
3. **Database and concurrency:** isolation levels and anomalies; optimistic vs pessimistic locking; "two requests withdraw from the same account"; idempotency keys on POST.
4. **Debugging scenarios:** "users get charged twice", "the provider timed out; did the debit go through?", "the same webhook arrived twice", "consumer lag grows after a deploy", "one partition stopped moving", "a consumer is stuck although new records keep arriving".

---

## 4. Go vs Spring Boot vs Quarkus

| Signal | Go | Spring Boot | Quarkus |
|---|---|---|---|
| Global postings, 90d (Skillenai, latest) | **19,090** (was 19,795; share change not published) ¹ | **6,802** (was 6,737; share change no longer published) | **246** (was 249; share change not published) |
| Share of Backend Engineer postings | **28.4%** | (Java 27.4%; Backend Engineer is 3.9% of Spring Boot postings) | n/a (Backend Engineer is 2.0% of Quarkus postings) |
| Top employers | Capital One 666, Cisco 452, SpaceX 240, **Stripe 219**, Uber 192, NVIDIA 181, Anduril 177, GitLab 176, Grafana Labs 159, CrowdStrike 141 | **Mastercard 300**, Wise 115, JPMorgan 87, Capco 76, VY Systems 75, **Barclays 69**, Cisco 54, Miratech 53, Citi 53, Fmr 49 | General Motors 11, Encora 10, Motorola Solutions 9, Cisco 7, Soficonv 6, Tealium 5 |
| Paired skills (Skillenai) | Python, Kubernetes, Java, AWS, CI/CD | Java, microservices, CI/CD, Kubernetes, AWS | Java, Spring Boot, Kubernetes, CI/CD, Docker |
| Fresh sample (n=18) | **10** (8 as a primary language: two junior, three mid, two senior, one unstated; 2 as nice-to-have; 7 also name Kafka) | **3** (Spring Boot; all senior and all fixed-term or contract, two through staffing firms) | **2** — a mid Java/Quarkus role through a US recruiter, and a mid Quarkus + IBM MQ + Kafka integration role at a Chilean consultancy |
| freehire junior / middle | go not in junior or middle top 40 | spring 18% junior / 32% middle | not in either top 40 |
| Vietnam ITviec (15 Dec) | **20** (was 21) | **34** (was 35; Java 78) | no tag page (≈0) |
| Release news | – | No Spring Boot release in the window; 4.2.0 (19 Nov) is the latest feature release ([releases](https://github.com/spring-projects/spring-boot/releases)) | **4.0.2** released 9 Dec (UTC), as scheduled under the new cadence; 3.40.2.1 and 3.33.5.1 on 15 Dec (UTC) ([releases](https://github.com/quarkusio/quarkus/releases)) |

¹ "Go" is an ambiguous word; treat Skillenai's count as an upper bound.

Sources: [Skillenai Go](https://skillenai.com/data/skill/go), [Skillenai Spring Boot](https://skillenai.com/data/skill/spring-boot), [Skillenai Quarkus](https://skillenai.com/data/skill/quarkus). SO 2026 and Java-org survey figures remain in the baseline [Earlier data](backend-job-market-2026-10-30.md#earlier-data-21-oct-and-28-oct).

**Verdict (unchanged direction):**
- **Spring Boot is the primary stack.** It is the only one of the three whose raw count rose this week (6,737 → 6,802); Java/Spring Boot cards dominate the ITviec kafka tag, and banks and payments firms lead its employer list.
- **Go is the second language for remote and global product companies.** It appears in 10 of 18 fresh postings (was 5), including both junior roles; it leads Java by 1.0 point in the Backend Engineer list. Two Ho Chi Minh City alert titles named Go for the first time.
- **Quarkus: concepts only.** 246 postings globally, about **3.6%** of Spring Boot's count (est.). Both Quarkus postings this week are integration-heavy enterprise roles (GCP microservices; IBM MQ and Kafka migration).

---

## 5. Salary ranges

**No new local survey this window.** No backend-relevant alert stated a salary. The ITviec survey is the 2025–2026 edition and the Second Talent pages are unchanged from the 30 Oct report; both are carried over.

### Vietnam local: ITviec 2025–2026 report, median **gross VND / month**
([ITviec report](https://itviec.com/report/vietnam-it-salary-and-recruitment-market), 1,839 respondents, surveyed May–Nov 2025)

| Role | <1 yr | 1–2 yr | 3–4 yr | 5–8 yr | >8 yr | Overall |
|---|---|---|---|---|---|---|
| **Back-end Developer** | 12.4M (≈$480) | 25.35M (≈$975) | 30.1M (≈$1,160) | **39.9M (≈$1,530)** | **54.9M (≈$2,110)** | 37.8M |
| Tech Lead | – | 45.3M | 53.85M | – | 68.45M | 51.8M (≈$1,990) |

- **Go (Second Talent rate card, vendor):** junior 20–35M, mid 35–55M, senior 55–80M VND/month ([source](https://www.secondtalent.com/developer-rate-card/golang-developer-vietnam/)). Unchanged; an upper-market estimate.
- **Paymetric Labs** Vietnam back-end (Java/Go/Node.js) median **₫41.6M/month** ([source](https://www.paymetriclabs.com/vn/salaries/back-end-developer-java-go-node-js)). Not re-checked; method not stated, cross-check only.
- **New this week, one stated Vietnam-remote figure:** a senior Go role (5+ years) listed by a remote job board at **VND 50,000,000/month net** (≈$1,920, est.) (#17). It is a **net** figure, so it is not directly comparable with the ITviec **gross** medians; it sits below the Second Talent senior Go band (55–80M, gross or unstated, so treat the comparison as rough).
- **ITviec first-page caps (15 Dec):** "up to $2000" on one Spring card and "up to 28M VND" (≈$1,080, est.) on a full-stack/Java card from one company.

### Remote / international (USD / month)

| Source | Back-end | Notes |
|---|---|---|
| [Second Talent APAC benchmark, Oct 2026](https://www.secondtalent.com/apac-salary-benchmark/) (vendor, carried over) | **Southeast Asia back-end family:** junior **$2,500** ($1,800–3,300), mid **$3,300** ($2,500–4,300), senior **$4,500** ($4,300–5,600), lead $5,400. **Vietnam back-end senior median: $4,600** | Remote contractor rates |
| [Second Talent, Vietnam rates 2026](https://www.secondtalent.com/resources/true-cost-outsource-software-development-vietnam/) (vendor) | Mid **$3,400–4,900** · Senior **$4,900–7,000** · Lead/Architect $7,000–9,800 | Unchanged |
| Fresh sample (n=6 with pay) | US/global annual figures: senior Java/Spring Boot contract **$114,400** (≈$9,530/mo, est.); senior Java contract **$83,000–165,000**; middle Go (global, recruiter) **$65,000–150,000** (≈$5,400–12,500/mo, est.); senior TypeScript/messaging **up to $230,000**. Europe: Go/Kafka **EUR 65,000–95,000**. Vietnam: senior Go **VND 50M net/month** (≈$1,920, est.) | All six from staffing firms or a job board; three are US-only roles |
| Global reference ([SO 2026 comp](https://survey.stackoverflow.co/2026/work/data/compensation)) | Back-end median **$85,296/yr** | Mostly US/EU respondents; baseline figure |

**Read (est.):** unchanged. Remote contractor rates for a Vietnam-based mid backend engineer are around **$2,500–4,300/mo** and a senior around **$4,300–5,600/mo**, roughly **2–3×** the local ITviec medians for 3–8 years. This week's only Vietnam-specific stated figure (VND 50M net, ≈$1,920/mo for a senior Go role) sits **below** the vendor senior contractor band and near the local senior medians, a reminder that "remote" from a Vietnam job board often pays local rates, while the US ranges above are for US-based candidates only.

---

## 6. Typical interview formats and common topics

*Unchanged from the baseline; not re-surveyed this window.*

- **Market-wide (CoderPad 2026, ~650 respondents):** algorithmic 43%, real-world scenarios 38%, system design 38%, pair programming 30%, code review 21%, debugging 19%. 46% of companies allow AI in interviews in some form; the skill signals are catching AI mistakes (66%) and explaining trade-offs (56%).
- **Backend loop (mid/senior):** recruiter → coding (DSA or a practical service task) → **system design** (seniors often get 2 rounds) → **deep-dive** (Spring internals or Go concurrency, DB and transactions, Kafka) → behavioural.
  - **Spring:** DI and bean lifecycle; `@Transactional` propagation and pitfalls; **JPA N+1**; connection pools; virtual threads.
  - **Go:** goroutines, channels, `context` cancellation, races (`-race`), worker pools.
  - **Messaging:** see §3.
- **Signals in this week's postings:** one recruiter posting (#12) says lack of "real distributed messaging" experience (ordering, idempotency, retries, consumer failure at volume) is "the single most common reason strong resumes get rejected", and that calling REST APIs does not count; the same posting and two others (#9, #11) expect hands-on use of AI coding agents and judgment about their output; on-call or incident response is named in #4, #11 and #14. #12 describes a four-stage interview process.
- **Vietnam specifics (est.):** outsourcing firms run a shorter loop (tech interview, English check). Foreign in-house and remote employers add system design.

---

## 7. Trends

**No published share changes at all; raw counts dip**
- Skillenai withdrew the last two backend share-change figures (Spring Boot and event-driven architecture). Raw 90-day counts fell for Kafka (−4.2%, est.), Go (−3.6%, est.), microservices (−3.4%, est.) and Quarkus, and rose for Spring Boot (+1.0%, est.), RabbitMQ (+0.6%, est.) and EDA (+2.9%, est.). The Backend Engineer title count fell from 3,198 to 3,139. Mastercard (64) and Wise (61) still lead EDA postings.

**Backend Engineer mix: flat; Node.js in, observability out**
- No skill in the Backend Engineer list moved more than 0.2 points (the page refreshed two days after the last read). Node.js (15.5%) replaced observability in the top 15. On freehire, observability, Kubernetes and distributed systems each rose in middle postings, and Kafka entered the junior list.

**Messaging releases: RabbitMQ maintenance; no Kafka release**
- **RabbitMQ 4.4.2 and 4.3.9** (14 Dec, UTC) are maintenance releases; 4.4.2 fixes, among others, quorum-queue leader placement and policy application in mixed-version clusters, and blocked TLS connections whose client had gone away not being detected by heartbeats ([4.4.2 release](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.2)).
- **Apache Kafka:** no release in the window; 4.4.0 (22 Oct) remains the latest feature release on the [downloads page](https://kafka.apache.org/community/downloads/). KIP-1396 (`read_committed` by default) is still the open proposal to watch.
- **Quarkus 4.0.2** (9 Dec, UTC) shipped on the date given by the new release cadence; **Spring Boot** and **Spring for Apache Kafka** had no release in the window (4.2.0 on 19 Nov is current).

**Backend open-role census keeps growing; junior growth slows**
- freehire's Backend census is **47,374** (was 46,677); median time-to-close **22 days** (unchanged); 28,471 new postings in 30 days. Middle 5,161, Junior 4,309 open roles; junior 30-day growth slowed to +695 (was +935).

**AI in backend postings: named more often in the fresh sample**
- Fresh sample **6 of 18** mention AI tooling or AI features (was 2 of 14): AI coding agents or assistants in daily work (#9, #11, #12, #16), AI tools for productivity (#4), and LLM integration for an AI platform (#8). freehire's middle "ai" mention rose 24% → 26%. Broad keyword; directional only.

**Recruiters and contracts in the remote sample**
- 7 of 18 fresh postings come from staffing firms (was 2 of 14), and 5 of 18 are contracts. Recruiter postings are where most stated pay ranges appear.

**Vietnam: local tags smaller, still office-first**
- ITviec backend-related tags shrank again between 8 and 15 Dec except "microservices" (flat at 23). Banks are the most visible Kafka employers on the local kafka tag. With a year-end period this may be seasonal, not a market change.

---

## 8. Recommended skill priority list (junior → mid backend)

*Order follows the baseline backend phases; changes from this week's data are marked **new**.*

### Stage 1: Junior foundations
1. **Java 21 + Spring Boot:** REST with OpenAPI, validation, error handling, JPA/Hibernate (including **N+1**); `RestClient` for outbound HTTP. *(Java 51% of junior freehire postings; Java in 6 of 18 fresh postings.)*
2. **SQL + PostgreSQL transactions:** joins, indexes, isolation levels, lost update. *(PostgreSQL 25.8% of Backend Engineer postings; a relational database in 9 of 18 fresh postings.)*
3. **Testing:** JUnit 5 + Mockito, then Testcontainers integration tests. *(Tests named in 6 of 18.)*
4. **Git, Maven, Docker, a CI pipeline (GitHub Actions).** *(Docker in 7 of 18; CI/CD in 9 of 18.)*

### Stage 2: Strong junior
5. **Idempotent consumer + retries with backoff, on RabbitMQ first.** A notifications consumer that dedupes by event id, retries with growing backoff and records history in PostgreSQL. *(Backend Engineer is 11.2% of RabbitMQ postings.)*
6. **Payments on the orders API with idempotency keys**, plus a first AWS deploy, including the provider-timeout exercise and a nightly reconciliation job. **new — add the unknown-outcome exercise:** after a provider timeout, retry with the same key or query status first, and dedupe repeated webhooks by event id (new note). *(#10, #11, #12.)*
7. **Auth (JWT/OAuth2 basics).**
8. **Kubernetes basics** (deploy the service, readiness and liveness probes). *(Kubernetes/EKS named in 8 of 18; 20% of middle postings.)*

### Stage 3: Mid-level
9. **Kafka with Spring for Apache Kafka:** keys and partitions, consumer groups, offset commits, retries/DLT, consumer lag, the dead-letter-publish failure case, transactional consumers and the last stable offset. *(Kafka in 13 of 18 fresh postings; now 6% of junior and 14% of middle freehire postings.)*
10. **Reliability patterns:** transactional outbox, saga with compensations, timeouts and circuit breakers, what exactly-once does and does not cover, schema evolution and upgrade order, reconciliation loops.
11. **Observability** (structured logs, Prometheus/Grafana, OTel traces across async hops). *(9 of 18; 20% of middle postings.)*
12. **Redis caching.** *(Redis in 4 of 18; 9% of middle postings.)*
13. **Hexagonal architecture** as the structure for the payments/orders service.

### Later: Go and architect track
14. **Go** as the second language, porting one service with a Kafka or RabbitMQ consumer. *(Go 28.4% of Backend Engineer postings; Go in 10 of 18 this week, including both junior roles.)*
15. **Quarkus**, 1–2 comparison lessons on the Java 21 baseline, targeting the 4.2 LTS line when it ships. **System design** practice (payments, wallet, subscriptions, notifications), ADRs. Event sourcing/CQRS as a reading topic.

---

## 9. Backend path vs the market

*Checked against this week's 18 fresh postings and freehire junior/middle data. The full 28 Oct gap analysis remains in the baseline [Earlier data](backend-job-market-2026-10-30.md#28-oct-gap-analysis-backend-path-vs-the-market); this section only records what this week's data adds or confirms.*

| Path element | This week's evidence | Verdict |
|---|---|---|
| Spring Boot CRUD + PostgreSQL + tests (Stage 1) | Java 6/18, Spring 3/18, relational DB 9/18, tests 6/18; three senior Java/Spring Boot contracts ask for REST, microservices and Kafka | **Covered, keep** |
| API idempotency and retries (Stage 2) | #10 asks for "idempotency, retry mechanisms, and data consistency"; #11 for timeouts, retries and duplicate requests; #12 for ordering, idempotency and retries | **Covered, keep** |
| Unknown outcomes and duplicate callbacks | #11 (third-party timeouts, duplicate requests, delivery-receipt webhooks); two excluded payment postings name unknown transaction results and duplicate callbacks | **Gap: covered by the new note this week** |
| Messaging basics (Stage 3) | Brokers or queues in 14/18; Kafka 13/18, RabbitMQ 4/18; Kafka now 6% of junior freehire postings | **Covered; keep RabbitMQ first, then Kafka, and consider an earlier Kafka intro** |
| Observability (Stage 3) | 9/18 name observability or monitoring tools; 20% of middle postings | **Covered, keep** |
| Kubernetes | 8/18 (6 as a requirement); 20% of middle postings | **Basics stay at the end of Stage 2** |
| Quarkus awareness | 2/18; 246 postings globally; 4.0.2 released on cadence | **Keep as 1–2 comparison lessons, not a primary stack** |
| Outbox / saga / exactly-once limits | Named in no sampled posting this week | **Keep as interview depth; no change** |
| Event sourcing / CQRS | 0 this week (1 each last week) | **Reading topic only** |

---

## 10. Key resources (official docs and courses)

1. **Spring Boot reference**: https://docs.spring.io/spring-boot/
2. **Spring for Apache Kafka reference** (retries, DLT, transactions): https://docs.spring.io/spring-kafka/reference/
3. **Spring AMQP (RabbitMQ) reference**: https://docs.spring.io/spring-amqp/reference/
4. **RabbitMQ reliability guide + dead-letter exchanges**: https://www.rabbitmq.com/docs/reliability · https://www.rabbitmq.com/docs/dlx
5. **Confluent Developer courses** (free): https://developer.confluent.io/courses/
6. **Apache Kafka docs, message delivery semantics**: https://kafka.apache.org/documentation/#semantics
7. **microservices.io: transactional outbox, saga, idempotent consumer**: https://microservices.io/patterns/data/transactional-outbox.html · https://microservices.io/patterns/data/saga.html · https://microservices.io/patterns/communication-style/idempotent-consumer.html
8. **PostgreSQL transaction isolation**: https://www.postgresql.org/docs/current/transaction-iso.html
9. **Testcontainers guides**: https://testcontainers.com/guides/
10. **Designing Data-Intensive Applications** (Kleppmann): https://dataintensive.net/
11. **Flyway docs** (migrations, versioning): https://documentation.red-gate.com/flyway
12. **Spring for Apache Kafka, exactly-once semantics and transactions**: https://docs.spring.io/spring-kafka/reference/kafka/exactly-once.html · https://docs.spring.io/spring-kafka/reference/kafka/transactions.html
13. **Kafka consumer configs (`isolation.level`) and producer configs (`transaction.timeout.ms`)**: https://kafka.apache.org/44/configuration/consumer-configs/ · https://kafka.apache.org/44/configuration/producer-configs/
14. **new — Stripe idempotent requests and webhook duplicates/ordering**: https://docs.stripe.com/api/idempotent_requests · https://docs.stripe.com/webhooks
15. **new — Adyen API idempotency** (key scope, validity, transient errors): https://docs.adyen.com/development-resources/api-idempotency
16. **new — PostgreSQL `INSERT ... ON CONFLICT`**: https://www.postgresql.org/docs/current/sql-insert.html

Optional extras: [A Tour of Go](https://go.dev/tour/) · [Quarkus Kafka guide](https://quarkus.io/guides/kafka) · [System Design Primer](https://github.com/donnemartin/system-design-primer)

*(Link check, 15 Dec 2026: 75 unique URLs in this report were checked with a scripted request; 68 returned HTTP 200. Seven returned 403 to the scripted check: three remotenex pages, the eurojobs posting, the jobleads posting, the jobflurry posting and the CEVA facts page. The remotenex, eurojobs and jobleads posting text was read from search-engine copies (see Caveats).)*

---

## Caveats

- **Seventh weekly report in the backend-engineer series.** "What changed" compares against the 8 Dec report (7 days). Skillenai pages refresh on different days inside the window and comparison windows overlap by most of their 90 days, so count moves are posting-mix signals, not a clean week of new hiring.
- **Skillenai** measures posting mix, not hiring volume. This week no backend skill page publishes a share change, so every skill is compared on raw 90-day counts only, which move with index coverage. The Backend Engineer page refreshed on 10 Dec, so its share moves cover only two days. "Go" may be inflated by the ambiguous word.
- **freehire** counts a skill anywhere in a posting (including nice-to-have), so its figures are a ceiling. Its census grew again (46,677 → 47,374).
- **Fresh-postings sample (n=18) is small and search-biased.** Remote share is 100% by design. The Go (5 → 10), staffing (2 → 7) and stated-pay (1 → 6) swings reflect what the searches surfaced. Most postings were read through aggregators (JobLeads, remotenex, Remotevital, ApplyChill, JobFlurry, RocketHunt, Eurojobs, Built In, FresherJobss, Taskbyte, OpenRoles), and "posted" dates come from those pages; #5, #6, #9, #10, #11 and #17 are dated from relative ages ("3 days ago", "yesterday", "6d"). Several aggregator pages returned 403 to a scripted request and were read from search-engine copies (#2, #3, #8, #12, #14). #15 gives conflicting location text (remote vs Mountain View) and no employer posting date. #3 and #16 do not name the employer.
- **Hiring-company classification** uses the company's own site or LinkedIn company page; three of 29 employers are marked unclear rather than guessed. Company sizes and HQs are filled only where the source states them. The job-alert and fresh samples have very different employer mixes (local alert digests vs remote web search), so the combined split is descriptive, not a market share.
- **ITviec** counts are a single read on 15 Dec compared with 8 Dec. Work-model counts are from first-page cards only.
- **Salaries:** ITviec figures are self-reported 2025 survey medians (gross); Second Talent is a vendor rate card; Paymetric Labs does not publish its method. 6 of 18 sampled postings stated pay, all via staffing firms or a job board; the Vietnam figure is net, the ITviec medians gross. Currency conversions (VND→USD at ≈26,000) are estimates.
- **Interview topic lists** come from prep sites and a vendor survey (secondary), carried over from the baseline.
- **Job-alert data** is alert titles and card text only, from a sample of 14 job-alert emails dated 9 – 15 Dec (4 backend-relevant, 11 cards, 1 of them a repeat). No personal data, recruiter names or contacts are included.
