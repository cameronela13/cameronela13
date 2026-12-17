# Cameron Ela

Data engineer and ML practitioner. M.S. in Artificial Intelligence student at Johns Hopkins, USC alumnus (M.S. Applied Data Science, B.S. Economics and Data Science), and data engineering intern at CureMetrix.

I build internal tools and data pipelines end to end, from the database schema to the screen someone uses every day.

**Featured projects**

- [Law Firm Referral Tracker](#law-firm-referral-tracker) is a role-based web app that tracks client referrals and the compliance documents each one needs.
- [Modern Software Concepts Portfolio](#modern-software-concepts-portfolio) is a Flask site presenting 13 modules that carry one GradCafe admissions dataset from scraping to a fine-tuned language model.

---

## Law Firm Referral Tracker

*Private client project · Flask, SQLAlchemy, SQLite, Bootstrap 5, APScheduler, Waitress*

> Screenshots below come from a demo instance seeded with fictional staff and clients. Branding has been replaced, and no real client data appears anywhere.

| Login | Dashboard | Referral Card
|---|---|---|
| ![Login](assets/referral-tracker/login.png) | ![Dashboard](assets/referral-tracker/dashboard.png) | ![Referral card](assets/referral-tracker/card.png) |

### Problem

A law firm exchanges client referrals with other firms and also takes in leads. Each referral has a case manager, may have an attorney, and moves through Pending, Accepted, Settled, or Rejected statuses. Referrals that split fees with another firm need signed paperwork under California Rule of Professional Conduct 1.5.1, plus a referral letter or non-engagement letter depending on the outcome.

The firm needed one place to see every referral, to keep staff from viewing cases outside their role, and to catch missing compliance documents before a case moved forward.

### Architecture

```mermaid
flowchart LR
    U[Staff browser / installed PWA] -->|HTTPS| N[Nginx reverse proxy]
    N --> W[Waitress WSGI server]
    W --> F[Flask app<br/>routes, role checks, validation]
    F --> DB[(SQLite via SQLAlchemy<br/>employees, clients, referrals)]
    F --> FS[(File store<br/>required docs, .eml/.msg, other docs)]
    S[APScheduler daily job] --> F
    S -->|SMTP STARTTLS| M[Gmail / Outlook alert emails]
```

- **Data model.** Three tables: employees, clients, and referrals. A referral's required document slots are derived from its type (Lead, To, From) and status, so the rules live in one function instead of the UI.
- **Status lock.** For To and From referrals, Accepted and Settled stay disabled until every required document is uploaded. The server enforces the same rule, so it cannot be bypassed from the browser.
- **Four roles.** Attorneys and case managers see only their own referrals. Admin attorneys and admin case managers see everything, and only admins see fee fields. Admin case managers also manage employee accounts.
- **Security.** Werkzeug scrypt password hashing, a strength policy with a five-password history, forced change after an admin reset, `no-store` caching on authenticated pages, and a per-startup session token that signs everyone out when the server restarts. PDF exports omit SSNs and fee notes for every role.
- **Alerts.** A scheduled job runs at startup and then daily. It finds referrals at least 30 days old with missing documents and emails each case manager a list from their own Gmail or Outlook account, with a 7-day cooldown. Admin case managers get a second firm-wide summary, and anyone can push an alert on demand.
- **Documents.** Drag-and-drop uploads for required documents, Outlook `.msg` and `.eml` emails, and other files, with in-app previews.
- **Deployment.** Waitress serves the app, and the deployment guide puts it behind Nginx with Cloudflare DNS and TLS. A PWA manifest lets staff add it to a phone or desktop home screen, and a CLI handles account creation, resets, and deactivation.

### Results

- Shipped v1.0.0 in June 2026 and v1.1.0 soon after, which made the attorney field optional through a schema migration that rebuilds the SQLite table in place without losing data.
- Gave the firm a single dashboard that filters by attorney, case manager, client, date range, type, source, document status, and case status, with per-attorney counts of missing documents.
- Missing compliance documents now surface on their own through the dashboard warning and daily emails, rather than waiting for someone to notice.
- About 5,700 lines across one Flask module, vanilla JavaScript, and Jinja templates, plus a deployment guide and a staff user guide written for non-technical users.

---

## Modern Software Concepts Portfolio

*Johns Hopkins, Modern Software Concepts in Python · Flask, Jinja, Pytest · Private course repository · [Docs](https://cela-jh-jhu-software-concepts.readthedocs.io/en/latest/)*

![Portfolio projects page](assets/jhu-software-concepts/projects.png)

### Problem

Over one semester I built 13 assignments in a single repository, each a step in one project. Graduate admissions results scraped from GradCafe move through a database, a web app, tests, security hardening, containers, AWS, analysis, and finally predictive models. Each module stands on its own with its own README and environment, so the repository alone does not show how the pieces connect or what each one taught me.

The portfolio site, which was itself Module 1, solves that. Its Projects page gives every module a card with a title, a short overview, a link to the module's folder, and a sentence on what I learned.

The data problem behind those cards is harder. GradCafe holds tens of thousands of self-reported results behind Cloudflare. Program and university names are spelled dozens of ways, GPAs and GRE scores mix scales, and decision dates arrive as loose text. The semester's job was to turn that into something queryable, trustworthy, and predictive.

### Architecture

**Portfolio site**

```mermaid
flowchart LR
    J[(projects.json<br/>repo URL + 13 entries)] --> L[load_projects<br/>validate, build links, sort]
    L --> R["/projects route<br/>core Blueprint"]
    R --> T[Jinja templates<br/>base.html + projects.html]
    T --> P[One card per module]
    X[Pytest suite<br/>100% coverage gate] -.-> L
    X -.-> R
```

- **Content as data.** Card text lives in `projects.json`, not in HTML. The file stores the repository URL once, and each entry names only its folder, so the GitHub links are built in code and cannot drift.
- **Validation.** `load_projects()` raises a clear error for a missing file, invalid JSON, or an entry without its module, folder, title, overview, or lesson. A bad edit fails loudly instead of rendering a broken card.
- **Structure.** Home, Contact, and Projects share one Blueprint with its own templates and static assets. A Jinja base template carries the navigation and layout, and the styling follows the University of Southern California website.
- **Tests.** Pytest checks the loader's error paths and confirms all 13 cards and links render. `pytest.ini` fails the run below 100% coverage.

**The GradCafe pipeline the cards describe**

```mermaid
flowchart LR
    A[GradCafe] -->|Selenium scraper<br/>+ local LLM cleanup| B[(40,008 results)]
    B --> C[(PostgreSQL)]
    C --> D[Flask analysis app<br/>raw SQL + SQLAlchemy]
    D --> E[Docker Compose<br/>web, RabbitMQ worker, Postgres]
    E --> F[AWS: S3, SageMaker, EC2]
    B --> G[Cleaning and EDA]
    G --> H[K-Means on program names]
    H --> I[MLflow / W&B tracking]
    G --> J[Dash dashboard]
    G --> K[NumPy neural net]
    G --> M[Fine-tuned DistilBERT]
```

| Stage | Modules | What it adds |
|---|---|---|
| Collect | 2 | Selenium scraper that respects robots.txt, deduplicates by URL, and standardizes names with a locally hosted LLM |
| Store and serve | 3 | PostgreSQL loader and a Flask page that answers admissions questions in raw SQL and the SQLAlchemy ORM |
| Test and document | 4 | Pytest suite with mocked browsers and subprocesses, and Sphinx on Read the Docs |
| Secure | 5 | psycopg query composition, a least-privilege database role, Snyk, and CI |
| Deploy | 6, 7 | Docker Compose microservices with a RabbitMQ worker, then S3, SageMaker, and EC2 |
| Analyze | 8, 9, 10 | Cleaning and EDA, K-Means clustering of program names, and a Dash research dashboard |
| Model | 11, 12, 13 | MLflow and W&B tracking, a two-layer NumPy network, and a fine-tuned DistilBERT model |

| Flask + PostgreSQL analysis page (Module 3) | Admissions dashboard (Module 10) | Choosing k for program clusters (Module 9) |
|---|---|---|
| ![Analysis page](assets/jhu-software-concepts/analysis-page.png) | ![Dashboard](assets/jhu-software-concepts/dashboard.png) | ![Elbow chart](assets/jhu-software-concepts/elbow.png) |

### Results

**Portfolio site**

- All 13 modules render from one JSON file. Adding or editing a module means changing data, not markup.
- The test suite covers the loader's error handling and every rendered page at 100% coverage.

**GradCafe pipeline**

- **Data.** Built a dataset of 40,008 unique admissions results, 40,006 of them with LLM-standardized program and university names. A date-parsing fix recovered 32,979 decision dates that had been empty.
- **Quality.** Modules 1, 4, and 5 hold 100% test coverage, with GitHub Actions enforcing it for Modules 4 and 5. Pylint scores were raised to 10.00 without global suppressions.
- **Security.** Removed raw database errors from HTTP responses, made debug mode opt-in, and set up Snyk scanning as a CI gate.
- **Analysis.** The dashboard found that degree type tracks outcomes far more than GPA does. Master's entries were accepted at 73% and PhD entries at about 32%, and acceptance did not rise with GPA for either.
- **Neural network from scratch.** The NumPy network reached 0.706 test accuracy against a 0.571 majority-class baseline on 32,116 applicants.
- **Language model.** The fine-tuned DistilBERT model reached 0.782 test accuracy and 0.733 F1. Outcome words in applicant comments were masked (6,247 of 17,804) so the model could not read the label, and validation loss came from a held-out slice of the training data, never the test set.
