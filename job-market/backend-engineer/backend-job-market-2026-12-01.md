# Backend Engineer Job Market 2026-12-01: Go · Spring Boot · Quarkus · Kafka · RabbitMQ

**Date:** 1 Dec 2026
**Purpose:** Backend-only market facts for Go, Spring Boot, Quarkus, Kafka and RabbitMQ roles, with extra attention to transaction and messaging skills.
**Coverage:** weekly **Backend Engineer** report. Job-alert window **25 Nov – 1 Dec 2026** (alerts up to 24 Nov were counted in the previous report, so there is no overlap); fresh postings sampled from **25 Nov – 1 Dec 2026**; index data as of **26 Nov – 1 Dec 2026**.
**Builds on:** [backend-job-market-2026-11-24.md](backend-job-market-2026-11-24.md) (previous weekly report) and [backend-job-market-2026-10-30.md](backend-job-market-2026-10-30.md) (series baseline). Backend figures from the older combined reports remain in the baseline's [Earlier data](backend-job-market-2026-10-30.md#earlier-data-21-oct-and-28-oct).

> **How to read the numbers**
> - **Skillenai** = a job-posting index (90-day rolling windows; Backend Engineer page says "as of 1 Dec 2026"). It shows how often a skill shows up in postings, not total hiring. Skill pages refresh on different days (Spring Boot, event-driven architecture and RabbitMQ 26 Nov; Quarkus 29 Nov; Kafka, Go and microservices 1 Dec). The Backend Engineer page still does **not** publish an adjusted demand-share change ("comparable posting coverage is insufficient").
> - **freehire** = a posting aggregator that splits Backend by seniority (updated 1 Dec 2026). It counts a skill if it appears *anywhere* in a posting, including as a nice-to-have, so its percentages are a ceiling. Last week's coverage jump is used as the new base; this week compares against it.
> - **ITviec counts: not refreshed this week.** Every itviec.com tag page returned **HTTP 403** (bot protection) to both scripted and normal fetches on 1 Dec 2026. A search-engine copy of the kafka tag page showed "18" and "20 kafka jobs" in two cached versions with no date, so they are not compared. The 24 Nov counts stay the latest Vietnam read.
> - **LinkedIn search snapshot:** not repeated this week. The 13 Nov snapshot (47 cards) stays the latest LinkedIn work-model read.
> - **Fresh-postings sample** = 14 public backend postings first posted **25 Nov – 1 Dec 2026**, found by web search for remote Go / Spring Boot / Quarkus / Kafka / RabbitMQ roles. **This is a small, search-biased sample (n=14), not a census.** All are remote (one is "remote or onsite by project") because the searches asked for remote, so it says nothing about the remote share of the market. Excluded: postings first posted before 25 Nov (several re-dated aggregator copies, including a junior Go fintech role already in last week's sample), hybrid or office-first roles, a posting with no publish date, and an aggregator listing labelled as a demo job.
> - **Job-alert sample** = aggregate counts from a sample of job-alert emails, mostly job titles. No personal data, recruiter names or contacts are included.
> - **Hiring companies** = each employer in the job-alert sample and the fresh sample, classified from its own website or LinkedIn company page (or, where noted, the company's own words in its posting).
> - Anything marked **(est.)** is an estimate or conversion made for this report. VND→USD uses about **26,000 VND/USD**, which is approximate.

---

## Top skills at a glance (1 Dec 2026)

**Backend — learn these first**

1. **Java + Spring Boot** for Vietnam and fintech — Java **27.0%** of Backend Engineer postings, down from 27.2% ([Skillenai Backend](https://skillenai.com/data/role/backend-engineer)); Spring Boot **6,532** postings across all roles, demand share **+4.6%** (was +7.6%) ([Skillenai Spring Boot](https://skillenai.com/data/skill/spring-boot)); java **52%** of junior and **53%** of middle Backend postings on freehire; Java named in **16 of 18** backend alert cards and in **8 of 14** fresh postings, Spring / Spring Boot in **6 of 14**.
2. **REST API design** — api **51%** of junior and **68%** of middle Backend postings, rest **35% / 41%** ([freehire junior](https://freehire.me/insights/roles/backend/junior), [freehire middle](https://freehire.me/insights/roles/backend/middle)); REST, SOAP or gRPC named in **7 of 14** fresh postings.
3. **PostgreSQL + SQL** — PostgreSQL **24.7%** of Backend Engineer postings (was 24.2%); **8 of 14** fresh postings name PostgreSQL and **10 of 14** name a relational database.
4. **A message broker: Kafka and RabbitMQ** — Kafka **19.1%** of Backend Engineer postings (was 18.7%); in the fresh sample **11 of 14** name a broker or queue: **Kafka 7, RabbitMQ 6** (counting "and/or" options and nice-to-haves). **4 of 14** spell out idempotency, retries or delivery semantics.
5. **Distributed systems / microservices + Kubernetes** — distributed systems **25.7%**, Kubernetes **31.6%**, microservices **19.0%** of Backend Engineer postings; Kubernetes or OpenShift in **4 of 14** fresh postings.

*Python (36.8%), AWS (33.6%) and Go (28.1%) remain higher in the global Backend Engineer list. Go now leads Java by 1.1 points (was 0.5). They matter for the global remote market; the order above weights Vietnam and the Java/Spring stack.*

---

## What changed this week (24 Nov → 1 Dec 2026)

**Job-alert sample: 16 alerts.** A sample of 16 job-alert emails dated 25 Nov – 1 Dec was counted. **6 were backend-relevant** (5 digests from a remote Java backend search set to Ho Chi Minh City, plus one QA-search digest that also carried two Java cards). The other 10 were QA/test, industrial or logistics automation, or DevOps. All were automated digests; none came from a named recruiter, and none of the backend-relevant alerts stated a salary range.

**The five changes worth acting on**

| # | Change | 24 Nov | 1 Dec | Read |
|---|---|---|---|---|
| 1 | **Spring Boot, Kafka and event-driven architecture all slowed; Go held** | Spring Boot +7.6%, Kafka +6.1%, EDA +37.3%, microservices +4.5%, Go +9.3% | **Spring Boot +4.6%**, **Kafka +3.1%**, **EDA +30.0%**, microservices +3.6%, **Go +9.1%** | Second slowdown in a row for EDA, and the first clear one for Spring Boot and Kafka. Spring Boot (6,671 → 6,532) and Kafka (10,176 → 10,067) 90-day counts dipped slightly. Go leads Java in the Backend Engineer list by **28.1% vs 27.0%** (was 27.7% vs 27.2%). |
| 2 | **Job-alert sample: product companies replaced outsourcing as the main poster** | 7 of 28 alerts backend-relevant (25%); outsourcing firms 9 of 16 cards; 0 remote titles | **6 of 16 (38%)**; outsourcing firms **3 of 18 cards**; product companies **5 of 18**; **1 remote title** | Four of the five product employers are payments or fintech (an e-wallet, a cross-border payments firm, a banking-domain fintech, a crypto exchange). One consultancy posted 4 cards. Go, Kafka, RabbitMQ and Quarkus still never appear in alert titles. |
| 3 | **Fresh sample: RabbitMQ nearly caught Kafka, and transaction wording became common** | Broker in 9 of 11 (Kafka 6, RabbitMQ 3); idempotency / delivery guarantees named in 1 | **Broker in 11 of 14 (Kafka 7, RabbitMQ 6)**; idempotency, retries or delivery semantics named in **4**; saga 1; event sourcing / CQRS 1 | One senior Go posting opens with "The provider timed out. Did the debit go through?" and asks for idempotent wallet debits, credits and rollbacks under retries. RabbitMQ shows up in .NET, Node.js and Go postings as well as Java. A search-mix effect is likely; see caveats. |
| 4 | **Framework releases: Quarkus 4.0, Spring Boot 4.2, Spring for Apache Kafka 4.2** | Not covered | **Quarkus 4.0** (25 Nov; Java 21 minimum, Vert.x 5, Hibernate ORM 8); **Spring Boot 4.2** (19 Nov; AMQP 1.0 support incl. RabbitMQ, RestTemplate deprecated); **Spring for Apache Kafka 4.2** (19 Nov; new `maxRecoveryFailures`) | The Spring Kafka change targets a classic messaging failure: a dead-letter publish that keeps failing. New teaching note this week (see §3). Quarkus is now indexed at **233** postings (was 230); Backend Engineer is 2.6% of them. |
| 5 | **freehire census kept growing; postings close faster** | 41,044 open Backend roles; median time to close 28 days; Middle 4,057, Junior 3,735 | **45,510**; **24 days**; **Middle 4,791, Junior 4,231** | Shares on the new base barely moved, except **kafka in middle postings 14% → 12%** and microservices 33% → 31%. New postings in the last 30 days: 25,203 → **27,115**. |

**Backend skill shares, 24 Nov → 1 Dec** (Skillenai, Backend Engineer; 3,142 → **3,128** postings; shares are of all postings in the window, so treat moves under 0.5 points as rounding):

| Skill | 24 Nov | 1 Dec | Skill | 24 Nov | 1 Dec |
|---|---|---|---|---|---|
| Python | 36.1% | **36.8%** | TypeScript | 19.6% | 19.5% |
| AWS | 33.4% | 33.6% | Kafka | 18.7% | 19.1% |
| Kubernetes | 31.0% | **31.6%** | Microservices | 18.5% | **19.0%** |
| Go | 27.7% | 28.1% | SQL | 17.7% | 17.7% |
| Java | 27.2% | 27.0% | Observability | 16.4% | **15.7%** |
| Distributed systems | 25.6% | 25.7% | Redis | not in top 15 | 15.2% |
| PostgreSQL | 24.2% | **24.7%** | Node.js | 15.1% | not in top 15 |
| CI/CD | 22.7% | **23.2%** | Docker | 22.4% | 22.6% |

Over the week the biggest moves are **Python +0.7 points, observability −0.7, Kubernetes +0.6**, and PostgreSQL, CI/CD and microservices each +0.5. Redis came back into the published top 15 and Node.js dropped out (the reverse of last week).

**Messaging and stacks, all roles (Skillenai 90-day totals).** Totals move partly because the index changes, so read the *share change*, not the raw count:

| Signal | 24 Nov | 1 Dec | Share change (latest page) |
|---|---|---|---|
| Kafka postings | 10,176 | **10,067** | **+3.1%** (was +6.1%) |
| RabbitMQ postings | 2,127 (19 Nov page) | **2,107** (26 Nov page) | not published |
| Event-driven architecture | 4,071 | **4,294** (26 Nov page) | **+30.0%** (was +37.3%) |
| Microservices | 13,505 | **13,493** | **+3.6%** (was +4.5%) |
| Go | 18,785 | **18,843** | **+9.1%** (was +9.3%) |
| Spring Boot | 6,671 | **6,532** (26 Nov page) | **+4.6%** (was +7.6%) |
| Quarkus | 230 (23 Nov page) | **233** (29 Nov page) | not published |

**freehire Middle Backend, 24 Nov → 1 Dec** (3,970 → **4,685** postings listing skills): kafka 14% → **12%**, rabbitmq not in top 40 (unchanged), event-driven 11% → 11%, microservices 33% → **31%**, spring 33% → 33%, java 53% → 53%, postgresql 22% → 22%, kubernetes 19% → **18%**, ci-cd 30% → **31%**, observability 20% → **19%**, distributed systems 17% → 17%, redis not in top 40 (unchanged), api 68% → 68%.

**Job-alert sample (aggregate, 25 Nov – 1 Dec):**
- **6 of 16 alerts (38%) were backend-relevant**, up from 25%. They carried **18 backend or backend-adjacent title cards from 14 employers**. Two pairs may be the same opening listed twice (one software studio appears under two company-page names; one consultancy lists both "Java Developer (Junior/Middle)" and "Java Developer (Camunda) (Junior/Middle)"), so unique openings are **16–18**.
- Titles (aggregate): Principal Java/Kotlin Engineer (Spring Boot, Banking domain), Java Backend Developer, Junior/Middle Software Engineer (Java), Java Software Engineer (Mid/Senior), Java Software Engineer, Java Developer (×4 employers), Java Developer (Junior/Middle), Java Developer (Camunda) (Junior/Middle), Java Tech Lead, Backend Java Developer, Senior Java Developer (×2 cards), JavaEE Developer (EJB, English), Fullstack Engineer (APAC Remote), Full Stack Engineer (APAC).
- **Seniority in the 18 cards:** 3 junior-to-middle, 1 mid-to-senior, 3 senior (two titles plus one ad asking for 6–8 years), 2 lead or principal, 9 unstated. Last week: 1 junior, 3 middle, 5 senior, 7 unstated of 16.
- **Remote: 1 title** explicitly remote (a crypto exchange's APAC-remote full-stack role); a second full-stack card comes from an employer-of-record firm and says only "APAC". Last week 0.
- **Go, Kafka, RabbitMQ and Quarkus: zero hits in alert titles** (Kafka, RabbitMQ and Quarkus have not appeared in alert titles in any backend report so far). Spring Boot appears in one title, Kotlin in one, Camunda in one, Java EE/EJB in one.
- **No salary ranges were stated in any backend-relevant alert.**
- **Who posts:** product companies **5 of 18 cards**, a consultancy **4**, in-house IT at non-tech firms **4**, outsourcing **3**, staffing 1, unclear 1 (see Hiring companies below). Two employers (a US insurer's Vietnam backend role and an IT-services firm) also appeared last week.

---

## Hiring companies (job-alert sample 25 Nov – 1 Dec, and fresh-postings sample)

Each company is classified from its own website or its LinkedIn company page (or, where noted, the company's own words in its posting). "–" means the source does not state it. Types: **product** company; **consultancy or agency**; **outsourcing or offshore service**; **staffing or recruiter** posting for an unnamed client; **other** (bank, insurer, retailer, logistics, restaurant group, in-house IT); **unclear** where sources are missing or conflict.

| Company | Sample | Type | Industry | Size | HQ | Roles posted (backend cards / postings) | Source |
|---|---|---|---|---|---|---|---|
| Money Forward Vietnam | Alerts | Product company | Fintech services for companies and individuals | – | Japan (parent) | Principal Java/Kotlin Engineer (Spring Boot, Banking domain) | [site](https://moneyforward.vn) |
| MoMo (M_Service) | Alerts | Product company | Finance app / e-wallet | – | Vietnam | Junior/Middle Software Engineer, Java | [site](https://www.momo.vn/) |
| Zalo (VNG) | Alerts | Product company | Messaging and internet services | – | Vietnam | Java Software Engineer (Mid/Senior) | [Zalo](https://zalo.me/), [VNG](https://www.vng.com.vn/) |
| Ant International | Alerts | Product company | Cross-border digital payments | – | – | Java Software Engineer | [site](https://www.ant-intl.com/en/) |
| Binance | Alerts | Product company | Crypto exchange | – | – | Fullstack Engineer - Square (APAC Remote) | [about](https://www.binance.com/en/about) |
| Amaris Consulting | Alerts | Consultancy or agency ("independent technology consulting firm") | Technology consulting | 7,600+ people (own site) | – | Java Developer; Java Developer (Junior/Middle); Java Developer (Camunda) (Junior/Middle); Java Tech Lead | [about](https://www.amaris.com/about-us/) |
| DXC Technology | Alerts | Outsourcing or offshore service | Enterprise IT services | – | – | Java Developer | [site](https://dxc.com/) |
| L4 Studio (also listed as "EL4 - Software Studio") | Alerts | Outsourcing or offshore service (software development services for startups and SMEs) | Custom software | – (2,412 LinkedIn followers) | Vietnam | Senior Java Developer (2 cards) | [site](https://l4studio.net), [LinkedIn](https://www.linkedin.com/company/el4-software-studio/) |
| VMG Media JSC | Alerts | Other (telecom value-added, digital media and e-identity services group) | Telecom and media | – | Vietnam | Java Developer | [site](https://vmgmedia.vn) |
| Golden Gate Restaurant Group | Alerts | Other (restaurant group, in-house IT) | Restaurants | 40+ brands, 500 restaurants (own site) | Vietnam | Java Developer (Hanoi) | [site](https://ggg.com.vn/) |
| CEVA Logistics | Alerts | Other (logistics, in-house IT) | Logistics | – | – | JavaEE Developer (EJB, English) | [site](https://www.cevalogistics.com/en/about-us) |
| Colonial Surety Company | Alerts | Other (insurer) | Insurance | 11–50 | US | Backend Java Developer - VN (also last week) | [site](https://www.colonialsurety.com/), [LinkedIn](https://www.linkedin.com/company/colonial-surety-company/) |
| RemotePeople | Alerts | Staffing or recruiter (employer-of-record and recruitment firm; client not named) | Employer of record, global payroll | – | – | Full Stack Engineer (APAC) | [site](https://remotepeople.com) |
| Exasoft | Alerts | Unclear (own site only says "Technology & Talent Solutions") | IT services / talent (per secondary listings) | – | Singapore (per its postings) | Java Backend Developer (6–8 years) | [site](https://exasoftglobal.com/), [LinkedIn](https://linkedin.com/company/exasoftglobal) |
| Just Eat Takeaway.com | Fresh #7 | Product company | Online food delivery | – | – | Senior Software Developer (Backend), Logistics | [site](https://www.justeattakeaway.com/) |
| PropertyRadar | Fresh #8 | Product company | Property data and marketing SaaS for small businesses | – | – | Senior Kafka / Java Engineer | [about](https://www.propertyradar.com/about) |
| Vyking | Fresh #9 | Product company (B2B iGaming platform) | Sportsbook and casino platform | – (founded 2018) | – (presence in Europe, Asia, Africa) | Senior Backend Engineer – Sportsbook & Casino (Go) | [about](https://www.vyking.com/about-us) |
| GitLab | Fresh #10 | Product company | DevSecOps / software delivery platform | – | – (all roles remote) | Backend Engineer (Go), Workflow Engine | [about](https://about.gitlab.com/company/) |
| Computrition | Fresh #12 | Product company | Foodservice software (healthcare, military, education) | – | US (West Hills, CA) | Senior Backend Engineer (.NET) | [site](https://www.computrition.com/), [about](https://www.computrition.com/why-computrition/about-us/) |
| BABEL | Fresh #4 | Consultancy or agency ("consultora tecnológica multinacional"; role placed with a client) | Technology consulting | – | – | Backend Developer Semi Senior (Java, AWS, OpenShift) | [site](https://babelgroup.com) |
| NovaCruitix | Fresh #1 | Staffing or recruiter (contract and direct-hire tech staffing; hires for US client projects) | IT staffing | – | US | Junior Java Developer (Entry Level) | [capabilities](https://www.novacruitix.com/capabilities) |
| Hivex | Fresh #3 | Staffing or recruiter (staff augmentation: "vetted developers, delivered in 72 hours") | Developer staffing | – | – | Backend Developer (NestJS) | [site](https://hivex.tech/) |
| Maania Consultancy Services | Fresh #14 | Staffing or recruiter (IT recruiting and placement) | IT staffing, cleared roles | – | US | Backend Software Engineer (Secret clearance) | [what we do](https://maania.com/what-we-do/), [LinkedIn](https://www.linkedin.com/company/maania) |
| Recruiter not named, for an unnamed health-tech company | Fresh #6 | Staffing or recruiter (ad says "we're supporting a health tech company") | Health tech (therapy practice software, per the ad) | – | – (role in Germany) | Backend Developer (Jakarta EE / Quarkus) | [posting](https://workpivot.online/remote-jobs/backend-developer-jakarta-ee-quarkus) |
| Block Labs | Fresh #11 | Unclear ("remote-first technology studio building Web3, AI and iGaming platforms"; whether it builds for clients or for itself is not stated) | Web3, AI, iGaming | – | – | Senior Backend Engineer (Go) | [careers](https://jobs.ashbyhq.com/block-labs), [Himalayas](https://himalayas.app/companies/block-labs/jobs/senior-backend-engineer-go) |
| Employer not named (Workdigger listing) | Fresh #2 | Unclear (employer not named) | Payment orchestration / PSP (per the ad) | – | – | Java Backend Developer (Middle+) | [posting](https://workdigger.com/jobs/51795) |
| Employer not named (workpivot listing) | Fresh #5 | Unclear (employer not named) | – | – | – | Desenvolvedor Java com Kafka | [posting](https://workpivot.online/remote-jobs/desenvolvedor-java-com-kafka) |
| Employer not named (workpivot listing) | Fresh #13 | Unclear (employer not named) | Product engineering (per the ad) | – | – (US role) | Senior Software Engineer — TypeScript & Node, Distributed Messaging | [posting](https://workpivot.online/remote-jobs/senior-software-engineer-typescript-node-distributed-messaging-kafka-rabbitmq-ai-coding-ag-1) |

**Split by type (28 employers):** product **10 (36%)** · staffing or recruiter **5 (18%)** · unclear **5 (18%)** · other **4 (14%)** · outsourcing or offshore **2 (7%)** · consultancy or agency **2 (7%)**.
- *Job-alert sample (14 employers, 18 cards):* product **5** employers / **5 cards (28%)** · other 4 / 4 · consultancy 1 / **4** · outsourcing 2 / 3 (17%) · staffing 1 / 1 · unclear 1 / 1.
- *Fresh sample (14 postings):* product **5** · staffing **4** · unclear 4 · consultancy 1 · outsourcing 0 · other 0.

**Week over week (vs [24 Nov](backend-job-market-2026-11-24.md), 23 employers):** product **30% → 36%** · outsourcing or offshore **26% → 7%** · unclear 22% → 18% · staffing or recruiter **9% → 18%** · consultancy 9% → 7% · other **4% → 14%**. In the job-alert sample, outsourcing's share of backend cards fell from **56% (9 of 16) to 17% (3 of 18)**, and product companies rose from 3 of 16 to 5 of 18 cards.

**Read:** with two small samples, the split swings with whichever digests and searches came up, so treat it as descriptive, not a market share. This week the Ho Chi Minh City alerts were led by payments and fintech product companies plus in-house IT at non-tech firms (a restaurant group, a logistics firm, a media group, an insurer), not by outsourcing firms. In the remote fresh sample, product companies again lead, and staffing firms (four of 14 postings) replaced last week's consultancies as the second group. Four fresh-sample employers could not be named or classified and are marked unclear rather than guessed.

---

## 0. Bottom line

1. **Growth in posting share slowed across the Java/Spring and messaging signals; Go held.** Spring Boot **+4.6%** (was +7.6%), Kafka **+3.1%** (was +6.1%), event-driven architecture **+30.0%** (was +37.3%), microservices +3.6%; Go **+9.1%**. Event-driven architecture is still the fastest-rising backend skill by a wide margin.
2. **Spring Boot remains the stack to lead with in Vietnam; Go leads globally by a wider margin.** Java appears in 16 of 18 Ho Chi Minh City alert cards. Go leads Java 28.1% vs 27.0% in the Backend Engineer list (gap 1.1 points, was 0.5).
3. **Messaging and money-safety wording is written into postings.** **11 of 14** fresh postings name a broker or queue (Kafka 7, RabbitMQ 6). **4 of 14** ask for idempotency, retries or delivery semantics in plain words; one names sagas and eventual consistency, one event sourcing and CQRS, one schema evolution with CDC (Debezium) as a bonus.
4. **Vietnam data is thin this week.** ITviec could not be read (403), so the latest local counts are from 24 Nov (0 remote on first-page cards for four reports running). The alert sample had 1 explicitly remote title. Fresh postings open to Vietnam-based engineers: **1 of 14** (a "remote worldwide" Java role).
5. **Pay: more stated, none for Vietnam.** **4 of 14** fresh postings stated pay (junior US contract $22–27/hour; senior Canada roles $108–135K and CAD 130–170K a year; a US senior Node/messaging role up to $230K plus equity). No backend alert stated a salary.

---

## 1. Most-demanded skills, with frequency signals

### A. Global: Skillenai, "Backend Engineer" title, 3,128 postings, 90 days to 1 Dec 2026
([source](https://skillenai.com/data/role/backend-engineer))

| Skill | Postings | Share | Skill | Postings | Share |
|---|---|---|---|---|---|
| Python | 1,152 | 36.8% | TypeScript | 611 | 19.5% |
| AWS | 1,052 | 33.6% | **Kafka** | **596** | **19.1%** |
| Kubernetes | 989 | 31.6% | **Microservices** | **595** | **19.0%** |
| **Go** | **879** | **28.1%** | SQL | 553 | 17.7% |
| **Java** | **844** | **27.0%** | Observability | 491 | 15.7% |
| **Distributed systems** | **804** | **25.7%** | Redis | 474 | 15.2% |
| PostgreSQL | 772 | 24.7% | | | |
| CI/CD | 725 | 23.2% | | | |
| Docker | 707 | 22.6% | | | |

- **Demand share change:** still not published on the 1 Dec page (insufficient comparable coverage). The −9.0% figure from 30 Oct is therefore **not updated**.
- **Top posters:** GitLab 160, Grafana Labs 105, CLERA 59, Wise 50, Vinted 46, Stripe 44, Spotify 30, Binance 28, Verkada 23, Xsolla 22. The top two are unchanged; Binance entered the top 10.
- **Top metros:** Berlin 3.7%, London 3.5%, San Francisco 3.0%, New York City 3.0%, Tel Aviv 1.7%, Bengaluru 1.3%, Paris 1.0%, Oslo 0.9%.
- **Career flows:** Backend Engineer hires come mainly from Software Engineer (124 moves in, 70 out; was 104 / 57). Same direction as before.

### B. By seniority: freehire, open Backend postings, updated 1 Dec 2026

| Level | Open postings | Skill leaders |
|---|---|---|
| **Junior** | **4,231** (3,830 list skills) | **java 52%**, api 51%, python 41%, rest 35%, sql 31%, git 28%, mysql 24%, **microservices 19%**, php 19%, nodejs 18%, cloud 18%, **spring 18%**, agile 17%, docker 17%, postgresql 16%, ci-cd 15%, mongodb 15%, csharp 14%, ai 13%, aws 10%, kubernetes 9%, redis 7%, unit-testing 6% (kafka not in top 40) |
| **Middle** | **4,791** (4,685 list skills) | api 68%, **java 53%**, rest 41%, cloud 36%, aws 34%, **spring 33%**, **microservices 31%**, ci-cd 31%, sql 26%, git 26%, docker 25%, ai 23%, postgresql 22%, **observability 19%**, **kubernetes 18%**, python 18%, azure 17%, **distributed systems 17%**, mysql 16%, mongodb 15%, kotlin 13%, **kafka 12%**, unit-testing 12%, **event-driven 11%**, graphql 10% (rabbitmq and redis not in top 40) |

([freehire junior](https://freehire.me/insights/roles/backend/junior), [freehire middle](https://freehire.me/insights/roles/backend/middle), [freehire seniority split](https://freehire.me/insights/roles/backend))

- **The junior-to-middle jump:** Kubernetes **9% → 18%**, microservices **19% → 31%**, CI/CD **15% → 31%**, AWS **10% → 34%**, Kafka **not in junior top 40 → 12%**, observability **not in junior top 40 → 19%**, Spring **18% → 33%**. Same pattern as last week: cloud, Kubernetes, messaging and observability separate middle from junior.
- **Seniority census, 1 Dec:** 45,510 open Backend roles — Senior 53,756, Lead 6,265, **Middle 4,791**, **Junior 4,231**, Staff 2,765, Intern 1,973, Principal 689, C-level 134 (levels sum above the total, as published). 30-day growth: Senior **+18,261**, Middle **+1,813**, Lead +1,624, **Junior +1,119**, Staff +761; every level positive.
- **Competition and speed:** median time a Backend posting stays open **24 days** (was 28; "down from 29 days the 30 days before"), **27,115** new postings in the last 30 days (was 25,203), and **5.7** page views per open posting a month (was 6.1; "up from 4.3" in the previous 30 days).

### C. Fresh postings sample: 14 remote backend postings, 25 Nov – 1 Dec 2026

*Small, search-biased sample (n=14). Use it for what employers write in backend postings right now, not for market shares. Senior-heavy this week (7 of 14).*

| # | Role (employer) | Posted | Level | Where | Stack named | Pay stated |
|---|---|---|---|---|---|---|
| 1 | [Junior Java Developer, Entry Level (NovaCruitix, via Jobfound)](https://jobfound.org/job/novacruitix-is-hiring-for-junior-java-developer-entry-level-2025-2026-graduates-united-states-remote-usa-27-november-2026) | 27 Nov | Junior (new graduates) | Remote or onsite by project, US work authorisation | Java, OOP, REST, SQL, Git; preferred **Spring Boot**, React, AWS | **$22–27/hour contract** |
| 2 | [Java Backend Developer, Middle+ (employer not named, via Workdigger)](https://workdigger.com/jobs/51795) | 26 Nov | Mid | **Remote, worldwide** | Java 17+, **Spring Boot**, microservices, async messaging, **Kafka and RabbitMQ**, PostgreSQL, MongoDB, JUnit/Mockito, Docker, Consul, Vault; payment orchestration / PSP; on-call | No |
| 3 | [Backend Developer, NestJS (Hivex, via ITA Jobs / Himalayas)](https://jobs.ita.am/jobs/a8a46a5a-33c8-52a2-a0a5-8e2e13dfc7f1) | 26 Nov | Mid (1+ yr NestJS) | Remote, worldwide (UTC+4 accepted) | TypeScript, NestJS, **RabbitMQ**, PostgreSQL / MySQL | No |
| 4 | [Backend Developer Semi Senior, Java + AWS + OpenShift (BABEL Chile, via remoteglide)](https://remoteglide.online/remote-jobs/backend-developer-semi-senior-java-aws-openshift-remoto) | 1 Dec | Mid ("semi senior") | Remote, Chile only; fixed-term | Java 8/21, **Spring Boot** (WebFlux a plus), microservices, REST + SOAP, **Kafka and/or SQS**, event-driven, AWS, Docker, Kubernetes/OpenShift, MongoDB, Redis, JUnit, CI/CD, OWASP | No |
| 5 | [Desenvolvedor Java com Kafka (employer not named, via workpivot)](https://workpivot.online/remote-jobs/desenvolvedor-java-com-kafka) | 27 Nov | Unstated (4+ yr Java, 4+ yr Kafka) | Remote, Brazil (possible later move to Portugal or Spain) | Java 8+, **Spring Boot**, **Kafka**, JPA, microservices, TDD/BDD, PostgreSQL / Oracle / MongoDB; plus: reactive, OpenAPI; 24×7 on-call rota | No |
| 6 | [Backend Developer, Jakarta EE / Quarkus (recruiter for a health-tech company, via workpivot)](https://workpivot.online/remote-jobs/backend-developer-jakarta-ee-quarkus) | 28 Nov | Mid (3+ yr) | Remote, Germany (German C1) | Java, Jakarta EE, **Quarkus**, backend security; plus: REST, microservices, CI/CD | No |
| 7 | [Senior Software Developer, Backend (Just Eat Takeaway.com, via remoteglide)](https://remoteglide.online/remote-jobs/senior-software-developer-backend-7) | 27 Nov | Senior (5+ yr) | Remote, Ontario (Canada) | Java (**Quarkus / Spring Boot**), Node.js, **Kafka**, SQS/SNS, DDD, pub/sub, **idempotency, eventual consistency, sagas**, PostgreSQL/MySQL, Redis, EKS, Datadog, Terraform, k6/Gatling/JMeter, AI coding tools | **$108–135K/yr** (currency as listed: USD) |
| 8 | [Senior Kafka / Java Engineer (PropertyRadar, via remotenex)](https://remotenex.us/remote-jobs/senior-kafka-java-engineer) | 28 Nov | Senior (5+ yr backend, 3+ yr Kafka) | Remote, US time zones preferred | Java, **Spring Boot** (or Micronaut / **Quarkus**), **Kafka**, Kafka Streams, AWS MSK, topic/partition design, **delivery semantics, retries, idempotency, exactly-once vs at-least-once**, schema evolution, consumer-lag monitoring; bonus: Debezium/CDC, Kafka Connect, schema registry, Flink; AI tools | No |
| 9 | [Senior Backend Engineer – Sportsbook & Casino (Vyking, via OnlyiGaming)](https://onlyigaming.com/careers/jobs/senior-backend-engineer-sportsbook-and-casino) | 1 Dec | Senior (5+ yr) | Remote, Europe | **Go**, REST, WebSockets, **RabbitMQ**, Redis, PostgreSQL/MySQL, Docker, CI/CD, Prometheus/Grafana/ELK; **idempotent APIs, wallet debits/credits/rollbacks under retries, timeouts, partial failures**; nice: Java, AI tools | No |
| 10 | [Backend Engineer (Go), Workflow Engine (GitLab, via Jobicy)](https://jobicy.com/jobs/165300-backend-engineer-go-primitives-workflow-engine) | 1 Dec | Senior (per the listing; "varying levels" welcome) | Remote, UK | **Go**, Docker, Kubernetes, PostgreSQL, production debugging, on-call, daily AI coding tools; helpful: workflow engines, durable execution, event-driven systems, async job processing | No |
| 11 | [Senior Backend Engineer, Go (Block Labs, via WithMira / Himalayas)](https://withmira.dev/jobs/block-labs-senior-backend-engineer-go) | 30 Nov | Senior | Remote, 13 listed European countries | **Go**, gRPC + REST, distributed systems, microservices, multi-tenant, observability, high-volume player activity streams, "correctness guarantees required when balances … are involved"; nice: event-driven systems, **Kafka** or message queues | No |
| 12 | [Senior Backend Engineer (Computrition, via workpivot)](https://workpivot.online/remote-jobs/senior-backend-engineer-287) | 28 Nov | Senior | Remote, Canada | C#/.NET, **event sourcing, CQRS**, DDD, vertical slices, PostgreSQL, **RabbitMQ** message contracts, Docker, AWS, AI-first workflow | **CAD 130–170K/yr** |
| 13 | [Senior Software Engineer — TypeScript & Node, Distributed Messaging (employer not named, via workpivot)](https://workpivot.online/remote-jobs/senior-software-engineer-typescript-node-distributed-messaging-kafka-rabbitmq-ai-coding-ag-1) | 27 Nov | Senior (5–15 yr) | Remote, US only | TypeScript, Node, **Kafka / RabbitMQ**: "ordering, idempotency, retries, and what happens when a consumer falls over at volume"; AI coding agents | **Up to $230K + equity** |
| 14 | [Backend Software Engineer with Secret clearance (Maania Consultancy Services, via remoteglide)](https://remoteglide.online/remote-jobs/remote-remote-backend-software-engineer-with-secret-clearance) | 28 Nov | Unstated (4+ yr) | Remote, US (security clearance) | Python, C#, FastAPI, **RabbitMQ**, Celery, gRPC, PostgreSQL/PostGIS, GitLab, OpenShift | No |

**Counts across the 14 (mentioned anywhere, including nice-to-have and "and/or" options):**

| Skill | Count | Skill | Count |
|---|---|---|---|
| **Any message broker or queue** | **11** | Java | 8 |
| PostgreSQL | 8 | **Kafka** | **7** |
| Tests named (unit/integration/TDD/load) | 7 | **RabbitMQ** | **6** |
| REST / SOAP / gRPC named | 7 | **Spring / Spring Boot** | **6** |
| Docker / containers | 5 | AWS | 5 |
| AI tools mentioned | 6 | Kubernetes / OpenShift | 4 |
| Microservices | 5 | Observability tools or practice | 5 |
| On-call named | 3 | **Go** | **3** |
| Redis | 3 | **Quarkus** | **3** (one as an alternative) |
| **Idempotency / retries / delivery semantics named** | **4** | Saga · event sourcing/CQRS · schema evolution · CDC | 1 each |

- **Seniority:** Junior 1, Mid 4, Senior 7, unstated 2. Junior count fell (3 of 11 → 1 of 14); the searches surfaced mostly senior roles this week.
- **Remote:** 14 of 14 by search design (one is remote or onsite by project). By region: US 4, Canada 2, Europe 4 (Europe-wide 1, UK 1, 13 European countries 1, Germany 1), Latin America 2 (Chile, Brazil), worldwide 2. **1 of 14** is explicitly open to Vietnam-based engineers (#2, "worldwide"; #3 accepts UTC+4, which excludes Vietnam). Last week 1 of 11.
- **Salary stated: 4 of 14** (was 2 of 11). All four are North American roles; none is open to Vietnam.
- **RabbitMQ nearly caught Kafka (6 vs 7).** Five of the six RabbitMQ postings are not Java (Go, .NET, two Node.js/TypeScript, Python/C#). Kafka stays Java-centred (5 of 7 Kafka postings are Java; the other two are a Go nice-to-have and a TypeScript role).
- **Transaction and messaging wording in postings:** #9 opens with "The provider timed out. Did the debit go through? A retry should get you an answer, not charge the player twice" and asks for idempotent APIs "that let you retry without double booking"; #8 lists "delivery semantics, error handling, retries, idempotency, and exactly-once/at-least-once patterns" and safe schema evolution; #7 asks for "pub/sub patterns, idempotency, eventual consistency, and sagas"; #13 asks for "ordering, idempotency, retries, and what happens when a consumer falls over at volume"; #12 asks for event sourcing and CQRS with RabbitMQ message contracts. No posting names the transactional outbox.
- **Excluded candidates:** a junior Go fintech role (re-dated aggregator copies on 27 and 29 Nov; it was in last week's sample under an unnamed employer), several mid Java/Kafka and Java/Quarkus roles first posted 2 – 24 Nov, an office-first junior Go role in Munich, a remote-Vietnam senior Go role with no publish date, and an aggregator listing marked as a demo job.

### D. Vietnam: ITviec, not refreshed on 1 Dec 2026

- All itviec.com tag pages returned **403** on 1 Dec 2026, so counts, work-model and seniority reads were not updated. Latest valid read (24 Nov): "java" **85**, "backend developer" **72**, "spring boot" **42**, "golang" **24**, "microservices" **36**, "kafka" **19**; first-page cards 0 remote on the kafka, golang and spring-boot tags (fourth report running). See [24 Nov §1D](backend-job-market-2026-11-24.md#d-vietnam-itviec-live-counts-and-first-page-read-24-nov-2026).
- A cached search-engine copy of the kafka tag page lists Java/Spring Boot backend roles at securities and finance firms, a gaming studio and a Go role at an e-commerce software firm, all "at office". It is undated, so it is used for colour only, not counted.
- The Ho Chi Minh City job-alert sample (see What changed) is this week's only fresh local signal: 18 cards, Java in 16, 1 remote title.

---

## 2. Must-have vs nice-to-have vs differentiator (junior → mid → senior)

*Synthesis from the frequencies above, the 14 fresh postings and the interview sources in §6.*

| Level | Must-have | Nice-to-have | Differentiator |
|---|---|---|---|
| **Junior** | Java + Spring Boot (or Go); REST; SQL + PostgreSQL; Git; unit tests (JUnit/Mockito); Docker basics | A message queue (Kafka or RabbitMQ); Redis; one cloud (AWS) | A small service that **dedupes events and retries with backoff**, tested |
| **Mid** | Spring Boot or Go in production; PostgreSQL (indexes, transactions); **one broker in depth** (Kafka or RabbitMQ): delivery guarantees, retries, **idempotent handlers**; integration tests (Testcontainers); CI/CD; Docker; one cloud | Kubernetes / OpenShift; observability; Redis; Quarkus or Jakarta EE; reactive Spring (WebFlux); on-call experience | Shipping changes safely while old and new versions coexist; payments correctness |
| **Senior** | Distributed systems: messaging, retries, timeouts, idempotent at-least-once handlers, transactional outbox, offset-commit strategy under rebalances, the limits of exactly-once, saga, consistency trade-offs; observability; performance and concurrency; system design; on-call | Event sourcing/CQRS; Kafka Streams/Connect/Debezium; schema registries; K8s operations; OAuth2/OIDC | **Proving money stays correct under retries and partial failure** (wallet debits, credits, rollbacks); ADRs and design docs |

*Change from 24 Nov: the senior differentiator now names correctness of money movements under retries and partial failures, which a senior Go posting (#9) wrote as its opening question; event sourcing/CQRS and schema registries appear as senior nice-to-haves (#12, #8). The mid row adds on-call (named in 3 postings) and reactive Spring as a plus (#4, #5).*

---

## 3. Messaging, transactions and distributed systems: how often, and how tested

### Frequency signals

| Signal | Number | Source |
|---|---|---|
| Kafka postings (all roles, 90d) | **10,067** (share **+3.1%** vs prior 4 weeks) | [Skillenai Kafka](https://skillenai.com/data/skill/kafka) |
| RabbitMQ postings (90d) | **2,107** → Kafka is about **4.8×** RabbitMQ (est.) | [Skillenai RabbitMQ](https://skillenai.com/data/skill/rabbitmq) |
| Event-driven architecture postings (90d) | **4,294** (share **+30.0%**) | [Skillenai EDA](https://skillenai.com/data/skill/event-driven-architecture) |
| Microservices postings (90d) | **13,493** (share +3.6%) | [Skillenai microservices](https://skillenai.com/data/skill/microservices) |
| Share of Backend Engineer postings | Distributed systems 25.7%, Kafka 19.1%, microservices 19.0%, observability 15.7% | [Skillenai Backend](https://skillenai.com/data/role/backend-engineer) |
| Share of **Middle** Backend postings | observability 19%, distributed systems 17%, **Kafka 12%**, event-driven 11%; RabbitMQ not in top 40 | [freehire middle](https://freehire.me/insights/roles/backend/middle) |
| Share of **Junior** Backend postings | Kafka and RabbitMQ not in top 40; microservices 19%, redis 7% | [freehire junior](https://freehire.me/insights/roles/backend/junior) |
| Top role for each broker | Software Engineer: 40.9% of Kafka postings, 43.9% of RabbitMQ postings; **Backend Engineer 5.9% of Kafka (596) and 11.0% of RabbitMQ (232) postings** | Skillenai Kafka / RabbitMQ |
| Roles most likely to require each broker | Kafka: Distributed Systems Engineer 36.4%, **Back-end Engineer 30.4%**, Data Platform Architect 29.2%. RabbitMQ: **Back-end Developer 31.6%**, CloudOps Engineer 21.7%, Integrations Engineer 20.5% | Skillenai Kafka / RabbitMQ |
| Top Kafka employers | **Wise 175**, Cisco 139, **Mastercard 112**, CrowdStrike 104, Bright Vision 67, **JPMorgan 65**, SentinelOne 64, Twilio 61, State Street 60 | [Skillenai Kafka](https://skillenai.com/data/skill/kafka) |
| Top EDA employers | **Mastercard 70, Wise 68**, CLERA 38, EPAM 34, Bright Vision 30, State Street 27, **Barclays 25**, Salesforce 24 | [Skillenai EDA](https://skillenai.com/data/skill/event-driven-architecture) |
| Top RabbitMQ employers (26 Nov page) | Xsolla 25, CLERA 21, Wrike 20, Encora 19, Bright Vision 18, Cisco 18 | [Skillenai RabbitMQ](https://skillenai.com/data/skill/rabbitmq) |
| Fresh sample (n=14) | Broker or queue named in **11**: Kafka 7, RabbitMQ 6; idempotency / retries / delivery semantics named in **4** (all senior); saga 1; event sourcing/CQRS 1; schema evolution 1 | §1C |
| Vietnam | Not refreshed (ITviec 403); 24 Nov: "kafka" 19, "microservices" 36 vs "java" 85 | ITviec, 24 Nov 2026 |

**Read (interpretation):**
- **Kafka is still the broker to lead with** for Java roles: banks and payments firms (Wise, Mastercard, JPMorgan) dominate its top employers, and 5 of 7 Kafka postings in the fresh sample are Java. Its share growth slowed to +3.1%.
- **RabbitMQ is the broker that crosses stacks.** Back-end Developer is the role most likely to name RabbitMQ (31.6% of those postings), Backend Engineer is 11.0% of RabbitMQ postings vs 5.9% of Kafka postings, and this week RabbitMQ appears in Go, .NET, Node.js and Python postings.
- **Retry safety is the transaction theme this week.** Four senior postings ask, in plain words, for idempotency and retries without double effects; one frames it as a wallet debit that timed out. The new note [When the dead-letter publish fails: recovery failures and maxRecoveryFailures](../../learning-material/backend-engineering/messaging-and-transactions/When%20the%20dead-letter%20publish%20fails%20-%20recovery%20failures%20and%20maxRecoveryFailures.md) covers the consumer side of the same problem, using the Spring for Apache Kafka 4.2 change released on 19 Nov.

### How it's tested in interviews
*Unchanged from the baseline; no new interview-format survey this window. Sources are prep sites and vendor surveys (secondary). Signals in this week's postings: a written application question about a third-party integration that broke after launch (#9), and AI-assisted resume screening disclosed in one sampled posting (#12).*

1. **System design round** (38% of technical tests per [CoderPad 2026](https://coderpad.io/survey-reports/coderpad-state-of-tech-hiring-2026/)): checkout, payment, wallet transfer, notifications. Expected: local transactions, **no 2PC**, **transactional outbox**, **saga** with compensations, **retries with backoff and timeouts**, **idempotent consumers**, **DLQ**.
2. **Kafka deep-dive:** partitions and ordering; consumer groups and rebalancing; offset commits; idempotent producer and transactions; why exactly-once covers Kafka-to-Kafka only; consumer lag; schema changes while producers and consumers run different versions; **what happens when the dead-letter publish itself fails**.
3. **Database and concurrency:** isolation levels and anomalies; optimistic vs pessimistic locking; "two requests withdraw from the same account"; idempotency keys on POST.
4. **Debugging scenarios:** "users get charged twice", "the provider timed out; did the debit go through?", "consumer lag grows after a deploy", "one partition stopped moving".

---

## 4. Go vs Spring Boot vs Quarkus

| Signal | Go | Spring Boot | Quarkus |
|---|---|---|---|
| Global postings, 90d (Skillenai, latest) | **18,843** (share **+9.1%**) ¹ | **6,532** (share +4.6%) | **233** (share change not published) |
| Share of Backend Engineer postings | **28.1%** | (Java 27.0%) | n/a (Backend Engineer is 2.6% of Quarkus postings) |
| Top employers | Capital One 674, Cisco 527, **Stripe 247**, SpaceX 232, GitLab 184, NVIDIA 179, Uber 169, Anduril 167, CrowdStrike 156, Grafana Labs 156 | **Mastercard 324**, Wise 131, JPMorgan 76, **Barclays 73**, Capco 71, VY Systems 69, Cisco 57 | Encora 11, General Motors 9, Motorola Solutions 8, Soficonv 6, Tealium 5, Cisco 5 |
| Paired skills | – | – | Java 218, Kubernetes 123, **Spring Boot 115**, CI/CD 96 |
| Fresh sample (n=14) | **3** (all senior; one names RabbitMQ) | **6** (Spring / Spring Boot) | **3** — one Jakarta EE/Quarkus mid role, one "Quarkus/Spring Boot" senior role, one listing Quarkus as an alternative to Spring Boot |
| freehire junior / middle | go not in junior or middle top 40 | spring 18% junior / 33% middle | not in either top 40 |
| Vietnam ITviec | not refreshed (24 Nov: **24**) | not refreshed (24 Nov: **42**; Java 85) | not refreshed (24 Nov: ≈0) |
| Release news | – | **Spring Boot 4.2.0** (19 Nov): AMQP 1.0 support (generic and RabbitMQ), OpenTelemetry semantic conventions, RestTemplate deprecated ([blog](https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now/)) | **Quarkus 4.0** (25 Nov): Java 21 minimum (25 recommended), Vert.x 5, Hibernate ORM 8, Jackson 3, Quarkus Data, opt-in HTTP/3, breaking changes ([blog](https://quarkus.io/blog/quarkus-4-0-released/)) |

¹ "Go" is an ambiguous word; treat Skillenai's count as an upper bound.

Sources: [Skillenai Go](https://skillenai.com/data/skill/go), [Skillenai Spring Boot](https://skillenai.com/data/skill/spring-boot), [Skillenai Quarkus](https://skillenai.com/data/skill/quarkus). SO 2026 and Java-org survey figures remain in the baseline [Earlier data](backend-job-market-2026-10-30.md#earlier-data-21-oct-and-28-oct).

**Verdict (unchanged direction):**
- **Spring Boot is the primary stack.** Its share growth eased again (+4.6%), but Java dominates the Ho Chi Minh City alerts (16 of 18 cards) and banks and payments firms lead its employer list.
- **Go is the second language for remote and global product companies.** It held its share gain (+9.1%) while Spring Boot slowed, and leads Java by 1.1 points in the Backend Engineer list. All three Go postings in this week's sample are senior.
- **Quarkus: concepts only, with a major version to note.** 233 postings globally, about **3.6%** of Spring Boot's count (est.); about half of Quarkus postings also name Spring Boot (115 of 233). Quarkus 4.0 raises the floor to Java 21, so comparison lessons can use the same Java baseline as Spring Boot.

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
- **Seen, not sampled:** a [Devwork "Backend Remote" listing](https://devwork.vn/viec-lam/14210/backend-remote) (Vietnam, 100% remote, senior Go/Python, 5+ years, client-facing English) states **30–35M VND/month** (≈$1,150–1,350, est.) with a six-round interview and a 30 Nov application deadline. It has no publish date, so it is not counted in §1C. It sits **below** the ITviec 5–8-year median for a senior remote role.

### Remote / international (USD / month)

| Source | Back-end | Notes |
|---|---|---|
| [Second Talent APAC benchmark, Oct 2026](https://www.secondtalent.com/apac-salary-benchmark/) (vendor, carried over) | **Southeast Asia back-end family:** junior **$2,500** ($1,800–3,300), mid **$3,300** ($2,500–4,300), senior **$4,500** ($4,300–5,600), lead $5,400. **Vietnam back-end senior median: $4,600** | Remote contractor rates |
| [Second Talent, Vietnam rates 2026](https://www.secondtalent.com/resources/true-cost-outsource-software-development-vietnam/) (vendor) | Mid **$3,400–4,900** · Senior **$4,900–7,000** · Lead/Architect $7,000–9,800 | Unchanged |
| Fresh sample (n=4 with pay) | US junior Java contract **$22–27/hour** (≈$3,500–4,300/month at 160 h, est.); Canada senior Quarkus/Spring Boot **$108–135K/yr** (≈$9,000–11,250/month, est.); Canada senior .NET/RabbitMQ **CAD 130–170K/yr** (≈$7,800–10,200/month, est.); US senior TypeScript messaging role **up to $230K + equity** | Single postings; all North American, none open to Vietnam |
| Global reference ([SO 2026 comp](https://survey.stackoverflow.co/2026/work/data/compensation)) | Back-end median **$85,296/yr** | Mostly US/EU respondents; baseline figure |

**Read (est.):** unchanged. Remote contractor rates for a Vietnam-based mid backend engineer are around **$2,500–4,300/mo** and a senior around **$4,300–5,600/mo**, roughly **2–3×** the local ITviec medians for 3–8 years. The four stated salaries this week are North American payroll figures and are not a guide to Vietnam-open remote pay. The Devwork listing shows that "remote" alone does not mean international pay.

---

## 6. Typical interview formats and common topics

*Unchanged from the baseline; not re-surveyed this window.*

- **Market-wide (CoderPad 2026, ~650 respondents):** algorithmic 43%, real-world scenarios 38%, system design 38%, pair programming 30%, code review 21%, debugging 19%. 46% of companies allow AI in interviews in some form; the skill signals are catching AI mistakes (66%) and explaining trade-offs (56%).
- **Backend loop (mid/senior):** recruiter → coding (DSA or a practical service task) → **system design** (seniors often get 2 rounds) → **deep-dive** (Spring internals or Go concurrency, DB and transactions, Kafka) → behavioural.
  - **Spring:** DI and bean lifecycle; `@Transactional` propagation and pitfalls; **JPA N+1**; connection pools; virtual threads.
  - **Go:** goroutines, channels, `context` cancellation, races (`-race`), worker pools.
  - **Messaging:** see §3.
- **Signals in this week's postings:** a senior Go posting asks applicants in writing about a third-party integration where "the tricky part showed up after launch": what went wrong, what they changed and how they knew the fix held up (#9); one posting discloses AI-assisted resume screening (#12); a Vietnam remote listing (seen, not sampled) states six interview rounds; three postings name on-call rotas (#2, #5, #10), which usually brings an incident-handling question into the loop (est.).
- **Vietnam specifics (est.):** outsourcing firms run a shorter loop (tech interview, English check). Foreign in-house and remote employers add system design.

---

## 7. Trends

**Event-driven architecture is still the fastest-rising backend skill, slowing for the second week**
- Share change **+30.0%** (4,294 postings), down from +37.3% on 24 Nov and +42.6% on 13 Nov. Mastercard (70) and Wise (68) lead, followed by CLERA (38) and EPAM (34).
- **Implication:** a messaging-focused skill set is still aligned with where demand is moving; two weeks of slower growth is a deceleration, not a reversal.

**Go keeps its gain while Java/Spring and Kafka slow**
- Go share change **+9.1%** vs Spring Boot **+4.6%**, Kafka **+3.1%** and microservices **+3.6%**. Go leads Java 28.1% vs 27.0% in the Backend Engineer list. Quarkus is indexed at 233 postings.

**Framework releases in the window: Spring Boot 4.2 and Quarkus 4.0**
- [Spring Boot 4.2.0](https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now/) (19 Nov) adds AMQP 1.0 client support (generic and RabbitMQ-specific), adopts OpenTelemetry semantic conventions, and deprecates `RestTemplate` / `TestRestTemplate` and Pulsar support. [Spring for Apache Kafka 4.2](https://docs.spring.io/spring-kafka/reference/whats-new.html) ships with it and adds `maxRecoveryFailures` to the default error handler (see the new note).
- [Quarkus 4.0](https://quarkus.io/blog/quarkus-4-0-released/) (25 Nov) is a major release: Java 21 minimum (25 recommended), Vert.x 5, Netty 4.2, Hibernate ORM 8, Jackson 3, CDI 5, Quarkus Data and opt-in HTTP/3, with breaking changes and a migration guide.
- **Apache Kafka:** no release in November; [4.4.0](https://kafka.apache.org/community/downloads/) (22 Oct) is the latest.

**Backend open-role census settles on the new base**
- freehire's Backend census is **45,510** (was 41,044 on 24 Nov, +11%); median time-to-close **24 days** (was 28); **5.7** views per posting (was 6.1); 27,115 new postings in 30 days. Middle 4,791, Junior 4,231 open roles.

**AI in backend postings: named more often in the fresh sample**
- Fresh sample **6 of 14** mention AI tooling (was 3 of 11), ranging from "AI tools as a plus" to an "AI-first" must-have (#12). One posting discloses AI-assisted applicant screening. Broad keyword; directional only.

**Vietnam: no fresh ITviec read**
- ITviec returned 403 on 1 Dec. The job-alert sample shifted from outsourcing firms (9 of 16 cards on 24 Nov) to product and in-house IT employers (outsourcing 3 of 18 cards). With n=18 this may be digest mix, not a market change.

---

## 8. Recommended skill priority list (junior → mid backend)

*Time estimates assume about 6–8 hrs/week of study and are estimates. Order follows the baseline backend phases; changes from this week's data are marked **new**.*

### Stage 1: Junior foundations (months 0–6)
1. **Java 21 + Spring Boot:** REST with OpenAPI, validation, error handling, JPA/Hibernate (including **N+1**). **new — use `RestClient` for outbound HTTP**; `RestTemplate` is deprecated as of Spring Boot 4.2. *(Java 52% of junior freehire postings; Java in 8 of 14 fresh postings and 16 of 18 alert cards.)*
2. **SQL + PostgreSQL transactions:** joins, indexes, isolation levels, lost update. *(PostgreSQL 24.7% of Backend Engineer postings; 8 of 14 fresh postings.)*
3. **Testing:** JUnit 5 + Mockito, then Testcontainers integration tests. *(Tests named in 7 of 14.)*
4. **Git, Maven, Docker, a CI pipeline (GitHub Actions).** *(Docker in 5 of 14.)*

### Stage 2: Strong junior (months 6–12)
5. **Idempotent consumer + retries with backoff, on RabbitMQ first.** A notifications consumer that dedupes by event id, retries with growing backoff and records history in PostgreSQL. *(RabbitMQ in 6 of 14 fresh postings; Backend Engineer is 11.0% of RabbitMQ postings.)*
6. **Payments on the orders API with idempotency keys**, plus a first AWS deploy. **new — add a provider-timeout exercise:** the payment provider times out after the debit may have happened; a retry with the same idempotency key must return the original result, not charge twice. *(Written as the opening question of a senior posting this week, #9.)*
7. **Auth (JWT/OAuth2 basics).**
8. **Treat AI coding tools as a habit, not a lesson.** *(Named in 6 of 14 fresh postings.)*

### Stage 3: Mid-level (months 12–24)
9. **Kafka with Spring for Apache Kafka:** keys and partitions, consumer groups, offset commits, retries/DLT, consumer lag. **new — add the case where the dead-letter publish itself fails** (`maxRecoveryFailures`, `resetStateOnRecoveryFailure`, waiting for the DLT send result). *(Kafka in 7 of 14 fresh postings; one senior posting asks for delivery semantics, retries and exactly-once vs at-least-once.)*
10. **Reliability patterns:** transactional outbox, saga with compensations, timeouts and circuit breakers, what exactly-once does and does not cover, schema evolution and upgrade order. *(Sagas and eventual consistency named in #7.)*
11. **Kubernetes basics + observability** (structured logs, Prometheus/Grafana, OTel traces across async hops). *(Kubernetes/OpenShift 4 of 14, observability 5 of 14; Spring Boot 4.2 aligns its metrics and traces with OTel semantic conventions.)*
12. **Redis caching.** *(Redis in 3 of 14.)*
13. **Hexagonal architecture** as the structure for the payments/orders service.

### Later: Go and architect track
14. **Go** as the second language, porting one service with a RabbitMQ or Kafka consumer. *(Go 28.1% of Backend Engineer postings and the largest share gain of the three stacks; all 3 Go postings this week are senior.)*
15. **Quarkus**, 1–2 comparison lessons, now on the Quarkus 4.0 / Java 21 baseline. **System design** practice (payments, wallet, notifications), ADRs. Event sourcing/CQRS as a reading topic (#12).

---

## 9. Backend path vs the market

*Checked against this week's 14 fresh postings and freehire junior/middle data. The full 28 Oct gap analysis remains in the baseline [Earlier data](backend-job-market-2026-10-30.md#28-oct-gap-analysis-backend-path-vs-the-market); this section only records what this week's data adds or confirms.*

| Path element | This week's evidence | Verdict |
|---|---|---|
| Spring Boot CRUD + PostgreSQL + tests (Stage 1) | Java 8/14, Spring 6/14, PostgreSQL 8/14, tests 7/14; the junior posting (#1) asks for Java, REST and SQL with Spring Boot preferred | **Covered, keep; switch HTTP-client examples to `RestClient`** |
| API idempotency and retries (Stage 2) | 4 senior postings name idempotency, retries or delivery semantics; #9 frames it as a timed-out wallet debit | **Covered; add the provider-timeout exercise** |
| Messaging basics (Stage 3) | Brokers or queues in 11/14; Kafka 7/14, RabbitMQ 6/14; RabbitMQ crosses stacks (5 of 6 non-Java) | **Covered; keep RabbitMQ first, then Kafka** |
| DLT and error-handler failure modes | One senior posting asks for "error handling, retries" and delivery semantics (#8); Spring for Apache Kafka 4.2 added `maxRecoveryFailures` | **Gap: add the recovery-failure case (new note this week)** |
| Observability (Stage 3) | 5/14 name observability tools or practice; 19% of middle postings | **Covered, keep** |
| Kubernetes | 4/14 | **Gap from 28 Oct still stands: move basics to end of Stage 2** |
| Quarkus awareness | 3/14 (one as an alternative to Spring Boot); 233 postings globally; Quarkus 4.0 released | **Keep as 1–2 comparison lessons, not a primary stack** |
| Outbox / saga / exactly-once limits | Saga named in 1 senior posting (#7); exactly-once vs at-least-once in 1 (#8); outbox in none | **Keep as interview depth; no change** |
| Event sourcing / CQRS | 1 senior .NET posting (#12) | **Reading topic only** |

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
13. **Confluent Schema Registry, schema evolution and compatibility**: https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html
14. **new — Spring for Apache Kafka 4.2 "What's new"** (bounded recovery failures, `maxRecoveryFailures`): https://docs.spring.io/spring-kafka/reference/whats-new.html
15. **new — Spring Boot 4.2 release notes and Quarkus 4.0 migration guide**: https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now/ · https://quarkus.io/blog/quarkus-4-0-released/

Optional extras: [A Tour of Go](https://go.dev/tour/) · [Quarkus Kafka guide](https://quarkus.io/guides/kafka) · [System Design Primer](https://github.com/donnemartin/system-design-primer)

*(Link check, 1 Dec 2026: 88 unique URLs in this report were checked with a scripted request; 84 returned HTTP 200. The Himalayas Block Labs page and the CEVA Logistics about page returned 403, the Binance about page returned 202, and the Hivex site timed out; all four had loaded in a normal fetch or search earlier the same day. ITviec tag pages returned 403 throughout and are linked only through the 24 Nov report.)*

---

## Caveats

- **Fifth weekly report in the backend-engineer series.** "What changed" compares against the 24 Nov report (7 days). Skillenai pages refresh on different days inside the window and comparison windows overlap by most of their 90 days, so share changes are posting-mix signals, not a clean week of new hiring.
- **Skillenai** measures posting mix, not hiring volume. The Backend Engineer demand-share change is unpublished. "Go" may be inflated by the ambiguous word, which matters with Go and Java 1.1 points apart. Quarkus has no published share change.
- **freehire** counts a skill anywhere in a posting (including nice-to-have), so its figures are a ceiling. Its census grew again (41,044 → 45,510); level shares are compared only against the 24 Nov base.
- **Fresh-postings sample (n=14) is small and search-biased.** Remote share is 100% by design. Senior-heavy this week (7 of 14) and weighted to North America and Europe; the RabbitMQ (3 → 6), stated-pay (2 → 4) and junior (3 → 1) swings reflect what the searches surfaced. Most postings were read through aggregators (Jobfound, Workdigger, ITA Jobs, remoteglide, workpivot, remotenex, OnlyiGaming, Jobicy, WithMira), and "posted" dates come from those pages. Three postings do not name their employer, and one names a recruiter rather than the hiring company.
- **Hiring-company classification** uses the company's own site or LinkedIn company page; five of 28 employers are marked unclear rather than guessed. The job-alert and fresh samples have very different employer mixes (local alert digests vs remote web search), so the combined split is descriptive, not a market share.
- **ITviec was not refreshed** (HTTP 403 on every tag page on 1 Dec 2026). Vietnam counts are the 24 Nov snapshot.
- **Salaries:** ITviec figures are self-reported 2025 survey medians; Second Talent is a vendor rate card; Paymetric Labs does not publish its method. Only 4 of 14 sampled postings stated pay, all North American. Currency conversions (VND→USD at ≈26,000, CAD→USD at ≈0.72, hourly at 160 h/month) are estimates.
- **Interview topic lists** come from prep sites and a vendor survey (secondary), carried over from the baseline.
- **Job-alert data** is alert titles and card text only, from a sample of 16 job-alert emails dated 25 Nov – 1 Dec (6 backend-relevant, 18 cards). No personal data, recruiter names or contacts are included.
