# Job Market 2026-12-04: QE / SDET / QA Automation

**Date:** 4 Dec 2026
**Purpose:** QA / QE automation market facts. This report covers QA, SDET and test automation roles only.
**Coverage:** weekly report. Window covered: **27 Nov – 4 Dec 2026**. The previous report's window ended on 27 Nov, so **27 Nov overlaps**; only **28 Nov – 4 Dec** is new in the job-alert sample.
**Builds on:** [job-market-2026-11-27.md](job-market-2026-11-27.md) (previous weekly report) and [qe-job-market-2026.md](qe-job-market-2026.md) (baseline, 21 Oct 2026).

> **How to read the numbers**
> - **Skillenai** = a job-posting index (90-day rolling window). Its SDET page was **not refreshed this week** (still 90 days ending 25 Nov 2026, 61 postings), so its figures are *carried over*.
> - **ITviec counts** = live listing counts from itviec.com tag pages, **refreshed this week** (4 Dec 2026).
> - **ROLIVA** = a job board that reads employers' careers pages. Counts are its 2,000 most recently confirmed QA and test engineer listings on 4 Dec 2026, so percentages describe *that board*, not the whole market. A mention is not necessarily a requirement.
> - **Jobpedia.AI** = a posting aggregator that publishes per-role skill shares over 90-day windows (here, 90 days to 3 Dec 2026).
> - **Codecaf** = a one-time count of 552 QA / SDET / automation postings collected 30–31 Oct 2026 (annual edition; unchanged).
> - **AssertHired** = a multi-country board of QA postings (here, 6,755 postings last seen 15 Sep – 4 Dec 2026). Framework, language and tool shares are over the subset that name a tool in that table, not every posting.
> - **Local posting texts** = **33** full LinkedIn job pages for the testing roles in the job-alert sample, read on 4 Dec 2026. Counts are keyword mentions ("named in N of 33"), not weighted requirements.
> - **JobRemotely**, **AutomationDataCamp (ADC)**, **Mentorpiece** and **CoderPad** were not re-published this week; their figures are carried over from earlier reports and marked *carried over*.
> - Anything marked **(est.)** is an estimate or conversion made for this report. VND→USD uses about **26,000 VND/USD**, which is approximate.
> - **Job-alert sample** = aggregate counts from a sample of job-alert emails (LinkedIn digests and recommendations, one Glassdoor digest, one ITviec digest), mostly job titles. No personal data, recruiter names or contacts are included.

---

## Top skills at a glance (4 Dec 2026)

**QE / automation — learn these first**
1. **CI/CD** — required in **40%** of QA-engineer roles ([Jobpedia](https://jobpedia.ai/roles/qa-engineer), 219 of 553); 59.0% of SDET postings ([Skillenai SDET](https://skillenai.com/data/role/software-development-engineer-in-test-sdet), *carried over*); named in **22 of 33** local posting texts.
2. **Python, then Java** — AssertHired language subset: Python **48%**, Java **46%** (unchanged) ([AssertHired](https://www.asserthired.com/qa-jobs/market)); Python 36% of Jobpedia QA roles (200 of 553) and **25%** of ROLIVA's 2,000 QA listings; in local posting texts Python 19 and Java 13 of 33.
3. **Playwright, ahead of Selenium** — AssertHired framework-named subset: Playwright **67%** vs Selenium **61%**; Skillenai SDET 42.6% vs 31.1% (*carried over*); local posting texts **19 vs 17** of 33.
4. **API testing** — required in **25%** of QA-engineer roles (Jobpedia, 140 of 553); named in **19 of 33** local posting texts. Postman (58%) and REST Assured (57%) are now almost level in the AssertHired API-tool subset.
5. **SQL** — required in 19% of QA-engineer roles (Jobpedia, 103 of 553); **12%** of ROLIVA's QA listings.

**Rising this week:** AI-assisted testing written into the role itself. **15 of 33** local posting texts ask for it in the duties or requirements, and **9 of 33** name coding agents or agentic tools by product (Claude Code, Copilot, Cursor, ChatGPT, Gemini, Codex, TesterArmy, mabl, Testim).

---

## What changed this week (27 Nov → 4 Dec 2026)

**Job-alert sample: 20 alerts dated 27 Nov – 4 Dec**, of which **18 are new since the previous report** (28 Nov – 4 Dec; 27 Nov overlaps). New digests came from LinkedIn job alerts and recommendations (16), one Glassdoor digest and one ITviec digest. Five of the 18 were backend or full-stack alerts and are out of scope here, so **13 alerts** feed the testing counts. None came from a named recruiter.

**The changes worth acting on**

| # | Change | 27 Nov | 4 Dec | Read |
|---|---|---|---|---|
| 1 | **Transaction-flow wording shrank back to one employer** | Idempotency 5 of 34 local posting texts, concurrency or race conditions 3, message queues or event-driven 6, Kafka 2; three employers (VORTECH, Hello Clever, an anonymous game-industry page) | **Idempotency 1 of 33** (Hello Clever's QA automation posting), concurrency or race conditions **0**, message queues or event-driven **2**, Kafka **0**. VORTECH posted no testing role this window | Last week's spread came mostly from one wallet-testing text posted three times. Payment and webhook testing is still asked for, but by one employer. New note on the recovery side of webhooks: [Recovering missed webhooks: backfill without double-processing](../../learning-material/qa-automation/Recovering%20missed%20webhooks%20-%20backfill%20without%20double-processing.md). |
| 2 | **AI-agent work moved from nice-to-have into the job description** | 13 of 34 name AI coding agents or AI-assisted test work | **15 of 33** ask for AI-assisted testing in duties or requirements; **9 of 33** name agents or agentic tools by product. CODE LEAP (for JTL-Software) asks for "AI-driven QA workflows that write tests, explore the UI, review pull requests for test gaps and turn production errors and support tickets into regression tests"; CoderPush asks for "integrating AI agents into test automation, including self-healing capabilities" | Using an agent is becoming part of the role; reviewing what it produces is the skill being hired. |
| 3 | **Product companies grew again; no recruiters; fewer senior titles** | Product 12 of 31 (39%), staffing 1; 24 of 48 cards senior or lead | **Product 12 of 27 (44%)**, outsourcing 9 (33%), consultancy 4 (15%), other 2 (7%), staffing **0**; **13 of 41 cards senior or lead (32%)** | 17 of the 27 companies are new this week. See [Hiring companies](#hiring-companies-job-alert-sample-28-nov--4-dec). |
| 4 | **Vietnam listing counts fell for a third week, except Playwright** | ITviec: tester 54, automation test 29, playwright 9, sdet 6 | **Tester 48, automation test 24, playwright 11, sdet 4** | The general tags keep falling; the Playwright tag rose by two. One board, one snapshot. |
| 5 | **Cypress 16.5 fixes 16.4's regressions; Playwright 1.65.2 is a security patch** | Cypress 16.4.0, Playwright 1.65.1 | **Cypress 16.5.0** (1 Dec): fixes console `ReferenceError`s on every page, service workers failing in Electron and Firefox, and custom reporters that could not load the bundled `mocha-junit-reporter` ([changelog](https://docs.cypress.io/app/references/changelog#16-5-0)). **Playwright 1.65.2** and **Playwright for Java 1.65.2** (1 Dec, UTC): dependency bumps for security advisories ([release](https://github.com/microsoft/playwright/releases/tag/v1.65.2)) | Teams that moved to Cypress 16.4 and saw new console errors or broken JUnit reporting should go to 16.5. |

**Jobpedia QA-engineer roles, 27 Nov → 3 Dec** ([source](https://jobpedia.ai/roles/qa-engineer); 90-day windows):

| Signal | 27 Nov | 3 Dec |
|---|---|---|
| Roles counted | 521 | **553** |
| Employers | 424 | **450** |
| CI/CD required | 40% | **40%** (219) |
| Test automation required | 39% | **39%** (213) |
| Python required | 38% | **36%** (200) |
| API testing required | 24% | **25%** (140) |
| SQL required | 19% | **19%** (103) |
| Remote | 82% | **83%** |
| Median stated pay | $120k | **$120k** (180 of 553 state pay) |

*Agile (116) moved up to fifth among required skills; Git slipped from 21% to 20% (112). The sample grew by 32 roles.*

**ITviec Vietnam, 4 Dec** (refreshed): tester **48**, automation test **24**, playwright **11**, sdet **4** ([tester](https://itviec.com/it-jobs/tester), [automation-test](https://itviec.com/it-jobs/automation-test), [playwright](https://itviec.com/it-jobs/playwright), [sdet](https://itviec.com/it-jobs/sdet)). 27 Nov: 54 / 29 / 9 / 6.

**Job-alert sample (aggregate, 27 Nov – 4 Dec):**
- **20 alerts in 8 days**, almost all with Ho Chi Minh City locations (one card in Hà Nội).
- **9 of 18 new subjects (50%)** were testing-titled (QA / QC / test automation), up from 40% in the previous report. Four were "automation engineer" or recommendation alerts whose subject job was not testing (DevOps, industrial, logistics, engineering consultancy) but which listed testing cards; five were backend or full-stack alerts.
- **41 testing job cards** across the digests, **36 distinct postings**, from **27 companies**. Workflow / low-code "automation" (Power Platform, Python process automation), industrial PLC, hardware validation, DevOps and quality-auditor cards are excluded.
- **Seniority from titles:** 13 of 41 cards are senior, lead or manager (32%); 5 name a junior, intermediate or middle level; the rest give no level. LinkedIn's own field marks 2 postings as entry level (CMC Global; EL4, which asks for 7+ years).
- **Stated minimum experience** in the posting texts runs from 1 to 7+ years; most ask for 3–5.
- **Work mode:** 1 posting states fully remote (Kake, contract, "paid in USD"); EL4 and Hello Clever state hybrid; the rest are on-site or hybrid in HCMC. CODE LEAP's role includes a daily overlap with German business hours (14:00–17:30 Vietnam time).
- **Stated pay this window:** EL4 QC and Automation Engineer (AI First), hybrid HCMC, 7+ years, **up to 70M VND gross/month** (≈$2,690, est.). The ITviec digest gave no figures.

---

## Hiring companies (job-alert sample, 28 Nov – 4 Dec)

Each company is classified from its own website or its LinkedIn company page. "–" means the source does not state it. Types: **product** company; **consultancy or agency**; **outsourcing or offshore service**; **staffing or recruiter** posting for an unnamed client; **other** (bank, insurer, retailer, in-house IT); **unclear** where sources conflict or say nothing. Sizes are LinkedIn bands unless stated otherwise.

| Company | Type | Industry | Size | HQ | Roles posted (testing cards) | Source |
|---|---|---|---|---|---|---|
| DXC Technology | Outsourcing or offshore service | Enterprise IT services | 10,001+ | US (Ashburn, VA) | Automation Tester (2 postings, same text); Quality Engineering; Senior Automation Test | [LinkedIn](https://www.linkedin.com/company/dxctechnology/), [site](https://dxc.com/) |
| HCLTech Vietnam | Outsourcing or offshore service (global technology services; group of 223,000+ people) | IT services | 201–500 (Vietnam page) | Vietnam (Hà Nội); group in India | Automotive Software Testing (SiL); Automotive System Testing (SiL) | [LinkedIn](https://www.linkedin.com/company/hcltechvietnam/) |
| CMC Global | Outsourcing or offshore service ("IT Services Partner", member of CMC Corporation) | IT services | 1,001–5,000 | Vietnam (Hà Nội) | Kỹ sư đảm bảo chất lượng (QA engineer, entry level) | [LinkedIn](https://www.linkedin.com/company/cmc-global-company-limited/), [site](https://cmcglobal.com.vn/) |
| CODE LEAP | Outsourcing or offshore service (role for named client JTL-Software) | IT services, Germany–Vietnam dev teams | 51–200 | Germany (Berlin) | Senior QA Automation Engineer (Shipping) – DC34 | [LinkedIn](https://www.linkedin.com/company/codeleapag/), [site](https://codeleap.de/) |
| Kake | Outsourcing or offshore service (Teams as a Service) | IT services | 201–500 | US (Austin, TX); remote-first | Senior QA Engineer – Remote (contract) | [LinkedIn](https://www.linkedin.com/company/kake/) |
| NTT DATA | Outsourcing or offshore service | IT services and consulting | 10,001+ | Japan (Tokyo) | Senior Associate Software QA / Testing Engineer | [LinkedIn](https://www.linkedin.com/company/ntt-data-inc/) |
| Ban Vien Corporation | Outsourcing or offshore service ("Trusted Technology Partner" in software and embedded development) | Software and embedded development | 501–1,000 | Vietnam (Thủ Đức, HCMC) | Senior Quality Control Engineer | [LinkedIn](https://www.linkedin.com/company/ban-vien-corp/) |
| EmbedIT | Outsourcing or offshore service ("IT services provider", part of PPF Group) | IT services | 501–1,000 | Czechia (Prague) | Automation QC Engineer | [LinkedIn](https://www.linkedin.com/company/embedit/) |
| Elisoft (Elinext Alliance) | Outsourcing or offshore service (custom software for international clients) | Software development | 51–200 | – (group offices in USA, Singapore, Hong Kong, Vietnam) | [HCM – Onsite] Senior QA Automation | [LinkedIn](https://www.linkedin.com/company/elisoft/) |
| Astek Vietnam | Consultancy or agency | Engineering and technology consulting | 5,001–10,000 | France (group) | Senior Quality Assurance Engineer (4 cards, 2 postings; Tosca and Selenium) | [LinkedIn](https://www.linkedin.com/company/astek-vietnam/) |
| PhoenixDX | Consultancy or agency (digital transformation, OutSystems low-code delivery) | IT services and consulting | 51–200 | Australia (North Sydney) | AI First Quality Control and Automation | [LinkedIn](https://www.linkedin.com/company/phoenixdx/) |
| CoderPush | Consultancy or agency ("AI Engineering Studio" with senior engineers for client teams) | IT services | 51–200 | – | Senior QA Automation Engineer | [LinkedIn](https://www.linkedin.com/company/coderpush/), [site](https://www.coderpush.com/) |
| EL4 – Software Studio | Consultancy or agency (technology solutions for clients in healthcare, hospitality, education, e-commerce) | Software development | 51–200 | Vietnam (HCMC) | QC and Automation Engineer (AI First); 17 of its 22 description lines match PhoenixDX's posting | [LinkedIn](https://www.linkedin.com/company/el4-software-studio/) |
| Motorola Solutions | Product company | Public-safety networks, video security | 10,001+ | US (Chicago) | QA Automation Engineer; Test Automation Engineer (2 postings); Test Developer (2 cards) | [LinkedIn](https://www.linkedin.com/company/motorolasolutions/) |
| CyberLogitec | Product company (shipping, terminal and logistics platforms) | Supply-chain software | 501–1,000 | South Korea (Seoul) | Automation QC Engineer (Playwright) (2 cards) | [LinkedIn](https://www.linkedin.com/company/cyberlogitec/), [site](https://www.cyberlogitec.com/) |
| Manabie | Product company | EdTech | 51–200 | Vietnam (HCMC) | QA Engineer (Middle/Senior, Japanese-speaking) (2 cards) | [LinkedIn](https://www.linkedin.com/company/manabie-co-ltd/) |
| Backbase | Product company | Banking software platform | 1,001–5,000 | Netherlands (Amsterdam) | Senior Software Development Engineer in Test (SDET) | [LinkedIn](https://www.linkedin.com/company/backbase/) |
| Hello Clever | Product company | Payments and loyalty fintech | 51–200 | Australia (Sydney) | QA Automation Engineer | [LinkedIn](https://www.linkedin.com/company/helloclever/), [site](https://helloclever.co/) |
| Corsair | Product company | Gaming hardware and peripherals | 1,001–5,000 | US (Milpitas, CA) | Automation Engineer (software test) | [LinkedIn](https://www.linkedin.com/company/corsair/) |
| RightShip | Product company (maritime safety and risk intelligence platform) | Maritime data | 201–500 | Singapore | Quality UI Automation Engineer (Hà Nội) | [LinkedIn](https://www.linkedin.com/company/rightship/) |
| ASSA ABLOY Group | Product company (access solutions) | Locks, doors, digital identity | 10,001+ | Sweden (Stockholm) | QA Automation Engineer | [LinkedIn](https://www.linkedin.com/company/assaabloy/) |
| NAKIVO | Product company (backup and ransomware recovery software) | Software | 51–200 | US (Sparks, NV) | Senior QA Manager (ITviec) | [LinkedIn](https://www.linkedin.com/company/nakivo/), [site](https://www.nakivo.com/) |
| GreenNode | Product company (AI cloud, member of VNG Group) | Cloud and AI infrastructure | 201–500 | Vietnam (HCMC) | (Junior/Middle) Software Tester (Automation & Manual) | [LinkedIn](https://www.linkedin.com/company/green-node/), [site](https://greennode.ai/) |
| Topicus Vietnam | Product company (software for healthcare, finance, education and the social domain) | Vertical-market software | 51–200 (group 1,001–5,000) | Vietnam (HCMC); group in the Netherlands (Deventer) | 03 Automation Testers (Intermediate / English) | [LinkedIn](https://www.linkedin.com/company/topicus-vietnam/), [site](https://topicus.nl/en) |
| Athena Studio | Product company (casual mobile games) | Games | – | – | Mobile Game Playtester (contractor, ITviec) | [site](https://athena.studio/) |
| SCC Vietnam | Other (service centre for a UK / French IT group) | IT services, group-internal | 201–500 | UK / France (group) | Middle QA Automation (Playwright); Software Test Engineer (Automation) (same text; ServiceNow ATF and Playwright) | [LinkedIn](https://www.linkedin.com/company/scc-vn/) |
| ACB (Asia Commercial Bank) | Other (bank) | Banking | – | Vietnam | Testing and quality management specialist (Glassdoor) | [site](https://acb.com.vn/) |

**Split by type (27 companies):** product **12 (44%)** · outsourcing or offshore **9 (33%)** · consultancy or agency **4 (15%)** · other **2 (7%)** · staffing or recruiter **0** · unclear **0**. By testing cards (41): product 18 (44%), outsourcing 13 (32%), consultancy 7 (17%), other 3 (7%).
**Week over week ([27 Nov](job-market-2026-11-27.md), 31 companies):** product 12 (39%) → **12 (44%)** · outsourcing 9 (29%) → **9 (33%)** · consultancy 3 (10%) → **4 (15%)** · other 5 (16%) → **2 (7%)** · staffing 1 (3%) → **0** · unclear 1 (3%) → **0**. 10 companies appear in both weeks (DXC, Kake, CODE LEAP, Elisoft, Astek, Motorola Solutions, Backbase, Hello Clever, Corsair, SCC Vietnam); 17 are new to the previous week's list.

**Read:** the same number of product and outsourcing companies on a smaller base. Product cards come from many employers with one or two roles each (logistics and maritime platforms, EdTech, banking software, AI cloud); outsourcing and consultancy cards cluster in a few large posters (DXC 4, Astek 4). Only one bank (ACB, via Glassdoor) and no insurers or digital-banking hubs this week, which is why "other" fell.

---

## 0. Bottom line

1. **Same skill core.** CI/CD (40% of Jobpedia QA roles), test automation, Python and Java, Playwright, API testing and SQL.
2. **Playwright still leads** in local postings (19 vs 17 of 33) and in AssertHired's multi-country subset (67% vs 61%). Selenium is named in about half of local texts.
3. **AI-assisted testing is now part of the job text** in 15 of 33 local postings, with agents named by product in 9.
4. **Transaction-flow testing went back to a niche:** idempotency, retries and webhooks appear in one local posting (Hello Clever) this week.
5. **Product companies are the largest hiring type** (44% of companies, 44% of cards); no recruiter posts.
6. **Pay:** Jobpedia median **$120k/yr**; one local band of **up to 70M VND gross/month** for a 7+ year automation role; ITviec survey medians unchanged.

---

## 1. Most-demanded skills, with frequency signals

### A. QE / Automation / SDET

**Global: Skillenai, SDET title, 61 postings, 90 days to 25 Nov 2026** ([source](https://skillenai.com/data/role/software-development-engineer-in-test-sdet)) — *not refreshed this week; carried over from the 27 Nov report.*

| Skill | Share of postings |
|---|---|
| CI/CD | 59.0% |
| Python | 55.7% |
| Playwright | 42.6% |
| Test automation | 41.0% |
| Java | 41.0% |
| Jenkins | 32.8% |
| Selenium | 31.1% |
| JavaScript | 31.1% |
| Kubernetes | 27.9% |
| API testing | 26.2% |
| GitHub Actions | 26.2% |
| TypeScript | 26.2% |
| Git | 24.6% |
| Cypress | 24.6% |
| Docker | 23.0% |

- **Messaging, Kafka and distributed systems are still absent from the SDET top 15.** For a QE they remain a **differentiator**, not a requirement.

**QA-engineer roles across all levels: Jobpedia.AI, 553 roles, 450 employers, 90 days to 3 Dec 2026** ([source](https://jobpedia.ai/roles/qa-engineer)) — required skills:

| Skill | Share | Skill | Share |
|---|---|---|---|
| CI/CD | 40% (219) | JavaScript | 21% (115) |
| Test automation | 39% (213) | TypeScript | 21% (114) |
| Python | 36% (200) | Git | 20% (112) |
| API testing | 25% (140) | Java | 19% (107) |
| Agile | 21% (116) | SQL | 19% (103) |

- Preferred skills: CI/CD 15%, test automation 10%, Jira 9%, Docker 8%, AWS 8%, Git 8%, Agile 8%, Python 7%, **AI 7%** (37 of 553), Jenkins 6%.
- **83% remote.** 46% of roles stating years ask 5–7 years; 60% ask at least 5.
- 18% require a degree; another 22% accept experience instead; 56% don't mention one.
- Employers with the most QA-engineer roles in the window: Akamai, Anduril and Natera (5 each).

**AssertHired, 6,755 QA postings across 17 countries, last seen 15 Sep – 4 Dec 2026** ([source](https://www.asserthired.com/qa-jobs/market)):

| Table (subset that names a tool) | Result | 27 Nov |
|---|---|---|
| Browser frameworks (1,067 postings) | Playwright **67%**, Selenium **61%**, Cypress 16%, WebdriverIO 3.3% | 66% / 61% / 15% / 1.9% |
| Languages (1,344 postings) | Python **48%**, Java **46%**, JavaScript 17%, TypeScript 16%, C# 14% | 48% / 46% / 18% / 15% / 15% |
| API tools (241 postings) | Postman 58%, REST Assured **57%** | 59% / 55% |
| Performance tools (81 postings) | JMeter 95%, Gatling 21%, k6 14% | 95% / 24% / 13% |
| Seniority (all 6,755) | Entry 2.9%, Mid 64%, Senior 24%, Lead/manager 8.3%; remote 4.2% | 3.1 / 64 / 25 / 8.6; 4.2% |

Country split for frameworks: US Playwright 75% / Selenium 67%; UK 75% / 38%; India 71% / 51%; Poland 64% / 55%; Selenium leads in Canada (72% / 58%), South Africa (70% / 49%) and, newly listed, **Singapore (74% / 56%)**. In the US, REST Assured (69%) leads Postman (56%) in the API-tool subset. The page now states its sample is every posting last seen in the 45 days before the update.

**Local posting texts: 33 testing roles from the job-alert sample, read in full on 4 Dec 2026** (LinkedIn job pages; keyword mentions):

| Named in … of 33 | Skills / tools | 27 Nov (of 34) |
|---|---|---|
| 22 | CI/CD (incl. "pipeline") | 26 |
| 19 | API testing; Playwright; Python | 24; 23; 20 |
| 17 | Selenium | 19 |
| 15 | JavaScript; AI-assisted testing in duties or requirements | 15; 13 |
| 13 | Java; Git | 11; 11 |
| 11 | TypeScript; performance, load or stress testing (k6, JMeter, Locust or the words) | 16; 15 |
| 10 | C# / .NET; Jira | 7; 10 |
| 9 | Cypress; AI coding agents or agentic tools named by product | 13; – |
| 8 | Jenkins; mobile app testing (iOS / Android) | 11; 13 |
| 7 | Postman; GitHub Actions | 14; 8 |
| 5 | Kubernetes; SQL; BDD / Cucumber; Japanese language | 5; 3; 2; – |
| 4 | Appium; GitLab CI; AWS; Azure; contract testing (Pact named by DXC and Hello Clever); TestNG / JUnit; ServiceNow ATF | 8; 8; 3; 7; 2; –; – |
| 3 | Docker; k6; ISTQB; microservices | 7; 6; 1; – |
| 2 | REST Assured; JMeter; pytest; flaky-test control; message queues or event-driven systems; Tosca; SiL (software-in-the-loop) | 7; 2; 4; 3; 6; –; – |
| 1 | Idempotency; webhooks; Robot Framework; WebdriverIO | 5; –; 2; – |
| 0 | Kafka; RabbitMQ; concurrency or race conditions; Testcontainers; GCP | 2; 1; 3; –; 1 |

**Codecaf, 552 QA / automation / SDET postings, collected 30–31 Oct 2026** ([source](https://codecaf.com/research/qa-hiring-statistics/)) — *annual edition, unchanged:* Selenium 47%, Playwright 46%, Cypress 33%; Python 43%, JavaScript 37%, Java 36%; API testing 68%; CI/CD or delivery tooling 60%; Postman 29%, RestAssured 19%; JMeter 16%, Appium 15%; ISTQB 9%; median stated experience minimum 4 years.

### B. Cloud platforms for QA roles

| Cloud | ROLIVA 27 Nov | ROLIVA 4 Dec | JobRemotely (remote listings, 1 Oct, *carried over*) | Codecaf (30–31 Oct) |
|---|---|---|---|---|
| **AWS** | 8% (155) | **8% (158)** | **53** of 687 (53 of the 64 that name a cloud) | 21% (117/552) |
| **Azure** | 11% (212) | **11% (225)** | 23 | 12% (67/552) |
| **GCP** | 3% (57) | **3% (55)** | 31 | 8% (44/552) |

Sources: [ROLIVA QA-engineer skill insights](https://rolivajobs.com/insights/skills/qa-engineer) (2,000 of 3,364 open QA and test engineer listings, 352 employers, 60 countries, as of 4 Dec 2026); [JobRemotely cloud-jobs analysis](https://jobremotely.io/blog/cloud-jobs-aws-azure-gcp); [Codecaf](https://codecaf.com/research/qa-hiring-statistics/).

**Read:**
- **Azure stays ahead of AWS on ROLIVA** (11% vs 8%). Local posting texts are level this week (4 vs 4). Codecaf's broader sample still puts AWS first.
- **GCP is third** everywhere and absent from local texts this week.

Other ROLIVA signals (4 Dec): Python **25% (490)**, Agile **18%**, Java **14%**, Jira 13%, SQL **12%**, JavaScript **10%**, Excel 9%, Scrum 7%, TypeScript 7%, Docker 5%, Kubernetes 5%, machine learning 3%, **LLM 3% (55)**, **Kafka 2% (32)**. Vietnam is **19 of the 2,000 listings (0.9%)**, up from 16.

---

## 2. Must-have vs nice-to-have vs differentiator (mid → senior)

*Largely unchanged. Additions this week are marked.*

| Level | Must-have | Nice-to-have | Differentiator |
|---|---|---|---|
| Mid | One browser framework deeply (Playwright *or* Selenium), API testing, CI/CD basics, one language (Python or Java), Git, SQL | Cypress familiarity, Docker, JMeter/k6, cloud basics, Postman *and* REST Assured, mobile basics (Appium), **ServiceNow ATF on ServiceNow projects** *(new: 4 postings, 2 employers)* | Contract tests, Testcontainers, flaky-test control in CI, cookie scoping by domain and path |
| Senior | Framework design, pipeline ownership, mentoring, risk-based strategy, **using AI coding agents in the test workflow and reviewing their output** *(now in the duties of several postings, not only nice-to-have)* | Kubernetes, performance ownership, multi-cloud, mobile framework from scratch, evaluating AI-native test platforms, **release gates (staging verification, smoke and rollout checks)** *(new)* | Messaging/async testing, race and double-spend tests on transaction APIs, webhook tests (duplicates, retries, out-of-order delivery, signatures), **recovery after an outage without double-processing** *(new)*, **validating non-deterministic systems** *(new: PhoenixDX bonus skill)* |

AssertHired's seniority mix (64% mid, 24% senior) and Jobpedia's experience bar (60% of roles stating years ask 5+) both say most advertised roles are mid-level and up. In the local sample, 13 of 41 testing cards are senior or lead this week (24 of 48 last week).

---

## 3. Testing messaging and distributed systems: why it matters for a QE

- **Messaging is still not a standard QE requirement.** Kafka is 2% (32) of ROLIVA's QA listings, absent from the SDET top 15, and named in **0 of 33** local posting texts this week (2 of 34 last week).
- **Event-driven systems appear as context in 2 local texts:** PhoenixDX describes a platform "re-architected into .NET 8 microservices, event-driven Azure" and asks for "understanding of distributed systems and event-driven architecture"; Hello Clever asks again for "validating asynchronous/event-driven architectures" and "API testing patterns (Authentication, Idempotency, Retries, Webhooks)".
- **Third-party integrations as the async boundary:** CODE LEAP's shipping role tests "carrier integrations against real sandbox environments, including label creation, tracking, cancellation and returns"; Hello Clever builds "mock services/stubs for external PSPs, banking rails, and webhooks to ensure deterministic, isolated test execution".
- **What happens after the webhook endpoint was down.** A payment provider retries for a while, but an outage still leaves a gap that a recovery script must fill. Stripe's guide: live-mode retries last "up to three days"; the List Events API with `ending_before` (the last event delivered before the outage) and `delivery_success=false` returns the missed events, only for the last 30 days; the recovery script "might run more than once, and Stripe's automatic retries might deliver some events while your script is running"; and "Stripe still considers manually processed events as undelivered and continues its automatic retry schedule", so an already-processed event must be answered with **200** to stop retries ([Stripe: process undelivered events](https://docs.stripe.com/webhooks/process-undelivered-events)). The tests that follow: backfill after an outage → each payment moves once; backfill twice → still once; retry after backfill → 200 and no movement; backfill and retry at the same moment → once. Worked example with Playwright and run results: [Recovering missed webhooks: backfill without double-processing](../../learning-material/qa-automation/Recovering%20missed%20webhooks%20-%20backfill%20without%20double-processing.md).
- Interview framing is unchanged (*carried over*): "How would you test a Kafka consumer?", duplicate charges, DLQ after a schema change, idempotency keys on POST.

---

## 4. Salary ranges

**No new ITviec salary survey this window.** The survey figures below are unchanged. Stated pay in this window's alerts is listed in "What changed this week".

### Vietnam local: ITviec 2025–2026 report, median **gross VND / month**
([ITviec report](https://itviec.com/report/vietnam-it-salary-and-recruitment-market), 1,839 respondents, surveyed May–Nov 2025)

| Role | <1 yr | 1–2 yr | 3–4 yr | 5–8 yr | >8 yr | Overall |
|---|---|---|---|---|---|---|
| Tester | 14.15M | 14.2M | 20.7M | 25.3M (≈$970) | 36.5M (≈$1,400) | 28.8M |
| QA-QC | – | 18M | 24.4M | 29.75M (≈$1,140) | 38.5M (≈$1,480) | 31.2M |

**Local stated bands, 28 Nov – 4 Dec (job-alert sample):**

| Role | Company type | Stated pay | USD (est.) |
|---|---|---|---|
| QC and Automation Engineer (AI First), hybrid HCMC, 7+ years | Consultancy or agency | up to 70M VND gross / month | ≈$2,690 |

- **Read:** the ceiling is well above the ITviec >8-year QA-QC median (38.5M), for a role that also asks for AI-assisted testing (Claude Code or LLM workflows). It is a cap, not a midpoint, and one band is a data point, not a market rate. Last week's recruiter band was up to $2,500 gross / month (senior Python automation).

### Remote / international
- **Jobpedia** (global QA-engineer roles that state pay): median **$120k/yr** (180 of 553 roles; was $120k on 173 of 521).
- Vendor and France figures (*carried over*): Second Talent senior QA automation remote from Vietnam **$3,900–5,600/mo**; ADC France median **€42,500/yr**.
- InterviewStack SDET board (*carried over* from Jul 2026 sample of 1,027 listings): median US base **$130,000** across 181 postings with US salary disclosed.
- **Read (est., unchanged):** a senior QA automation engineer working remotely from Vietnam lands around **$4–5.5K/mo**.

---

## 5. Typical interview formats and common topics

*Survey data carried over; no new interview-format survey was published this window.* CoderPad 2026 (about 650 respondents): technical discussion and live coding best predict the job (60% each); 46% of companies allow AI in interviews in some form, and when they do, catching and fixing AI mistakes (66%) is the top signal ([source](https://coderpad.io/survey-reports/coderpad-state-of-tech-hiring-2026/)). The SDET loop (coding screen → framework design → API testing practical → test strategy → behavioural) is unchanged.

Likely new practical questions after this week's postings:
- "The webhook endpoint was down for two hours. How do you recover the missed events, and how do you prove the recovery did not charge anyone twice?"
- "Your backfill script and the provider's automatic retry deliver the same event at the same moment. What makes exactly one of them win?"
- "An AI agent wrote twenty tests for this feature. How do you review them before they go into the suite?"
- "Which checks belong in a release gate before a rollout, and which stay in the nightly suite?"

---

## 6. Trends

**Cypress 16.5.0 (1 Dec 2026)** ([changelog](https://docs.cypress.io/app/references/changelog#16-5-0), [release](https://github.com/cypress-io/cypress/releases/tag/v16.5.0))
- Finds a `cypress.config.mts` or `cypress.config.cts` file without `--config-file`.
- Fixes 16.4.0 regressions: `ReferenceError`s logged on every page, service workers failing to register in Electron and Firefox, slower download detection, and custom reporters that could no longer `require` the bundled `mocha-junit-reporter` or `mocha-teamcity-reporter`.
- `requestAnimationFrame()` callbacks that come due during `cy.screenshot()` now get the time they actually run; dependency removals and upgrades address several CVEs reported by security scanners.
- **Implication:** 16.4's headless `cypress tap` mode for AI coding agents (previous report) shipped with regressions; 16.5 is the version to pin.

**Playwright 1.65.2 and Playwright for Java 1.65.2 (1 Dec 2026, UTC)** ([Node](https://github.com/microsoft/playwright/releases/tag/v1.65.2), [Java](https://github.com/microsoft/playwright-java/releases/tag/v1.65.2)) — dependency bumps for security advisories only; no API changes.

**No new releases this window:** Selenium stays at 4.54.0 (23 Nov), Appium at 4.0.2 (27 Nov), k6 at 2.4.0 / 1.8.3 (12–13 Nov) ([GitHub releases](https://github.com/SeleniumHQ/selenium/releases)).

**Playwright vs Selenium: Playwright ahead, Selenium holds in some countries**
- AssertHired framework-named: Playwright 67% vs Selenium 61%; Playwright leads in the US, UK, India and Poland; Selenium leads in Canada, South Africa and Singapore.
- Local posting texts: 19 vs 17 of 33; several local postings list both (EL4 and PhoenixDX: "Selenium, Playwright, Cypress, or similar").
- Codecaf mixed QA (unchanged): Selenium 47% vs Playwright 46%.
- **Implication:** pick one framework deeply; treat the other as transferable skill.

**Enterprise-platform test tools in local ads:** Astek's two senior QA postings ask for Tosca with Selenium; SCC and DXC ask for ServiceNow's Automated Test Framework (ATF), SCC alongside Playwright and "AI-assisted testing". Platform-specific tools sit next to code-based frameworks, not instead of them.

**AI in testing: agents inside the workflow**
- Local posting texts: **15 of 33** put AI-assisted testing in duties or requirements; **9 of 33** name agents or agentic tools (Claude Code, Copilot, Cursor, ChatGPT, Gemini, Codex; TesterArmy, mabl, Testim, BrowserStack AI).
- Wording: "Develop AI-driven QA workflows that write tests, explore the UI, review pull requests for test gaps and turn production errors and support tickets into regression tests" (CODE LEAP); "Experience integrating AI agents into test automation, including self-healing capabilities" (CoderPush); "Validate AI-generated code and features" (Kake); "Experience in using AI agents, AI tools to support testing assignment" (GreenNode); "Apply AI-assisted tools to analyse defect trends, identify release risks, prioritise tests" (Astek).
- **Testing non-deterministic output:** PhoenixDX lists "fuzzy logic testing or non-deterministic system validation" as a bonus skill.
- Preferred-skill share for AI on Jobpedia: **7%** (37 of 553); LLM is 3% (55) of ROLIVA QA listings.

**Carried over from earlier reports:** manual QA contracting decline (Mentorpiece), Playwright ahead of Selenium in French QA ads, and the "boring five" (CI/CD, API testing, one language, Git, SQL) co-occurring in 60%+ of automation ads (TestDino).

**SDET career moves** ([Skillenai SDET](https://skillenai.com/data/role/software-development-engineer-in-test-sdet), unchanged): 43 same-role moves; **QA Automation Engineer → SDET 13 moves**, Software Engineer → SDET 9.

---

## 7. Recommended QA / automation skill priority list

*Order unchanged; changes are marked.*

1. **API testing in depth** (Playwright `request` + REST Assured, Postman for exploration): auth, schema, negative cases, idempotent methods, cookie scoping and query building, signed webhook requests. *(25% of Jobpedia QA roles; 19 of 33 local posting texts.)*
2. **SQL + PostgreSQL transactions:** isolation levels, lost update and write skew, locking. Reproduce a race condition in a test, including a parallel-request burst with k6.
3. **Testcontainers** (Java and Go) with Postgres + Kafka + RabbitMQ in CI. *(CI/CD is required in 40% of Jobpedia QA roles.)*
4. **Testing async/event flows:** eventual consistency without sleep, duplicates, out-of-order, DLQ, contract tests (Pact), payment webhooks with retries and replays, **backfill after an outage racing the provider's retries** *(new)*.
5. **AI-in-testing literacy:** drive an agent to draft tests, then review every assertion against a requirement; know what AI-native platforms do and where scripted tests stay. *(Now in the duties of 15 of 33 local postings.)*
6. **Parallel-safe suites:** unique test data per test; named Playwright locks for shared resources; even Grid spread on Selenium 4.53+.
7. **One cloud, well.** AWS or Azure are both defensible; the lead flips between boards and weeks.

---

## 8. Key resources (official docs and primary sources)

1. **Stripe: process undelivered webhook events** (backfill with List Events, guard against double processing, answer retries with 200): https://docs.stripe.com/webhooks/process-undelivered-events
2. **Stripe: List all events API** (`ending_before`, `delivery_success`, 30-day window): https://docs.stripe.com/api/events/list
3. **Stripe: receive events in your webhook endpoint** (retries, ordering, duplicates, signatures): https://docs.stripe.com/webhooks
4. **Cypress changelog 16.5.0**: https://docs.cypress.io/app/references/changelog#16-5-0
5. **Playwright 1.65.2 release notes**: https://github.com/microsoft/playwright/releases/tag/v1.65.2
6. **AssertHired QA job market (by country)**: https://www.asserthired.com/qa-jobs/market
7. **Jobpedia QA-engineer roles**: https://jobpedia.ai/roles/qa-engineer
8. **ROLIVA QA-engineer skill insights**: https://rolivajobs.com/insights/skills/qa-engineer
9. **Skillenai SDET role page**: https://skillenai.com/data/role/software-development-engineer-in-test-sdet

*(URLs checked for HTTP 200 on 4 Dec 2026. LinkedIn pages answer automated checks with 999 or 429.)*

---

## Caveats

- **Window overlap:** this report's alert window (27 Nov – 4 Dec) overlaps the previous one on 27 Nov. Only alerts from 28 Nov – 4 Dec are new; the 27 Nov alerts were counted last week.
- **Skillenai** was not refreshed (still 90 days to 25 Nov), so its figures repeat last week's.
- **ITviec** counts are a single-day snapshot of live tag pages. **ITviec salaries** are self-reported 2025 survey medians.
- **ROLIVA** counts its own board and caps at 2,000 listings per role; its employer count fell from 364 to 352 this week. Its own month-on-month column compares with its 30 Nov count, not with this series' 27 Nov figures.
- **AssertHired** shares are over the subset that name a tool in each table (27% of its tracked postings carry any tool tag), so they are not comparable one-to-one with Skillenai or Codecaf percentages of *all* postings. Its performance-tool subset is small (81 postings), and Singapore is newly listed in its framework table.
- **Local posting texts** are 33 LinkedIn pages for one city's alerts, read after several HTTP 429 retries; all testing postings in the sample were eventually read. Two pairs share the same text (SCC ×2, DXC Automation Tester ×2), and EL4's text largely repeats PhoenixDX's, so the 33 texts hold about 30 distinct descriptions. Counts are keyword mentions and include "nice to have" lines. Boilerplate (company blurbs, recruitment-fraud notices, "referral payment plan") was excluded from the AI and payment counts by reading the matching lines. The "AI coding agents or agentic tools named by product" row is new this week, so it has no 27 Nov figure.
- **Company types** come from each company's own description on its site or LinkedIn page. EmbedIT describes itself as an "IT services provider" within PPF Group; it could also be read as group-internal IT. Athena Studio is classified from its game-studio site; the ITviec card did not link a company page. EL4's posting text largely matches PhoenixDX's, which may mean EL4 is hiring for that platform; both are classified by their own descriptions.
- **Codecaf** is a two-day snapshot (30–31 Oct), English-language and ATS-heavy, refreshed annually.
- **JobRemotely, ADC, Mentorpiece, TestDino, InterviewStack and CoderPad** figures are carried over, not re-checked this week.
- **Jobpedia's** pay median covers only the 180 roles that state pay.
- **The VND→USD conversion** (≈26,000) is approximate.
- **Job-alert data** is alert titles, listed job cards and the linked public postings, from a sample of 20 alerts (18 new). Workflow / low-code automation, industrial PLC, hardware validation, DevOps, quality-auditor and backend/developer alerts are excluded from the testing counts. No personal data, recruiter names or contacts are included.
