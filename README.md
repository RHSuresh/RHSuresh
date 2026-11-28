<h1 align="center">Rohit Suresh</h1>



<p align="center">

&#x20; <b>Security-minded software engineer</b> · I build systems, then measure how they break.

</p>



<p align="center">

&#x20; <a href="https://rhsuresh.github.io">Portfolio</a> \&nbsp;·\&nbsp;

</p>



<p align="center">

&#x20; <img src="https://img.shields.io/badge/CompTIA-Security%2B%20CE-0b4c48?style=flat-square" alt="Security+"/>

&#x20; <img src="https://img.shields.io/badge/AWS-Cloud%20Practitioner-0b4c48?style=flat-square" alt="AWS CCP"/>

&#x20; <img src="https://img.shields.io/badge/UConn-B.S.%20CS%20(Cybersecurity)%20'26-0b4c48?style=flat-square" alt="UConn"/>

</p>



\---



\### About Me



\- \*\*Associate Programmer @ Infosys\*\* — Java/Spring Boot backend with \*\*96.2% service-layer test coverage\*\*

\- \*\*Shipped a production SaaS\*\* (\[confirmaddress.app](https://confirmaddress.app)) — RLS-secured Supabase backend chaining \*\*3 production APIs\*\* into one workflow

\- \*\*Scanned 20,000 websites\*\* for security-header misconfigurations — found \*\*36.6% unsafe CSP\*\* and \*\*82% insecure CORS\*\*

\- \*\*Quantified alert fatigue\*\* — modeled a \*\*\~30% drop in SOC detection accuracy\*\* when false positives double



\---



\### Proof of work



| Objective | Evidence | Link |

|---|---|---|

| Find security weaknesses at scale | Async scanner across \*\*20,000 sites\*\*; findings mapped to NIST controls | \[repo](https://github.com/RHSuresh/Projects/tree/main/4402Project) |

| Design event-driven cloud systems | Serverless auction on \*\*8 AWS services\*\* with atomic, all-or-nothing bid settlement | Course project |

| Ship secure software to real users | Row-Level Security, OAuth2, security-gap remediation in production | \[live](https://confirmaddress.app) |

| Write tested, maintainable backend code | \*\*96.2%\*\* service-layer coverage with valid, invalid, and destructive test cases | Infosys (internal) |

| Measure the human side of security | 8-hour SOC shift simulation of cognitive load and alert fatigue | \[repo](https://github.com/RHSuresh/HumanLimitedSOCSim) |

| Move data reliably between systems | OAuth2 Python ETL, \*\*50+ enterprise records\*\*, \*\*100% accuracy\*\* | Client work (private) |



\---



\### Featured projects



\#### \[HTTP Security Headers Adoption Monitor](https://github.com/RHSuresh/Projects/tree/main/4402Project)

`Python` `asyncio` `aiohttp` `Data Analysis`

\- \*\*Problem:\*\* How many of the most popular websites have misconfigured headers?

\- \*\*Built:\*\* An async scanner that crawls and grades CSP, CORS, and related headers across 20,000 sites.

\- \*\*Result:\*\* 36.6% of CSP policies unsafe, 82% of CORS setups insecure; every finding mapped to a NIST control.



\#### Serverless Online Auction Platform

`AWS Lambda` `API Gateway` `DynamoDB` `Step Functions` `SNS` `SQS` `EventBridge` `S3` `React` `GitHub Actions`

\- \*\*Problem:\*\* Bids must be validated in real time and auctions must close without race conditions.

\- \*\*Built:\*\* An Express Step Functions state machine (JSONata) enforcing fund sufficiency and highest-bid rules, plus SNS → SQS → EventBridge notifications to bidders.

\- \*\*Result:\*\* Atomic auction-close transactions, fully automated CI/CD deploys, React frontend on S3 with CORS-scoped API routes.



\#### confirmaddress.app — LeaderLev Consulting

`Supabase` `PostgreSQL` `OAuth2` `Slack API` `Handwrytten API`

\- \*\*Problem:\*\* A manual address-confirmation and mailing process for a consulting client.

\- \*\*Built:\*\* A full-stack platform with RLS policies, a Slack bot, and Handwrytten integration, plus an ETL pipeline syncing Google Sheets, Zapier, and Lightfield CRM.

\- \*\*Result:\*\* Three production APIs chained into one automated workflow.

\#### \[Human-Limited SOC Simulation](https://github.com/RHSuresh/HumanLimitedSOCSim)

`Python` `Cognitive Modeling` `matplotlib`

\- \*\*Problem:\*\* Security tooling assumes analysts don't get tired. They do.

\- \*\*Built:\*\* A simulation grounded in Wickens' Multiple Resource Theory, modeling analyst miss rate and triage delay across an 8-hour shift under controlled false-positive volumes.

\- \*\*Result:\*\* Doubling false positives cut detection accuracy by \~30% showing us that tuning alerts is necessary.



<details>

<summary><b>More projects</b></summary>



\- \*\*\[Illegal Parking Detection](https://github.com/RHSuresh/Projects/tree/main/Illegal%20Parking%20Detection)\*\* — computer-vision detector built at the Voxel51 Hackathon (led 3-person team). `Python` `CV` `Docker` `MongoDB`

\- \*\*\[Pet Adoption Website](https://github.com/RHSuresh/Projects/tree/main/cse2102-spring25-team3-main)\*\* — full-stack app built by a 4-person Agile team with CI/CD. `React` `Flask` `SQL`

\- \*\*\[Hate Speech Classification Model](https://github.com/RHSuresh/Projects/tree/main/Hate%20Speech%20Classification%20Model)\*\* — machine-learning model that classifies text as hateful or not. `Python` `ML`

\- \*\*Club-Matching API\*\* — Python API matching students to clubs for UConn Data Science Club.



</details>



\---



\### Experience



| Role | Company | When | Outcome |

|---|---|---|---|

| Associate Programmer | Infosys | Jul 2026 – Present | Implemented Spring Boot REST backend, 96.2% test coverage |

| Full-Stack Developer | LeaderLev Consulting | Jun 2025 – Jun 2026 | Shipped confirmaddress.app to production |

| Full-Stack Developer | Trust2Connect.ai | Dec 2025 - Dec 2025 | ETL with 100% data accuracy; solved Windows MAX\_PATH limits |



\---



\### Skills — and where I've used them



| Area | Tools | Proven in |

|---|---|---|

| Security | NIST CSF, security headers, RLS, OAuth2/JWT, Wireshark | Headers Monitor, confirmaddress.app, Cybersecurity Lab |

| Cloud | AWS Lambda, API Gateway, DynamoDB, Step Functions, SNS/SQS, S3, EventBridge | Auction Platform |

| Backend | Java Spring Boot, Python, Flask, PostgreSQL, Supabase, REST | Infosys, LeaderLev, Pet Adoption |

| Frontend | React, TypeScript, Tailwind | Auction Platform, Pet Adoption |

| DevOps | Docker, GitHub Actions, Linux | Auction CI/CD, Parking Detection |

| Testing | JUnit, Mockito | Infosys |



\---



<details>

<summary><b>GitHub activity</b></summary>

<br/>

<p align="center">

&#x20; <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=RHSuresh\&theme=transparent\&title\_color=6fe0d4\&text\_color=c5dbd9\&bg\_color=0b4c48\&border\_color=1a7a72" height="150" alt="Profile Stats"/>

&#x20; <img src="https://github-readme-streak-stats-eight.vercel.app?user=RHSuresh\&background=0b4c48\&ring=6fe0d4\&fire=6fe0d4\&currStreakLabel=6fe0d4\&sideLabels=c5dbd9\&dates=93b3b1\&border=1a7a72\&border\_radius=6\&stroke=1a7a72" height="150" alt="GitHub Streak"/>

</p>

</details>



