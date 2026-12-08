# Backend Engineer Job Market 2026-12-08: Go · Spring Boot · Quarkus · Kafka · RabbitMQ

**Date:** 8 Dec 2026
**Purpose:** Backend-only market facts for Go, Spring Boot, Quarkus, Kafka and RabbitMQ roles, with extra attention to transaction and messaging skills.
**Coverage:** weekly **Backend Engineer** report. Job-alert window **2 – 8 Dec 2026** (alerts up to 1 Dec were counted in the previous report, so there is no overlap); fresh postings sampled from **2 – 8 Dec 2026**; index data as of **2 – 8 Dec 2026**.
**Builds on:** [backend-job-market-2026-12-01.md](backend-job-market-2026-12-01.md) (previous weekly report) and [backend-job-market-2026-10-30.md](backend-job-market-2026-10-30.md) (series baseline). Backend figures from the older combined reports remain in the baseline's [Earlier data](backend-job-market-2026-10-30.md#earlier-data-21-oct-and-28-oct).

> **How to read the numbers**
> - **Skillenai** = a job-posting index (90-day rolling windows; Backend Engineer page "as of 8 Dec 2026"). It shows how often a skill shows up in postings, not total hiring. Skill pages refresh on different days (event-driven architecture 2 Dec; Spring Boot and RabbitMQ 3 Dec; Quarkus 6 Dec; Kafka, Go and microservices 8 Dec). **New this week:** the Kafka, Go, microservices, RabbitMQ and Quarkus pages no longer publish a demand-share change ("comparable posting coverage is insufficient"); only Spring Boot and event-driven architecture still do. Share changes for the others are therefore **not compared** this week.
> - **freehire** = a posting aggregator that splits Backend by seniority (updated 8 Dec 2026). It counts a skill if it appears *anywhere* in a posting, including as a nice-to-have, so its percentages are a ceiling.
> - **ITviec counts: refreshed this week.** Tag pages loaded normally on 8 Dec 2026 (they returned HTTP 403 on 1 Dec), so Vietnam counts compare against the 24 Nov read.
> - **LinkedIn search snapshot:** not repeated this week. The 13 Nov snapshot (47 cards) stays the latest LinkedIn work-model read.
> - **Fresh-postings sample** = 14 public backend postings first posted **2 – 8 Dec 2026**, found by web search for remote Go / Spring Boot / Quarkus / Kafka / RabbitMQ roles. **This is a small, search-biased sample (n=14), not a census.** All are remote because the searches asked for remote, so it says nothing about the remote share of the market. Excluded: postings first seen before 2 Dec (including re-dated aggregator copies), a posting whose only date was "last updated", hybrid or office-first roles, postings with no publish date, and a training-and-placement programme.
> - **Job-alert sample** = aggregate counts from a sample of job-alert emails, mostly job titles. No personal data, recruiter names or contacts are included.
> - **Hiring companies** = each employer in the job-alert sample and the fresh sample, classified from its own website or LinkedIn company page (or, where noted, the company's own words in its posting).
> - Anything marked **(est.)** is an estimate or conversion made for this report. VND→USD uses about **26,000 VND/USD**, which is approximate.

---

## Top skills at a glance (8 Dec 2026)

**Backend — learn these first**

1. **Java + Spring Boot** for Vietnam and fintech — Java **27.4%** of Backend Engineer postings, up from 27.0% ([Skillenai Backend](https://skillenai.com/data/role/backend-engineer)); Spring Boot **6,737** postings across all roles, demand share **+3.2%** (was +4.6%) ([Skillenai Spring Boot](https://skillenai.com/data/skill/spring-boot)); java **52%** of junior and **52%** of middle Backend postings on freehire; Java named in **7 of 12** backend alert cards and in **7 of 14** fresh postings, Spring / Spring Boot in **5 of 14**. ITviec "java" tag **85** (unchanged since 24 Nov).
2. **REST API design** — api **51%** of junior and **69%** of middle Backend postings, rest **34% / 41%** ([freehire junior](https://freehire.me/insights/roles/backend/junior), [freehire middle](https://freehire.me/insights/roles/backend/middle)); REST, gRPC or OpenAPI named in **8 of 14** fresh postings.
3. **PostgreSQL + SQL** — PostgreSQL **25.7%** of Backend Engineer postings (was 24.7%, the largest gain this week together with CI/CD); **7 of 14** fresh postings name PostgreSQL and **11 of 14** name a relational database.
4. **A message broker, Kafka first** — Kafka **19.2%** of Backend Engineer postings (was 19.1%); in the fresh sample **12 of 14** name a broker or queue: **Kafka 9, RabbitMQ 3** (counting "or similar" options and nice-to-haves). **3 of 14** spell out idempotency, retries or reconciliation.
5. **Distributed systems / microservices + Kubernetes** — Kubernetes **32.5%**, distributed systems **25.3%**, microservices **19.6%** of Backend Engineer postings; Kubernetes (incl. EKS) named in **11 of 14** fresh postings (5 of them as nice-to-have or preferred).

*Python (37.2%), AWS (34.4%) and Go (28.4%) remain higher in the global Backend Engineer list. Go leads Java by 1.0 point (was 1.1). They matter for the global remote market; the order above weights Vietnam and the Java/Spring stack.*

---

## What changed this week (1 Dec → 8 Dec 2026)

**Job-alert sample: 18 alerts.** A sample of 18 job-alert emails dated 2 – 8 Dec was counted. **7 were backend-relevant** (6 digests from a remote Java backend search set to Ho Chi Minh City, plus one QA-search digest that also carried two Java cards). The other 11 were QA/test, industrial automation or DevOps. All were automated digests; none came from a named recruiter, and none of the backend-relevant alerts stated a salary range.

**The five changes worth acting on**

| # | Change | 1 Dec | 8 Dec | Read |
|---|---|---|---|---|
| 1 | **Skillenai stopped publishing share changes for Kafka, Go, microservices, RabbitMQ and Quarkus; the two still published slowed again** | Spring Boot +4.6%, EDA +30.0%, Kafka +3.1%, Go +9.1%, microservices +3.6% | **Spring Boot +3.2%**, **EDA +24.1%**; Kafka, Go, microservices: **not published** | Third slowdown in a row for event-driven architecture (+42.6% → +37.3% → +30.0% → +24.1%) and the second for Spring Boot. Raw 90-day counts all rose: Kafka 10,067 → **10,496**, Go 18,843 → **19,795**, microservices 13,493 → **13,977**, Spring Boot 6,532 → **6,737**, RabbitMQ 2,107 → **2,204**, EDA 4,294 → **4,619**, Quarkus 233 → **249**. Counts move with index coverage, so they are not a growth rate. |
| 2 | **Job-alert sample: outsourcing firms back as the main poster; three remote-Vietnam titles** | 6 of 16 alerts backend-relevant; outsourcing 3 of 18 cards; product 5 of 18; 1 remote title | **7 of 18 (39%)**; outsourcing **6 of 12 cards (50%)**, one IT-services firm alone **4 cards**; product **2 of 12**; **3 remote titles** | Last week's payments-and-fintech product mix did not repeat. All three remote titles are "Remote, Vietnam" or "[Remote]" roles (one outsourcing firm, one HR/payroll software company with two cards). Two cards require a second language (Mandarin; Japanese N3/N2). Go, Kafka, RabbitMQ and Quarkus still never appear in alert titles. |
| 3 | **Fresh sample: Kafka pulled ahead of RabbitMQ again; Go up; stated pay down** | Broker in 11 of 14 (Kafka 7, RabbitMQ 6); Go 3; pay stated 4 of 14 | **Broker in 12 of 14 (Kafka 9, RabbitMQ 3)**; **Go 5**; pay stated **1 of 14**; idempotency/retries/reconciliation named in **3** | Last week's RabbitMQ near-tie looks like search mix, as flagged then. Two senior Java postings (#2, #3) ask for idempotent workflows, retry logic, reconciliation and eventual consistency; #5 is a Go "gaming transactions engine". Four of 14 are fixed-term contracts. |
| 4 | **Vietnam: ITviec readable again; most backend tags smaller than on 24 Nov** | Not refreshed (403); 24 Nov: java 85, backend developer 72, spring boot 42, microservices 36, golang 24, kafka 19 | java **85**, backend developer **61**, spring boot **35**, microservices **23**, golang **21**, kafka **18** | First-page cards: kafka, golang and spring boot still **0 remote** (fifth read running). The only remote cards on any backend tag were 3 "Remote, Vietnam" roles from one HR/payroll software company on the microservices tag. A two-week gap and a year-end period; treat as a dip, not a trend. |
| 5 | **Kafka proposal to make `read_committed` the consumer default; Quarkus changes its release cadence** | Not covered | **KIP-1396** (Under Discussion): default `isolation.level` and `share.isolation.level` → `read_committed` from Kafka 5.0. **Quarkus 4 cadence** (7 Dec): feature release every 2 months, LTS every 6 months | KIP-1396 matters for every Kafka consumer that relies on transactions, and it changes when consumers can make progress (held at the last stable offset). New teaching note this week (see §3). |

**Backend skill shares, 1 Dec → 8 Dec** (Skillenai, Backend Engineer; 3,128 → **3,198** postings; shares are of all postings in the window, so treat moves under 0.5 points as rounding):

| Skill | 1 Dec | 8 Dec | Skill | 1 Dec | 8 Dec |
|---|---|---|---|---|---|
| Python | 36.8% | 37.2% | TypeScript | 19.5% | 19.6% |
| AWS | 33.6% | **34.4%** | Microservices | 19.0% | **19.6%** |
| Kubernetes | 31.6% | **32.5%** | Kafka | 19.1% | 19.2% |
| Go | 28.1% | 28.4% | SQL | 17.7% | 18.0% |
| Java | 27.0% | 27.4% | Redis | 15.2% | **15.7%** |
| PostgreSQL | 24.7% | **25.7%** | Observability | 15.7% | 15.3% |
| Distributed systems | 25.7% | 25.3% | Docker | 22.6% | **23.4%** |
| CI/CD | 23.2% | **24.2%** | | | |

Over the week the biggest moves are **PostgreSQL +1.0 points, CI/CD +1.0, Kubernetes +0.9**, AWS and Docker +0.8 each. Distributed systems and observability each fell 0.4. PostgreSQL moved ahead of distributed systems.

**Messaging and stacks, all roles (Skillenai 90-day totals).** Totals move partly because the index changes; this week most pages publish no share change:

| Signal | 1 Dec | 8 Dec | Share change (latest page) |
|---|---|---|---|
| Kafka postings | 10,067 | **10,496** | **not published** (was +3.1%) |
| RabbitMQ postings | 2,107 (26 Nov page) | **2,204** (3 Dec page) | not published |
| Event-driven architecture | 4,294 (26 Nov page) | **4,619** (2 Dec page) | **+24.1%** (was +30.0%) |
| Microservices | 13,493 | **13,977** | **not published** (was +3.6%) |
| Go | 18,843 | **19,795** | **not published** (was +9.1%) |
| Spring Boot | 6,532 (26 Nov page) | **6,737** (3 Dec page) | **+3.2%** (was +4.6%) |
| Quarkus | 233 (29 Nov page) | **249** (6 Dec page) | not published |

**freehire Middle Backend, 1 Dec → 8 Dec** (4,685 → **4,844** postings listing skills): kafka 12% → **13%**, rabbitmq not in top 40 (unchanged), event-driven 11% → **12%**, microservices 31% → 31%, spring 33% → **32%**, java 53% → **52%**, postgresql 22% → 22%, kubernetes 18% → **19%**, ci-cd 31% → **32%**, observability 19% → 19%, distributed systems 17% → **16%**, **redis not in top 40 → 9%**, api 68% → **69%**, cloud 36% → **38%**.

**Job-alert sample (aggregate, 2 – 8 Dec):**
- **7 of 18 alerts (39%) were backend-relevant** (was 38%). They carried **12 backend or backend-adjacent title cards from 7 employers**. Two cards (a consultancy's "Java Developer (Camunda) (Junior/Middle)" and "Java Tech Lead") were already counted last week and reappear in a weekly digest, so **new openings are 10**.
- Titles (aggregate): Senior Java Developers, Middle Java Developer, Java Developer (Mandarin), Software Engineer (Japanese N3/N2), Senior Java Developer, [Remote] Java Developer (Middle/Senior), Intermediate Backend Engineer (Remote, Vietnam), Senior Backend Engineer (Remote, Vietnam), Senior Software Engineer – AI Applications, Lead Software Engineer, plus the two repeated consultancy cards.
- **Seniority in the 12 cards:** 4 senior, 2 middle, 1 middle-to-senior, 1 junior-to-middle (repeat), 2 lead (one repeat), 2 unstated. Last week: 3 junior-to-middle, 1 mid-to-senior, 3 senior, 2 lead or principal, 9 unstated of 18.
- **Remote: 3 titles** explicitly remote (an outsourcing firm's "[Remote] Java Developer (Middle/Senior)" and two "Remote, Vietnam" backend roles at an HR/payroll software company whose stack is mainly Ruby). Last week 1.
- **Go, Kafka, RabbitMQ and Quarkus: zero hits in alert titles** (none of the four has appeared in an alert title in any backend report so far). Language requirements appear in two titles (Mandarin, Japanese); "AI Applications" in one.
- **No salary ranges were stated in any backend-relevant alert.**
- **Who posts:** outsourcing **6 of 12 cards**, product 2, consultancy 2 (repeats), other (a job board) 1, unclear 1 (see Hiring companies below). One IT-services firm posted 4 cards this week and 1 last week; one consultancy's two cards are carried over.

---

## Hiring companies (job-alert sample 2 – 8 Dec, and fresh-postings sample)

Each company is classified from its own website or its LinkedIn company page (or, where noted, the company's own words in its posting). "–" means the source does not state it. Types: **product** company; **consultancy or agency**; **outsourcing or offshore service**; **staffing or recruiter** posting for an unnamed client; **other** (bank, insurer, retailer, job board, in-house IT); **unclear** where sources are missing or conflict.

| Company | Sample | Type | Industry | Size | HQ | Roles posted (backend cards / postings) | Source |
|---|---|---|---|---|---|---|---|
| DXC Technology | Alerts | Outsourcing or offshore service | Enterprise IT services | – | – | Senior Java Developers; Middle Java Developer; Java Developer (Mandarin); Software Engineer (Japanese N3/N2) | [site](https://dxc.com/) |
| Hydsoft (Hydsoft Vietnam) | Alerts | Outsourcing or offshore service (software development, testing, offshore development centres for global customers) | IT services | 10,000+ employees (own site) | China ("rooted in China"; Vietnam office) | Senior Software Engineer – AI Applications | [site](https://www.hydsoft.com/en/index.html) |
| Saigon Technology | Alerts | Outsourcing or offshore service ("Why Outsource Software Development to Vietnam"; dedicated offshore teams) | Custom software | 400+ developers (own site) | Vietnam (Ho Chi Minh City head office) | [Remote] Java Developer (Middle/Senior) | [site](https://saigontechnology.com/) |
| Employment Hero | Alerts | Product company (HR, payroll and hiring platform) | HR / payroll software | 350,000+ business customers (own job page) | – (Australia, per its ITviec blurb) | Intermediate Backend Engineer (Remote, Vietnam); Senior Backend Engineer (Remote, Vietnam) | [job page](https://employmenthero.com/jobs/position/employment-hero-intermediate-backend-engineer-remote-vietnam-cvp1o/), [site](https://www.employmenthero.com/about-us/) |
| Amaris Consulting | Alerts | Consultancy or agency ("independent technology consulting firm") | Technology consulting | 7,600+ people (own site) | – | Java Developer (Camunda) (Junior/Middle); Java Tech Lead (both repeats from last week) | [about](https://www.amaris.com/about-us/) |
| EngRadar | Alerts | Other (direct-apply job board that relays roles from companies' own hiring boards; underlying employer not named on the card) | Job board | – | – | Lead Software Engineer | [site](https://engradar.com) |
| VORTECH Service Company Limited | Alerts | Unclear (no company website found; secondary listings describe both software outsourcing and online gaming services) | – | – | Vietnam | Senior Java Developer | [LinkedIn](https://linkedin.com/company/vortech-entertainment) |
| Aditude | Fresh #4 | Product company (ad-ops platform for publishers) | Ad tech | – | – (US role) | Senior Software Engineer (Backend), Go + Kafka | [about](https://www.aditude.com/about) |
| Sky Betting & Gaming | Fresh #5 | Product company (online betting and gaming brand within Flutter UK & Ireland) | Sports betting, gaming | – | UK (Leeds) | Remote Golang Engineer, Gaming Transactions | [careers](https://careers.flutteruki.com/our-brands/sky-betting-gaming/) |
| Jibble Group | Fresh #6 | Product company (time-tracking software) | Workforce SaaS | – | – | Senior Back-End Developer (.NET) | [about](https://www.jibble.io/about) |
| Duna | Fresh #7 | Product company ("AI-native compliance infrastructure" for banks and fintechs) | Fintech compliance | – | – (remote Europe) | (Senior/Staff) Backend Engineer | [site](https://www.duna.com/) |
| Block | Fresh #9 | Product company (Square, Cash App, Afterpay, TIDAL) | Payments / fintech | – | US | Software Engineer – Backend (New Grad) | [site](https://block.xyz/) |
| RWB (Wildberries & Russ) | Fresh #14 | Product company ("international technology company", per its posting; e-commerce) | E-commerce, logistics | – | – | Golang developer (internal control, logistics) | [posting](https://freehire.me/jobs/golang-developer-vnutrennii-kontrol-rwb-klicezad) |
| Centric Consulting | Fresh #2 | Consultancy or agency ("Business and Technology Consulting Company") | Business and technology consulting | – | – (US) | Senior Software Engineer – Java Backend | [about](https://www.centricconsulting.com/about-us/) |
| Proximity Works (posting as "Prox-works") | Fresh #3 | Consultancy or agency (builds AI and engineering systems for sports, media and entertainment clients; this role works on a client's subscriptions and payments system) | Engineering services | – (fully distributed) | – | Senior Backend Engineer – Java (6-month contract) | [site](https://proximity.tech/), [about](https://proximity.tech/about) |
| umoov | Fresh #8 | Consultancy or agency ("provider of software development, data analytics, data security"; software "tailored to your business") | Custom software and data services | – | Switzerland (per its posting) | .NET Backend Developer (Middle/Senior) | [site](https://umoov.ch) |
| Zensar | Fresh #11 | Outsourcing or offshore service (digital and IT services for 130+ enterprises, per its posting; part of RPG Group) | IT services | 10,000+ (per its posting) | – (India role) | Back End Developer — Java / Spring Boot | [site](https://www.zensar.com/), [posting](https://remotenex.us/remote-jobs/back-end-developer-java-spring-boot-1) |
| Javen Technologies | Fresh #1 | Staffing or recruiter ("IT Solutions & Staffing Services"; client not named) | IT staffing | – | – (offices in the US and Canada) | Java Kafka Backend Developer (12-month contract) | [site](https://javentechnologies.com/) |
| LanceSoft | Fresh #10 | Staffing or recruiter ("Global Workforce Solutions"; client not named) | Workforce solutions / staffing | 2,000–2,499 (per its posting) | US (DC metro, per its posting) | Java Developer – Intermediate (contract) | [site](https://www.lancesoft.com/) |
| XTENT Group | Fresh #12 | Unclear (own site lists both managed infrastructure, cloud and security services and its own products) | Digital infrastructure, AI | – | – (Brazil role) | Desenvolvedor(a) Backend (Quarkus Java + PostgreSQL) | [site](https://www.xtentgroup.com/) |
| "Better" (as named by the aggregator) | Fresh #13 | Unclear (the aggregator text describes both a white-label casino/sportsbook provider and a US mortgage company; the employer cannot be confirmed) | – | – | – | [Remote] Middle Golang Developer (Backend / Platform) | [posting](https://remotenex.us/remote-jobs/remote-middle-golang-developer-backend-platform) |

**Split by type (21 employers):** product **7 (33%)** · outsourcing or offshore **4 (19%)** · consultancy or agency **4 (19%)** · unclear **3 (14%)** · staffing or recruiter **2 (10%)** · other **1 (5%)**.
- *Job-alert sample (7 employers, 12 cards):* outsourcing **3** employers / **6 cards (50%)** · product 1 / 2 · consultancy 1 / 2 · other 1 / 1 · unclear 1 / 1 · staffing 0.
- *Fresh sample (14 postings):* product **6** · consultancy 3 · staffing 2 · unclear 2 · outsourcing 1 · other 0.

**Week over week (vs [1 Dec](backend-job-market-2026-12-01.md), 28 employers):** product **36% → 33%** · outsourcing or offshore **7% → 19%** · consultancy **7% → 19%** · unclear 18% → 14% · staffing or recruiter **18% → 10%** · other **14% → 5%**. In the job-alert sample, outsourcing's share of backend cards rose from **17% (3 of 18) to 50% (6 of 12)**, and product companies fell from 5 of 18 to 2 of 12 cards.

**Read:** with two small samples, the split swings with whichever digests and searches came up, so treat it as descriptive, not a market share. This week the Ho Chi Minh City alerts went back to outsourcing and IT-services firms (as on 24 Nov), with one firm posting four Java cards. In the remote fresh sample, product companies lead again (betting, payments, ad tech, e-commerce, workforce SaaS, fintech compliance); consultancies replaced staffing firms as the second group. Two fresh-sample employers and one alert employer are marked unclear rather than guessed.

---

## 0. Bottom line

1. **The index stopped publishing most share-change figures.** Only Spring Boot (**+3.2%**, was +4.6%) and event-driven architecture (**+24.1%**, was +30.0%) still have one; both slowed again. Raw 90-day counts rose for every tracked skill.
2. **Spring Boot remains the stack to lead with in Vietnam; Go stays slightly ahead globally.** Java appears in 7 of 12 Ho Chi Minh City alert cards and the ITviec "java" tag holds at 85. Go leads Java 28.4% vs 27.4% in the Backend Engineer list (gap 1.0 point, was 1.1).
3. **Kafka is the broker in this week's postings.** **12 of 14** fresh postings name a broker or queue (Kafka 9, RabbitMQ 3). **3 of 14** ask for idempotency, retries or reconciliation in plain words; two name event sourcing or CQRS.
4. **Vietnam: local tags shrank and stay office-first.** ITviec backend tags are smaller than on 24 Nov (backend developer 72 → 61, microservices 36 → 23). 0 remote on kafka, golang and spring boot first pages for the fifth read running. Fresh postings open to Vietnam-based engineers: **1 of 14** (a worldwide .NET role limited to UTC to UTC+8).
5. **Pay: less stated.** **1 of 14** fresh postings stated pay (**USD 4,000–5,000 a month**, the same Vietnam-open .NET role). No backend alert stated a salary.

---

## 1. Most-demanded skills, with frequency signals

### A. Global: Skillenai, "Backend Engineer" title, 3,198 postings, 90 days to 8 Dec 2026
([source](https://skillenai.com/data/role/backend-engineer))

| Skill | Postings | Share | Skill | Postings | Share |
|---|---|---|---|---|---|
| Python | 1,189 | 37.2% | TypeScript | 628 | 19.6% |
| AWS | 1,100 | 34.4% | **Microservices** | **626** | **19.6%** |
| Kubernetes | 1,040 | 32.5% | **Kafka** | **615** | **19.2%** |
| **Go** | **907** | **28.4%** | SQL | 576 | 18.0% |
| **Java** | **877** | **27.4%** | Redis | 501 | 15.7% |
| PostgreSQL | 821 | 25.7% | Observability | 489 | 15.3% |
| **Distributed systems** | **809** | **25.3%** | | | |
| CI/CD | 775 | 24.2% | | | |
| Docker | 749 | 23.4% | | | |

- **Demand share change:** still not published on the Backend Engineer page (insufficient comparable coverage).
- **Top posters:** GitLab 166, Grafana Labs 82, CLERA 60, Wise 48, Stripe 43, Vinted 42, Spotify 32, Binance 28, Xsolla 23, Verkada 20. Grafana Labs fell from 105 to 82; the top two are unchanged.
- **Top metros:** Berlin 3.8%, London 3.7%, New York City 3.1%, San Francisco 3.0%, Tel Aviv 1.5%, Bengaluru 1.5%, Paris 1.0%, Oslo 0.8%, San Mateo 0.8%.

### B. By seniority: freehire, open Backend postings, updated 8 Dec 2026

| Level | Open postings | Skill leaders |
|---|---|---|
| **Junior** | **4,287** (3,903 list skills) | **java 52%**, api 51%, python 41%, rest 34%, sql 30%, git 27%, mysql 24%, php 18%, nodejs 18%, **spring 18%**, **microservices 18%**, agile 17%, docker 17%, cloud 17%, postgresql 15%, mongodb 15%, csharp 14%, ci-cd 14%, ai 13%, aws 11%, kubernetes 10%, redis 7%, unit-testing 6% (kafka not in top 40) |
| **Middle** | **4,994** (4,844 list skills) | api 69%, **java 52%**, rest 41%, cloud 38%, aws 34%, **spring 32%**, ci-cd 32%, **microservices 31%**, sql 26%, git 26%, docker 25%, ai 24%, postgresql 22%, **observability 19%**, **kubernetes 19%**, python 18%, azure 17%, mysql 17%, **distributed systems 16%**, mongodb 16%, kotlin 13%, **kafka 13%**, unit-testing 12%, **event-driven 12%**, graphql 10%, **redis 9%** (rabbitmq not in top 40) |

([freehire junior](https://freehire.me/insights/roles/backend/junior), [freehire middle](https://freehire.me/insights/roles/backend/middle), [freehire seniority split](https://freehire.me/insights/roles/backend))

- **The junior-to-middle jump:** Kubernetes **10% → 19%**, microservices **18% → 31%**, CI/CD **14% → 32%**, AWS **11% → 34%**, Kafka **not in junior top 40 → 13%**, observability **not in junior top 40 → 19%**, Spring **18% → 32%**. Same pattern as the last four reports.
- **Seniority census, 8 Dec:** 46,677 open Backend roles (was 45,510) — Senior 55,752, Lead 6,454, **Middle 4,994**, **Junior 4,287**, Staff 2,985, Intern 2,005, Principal 721, C-level 145 (levels sum above the total, as published). 30-day growth: Senior **+16,878**, Middle **+1,671**, Lead +1,371, Staff +998, **Junior +935**; every level positive, but junior growth slowed (+1,119 last week).
- **Competition and speed:** median time a Backend posting stays open **22 days** (was 24; "down from 30 days the 30 days before"), **27,207** new postings in the last 30 days (was 27,115), and **5** page views per open posting a month (was 5.7).

### C. Fresh postings sample: 14 remote backend postings, 2 – 8 Dec 2026

*Small, search-biased sample (n=14). Use it for what employers write in backend postings right now, not for market shares. Six of 14 are senior or above (was 7); five are mid-level.*

| # | Role (employer) | Posted | Level | Where | Stack named | Pay stated |
|---|---|---|---|---|---|---|
| 1 | [Java Kafka Backend Developer (Javen Technologies, via Dice)](https://www.dice.com/job-detail/ad8dc27b-baed-48d5-b7ba-694c1aef2206) | ~3 Dec ("5 days ago") | Senior (10+ yr) | Remote, US; 12-month W2 contract | Java, **Spring Boot**, microservices, **Kafka** (must have), event-driven architecture, AWS, REST, distributed systems; preferred Docker, Kubernetes, CI/CD; banking or payments domain preferred | No ("depends on experience") |
| 2 | [Senior Software Engineer – Java Backend (Centric Consulting, via WorkPulse)](https://dailyjobs.remotejobs.synergize.co/job/senior-software-engineer-java-backend-2/) | 8 Dec | Senior (5–8+ yr) | Remote, US (quarterly travel) | Java, **Spring Boot**, REST, **Kafka**, SNS/SQS/Kinesis, pub/sub, **"thoughtful retry logic, and safe, idempotent workflows"**, PostgreSQL, MongoDB, Redis, AWS EKS, unit/integration/contract tests, CI gates, New Relic/Datadog/Splunk, incident response; nice: Terraform/CDK, schema registries, CDC, stream processing; Copilot / Amazon Q | No |
| 3 | [Senior Backend Engineer – Java, 6-month contract (Proximity Works, via Workable)](https://apply.workable.com/j/74E3C3B7B4) | 3 Dec | Senior (7+ yr) | Remote, India | Java, **Spring Boot**, REST, microservices, subscriptions and payments, **"idempotent transaction-processing systems"**, **retries, failures, reconciliation and eventual consistency**, transaction management, **Kafka** or similar, PostgreSQL/MySQL, Redis, AWS, Docker, Kubernetes, CI/CD | No |
| 4 | [Senior Software Engineer, Backend (Aditude, via remotenex)](https://remotenex.us/remote-jobs/remote-senior-software-engineer-backend-64) | 3 Dec | Senior (5+ yr) | Remote, US | **Go** (internals), **Kafka** (clusters, producers/consumers, topics/partitions), distributed systems, AWS/GCP/Azure, concurrency; plus: Arrow, Parquet, Docker, Kubernetes, microservices, Flink / Spark Streaming | No (bonus) |
| 5 | [Remote Golang Engineer (Sky Betting & Gaming, via workpivot)](https://workpivot.online/remote-jobs/remote-golang-engineer-sky-betting-gaming) | 7 Dec | Unstated | Remote (location not stated) | **Go** API backends for a **gaming transactions engine**, MySQL, **Kafka**, Docker, Jenkins, Kubernetes, Prometheus/Grafana, AWS, Terraform | No |
| 6 | [Senior Back-End Developer (Jibble Group, via TheJobsMap)](https://www.thejobsmap.com/job/e2b23e74-3ec5-490f-98be-a2843ae00312) | 3 Dec | Senior (3+ yr) | **Remote, worldwide; UTC to UTC+8** | C#, .NET Core, PostgreSQL, EF Core, message broker (**RabbitMQ** preferred), AWS ECS, OpenAPI | **USD 4,000–5,000/month** |
| 7 | [(Senior/Staff) Backend Engineer (Duna, via Index Ventures)](https://www.indexventures.com/startup-jobs/duna/seniorstaff-backend-engineer/) | 4 Dec | Senior / Staff | Remote, Europe | Node.js, TypeScript, **event sourcing**, Express, Postgres, **RabbitMQ**, Kubernetes, AWS (all "a plus, but not required"); AI features and evaluations as a bonus | No |
| 8 | [.NET Backend Developer, Middle/Senior (umoov, via Alion)](https://alion.io/job/umoov-net-backend-developer-middlesenior) | 8 Dec | Mid / Senior (3+ / 5+ yr) | Remote, Ukraine | C#, .NET 8+, ASP.NET Core, EF Core, SQL Server, Clean Architecture, **CQRS** (MediatR), microservices, message brokers (MassTransit, Azure Service Bus or **RabbitMQ**), Redis, OAuth 2.0/OIDC, xUnit, Docker, CI/CD | No |
| 9 | [Software Engineer – Backend, New Grad (Block, via FresherJobss)](https://fresherjobss.com/job/1458/software-engineer-backend-new-grad) | 2 Dec | **Junior** (new grad) | Remote, US | **Java and Go**, MySQL, Aurora PostgreSQL (ledger and transaction systems), **Kafka** event-driven microservices for payment notifications and **financial reconciliation**, AWS, Terraform, Datadog | No (salary + equity, no range) |
| 10 | [Java Developer – Intermediate (LanceSoft, via workpivot)](https://workpivot.online/remote-jobs/java-developer-intermediate) | 5 Dec | Mid (3–5 yr) | Remote, US; W2 contract | Java 17, **Spring Boot**, microservices, **Kafka** pipelines, AWS (Lambda, S3, SQS, DynamoDB, EKS, Aurora), GitLab CI/CD, Jenkins, Gradle; preferred Spark, Avro, Cassandra | Negotiable (no figure) |
| 11 | [Back End Developer — Java / Spring Boot (Zensar, via remotenex)](https://remotenex.us/remote-jobs/back-end-developer-java-spring-boot-1) | 5 Dec | Mid (3–5 yr) | Remote, India (Pune) | Java, **Spring Boot**, Spring Security, Spring Data, REST, Docker, unit/integration/component tests, CI/CD, Git; nice: MongoDB, **Kafka**, Elasticsearch, Kubernetes | No |
| 12 | [Desenvolvedor(a) Backend, Quarkus Java + PostgreSQL (XTENT Group, via remoty / Himalayas)](https://remoty.work/jobs/167008/) | 7 Dec | Mid; contractor | Remote, Brazil | Java, **Quarkus**, PostgreSQL, REST, external API integrations, Git; plus: Docker, Kubernetes, observability | No |
| 13 | [[Remote] Middle Golang Developer (employer unclear, via remotenex)](https://remotenex.us/remote-jobs/remote-middle-golang-developer-backend-platform) | 5 Dec | Mid (2–4 yr Go) | Remote, US | **Go** (goroutines, channels, `context`), HTTP/gRPC, SQL, Redis/Valkey, Kubernetes, AWS EKS, Docker, unit and integration tests, logs and metrics | No |
| 14 | [Golang developer, internal control (RWB, via freehire)](https://freehire.me/jobs/golang-developer-vnutrennii-kontrol-rwb-klicezad) | 7 Dec | Mid (3+ yr) | Remote (location not stated) | **Go**, PostgreSQL/MongoDB, **Kafka**, ClickHouse, microservices for an e-commerce logistics platform | No |

**Counts across the 14 (mentioned anywhere, including nice-to-have and "or similar" options):**

| Skill | Count | Skill | Count |
|---|---|---|---|
| **Any message broker or queue** | **12** | Relational database (any) | 11 |
| **Kafka** | **9** | Kubernetes / EKS | 11 (5 as nice-to-have or preferred) |
| AWS | 10 | Microservices | 9 |
| Docker / containers | 8 | REST / gRPC / OpenAPI named | 8 |
| Java | 7 | PostgreSQL | 7 |
| CI/CD | 7 | Observability or monitoring tools | 6 |
| **Go** | **5** | **Spring / Spring Boot** | **5** |
| Tests named (unit/integration/contract) | 5 | Redis | 4 |
| Distributed systems named | 4 | Event-driven architecture named | 4 |
| **RabbitMQ** | **3** | **Idempotency / retries / reconciliation named** | **3** |
| Streaming / big data (Flink, Spark, ClickHouse) | 3 | AWS queues (SQS/SNS/Kinesis) | 2 |
| Event sourcing · CQRS | 1 each | **Quarkus** | **1** |
| AI tools mentioned | 2 | CDC / schema registry | 1 |

- **Seniority:** Junior 1, Mid 5, Mid/Senior 1, Senior 5, Senior/Staff 1, unstated 1. Mid-level count rose (4 of 14 → 5 of 14, plus one mid/senior); junior stayed at 1.
- **Remote:** 14 of 14 by search design. By region: US 6, India 2, Brazil 1, Europe 1, Ukraine 1, worldwide 1, not stated 2. **1 of 14** is explicitly open to Vietnam-based engineers (#6, UTC to UTC+8). Last week 1 of 14.
- **Salary stated: 1 of 14** (was 4 of 14). Two others say only "depends on experience" or "negotiable".
- **Contracts:** 4 of 14 are fixed-term or contractor roles (#1, #3, #10, #12), three of them through staffing or consulting firms.
- **Kafka pulled away from RabbitMQ (9 vs 3).** Kafka shows up in Java (6 of 9) and Go (3 of 9) postings; all three RabbitMQ postings are .NET or Node.js. Last week's 7 vs 6 was the outlier.
- **Transaction and messaging wording in postings:** #3 asks for "idempotent transaction-processing systems" and to "handle retries, failures, reconciliation and eventual consistency across distributed services", plus "transaction management, idempotency and data consistency"; #2 asks for "thoughtful retry logic, and safe, idempotent workflows" on Kafka and AWS queues, with schema registries and CDC as a plus; #9 names Kafka for "financial reconciliation" over a ledger in Aurora PostgreSQL; #5 is a Go team running a "transactions engine"; #7 runs on event sourcing with RabbitMQ; #8 asks for CQRS and message brokers. No posting names the transactional outbox or sagas.
- **Excluded candidates:** a senior Go fintech/crypto role that lists sagas, outbox, idempotent consumers and reconciliation loops (re-dated aggregator copy on 7 Dec; first seen on 23 Oct), a senior Java/Quarkus/RabbitMQ role in Brazil (published about a month ago), a Java/Quarkus contract in the Netherlands (hybrid start), a Java/Keycloak/Quarkus role (first seen 2 Sep), a junior Java/Spring Boot staffing role (recruitment began 1 Dec, inside the previous window, and hybrid at client sites), a Go/Kafka role whose only date was "last updated 3 Dec", a Python/RabbitMQ search role ("posted 1wk ago"), several Java/Kafka and Quarkus roles with no publish date, and a training-and-placement programme.

### D. Vietnam: ITviec live counts and first-page read, 8 Dec 2026

- **Counts (8 Dec vs 24 Nov):** "java" **85** (85), "backend developer" **61** (72), "spring boot" **35** (42), "golang" **21** (24), "microservices" **23** (36), "kafka" **18** (19); "quarkus" and "rabbitmq" have no tag page (404, ≈0). ([java](https://itviec.com/it-jobs/java), [backend developer](https://itviec.com/it-jobs/backend-developer), [spring boot](https://itviec.com/it-jobs/spring-boot), [golang](https://itviec.com/it-jobs/golang), [microservices](https://itviec.com/it-jobs/microservices), [kafka](https://itviec.com/it-jobs/kafka))
- **Work model, first-page cards:** kafka **16 office / 2 hybrid / 0 remote** (18 cards); golang **15 / 5 / 0**; spring boot **16 / 4 / 0**; java 18 / 2 / 0; backend developer 17 / 3 / 0; microservices **13 / 4 / 3**. Fifth read running with 0 remote on kafka, golang and spring boot. The 3 remote microservices cards are all "Remote, Vietnam" roles from one HR/payroll software company, posted about 13 days earlier.
- **Stated caps on first pages:** one "up to $3,200" card (java, backend developer and spring boot tags) and one "up to 28M VND" card (≈$1,080, est.; golang and microservices tags). Caps of the same amounts appeared on 24 Nov.
- The Ho Chi Minh City job-alert sample (see What changed) is the other local signal: 12 cards, Java in 7, 3 remote titles.

---

## 2. Must-have vs nice-to-have vs differentiator (junior → mid → senior)

*Synthesis from the frequencies above, the 14 fresh postings and the interview sources in §6.*

| Level | Must-have | Nice-to-have | Differentiator |
|---|---|---|---|
| **Junior** | Java + Spring Boot (or Go); REST; SQL + PostgreSQL; Git; unit tests (JUnit/Mockito); Docker basics | A message queue (Kafka or RabbitMQ); Redis; one cloud (AWS) | A small service that **dedupes events and retries with backoff**, tested |
| **Mid** | Spring Boot or Go in production; PostgreSQL (indexes, transactions); **one broker in depth** (Kafka or RabbitMQ): delivery guarantees, retries, **idempotent handlers**; integration tests (Testcontainers); CI/CD; Docker; one cloud | Kubernetes / EKS; observability; Redis; Quarkus or Jakarta EE; AWS queues (SQS/SNS); streaming (Spark, Flink) | Shipping changes safely while old and new versions coexist; knowing what transactional consumers see (`read_committed`, last stable offset) |
| **Senior** | Distributed systems: messaging, retries, timeouts, idempotent at-least-once handlers, transactional outbox, offset-commit strategy under rebalances, the limits of exactly-once, saga, consistency trade-offs; **reconciliation** between systems; observability; performance and concurrency; system design; on-call / incident response | Event sourcing/CQRS; Kafka Streams/Connect/Debezium; schema registries and CDC; K8s operations; OAuth2/OIDC | **Proving money stays correct under retries and partial failure** (debits, subscriptions, ledgers, reconciliation); ADRs and design docs |

*Change from 1 Dec: reconciliation moves into the senior must-have column (named in #3 and #9, and in the excluded Go fintech role); the mid row adds AWS queues and streaming as nice-to-haves (#2, #4, #10); the mid differentiator adds transactional-consumer behaviour, following this week's Kafka proposal (§3).*

---

## 3. Messaging, transactions and distributed systems: how often, and how tested

### Frequency signals

| Signal | Number | Source |
|---|---|---|
| Kafka postings (all roles, 90d) | **10,496** (share change not published this week) | [Skillenai Kafka](https://skillenai.com/data/skill/kafka) |
| RabbitMQ postings (90d) | **2,204** → Kafka is about **4.8×** RabbitMQ (est.) | [Skillenai RabbitMQ](https://skillenai.com/data/skill/rabbitmq) |
| Event-driven architecture postings (90d) | **4,619** (share **+24.1%**) | [Skillenai EDA](https://skillenai.com/data/skill/event-driven-architecture) |
| Microservices postings (90d) | **13,977** (share change not published) | [Skillenai microservices](https://skillenai.com/data/skill/microservices) |
| Share of Backend Engineer postings | Distributed systems 25.3%, microservices 19.6%, Kafka 19.2%, observability 15.3% | [Skillenai Backend](https://skillenai.com/data/role/backend-engineer) |
| Share of **Middle** Backend postings | observability 19%, distributed systems 16%, **Kafka 13%**, event-driven 12%, redis 9%; RabbitMQ not in top 40 | [freehire middle](https://freehire.me/insights/roles/backend/middle) |
| Share of **Junior** Backend postings | Kafka and RabbitMQ not in top 40; microservices 18%, redis 7% | [freehire junior](https://freehire.me/insights/roles/backend/junior) |
| Top role for each broker | Software Engineer: 40.9% of Kafka postings, 44.0% of RabbitMQ postings; **Backend Engineer 5.9% of Kafka (615) and 11.1% of RabbitMQ (244) postings**; Backend Engineer 6.2% of EDA postings (286) | Skillenai Kafka / RabbitMQ / EDA |
| Roles most likely to require each broker | Kafka: Distributed Systems Engineer 35.2%, **Back-end Engineer 31.3%**, Data Platform Architect 29.2%. RabbitMQ: **Back-end Developer 30.0%**, Integrations Engineer 17.4%, Back-End Developer 12.3% | Skillenai Kafka / RabbitMQ |
| Top Kafka employers | **Wise 163**, Cisco 138, CrowdStrike 107, **Mastercard 104**, **JPMorgan 79**, Bright Vision 67, Twilio 65, State Street 61, **Visa 59**, Reddit 59 | [Skillenai Kafka](https://skillenai.com/data/skill/kafka) |
| Top EDA employers | **Mastercard 68, Wise 60**, CLERA 40, EPAM 36, Bright Vision 30, Salesforce 27, State Street 27, Miratech 26, **Barclays 26**, CBA 26 | [Skillenai EDA](https://skillenai.com/data/skill/event-driven-architecture) |
| Top RabbitMQ employers (3 Dec page) | Xsolla 27, Miratech 23, Encora 19, M-KOPA 18, CLERA 18, Bright Vision 18, Klaviyo 18 | [Skillenai RabbitMQ](https://skillenai.com/data/skill/rabbitmq) |
| Fresh sample (n=14) | Broker or queue named in **12**: Kafka 9, RabbitMQ 3; idempotency / retries / reconciliation named in **3** (two senior, one new-grad); event sourcing 1; CQRS 1; outbox and saga 0 | §1C |
| Vietnam | ITviec "kafka" **18**, "microservices" **23** vs "java" 85 (8 Dec) | ITviec, 8 Dec 2026 |

**Read (interpretation):**
- **Kafka is the broker to lead with** for Java and Go roles: payments and banking firms (Wise, Mastercard, JPMorgan, Visa) lead its employer list, and 9 of 14 fresh postings name it. Visa entered the Kafka top 10 this week.
- **RabbitMQ stays the cross-stack broker** (Back-end Developer is the role most likely to name it; Backend Engineer is 11.1% of RabbitMQ postings vs 5.9% of Kafka postings). This week all three RabbitMQ postings are .NET or Node.js.
- **Reconciliation is the transaction word this week.** Two Java postings and one new-grad posting tie messaging to reconciliation, ledgers or payments correctness. Last week's theme (idempotent retries after a provider timeout) continues in #2 and #3.
- **Kafka proposal KIP-1396** ([wiki](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1396%3A+Consumer+isolation+level+read-committed+by+default), status "Under Discussion"; summarised in the [Kafka Monthly Digest, November 2026](https://developers.redhat.com/blog/2026/12/02/kafka-monthly-digest-november-2026)) proposes `read_committed` as the default consumer and share-group isolation level from Kafka 5.0. Its compatibility section says consumers "will no longer see aborted transactional records" and that progress "will be held back to the Last Stable Offset if there are any open transactions on a partition". New note: [read_committed and the last stable offset: how open transactions hold consumers back](../../learning-material/backend-engineering/messaging-and-transactions/read_committed%20and%20the%20last%20stable%20offset%20-%20how%20open%20transactions%20hold%20consumers%20back.md).

### How it's tested in interviews

*Unchanged from the baseline; no new interview-format survey this window. Sources are prep sites and vendor surveys (secondary).*

1. **System design round** (38% of technical tests per [CoderPad 2026](https://coderpad.io/survey-reports/coderpad-state-of-tech-hiring-2026/)): checkout, payment, wallet transfer, subscriptions, notifications. Expected: local transactions, **no 2PC**, **transactional outbox**, **saga** with compensations, **retries with backoff and timeouts**, **idempotent consumers**, **DLQ**, **reconciliation** jobs for "our side vs their side".
2. **Kafka deep-dive:** partitions and ordering; consumer groups and rebalancing; offset commits; idempotent producer and transactions; why exactly-once covers Kafka-to-Kafka only; **what `read_committed` consumers see while a transaction is open**; consumer lag; schema changes while producers and consumers run different versions; what happens when the dead-letter publish itself fails.
3. **Database and concurrency:** isolation levels and anomalies; optimistic vs pessimistic locking; "two requests withdraw from the same account"; idempotency keys on POST.
4. **Debugging scenarios:** "users get charged twice", "the provider timed out; did the debit go through?", "consumer lag grows after a deploy", "one partition stopped moving", "a consumer is stuck although new records keep arriving" (an open transaction, est.).

---

## 4. Go vs Spring Boot vs Quarkus

| Signal | Go | Spring Boot | Quarkus |
|---|---|---|---|
| Global postings, 90d (Skillenai, latest) | **19,795** (share change not published) ¹ | **6,737** (share **+3.2%**) | **249** (share change not published) |
| Share of Backend Engineer postings | **28.4%** | (Java 27.4%) | n/a (Backend Engineer is 2.0% of Quarkus postings) |
| Top employers | Capital One 707, Cisco 506, SpaceX 243, **Stripe 232**, Uber 195, NVIDIA 193, GitLab 185, Anduril 183, Grafana Labs 163, CrowdStrike 149 | **Mastercard 305**, Wise 124, JPMorgan 89, Capco 76, VY Systems 74, **Barclays 72**, Fmr 56, Cisco 54, Citi 52 | General Motors 11, Encora 10, Motorola Solutions 9, Cisco 7, Soficonv 6, Tealium 5 |
| Paired skills (Skillenai) | Python, Kubernetes, Java, AWS, CI/CD | Java, microservices, CI/CD, AWS, Kubernetes | Java, Spring Boot, Kubernetes, CI/CD, Docker |
| Fresh sample (n=14) | **5** (one junior with Java, two mid, one senior, one unstated; 4 name Kafka) | **5** (Spring / Spring Boot; 3 senior, two of them contracts; 2 mid, one a contract) | **1** — a mid Quarkus + PostgreSQL contractor role in Brazil |
| freehire junior / middle | go not in junior or middle top 40 | spring 18% junior / 32% middle | not in either top 40 |
| Vietnam ITviec (8 Dec) | **21** (was 24) | **35** (was 42; Java 85) | no tag page (≈0) |
| Release news | – | No Spring Boot release in the window; 4.2.0 (19 Nov) is the latest feature release ([blog](https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now/)) | **New release cadence** (7 Dec): feature release every 2 months with patches 2 and 6 weeks later, LTS every 6 months maintained 12 months; 3.40 is the last 3.x release (LTS until end of Sep 2027); 4.0.2 scheduled 9 Dec, 4.1.0 27 Jan 2027, 4.2 LTS end of Mar 2027 ([blog](https://quarkus.io/blog/quarkus-4-release-cadence/)) |

¹ "Go" is an ambiguous word; treat Skillenai's count as an upper bound.

Sources: [Skillenai Go](https://skillenai.com/data/skill/go), [Skillenai Spring Boot](https://skillenai.com/data/skill/spring-boot), [Skillenai Quarkus](https://skillenai.com/data/skill/quarkus). SO 2026 and Java-org survey figures remain in the baseline [Earlier data](backend-job-market-2026-10-30.md#earlier-data-21-oct-and-28-oct).

**Verdict (unchanged direction):**
- **Spring Boot is the primary stack.** Its share growth eased again (+3.2%), but Java leads the Ho Chi Minh City alerts (7 of 12 cards), the ITviec "java" tag held at 85 while other tags shrank, and banks and payments firms lead its employer list.
- **Go is the second language for remote and global product companies.** It appears in 5 of 14 fresh postings (was 3), including two mid-level roles and a new-grad role paired with Java; it leads Java by 1.0 point in the Backend Engineer list.
- **Quarkus: concepts only.** 249 postings globally, about **3.7%** of Spring Boot's count (est.). The new cadence (LTS every six months, 4.2 LTS at the end of March 2027) gives a stable target for comparison lessons on the Java 21 baseline.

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
- **ITviec first-page caps (8 Dec):** "up to $3,200" on one Java card and "up to 28M VND" (≈$1,080, est.) on one Go card; both also seen on 24 Nov.

### Remote / international (USD / month)

| Source | Back-end | Notes |
|---|---|---|
| [Second Talent APAC benchmark, Oct 2026](https://www.secondtalent.com/apac-salary-benchmark/) (vendor, carried over) | **Southeast Asia back-end family:** junior **$2,500** ($1,800–3,300), mid **$3,300** ($2,500–4,300), senior **$4,500** ($4,300–5,600), lead $5,400. **Vietnam back-end senior median: $4,600** | Remote contractor rates |
| [Second Talent, Vietnam rates 2026](https://www.secondtalent.com/resources/true-cost-outsource-software-development-vietnam/) (vendor) | Mid **$3,400–4,900** · Senior **$4,900–7,000** · Lead/Architect $7,000–9,800 | Unchanged |
| Fresh sample (n=1 with pay) | Worldwide senior .NET/RabbitMQ role (UTC to UTC+8) **USD 4,000–5,000/month** ($48–60K/yr) | One posting; open to Vietnam by time zone |
| Global reference ([SO 2026 comp](https://survey.stackoverflow.co/2026/work/data/compensation)) | Back-end median **$85,296/yr** | Mostly US/EU respondents; baseline figure |

**Read (est.):** unchanged. Remote contractor rates for a Vietnam-based mid backend engineer are around **$2,500–4,300/mo** and a senior around **$4,300–5,600/mo**, roughly **2–3×** the local ITviec medians for 3–8 years. The single stated salary this week ($4,000–5,000/month for a senior, Vietnam-open by time zone) sits inside the vendor senior band.

---

## 6. Typical interview formats and common topics

*Unchanged from the baseline; not re-surveyed this window.*

- **Market-wide (CoderPad 2026, ~650 respondents):** algorithmic 43%, real-world scenarios 38%, system design 38%, pair programming 30%, code review 21%, debugging 19%. 46% of companies allow AI in interviews in some form; the skill signals are catching AI mistakes (66%) and explaining trade-offs (56%).
- **Backend loop (mid/senior):** recruiter → coding (DSA or a practical service task) → **system design** (seniors often get 2 rounds) → **deep-dive** (Spring internals or Go concurrency, DB and transactions, Kafka) → behavioural.
  - **Spring:** DI and bean lifecycle; `@Transactional` propagation and pitfalls; **JPA N+1**; connection pools; virtual threads.
  - **Go:** goroutines, channels, `context` cancellation, races (`-race`), worker pools (named directly in #13).
  - **Messaging:** see §3.
- **Signals in this week's postings:** incident response and "production debugging" are named in #2, #3 and #13; one HR/payroll software employer in the alert sample states that it may use AI tools to review applications and that it verifies candidate identity and location ([job page](https://employmenthero.com/jobs/position/employment-hero-intermediate-backend-engineer-remote-vietnam-cvp1o/)).
- **Vietnam specifics (est.):** outsourcing firms run a shorter loop (tech interview, English check; this week also Mandarin or Japanese for two cards). Foreign in-house and remote employers add system design.

---

## 7. Trends

**Fewer published share changes; the two that remain keep slowing**
- Skillenai withdrew share-change figures for Kafka, Go, microservices, RabbitMQ and Quarkus ("comparable posting coverage is insufficient"). Spring Boot **+3.2%** and event-driven architecture **+24.1%** are the only backend skills with a published change; EDA has slowed four weeks running but is still the fastest-rising backend skill tracked. Mastercard (68) and Wise (60) still lead EDA postings.

**Backend Engineer mix: databases, CI/CD and cloud up**
- PostgreSQL (+1.0), CI/CD (+1.0), Kubernetes (+0.9), AWS and Docker (+0.8 each) rose in the Backend Engineer list; distributed systems and observability fell 0.4 each. Redis entered freehire's middle top 40 at 9%.

**Kafka transactions on the agenda; Quarkus slows its release train**
- [KIP-1396](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1396%3A+Consumer+isolation+level+read-committed+by+default) proposes `read_committed` as the default for consumers and share groups in Kafka 5.0 (Under Discussion). November also brought a group of share-group KIPs (selective redelivery, redelivery delay and backoff, Connect sink support, adaptive assignment) ([digest](https://developers.redhat.com/blog/2026/12/02/kafka-monthly-digest-november-2026)).
- **Apache Kafka:** 4.4.1 and 3.9.3 are in progress (3.9.3 planned for December); 4.5.0 KIP freeze is 13 Jan 2027. No release in the window.
- **RabbitMQ:** no stable release in the window; 4.4.1 (16 Nov, UTC) is the latest stable per the [server releases](https://github.com/rabbitmq/rabbitmq-server/releases).
- **Quarkus** moves to a feature release every two months and an LTS every six ([blog](https://quarkus.io/blog/quarkus-4-release-cadence/)).

**Backend open-role census keeps growing; postings close faster**
- freehire's Backend census is **46,677** (was 45,510); median time-to-close **22 days** (was 24); 27,207 new postings in 30 days. Middle 4,994, Junior 4,287 open roles; junior 30-day growth slowed to +935.

**AI in backend postings: named less in the fresh sample**
- Fresh sample **2 of 14** mention AI tooling (was 6 of 14): one lists Copilot and Amazon Q in daily delivery (#2), one wants AI features and evaluations as a bonus (#7). In the alert sample, one HR/payroll software employer describes itself as "AI First" and expects AI coding agents in daily work. Broad keyword; directional only.

**Vietnam: local tags smaller, still office-first**
- ITviec backend-related tags shrank between 24 Nov and 8 Dec except "java" (flat at 85). The job-alert sample shifted back to outsourcing firms (6 of 12 cards). With n=12 and a year-end period this may be digest mix, not a market change.

---

## 8. Recommended skill priority list (junior → mid backend)

*Order follows the baseline backend phases; changes from this week's data are marked **new**.*

### Stage 1: Junior foundations
1. **Java 21 + Spring Boot:** REST with OpenAPI, validation, error handling, JPA/Hibernate (including **N+1**); `RestClient` for outbound HTTP. *(Java 52% of junior freehire postings; Java in 7 of 14 fresh postings and 7 of 12 alert cards.)*
2. **SQL + PostgreSQL transactions:** joins, indexes, isolation levels, lost update. *(PostgreSQL 25.7% of Backend Engineer postings, the largest gain this week; 7 of 14 fresh postings.)*
3. **Testing:** JUnit 5 + Mockito, then Testcontainers integration tests. *(Tests named in 5 of 14.)*
4. **Git, Maven, Docker, a CI pipeline (GitHub Actions).** *(Docker in 8 of 14; CI/CD in 7 of 14.)*

### Stage 2: Strong junior
5. **Idempotent consumer + retries with backoff, on RabbitMQ first.** A notifications consumer that dedupes by event id, retries with growing backoff and records history in PostgreSQL. *(Backend Engineer is 11.1% of RabbitMQ postings.)*
6. **Payments on the orders API with idempotency keys**, plus a first AWS deploy, including the provider-timeout exercise. **new — add a nightly reconciliation job** that compares local payment records with a provider export and flags missing, duplicate and mismatched entries. *(Reconciliation named in #3 and #9.)*
7. **Auth (JWT/OAuth2 basics).**
8. **Kubernetes basics** (deploy the service, readiness and liveness probes). *(Kubernetes/EKS named in 11 of 14, 6 as a requirement.)*

### Stage 3: Mid-level
9. **Kafka with Spring for Apache Kafka:** keys and partitions, consumer groups, offset commits, retries/DLT, consumer lag, the dead-letter-publish failure case. **new — add transactional consumers:** set `isolation.level` explicitly, and show how an open transaction holds a `read_committed` consumer at the last stable offset (new note). *(Kafka in 9 of 14 fresh postings; KIP-1396.)*
10. **Reliability patterns:** transactional outbox, saga with compensations, timeouts and circuit breakers, what exactly-once does and does not cover, schema evolution and upgrade order, **reconciliation loops**.
11. **Observability** (structured logs, Prometheus/Grafana, OTel traces across async hops). *(6 of 14.)*
12. **Redis caching.** *(Redis in 4 of 14; 9% of middle postings.)*
13. **Hexagonal architecture** as the structure for the payments/orders service.

### Later: Go and architect track
14. **Go** as the second language, porting one service with a Kafka or RabbitMQ consumer. *(Go 28.4% of Backend Engineer postings; Go in 5 of 14 this week, two of them mid-level and one new-grad with Java.)*
15. **Quarkus**, 1–2 comparison lessons on the Java 21 baseline, targeting the 4.2 LTS line when it ships. **System design** practice (payments, wallet, subscriptions, notifications), ADRs. Event sourcing/CQRS as a reading topic (#7, #8).

---

## 9. Backend path vs the market

*Checked against this week's 14 fresh postings and freehire junior/middle data. The full 28 Oct gap analysis remains in the baseline [Earlier data](backend-job-market-2026-10-30.md#28-oct-gap-analysis-backend-path-vs-the-market); this section only records what this week's data adds or confirms.*

| Path element | This week's evidence | Verdict |
|---|---|---|
| Spring Boot CRUD + PostgreSQL + tests (Stage 1) | Java 7/14, Spring 5/14, PostgreSQL 7/14, tests 5/14; two mid Java/Spring Boot postings (#10, #11) ask for 3–5 years with REST, Docker and CI/CD | **Covered, keep** |
| API idempotency and retries (Stage 2) | #2 asks for "safe, idempotent workflows" and retry logic; #3 for idempotent transaction processing | **Covered, keep** |
| Reconciliation | #3 and #9 name reconciliation; the excluded Go fintech role lists "reconciliation loops" | **Gap: add a reconciliation exercise to Stage 2** |
| Messaging basics (Stage 3) | Brokers or queues in 12/14; Kafka 9/14, RabbitMQ 3/14 | **Covered; keep RabbitMQ first, then Kafka** |
| Transactional consumers | KIP-1396 proposes `read_committed` by default in Kafka 5.0; existing exactly-once note covers the setting but not the last-stable-offset stall | **Gap: covered by the new note this week** |
| Observability (Stage 3) | 6/14 name observability or monitoring tools; 19% of middle postings | **Covered, keep** |
| Kubernetes | 11/14 (6 as a requirement); 19% of middle postings | **Gap from 28 Oct still stands: basics now placed at the end of Stage 2** |
| Quarkus awareness | 1/14; 249 postings globally; new LTS cadence | **Keep as 1–2 comparison lessons, not a primary stack** |
| Outbox / saga / exactly-once limits | Named in no sampled posting this week (saga and outbox only in the excluded Go fintech role) | **Keep as interview depth; no change** |
| Event sourcing / CQRS | 1 each (#7, #8) | **Reading topic only** |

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
13. **new — Kafka consumer configs (`isolation.level`) and producer configs (`transaction.timeout.ms`)**: https://kafka.apache.org/44/configuration/consumer-configs/ · https://kafka.apache.org/44/configuration/producer-configs/
14. **new — KIP-1396, consumer isolation level read-committed by default**: https://cwiki.apache.org/confluence/display/KAFKA/KIP-1396%3A+Consumer+isolation+level+read-committed+by+default
15. **new — Quarkus 4 release cadence**: https://quarkus.io/blog/quarkus-4-release-cadence/

Optional extras: [A Tour of Go](https://go.dev/tour/) · [Quarkus Kafka guide](https://quarkus.io/guides/kafka) · [System Design Primer](https://github.com/donnemartin/system-design-primer)

*(Link check, 8 Dec 2026: 85 unique URLs in this report were checked with a scripted request; 76 returned HTTP 200. Nine returned 403 to the scripted check: three remotenex pages, two workpivot pages, the Alion umoov page, the Employment Hero about page, the Red Hat Kafka digest and the WorkPulse Centric posting. All but the WorkPulse page had loaded in a normal fetch earlier the same day; the WorkPulse posting text was read from a search-engine copy.)*

---

## Caveats

- **Sixth weekly report in the backend-engineer series.** "What changed" compares against the 1 Dec report (7 days). Skillenai pages refresh on different days inside the window and comparison windows overlap by most of their 90 days, so share moves are posting-mix signals, not a clean week of new hiring.
- **Skillenai** measures posting mix, not hiring volume. This week most skill pages publish no share change, so Kafka, Go, microservices, RabbitMQ and Quarkus are compared on raw 90-day counts only, which move with index coverage. "Go" may be inflated by the ambiguous word.
- **freehire** counts a skill anywhere in a posting (including nice-to-have), so its figures are a ceiling. Its census grew again (45,510 → 46,677).
- **Fresh-postings sample (n=14) is small and search-biased.** Remote share is 100% by design. The Kafka (7 → 9), RabbitMQ (6 → 3), Go (3 → 5) and stated-pay (4 → 1) swings reflect what the searches surfaced. Most postings were read through aggregators (Dice, WorkPulse, Workable, remotenex, workpivot, TheJobsMap, Index Ventures, Alion, FresherJobss, remoty, freehire), and "posted" dates come from those pages; #1 is dated from a relative "5 days ago". One aggregator page (#13) gives conflicting employer descriptions, so its employer is marked unclear.
- **Hiring-company classification** uses the company's own site or LinkedIn company page; three of 21 employers are marked unclear rather than guessed. Company sizes and HQs are filled only where the source states them. The job-alert and fresh samples have very different employer mixes (local alert digests vs remote web search), so the combined split is descriptive, not a market share.
- **ITviec** counts are a single read on 8 Dec compared with 24 Nov (two weeks apart, since 1 Dec could not be read). Work-model counts are from first-page cards only.
- **Salaries:** ITviec figures are self-reported 2025 survey medians; Second Talent is a vendor rate card; Paymetric Labs does not publish its method. Only 1 of 14 sampled postings stated pay. Currency conversions (VND→USD at ≈26,000) are estimates.
- **Interview topic lists** come from prep sites and a vendor survey (secondary), carried over from the baseline.
- **Job-alert data** is alert titles and card text only, from a sample of 18 job-alert emails dated 2 – 8 Dec (7 backend-relevant, 12 cards, 2 of them repeats). No personal data, recruiter names or contacts are included.
