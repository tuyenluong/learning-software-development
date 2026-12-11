# Job Market 2026-12-11: QE / SDET / QA Automation

**Date:** 11 Dec 2026
**Purpose:** QA / QE automation market facts. This report covers QA, SDET and test automation roles only.
**Coverage:** weekly report. Window covered: **4 – 11 Dec 2026**. The previous report's window ended on 4 Dec, so **4 Dec overlaps**; only **5 – 11 Dec** is new in the job-alert sample.
**Builds on:** [job-market-2026-12-04.md](job-market-2026-12-04.md) (previous weekly report) and [qe-job-market-2026.md](qe-job-market-2026.md) (baseline, 21 Oct 2026).

> **How to read the numbers**
> - **Skillenai** = a job-posting index (90-day rolling window). Its SDET page **was refreshed this week** (90 days ending 8 Dec 2026, **41 postings**, down from 61), so its shares move more than usual on a smaller base.
> - **ITviec counts** = live listing counts from itviec.com tag pages, **refreshed this week** (11 Dec 2026).
> - **ROLIVA** = a job board that reads employers' careers pages. Counts are its 2,000 most recently confirmed QA and test engineer listings on 11 Dec 2026, so percentages describe *that board*, not the whole market. A mention is not necessarily a requirement.
> - **Jobpedia.AI** = a posting aggregator that publishes per-role skill shares over 90-day windows (here, 90 days to 10 Dec 2026).
> - **Codecaf** = a one-time count of 552 QA / SDET / automation postings collected 30–31 Oct 2026 (annual edition; unchanged).
> - **AssertHired** = a multi-country board of QA postings (here, 7,037 postings last seen 15 Sep – 11 Dec 2026). Framework, language and tool shares are over the subset that name a tool in that table, not every posting.
> - **Local posting texts** = **28** full LinkedIn job pages for the distinct testing postings in the job-alert sample, read on 11 Dec 2026. Counts are keyword mentions ("named in N of 28"), not weighted requirements. Last week's base was 33 texts, so compare shares, not raw counts.
> - **JobRemotely**, **AutomationDataCamp (ADC)**, **Mentorpiece** and **CoderPad** were not re-published this week; their figures are carried over from earlier reports and marked *carried over*.
> - Anything marked **(est.)** is an estimate or conversion made for this report. VND→USD uses about **26,000 VND/USD**, which is approximate.
> - **Job-alert sample** = aggregate counts from a sample of job-alert emails (LinkedIn digests and recommendations, one Glassdoor digest), mostly job titles. No personal data, recruiter names or contacts are included.

---

## Top skills at a glance (11 Dec 2026)

**QE / automation — learn these first**
1. **CI/CD** — required in **41%** of QA-engineer roles ([Jobpedia](https://jobpedia.ai/roles/qa-engineer), 237 of 585); **61.0%** of SDET postings ([Skillenai SDET](https://skillenai.com/data/role/software-development-engineer-in-test-sdet), refreshed); named in **18 of 28** local posting texts.
2. **Python, then Java** — AssertHired language subset: Python **48%**, Java **47%** ([AssertHired](https://www.asserthired.com/qa-jobs/market)); Python 35% of Jobpedia QA roles (206 of 585) and **24%** of ROLIVA's 2,000 QA listings; in local posting texts Python 17 and Java 16 of 28.
3. **Playwright and Selenium, now level** — AssertHired framework-named subset: Playwright **67%** vs Selenium **61%**; Skillenai SDET 41.5% vs 26.8%; but local posting texts **14 vs 15** of 28 (Selenium one ahead, for the first time in this series' local counts).
4. **API testing** — required in **26%** of QA-engineer roles (Jobpedia, 153 of 585); API work named in **20 of 28** local posting texts; Postman (11) and REST Assured (7) both appear. Postman and REST Assured are tied at **56%** in the AssertHired API-tool subset.
5. **SQL** — required in 19% of QA-engineer roles (Jobpedia, 109 of 585); **12%** of ROLIVA's QA listings; 8 of 28 local texts.

**Rising this week:** transaction-flow testing written into a local job description again. One senior QC posting asks for automated tests of "wallet operations (debit, credit, rollback)", "idempotency and duplicate request handling", "concurrency and race-condition scenarios" and mocks that inject "timeouts, retries, partial failures" (VORTECH). Flaky-test control is asked for in **4 of 28** texts (2 of 33 last week).

---

## What changed this week (4 Dec → 11 Dec 2026)

**Job-alert sample: 19 alerts dated 4 – 11 Dec**, of which **17 are new since the previous report** (5 – 11 Dec; the two 4 Dec alerts were counted last week). New digests came from LinkedIn job alerts and recommendations (16) and one Glassdoor digest; there was no ITviec digest this week. Six of the 17 were backend alerts and are out of scope here, and two (a DevOps recommendation and an "AI loop engineer" alert) listed no testing cards, so **9 alerts** feed the testing counts. None came from a named recruiter.

**The changes worth acting on**

| # | Change | 4 Dec | 11 Dec | Read |
|---|---|---|---|---|
| 1 | **Transaction-flow wording came back, with rollbacks and timeouts** | Idempotency 1 of 33 local texts, concurrency or race conditions 0, message queues or event-driven 2, Kafka 0 | **Idempotency 2 of 28** (VORTECH, Hello Clever), concurrency or race conditions **1** (VORTECH), message queues or event-driven **3**, Kafka **1** (Orient Software: "event driven architecture such as Kafka, service bus") | VORTECH's role is the most detailed transaction-testing text in this series so far: debit, credit and rollback, duplicate requests, races, "timeouts, retries, partial failures", and checks against "database queries and transaction logs". New note: [Wallet debits, retries and rollbacks: testing timeouts and partial failures](../../learning-material/qa-automation/Wallet%20debits%2C%20retries%20and%20rollbacks%20-%20testing%20timeouts%20and%20partial%20failures.md). |
| 2 | **More senior titles; recruiters back; product share down** | 13 of 41 cards senior or lead (32%); product 12 of 27 companies (44%), staffing 0 | **18 of 33 cards senior, lead or principal (55%)**; product **9 of 26 (35%)**, outsourcing **9 (35%)**, consultancy 3 (12%), staffing **2 (8%)**, other 2 (8%), unclear 1 (4%) | 18 of the 26 companies are new this week. See [Hiring companies](#hiring-companies-job-alert-sample-5--11-dec). |
| 3 | **Playwright 1.66 adds conditional retries; Selenium 4.55, Cypress 16.5.1 and Appium 4.1 also shipped** | Playwright 1.65.2, Selenium 4.54.0, Cypress 16.5.0, Appium 4.0.2 | **Playwright 1.66.0** (11 Dec, Vietnam time): `retries` can be a list of rules matched against the error message, a `'deferred'` retry strategy, per-project `webServer`, `locateOnlyVisible`, and breaking changes ([release](https://github.com/microsoft/playwright/releases/tag/v1.66.0)). **Selenium 4.55.0** (11 Dec): mostly BiDi work across bindings ([release](https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.55.0)). **Cypress 16.5.1** (9 Dec): fixes installs with pnpm 12.24+ and `cy.visit()` to `http://` hanging in recent Chrome ([changelog](https://docs.cypress.io/app/references/changelog)). **Appium 4.1.0** (9 Dec): BiDi event forwarding ([release](https://github.com/appium/appium/releases/tag/appium%404.1.0)) | Conditional retries let a suite retry infrastructure crashes without retrying a failed assertion; the new note uses this for money tests. |
| 4 | **Flaky-test control moved into requirements** | Flaky-test control 2 of 33 | **4 of 28**: Billease asks for someone who "has measurably reduced flakiness in a real suite and can explain the approach"; Safetrust's lead role owns a "flakiness budget" and "flaky-test quarantine"; Money Forward and Hello Clever also name it | Stability work is being asked for as evidence, not as a phrase. |
| 5 | **Vietnam listing counts rose for the first time in four weeks** | ITviec: tester 48, automation test 24, playwright 11, sdet 4 | **Tester 48, automation test 27, playwright 13, sdet 7** | Every testing tag except "tester" rose. One board, one snapshot. |

**Jobpedia QA-engineer roles, 3 Dec → 10 Dec** ([source](https://jobpedia.ai/roles/qa-engineer); 90-day windows):

| Signal | 3 Dec | 10 Dec |
|---|---|---|
| Roles counted | 553 | **585** |
| Employers | 450 | **477** |
| CI/CD required | 40% | **41%** (237) |
| Test automation required | 39% | **38%** (224) |
| Python required | 36% | **35%** (206) |
| API testing required | 25% | **26%** (153) |
| SQL required | 19% | **19%** (109) |
| Remote | 83% | **84%** |
| Median stated pay | $120k | **$120.1k** (199 of 585 state pay) |

*JavaScript (123) joined Agile (123) in fifth place among required skills; 59% of roles stating years ask for at least 5 (was 60%). The sample grew by 32 roles.*

**ITviec Vietnam, 11 Dec** (refreshed): tester **48**, automation test **27**, playwright **13**, sdet **7** ([tester](https://itviec.com/it-jobs/tester), [automation-test](https://itviec.com/it-jobs/automation-test), [playwright](https://itviec.com/it-jobs/playwright), [sdet](https://itviec.com/it-jobs/sdet)). 4 Dec: 48 / 24 / 11 / 4.

**Job-alert sample (aggregate, 4 – 11 Dec):**
- **19 alerts in 8 days**, almost all with Ho Chi Minh City locations (one Đà Nẵng card).
- **8 of 17 new subjects (47%)** were testing-titled (QA / QC / SDET / test automation), down from 50% in the previous report. Six were backend alerts; one DevOps recommendation and one "AI loop engineer" alert listed no testing cards; the Glassdoor digest's subject named no role.
- **33 testing job cards** across the digests, **29 distinct postings**, from **26 companies**. Workflow automation ("AI & Automation Specialist"), DevOps, system-software, manufacturing and CAD cards are excluded, and so is one Glassdoor "QA Analyst" card from a recruiter whose QA postings found online are process and customer-care QA rather than software testing.
- **Seniority from titles:** 18 of 33 cards are senior, lead or principal (55%); 2 name a junior or middle level (Manpower Vietnam "Junior/Middle", Saigon Technology "Middle/Senior"); the rest give no level. LinkedIn's own field marks 4 postings as entry level, including Saigon Technology, which asks for 5+ years of automation and 3+ years of Playwright.
- **Stated minimum experience** in the posting texts runs from 1 to 7+ years; most ask for 3–5.
- **Work mode:** Saigon Technology offers full remote (as full-time freelance) or hybrid 3 office days; SMG offers hybrid plus 12 remote weeks a year; Orient Software, EPAM, Restaff and Hello Clever state hybrid; VORTECH is on-site with 3 work-from-home days a month; the rest are on-site in HCMC.
- **Stated pay this window:** no numeric bands. Two postings advertise a sign-on bonus (Orient Software: one month's salary for joining between 1 Oct and 30 Dec 2026; Manpower Vietnam's client role).

---

## Hiring companies (job-alert sample, 5 – 11 Dec)

Each company is classified from its own website or its LinkedIn company page. "–" means the source does not state it. Types: **product** company; **consultancy or agency**; **outsourcing or offshore service**; **staffing or recruiter** posting for an unnamed client; **other** (bank, insurer, retailer, in-house IT); **unclear** where sources conflict or say nothing. Sizes are LinkedIn bands unless stated otherwise.

| Company | Type | Industry | Size | HQ | Roles posted (testing cards) | Source |
|---|---|---|---|---|---|---|
| Billease | Product company | Consumer finance / buy now pay later | 201–500 | – | Senior QA Automation Engineer (mobile) | [LinkedIn](https://www.linkedin.com/company/billease/) |
| OPSWAT | Product company (critical-infrastructure cybersecurity) | Computer and network security | 501–1,000 | US (Tampa, FL) | SDET – Secure File Gateway | [LinkedIn](https://www.linkedin.com/company/opswat/) |
| Axiado Corporation | Product company (hardware-anchored platform security, its own TCU processor) | Computer and network security | 51–200 | US (San Jose, CA) | Senior QA Engineer — Secure BMC System | [LinkedIn](https://www.linkedin.com/company/axiado-corporation/) |
| Safetrust | Product company | Physical access software | 51–200 | – | Quality Assurance Automation Lead (2 cards); Firmware & Device QA Engineer (IoT Product) | [LinkedIn](https://www.linkedin.com/company/safetrust-inc-/) |
| Hansen Technologies | Product company (software for energy, utilities and telecom) | Software development | 1,001–5,000 | Australia (Melbourne) | Senior Automation Test Engineer | [LinkedIn](https://www.linkedin.com/company/hansen-technologies/) |
| Money Forward Vietnam | Product company (subsidiary of Japanese fintech Money Forward, Inc.) | Fintech | 51–200 | Vietnam (HCMC); parent in Japan | Automation QA QC Test Principal/Lead (SDET, AI) | [LinkedIn](https://www.linkedin.com/company/money-forward-vietnam/) |
| Qualgo Technologies | Product company | Cybersecurity products | 201–500 | – | Senior QA Engineer (2 cards); Senior QA Engineer (B2B Security Platform) | [LinkedIn](https://www.linkedin.com/company/qualgotech/) |
| Hello Clever | Product company | Payments and loyalty fintech | 51–200 | Australia (Sydney) | QA Automation Engineer | [LinkedIn](https://www.linkedin.com/company/helloclever/), [site](https://helloclever.co/) |
| SMG Swiss Marketplace Group | Product company (online marketplaces: real estate, automotive, general, finance) | Software development | 501–1,000 | Switzerland (Zürich) | QA Engineer – Hybrid, HCMC | [LinkedIn](https://www.linkedin.com/company/smg-marketplace/), [site](https://swissmarketplace.group/) |
| DXC Technology | Outsourcing or offshore service | Enterprise IT services | 10,001+ | US (Ashburn, VA) | Senior Automation Test; QC automation | [LinkedIn](https://www.linkedin.com/company/dxctechnology/), [site](https://dxc.com/) |
| HCLTech Vietnam | Outsourcing or offshore service (global technology services) | IT services | 201–500 (Vietnam page) | Vietnam (Hà Nội); group in India | Senior Embedded System Test | [LinkedIn](https://www.linkedin.com/company/hcltechvietnam/) |
| EPAM Systems | Outsourcing or offshore service ("custom software, product and platform engineering" and consulting for clients) | IT services and consulting | 10,001+ | US (Newtown, PA) | Test Automation Engineer | [LinkedIn](https://www.linkedin.com/company/epam-systems/) |
| VORTECH | Outsourcing or offshore service ("technology outsourcing partner", IT staffing, custom development and testing services; founded 2025) | Information services | 201–500 | UAE | Senior QC Engineer (Automation) | [LinkedIn](https://www.linkedin.com/company/vortech-entertainment/) |
| Orient Software | Outsourcing or offshore service | Software development outsourcing | – | Vietnam | [HCM/DN] Senior Automation Test Engineer (Sign-on Bonus) | [site](https://www.orientsoftware.com/) |
| Saigon Technology | Outsourcing or offshore service ("software outsourcing in Vietnam", dedicated teams) | Software development | 201–500 | Vietnam (HCMC) | Automation QC (Middle/Senior), Đà Nẵng | [LinkedIn](https://www.linkedin.com/company/saigon-technology/) |
| Restaff – House of Norway | Outsourcing or offshore service (dedicated development teams for Nordic companies) | IT services | 51–200 | Vietnam (HCMC) | Quality Control Engineer (Manual & Automation) | [LinkedIn](https://www.linkedin.com/company/restaff/), [site](http://www.restaff.no) |
| Ban Vien Corporation | Outsourcing or offshore service ("Trusted Technology Partner" in software and embedded development) | Software and embedded development | 501–1,000 | Vietnam (Thủ Đức, HCMC) | Embedded Test Engineer (Component & System) | [LinkedIn](https://www.linkedin.com/company/ban-vien-corp/) |
| Elisoft (Elinext Alliance) | Outsourcing or offshore service (custom software for international clients) | Software development | 51–200 | – (group offices in USA, Singapore, Hong Kong, Vietnam) | [HCM – Onsite] QA Automation – Good English speaking | [LinkedIn](https://www.linkedin.com/company/elisoft/) |
| Astek Vietnam | Consultancy or agency (Astek Group engineering and IT consulting; its Vietnam unit calls itself an "offshore delivery centre") | Engineering and technology consulting | 5,001–10,000 | France (group) | Senior Quality Assurance Engineer (2 cards, 1 posting) | [LinkedIn](https://www.linkedin.com/company/astek-vietnam/) |
| CoderPush | Consultancy or agency ("AI Engineering Studio" with senior engineers for client teams) | IT services | 51–200 | – | Senior QA Automation Engineer | [LinkedIn](https://www.linkedin.com/company/coderpush/), [site](https://www.coderpush.com/) |
| TESO GLOBAL | Consultancy or agency (bespoke websites, apps and CRM for clients) | IT services | 11–50 | Vietnam (HCMC) | Software tester (QA/QC) with automation | [LinkedIn](https://www.linkedin.com/company/tesoglobal/), [site](http://tesosoft.com) |
| Manpower Vietnam | Staffing or recruiter (unnamed client) | Staffing and recruiting | 201–500 | – (ManpowerGroup subsidiary) | [HCMC] QA Automation Engineer – Appium (Junior/Middle) | [LinkedIn](https://www.linkedin.com/company/manpowervn/) |
| Career Today | Staffing or recruiter (unnamed client; "Recruitment" and HR services) | Human resources services | 11–50 | Vietnam (HCMC) | AUTOMATION QC | [LinkedIn](https://www.linkedin.com/company/career-today/), [site](https://careertoday.com.vn/) |
| Timo Digital Bank by BVBank | Other (digital bank) | Banking | 201–500 | Vietnam (HCMC) | Senior Automation Engineer (SDET) (2 cards) | [LinkedIn](https://www.linkedin.com/company/timo-digital-bank-by-bvbank/), [site](https://www.timo.vn) |
| ACB (Asia Commercial Bank) | Other (bank) | Banking | – | Vietnam | Testing and quality management specialist (Glassdoor; same listing as last week) | [site](https://acb.com.vn/) |
| Verichains | Unclear (blockchain security services such as audits and penetration testing, plus its own products; the posting is for its TrueID eKYC product) | Computer and network security | 11–50 | Vietnam (HCMC) | Quality Control Engineer (TrueID) | [LinkedIn](https://www.linkedin.com/company/verichains/) |

**Split by type (26 companies):** product **9 (35%)** · outsourcing or offshore **9 (35%)** · consultancy or agency **3 (12%)** · staffing or recruiter **2 (8%)** · other **2 (8%)** · unclear **1 (4%)**. By testing cards (33): product 13 (39%), outsourcing 10 (30%), consultancy 4 (12%), other 3 (9%), staffing 2 (6%), unclear 1 (3%).
**Week over week ([4 Dec](job-market-2026-12-04.md), 27 companies):** product 12 (44%) → **9 (35%)** · outsourcing 9 (33%) → **9 (35%)** · consultancy 4 (15%) → **3 (12%)** · other 2 (7%) → **2 (8%)** · staffing 0 → **2 (8%)** · unclear 0 → **1 (4%)**. 8 companies appear in both weeks (DXC, HCLTech Vietnam, Ban Vien, Elisoft, Astek, CoderPush, Hello Clever, ACB); 18 are new to the previous week's list.

**Read:** product and outsourcing companies are level this week. The product employers lean towards security (OPSWAT, Axiado, Qualgo, Safetrust) and fintech (Billease, Money Forward, Hello Clever); together with a digital bank (Timo) that puts payments and security behind 10 of the 26 companies. Recruiters are back with two junior-to-mid automation roles after a week with none.

---

## 0. Bottom line

1. **Same skill core.** CI/CD (41% of Jobpedia QA roles), test automation, Python and Java, a browser framework, API testing and SQL.
2. **Playwright and Selenium are level in local postings** (14 vs 15 of 28); Playwright still leads in AssertHired's multi-country subset (67% vs 61%) and in Skillenai's SDET list (41.5% vs 26.8%).
3. **Transaction-flow testing is back in a local job text**, in the most detail yet: wallet debit, credit and rollback, idempotency, races, timeouts and partial failures (VORTECH).
4. **AI-assisted testing stays in the job text** in 12 of 28 local postings (15 of 33 last week); agents named by product in 5.
5. **Senior roles dominate the sample** (55% of cards); product and outsourcing companies are level (35% each); two recruiter posts.
6. **Pay:** Jobpedia median **$120.1k/yr**; no local numeric bands this window; ITviec survey medians unchanged.

---

## 1. Most-demanded skills, with frequency signals

### A. QE / Automation / SDET

**Global: Skillenai, SDET title, 41 postings, 90 days to 8 Dec 2026** ([source](https://skillenai.com/data/role/software-development-engineer-in-test-sdet)) — *refreshed this week; 25 Nov figures in brackets.*

| Skill | Share of postings |
|---|---|
| CI/CD | 61.0% (59.0%) |
| Python | 58.5% (55.7%) |
| Playwright | 41.5% (42.6%) |
| Java | 39.0% (41.0%) |
| Test automation | 36.6% (41.0%) |
| GitHub Actions | 34.1% (26.2%) |
| Jenkins | 34.1% (32.8%) |
| JavaScript | 31.7% (31.1%) |
| Kubernetes | 29.3% (27.9%) |
| API testing | 29.3% (26.2%) |
| Git | 29.3% (24.6%) |
| Selenium | 26.8% (31.1%) |
| Docker | 24.4% (23.0%) |
| Postman | 22.0% (–) |
| Cypress | 22.0% (24.6%) |

- **The index shrank from 61 to 41 postings**, so a single posting moves a share by about 2.4 points. TypeScript left the top 15 and Postman entered.
- **Messaging, Kafka and distributed systems are still absent from the SDET top 15.** For a QE they remain a **differentiator**, not a requirement.

**QA-engineer roles across all levels: Jobpedia.AI, 585 roles, 477 employers, 90 days to 10 Dec 2026** ([source](https://jobpedia.ai/roles/qa-engineer)) — required skills:

| Skill | Share | Skill | Share |
|---|---|---|---|
| CI/CD | 41% (237) | JavaScript | 21% (123) |
| Test automation | 38% (224) | TypeScript | 21% (121) |
| Python | 35% (206) | Git | 21% (120) |
| API testing | 26% (153) | Java | 19% (111) |
| Agile | 21% (123) | SQL | 19% (109) |

- Preferred skills: CI/CD 14%, test automation 10%, Docker 9%, Jira 9%, AWS 8%, Agile 8%, Git 7%, Python 7%, **AI 7%** (40 of 585), Jenkins 6%.
- **84% remote.** 45% of roles stating years ask 5–7 years; 59% ask at least 5.
- 18% require a degree; another 22% accept experience instead; 56% don't mention one.
- Employers with the most QA-engineer roles in the window: Akamai, Anduril and Natera (5 each).

**AssertHired, 7,037 QA postings across 17 countries, last seen 15 Sep – 11 Dec 2026** ([source](https://www.asserthired.com/qa-jobs/market)):

| Table (subset that names a tool) | Result | 4 Dec |
|---|---|---|
| Browser frameworks (1,091 postings) | Playwright **67%**, Selenium **61%**, Cypress 15%, WebdriverIO 3.3% | 67% / 61% / 16% / 3.3% |
| Languages (1,368 postings) | Python **48%**, Java **47%**, JavaScript 16%, TypeScript 15%, C# 14% | 48% / 46% / 17% / 16% / 14% |
| API tools (241 postings) | Postman **56%**, REST Assured **56%** | 58% / 57% |
| Performance tools (87 postings) | JMeter 91%, Gatling 20%, k6 14% | 95% / 21% / 14% |
| Seniority (all 7,037) | Entry 2.8%, Mid 65%, Senior 25%, Lead/manager 7.9%; remote 3.9% | 2.9 / 64 / 24 / 8.3; 4.2% |

Country split for frameworks: **US now level at 70% / 70%** (75% / 67% last week); UK 77% / 40%; India 74% / 50%; Poland 62% / 54%; Selenium leads in Canada (78% / 58%) and South Africa (66% / 53%). Singapore dropped out of the framework table this week. In the US, REST Assured (67%) still leads Postman (55%) in the API-tool subset.

**Local posting texts: 28 distinct testing postings from the job-alert sample, read in full on 11 Dec 2026** (LinkedIn job pages; keyword mentions):

| Named in … of 28 | Skills / tools | 4 Dec (of 33) |
|---|---|---|
| 20 | API work (API testing, API automation or API tools) | 19 |
| 18 | CI/CD (incl. "pipeline") | 22 |
| 17 | Python | 19 |
| 16 | Java | 13 |
| 15 | Selenium | 17 |
| 14 | Playwright | 19 |
| 12 | AI-assisted testing in duties or requirements | 15 |
| 11 | Mobile app testing (iOS / Android); Postman | 8; 7 |
| 10 | JavaScript | 15 |
| 9 | TypeScript; Cypress; Appium; Jenkins; Jira | 11; 9; 4; 8; 10 |
| 8 | SQL or database checks | 5 |
| 7 | Performance, load or stress testing (k6, JMeter or the words); GitLab CI; REST Assured; Git | 11; 4; 2; 13 |
| 6 | C# / .NET; GitHub Actions; AWS | 10; 7; 4 |
| 5 | k6; AI coding agents or agentic tools named by product | 3; 9 |
| 4 | Contract testing (Pact named by DXC and Billease); flaky-test control; Docker; JMeter; ISTQB; TestNG / JUnit; embedded, firmware or BMC testing roles | 4; 2; 3; 2; 3; 4; – |
| 3 | Kubernetes; Azure; pytest; message queues or event-driven systems | 5; 4; 2; 2 |
| 2 | Idempotency; BDD / Cucumber; Robot Framework | 1; 5; 1 |
| 1 | Kafka; webhooks; concurrency or race conditions; Testcontainers; Tosca; WebdriverIO; microservices; Japanese language | 0; 1; 0; 0; 2; 1; 3; 5 |
| 0 | RabbitMQ; GCP; ServiceNow ATF | 0; 0; 4 |

**Codecaf, 552 QA / automation / SDET postings, collected 30–31 Oct 2026** ([source](https://codecaf.com/research/qa-hiring-statistics/)) — *annual edition, unchanged:* Selenium 47%, Playwright 46%, Cypress 33%; Python 43%, JavaScript 37%, Java 36%; API testing 68%; CI/CD or delivery tooling 60%; Postman 29%, RestAssured 19%; JMeter 16%, Appium 15%; ISTQB 9%; median stated experience minimum 4 years.

### B. Cloud platforms for QA roles

| Cloud | ROLIVA 4 Dec | ROLIVA 11 Dec | JobRemotely (remote listings, 1 Oct, *carried over*) | Codecaf (30–31 Oct) |
|---|---|---|---|---|
| **AWS** | 8% (158) | **7% (149)** | **53** of 687 (53 of the 64 that name a cloud) | 21% (117/552) |
| **Azure** | 11% (225) | **11% (216)** | 23 | 12% (67/552) |
| **GCP** | 3% (55) | **3% (52)** | 31 | 8% (44/552) |

Sources: [ROLIVA QA-engineer skill insights](https://rolivajobs.com/insights/skills/qa-engineer) (2,000 of 3,322 open QA and test engineer listings, 359 employers, 61 countries, as of 11 Dec 2026); [JobRemotely cloud-jobs analysis](https://jobremotely.io/blog/cloud-jobs-aws-azure-gcp); [Codecaf](https://codecaf.com/research/qa-hiring-statistics/).

**Read:**
- **Azure stays ahead of AWS on ROLIVA** (11% vs 7%). Local posting texts lean the other way this week (AWS 6, Azure 3 of 28). Codecaf's broader sample still puts AWS first.
- **GCP is third** everywhere and absent from local texts again.

Other ROLIVA signals (11 Dec): Python **24% (483)**, Agile **17%**, Java **14%**, SQL **12%**, Jira 12%, JavaScript **9%**, Excel 9%, Scrum 7%, TypeScript 7%, Docker 5%, Kubernetes **4%**, machine learning 3%, **LLM 3% (66)**, **Kafka 2% (31)**. Vietnam is **19 of the 2,000 listings (0.9%)**, unchanged.

---

## 2. Must-have vs nice-to-have vs differentiator (mid → senior)

*Largely unchanged. Additions this week are marked.*

| Level | Must-have | Nice-to-have | Differentiator |
|---|---|---|---|
| Mid | One browser framework deeply (Playwright *or* Selenium), API testing, CI/CD basics, one language (Python or Java), Git, SQL | Cypress familiarity, Docker, JMeter/k6, cloud basics, Postman *and* REST Assured, mobile basics (Appium) | Contract tests, Testcontainers, flaky-test control in CI, cookie scoping by domain and path |
| Senior | Framework design, pipeline ownership, mentoring, risk-based strategy, using AI coding agents in the test workflow and reviewing their output, **evidence of reducing flakiness in a real suite** *(new: Billease lists it as non-negotiable experience)* | Kubernetes, performance ownership, multi-cloud, mobile framework from scratch, evaluating AI-native test platforms, release gates, **automation KPIs (flake rate, mean time to triage, suite runtime)** *(new: Safetrust lead role)* | Messaging/async testing, race and double-spend tests on transaction APIs, webhook tests, recovery after an outage without double-processing, **wallet rollback and timeout scenarios with fault-injecting mocks** *(new: VORTECH)*, **measuring AI model quality (false accept / reject rates) for eKYC** *(new: Verichains)* |

AssertHired's seniority mix (65% mid, 25% senior) and Jobpedia's experience bar (59% of roles stating years ask 5+) both say most advertised roles are mid-level and up. In the local sample, 18 of 33 testing cards are senior, lead or principal this week (13 of 41 last week).

---

## 3. Testing messaging and distributed systems: why it matters for a QE

- **Messaging is still not a standard QE requirement.** Kafka is 2% (31) of ROLIVA's QA listings, absent from the SDET top 15, and named in **1 of 28** local posting texts this week (Orient Software: "event driven architecture such as Kafka, service bus").
- **A wallet-integration QC role spells out the transaction edge cases.** VORTECH's senior QC posting asks for automated tests of "wallet operations (debit, credit, rollback)", "idempotency and duplicate request handling" and "concurrency and race-condition scenarios"; mock services that emulate the partner's behaviour with "timeouts, retries, partial failures, and network instability"; load tests with k6; and checks that "verify correctness of persisted data via database queries and transaction logs". It lists a "distributed systems mindset: … concurrency, consistency, isolation, retries, and idempotency" as a requirement.
- **Payments as an integration boundary:** Hello Clever again asks for "mock services/stubs for external PSPs, banking rails, and webhooks" and test data for "complex transactional flows, including multi-currency accounts, loyalty balance calculations".
- **What the wallet APIs themselves require.** Public seamless-wallet specs describe the same cases: the transaction id is the idempotency key, and a repeat "MUST return the original outcome"; the same id with a different body is a conflict; "rollback of a transaction the operator never saw MUST return OK and remember the target … so a late-arriving original is refused" ([bhub seamless wallet API](https://bhubsystems.com/docs/api/seamless-wallet/)). Another provider: "If a rollback arrives before the original action … create a tombstone … Return a successful response (HTTP 200), not an error", and a repeated rollback must "return the original response" ([Beexar FAQ](https://docs.beexar.com/guides/faq/)). Hub88 retries a failed call "3 times with 1 sec of timeout", after which "the bet may be rolled back" ([Hub88 wallet API](https://docs.hub88.io/developer-docs/operator-api-reference/wallet-api)). The tests that follow: retry after a timeout → one debit; rollback before its debit → the late debit is refused; rollback twice → one refund; same id with a new amount → conflict; retry and rollback together → balance whole. Worked example with Playwright 1.66 and run results: [Wallet debits, retries and rollbacks: testing timeouts and partial failures](../../learning-material/qa-automation/Wallet%20debits%2C%20retries%20and%20rollbacks%20-%20testing%20timeouts%20and%20partial%20failures.md).
- Interview framing is unchanged (*carried over*): "How would you test a Kafka consumer?", duplicate charges, DLQ after a schema change, idempotency keys on POST.

---

## 4. Salary ranges

**No new ITviec salary survey this window.** The survey figures below are unchanged. No posting in this window's alerts stated a numeric pay band.

### Vietnam local: ITviec 2025–2026 report, median **gross VND / month**
([ITviec report](https://itviec.com/report/vietnam-it-salary-and-recruitment-market), 1,839 respondents, surveyed May–Nov 2025)

| Role | <1 yr | 1–2 yr | 3–4 yr | 5–8 yr | >8 yr | Overall |
|---|---|---|---|---|---|---|
| Tester | 14.15M | 14.2M | 20.7M | 25.3M (≈$970) | 36.5M (≈$1,400) | 28.8M |
| QA-QC | – | 18M | 24.4M | 29.75M (≈$1,140) | 38.5M (≈$1,480) | 31.2M |

**Local pay signals, 5 – 11 Dec (job-alert sample):** no numeric bands. Benefits named instead: a guaranteed 13th-month salary in most texts, sign-on bonuses (Orient Software: one month's salary for joining between 1 Oct and 30 Dec 2026; Manpower Vietnam's client), a profit-share plan (SMG). Last week's only band was up to 70M VND gross / month for a 7+ year automation role (≈$2,690, est.).

### Remote / international
- **Jobpedia** (global QA-engineer roles that state pay): median **$120.1k/yr** (199 of 585 roles; was $120k on 180 of 553).
- Vendor and France figures (*carried over*): Second Talent senior QA automation remote from Vietnam **$3,900–5,600/mo**; ADC France median **€42,500/yr**.
- InterviewStack SDET board (*carried over* from Jul 2026 sample of 1,027 listings): median US base **$130,000** across 181 postings with US salary disclosed.
- **Read (est., unchanged):** a senior QA automation engineer working remotely from Vietnam lands around **$4–5.5K/mo**.

---

## 5. Typical interview formats and common topics

*Survey data carried over; no new interview-format survey was published this window.* CoderPad 2026 (about 650 respondents): technical discussion and live coding best predict the job (60% each); 46% of companies allow AI in interviews in some form, and when they do, catching and fixing AI mistakes (66%) is the top signal ([source](https://coderpad.io/survey-reports/coderpad-state-of-tech-hiring-2026/)). The SDET loop (coding screen → framework design → API testing practical → test strategy → behavioural) is unchanged.

Likely new practical questions after this week's postings:
- "The partner timed out on a debit and sent a rollback. Then the original debit arrived. What should the wallet do, and how do you test it?"
- "A retry of a debit uses the same transaction id but a different amount. What response do you expect?"
- "You reduced flakiness in a suite. How did you measure it, and what did you change first?"
- "Which failures should your test runner retry automatically, and which must never be retried?"
- "How would you measure the false accept and false reject rate of a face-match model before a release?"

---

## 6. Trends

**Playwright 1.66.0 (10 Dec 2026, UTC; 11 Dec, Vietnam time)** ([release](https://github.com/microsoft/playwright/releases/tag/v1.66.0), [retries docs](https://playwright.dev/docs/test-retries))
- **Conditional retries:** `retries` in the config, a project or `test.describe.configure()` accepts a list of `{ count, condition }` rules matched against the error message; "the largest matching `count` applies".
- **`retryStrategy: 'deferred'`** queues retries after tests that have not yet run; unlike `'isolated'` they can run in parallel.
- **Per-project `webServer`** starts only when its project (or a dependent) is selected; **`locateOnlyVisible`** makes locators, `first()`, `last()` and `nth()` consider only visible elements.
- **Breaking changes:** `locator.waitForFunction()` now awaits a promise returned by the predicate; aria snapshots add `[required]`; cookies added with a `url` use the RFC 6265 default path without its final slash (`/api`, not `/api/`). Chromium 160, Firefox 162, WebKit 27.2.
- **Implication:** a suite can retry "Target crashed" or connection resets without retrying a failed assertion. The new wallet note uses `retries: [{ count: 0 }, { count: 2, condition: /ECONNRESET|socket hang up/ }]` and checks that the failed money assertions ran once.

**Selenium 4.55.0 (11 Dec)** ([release](https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.55.0)) — mostly WebDriver BiDi work across bindings: BiDi web-extension support and typed BiDi exceptions in Java, Safari BiDi subscriptions no longer failing, thread-safe HTTP commands in Ruby; Grid stops setting a Kubernetes job `activeDeadlineSeconds`.

**Cypress 16.5.1 (8 Dec, US time; 9 Dec, Vietnam time)** ([changelog](https://docs.cypress.io/app/references/changelog)) — faster spec start in `cypress run`; fixes installing with pnpm 12.24.0+ (most earlier releases since 14.5.3 still fail with those pnpm versions), `cy.visit()` to an `http://` URL hanging in recent Chrome because of HTTPS-First mode, and `cy.screenshot()` timing out in Electron on Wayland.

**Appium 4.1.0 (9 Dec)** ([release](https://github.com/appium/appium/releases/tag/appium%404.1.0)) — delivers Appium's own BiDi events on forwarded connections; isolates BiDi subscription retries.

**No new releases this window:** k6 stays at 2.4.0 / 1.8.3 (12–13 Nov) ([GitHub releases](https://github.com/grafana/k6/releases)); Playwright for Java is still on 1.65.2.

**Playwright vs Selenium: level locally, Playwright ahead in larger samples**
- Local posting texts: Selenium 15 vs Playwright 14 of 28 (19 vs 17 for Playwright last week); several postings list both.
- AssertHired framework-named: Playwright 67% vs Selenium 61%; the US is now level at 70% each.
- Skillenai SDET (refreshed): Playwright 41.5% vs Selenium 26.8%.
- **Implication:** pick one framework deeply; treat the other as transferable skill. Local service companies still ask for Selenium.

**Security and embedded products in local ads:** four security-product employers (OPSWAT, Axiado, Qualgo, Safetrust) and four embedded, firmware or BMC testing roles (Axiado, Safetrust, HCLTech, Ban Vien) this week. Axiado asks for "5+ years of hands-on Python development and test automation experience" on a secure BMC system.

**AI in testing: still in the job text, fewer named tools**
- Local posting texts: **12 of 28** put AI-assisted testing in duties or requirements; **5 of 28** name agents or tools by product (GitHub Copilot, Claude Code, Codex, Cursor, ChatGPT, Claude; TesterArmy, mabl, Testim, BrowserStack AI).
- Wording: "Apply AI tools (e.g., GitHub Copilot, Claude Code, Codex) across the testing workflow, including generating test cases, writing and refactoring automation code, analyzing logs, and triaging failures" (OPSWAT); "Design and build in-house AI QA tools and agents … that fit into the team's daily testing and CI/CD pipelines" and "measure the impact of AI in QA (e.g., time saved, test coverage, defect detection rate, AI output accuracy, adoption rate)" (Money Forward); "the ability to think critically about AI output" (Restaff); "evaluate and adopt AI-assisted tools … and set guardrails where they fall short" (Billease).
- **Testing AI output itself:** Verichains asks QC to build "evaluation criteria (accuracy, false accept/reject rate) for model quality" on an eKYC product.
- Preferred-skill share for AI on Jobpedia: **7%** (40 of 585); LLM is 3% (66) of ROLIVA QA listings.

**Carried over from earlier reports:** manual QA contracting decline (Mentorpiece), Playwright ahead of Selenium in French QA ads, and the "boring five" (CI/CD, API testing, one language, Git, SQL) co-occurring in 60%+ of automation ads (TestDino).

**SDET career moves** ([Skillenai SDET](https://skillenai.com/data/role/software-development-engineer-in-test-sdet), refreshed): 43 same-role moves; **QA Automation Engineer → SDET 11 moves** (13 last week), Software Engineer → SDET 9.

---

## 7. Recommended QA / automation skill priority list

*Order unchanged; changes are marked.*

1. **API testing in depth** (Playwright `request` + REST Assured, Postman for exploration): auth, schema, negative cases, idempotent methods, cookie scoping and query building, signed webhook requests. *(26% of Jobpedia QA roles; API work in 20 of 28 local posting texts.)*
2. **SQL + PostgreSQL transactions:** isolation levels, lost update and write skew, locking. Reproduce a race condition in a test, including a parallel-request burst with k6; **check persisted state and transaction logs against API responses** *(new: VORTECH)*.
3. **Testcontainers** (Java and Go) with Postgres + Kafka + RabbitMQ in CI. *(CI/CD is required in 41% of Jobpedia QA roles.)*
4. **Testing async/event flows:** eventual consistency without sleep, duplicates, out-of-order, DLQ, contract tests (Pact), payment webhooks with retries and replays, backfill after an outage, **wallet retries and rollbacks after a timeout, including a rollback that arrives before its debit** *(new)*.
5. **AI-in-testing literacy:** drive an agent to draft tests, then review every assertion against a requirement; know what AI-native platforms do and where scripted tests stay. *(In the duties of 12 of 28 local postings.)*
6. **Parallel-safe, stable suites:** unique test data per test; named Playwright locks for shared resources; **retry only infrastructure errors (Playwright 1.66 conditional retries), quarantine and measure flake rate** *(changed: flaky-test control in 4 of 28 local texts)*.
7. **One cloud, well.** AWS or Azure are both defensible; the lead flips between boards and weeks.

---

## 8. Key resources (official docs and primary sources)

1. **Playwright 1.66.0 release notes** (conditional retries, deferred retry strategy, per-project web servers, breaking changes): https://github.com/microsoft/playwright/releases/tag/v1.66.0
2. **Playwright: test retries** (conditional retries and retry strategies): https://playwright.dev/docs/test-retries
3. **bhub: seamless wallet API** (idempotency contract, rollback of an unseen transaction, retry policy): https://bhubsystems.com/docs/api/seamless-wallet/
4. **Beexar: FAQ** (rollback before the original action, duplicate rollbacks): https://docs.beexar.com/guides/faq/
5. **Hub88: wallet API** (transaction ids processed once, retry policy, rollback by reference): https://docs.hub88.io/developer-docs/operator-api-reference/wallet-api
6. **Selenium 4.55.0 release notes**: https://github.com/SeleniumHQ/selenium/releases/tag/selenium-4.55.0
7. **Cypress changelog 16.5.1**: https://docs.cypress.io/app/references/changelog
8. **Appium 4.1.0 release notes**: https://github.com/appium/appium/releases/tag/appium%404.1.0
9. **AssertHired QA job market (by country)**: https://www.asserthired.com/qa-jobs/market
10. **Jobpedia QA-engineer roles**: https://jobpedia.ai/roles/qa-engineer
11. **ROLIVA QA-engineer skill insights**: https://rolivajobs.com/insights/skills/qa-engineer
12. **Skillenai SDET role page**: https://skillenai.com/data/role/software-development-engineer-in-test-sdet

*(URLs checked for HTTP 200 on 11 Dec 2026. LinkedIn pages answer automated checks with 999 or 429.)*

---

## Caveats

- **Window overlap:** this report's alert window (4 – 11 Dec) overlaps the previous one on 4 Dec. Only alerts from 5 – 11 Dec are new; the two 4 Dec alerts were counted last week.
- **Skillenai** was refreshed and its SDET sample fell from 61 to 41 postings, so changes of a few points are within one or two postings.
- **ITviec** counts are a single-day snapshot of live tag pages. **ITviec salaries** are self-reported 2025 survey medians.
- **ROLIVA** counts its own board and caps at 2,000 listings per role; its employer count rose from 352 to 359 this week. Its own month-on-month column compares with its 30 Nov count, not with this series' 4 Dec figures.
- **AssertHired** shares are over the subset that name a tool in each table (27% of its tracked postings carry any tool tag), so they are not comparable one-to-one with Skillenai or Codecaf percentages of *all* postings. Its performance-tool subset is small (87 postings), and a country appears in a table only with 50+ postings, which is why Singapore dropped out.
- **Local posting texts** are 28 LinkedIn pages for one city's alerts (plus one Đà Nẵng role), read on 11 Dec 2026; 17 were read from LinkedIn's public job pages and 11, after HTTP 429 responses, through a read-only LinkedIn connector. Duplicated cards (Timo, Safetrust lead, Qualgo, Astek) were counted once. Counts are keyword mentions and include "nice to have" lines; company blurbs and recruitment-fraud notices were excluded from the AI and payment counts by reading the matching lines. "Git" counts the word itself, which may count lower than last week if that count included GitHub or GitLab mentions.
- **Company types** come from each company's own description on its site or LinkedIn page. Verichains describes both security services and products, so it is marked unclear. EPAM describes itself as engineering and consulting for clients and is classified as outsourcing; it could also be read as consultancy. Astek Vietnam calls itself an offshore delivery centre of a consulting group; it is kept as consultancy, as in earlier reports. VORTECH's LinkedIn page now states a UAE headquarters.
- **Excluded card:** a Glassdoor "QA Analyst" card from Shelby Global, a recruiter whose QA postings found online are process and customer-care QA, not software testing.
- **Codecaf** is a two-day snapshot (30–31 Oct), English-language and ATS-heavy, refreshed annually.
- **JobRemotely, ADC, Mentorpiece, TestDino, InterviewStack and CoderPad** figures are carried over, not re-checked this week.
- **Jobpedia's** pay median covers only the 199 roles that state pay.
- **The VND→USD conversion** (≈26,000) is approximate.
- **Job-alert data** is alert titles, listed job cards and the linked public postings, from a sample of 19 alerts (17 new). Workflow automation, DevOps, system-software, manufacturing, CAD and backend/developer alerts are excluded from the testing counts. No personal data, recruiter names or contacts are included.
