# Cameron Ela

Data engineer and ML practitioner. M.S. in Artificial Intelligence student at Johns Hopkins, USC alumnus (M.S. Applied Data Science, B.S. Economics and Data Science), and data engineering intern at CureMetrix.

I build internal tools and data pipelines end to end, from the database schema to the screen someone uses every day.

**Featured projects**

- [Law Firm Referral Tracker](#law-firm-referral-tracker) is a role-based web app that tracks client referrals and the compliance documents each one needs.
- [GradCafe Admissions, Scrape to Model](#gradcafe-admissions-scrape-to-model) carries one dataset through scraping, SQL, testing, security, Docker, AWS, clustering, MLOps, and two predictive models.

---

## Law Firm Referral Tracker

*Private client project · Flask, SQLAlchemy, SQLite, Bootstrap 5, APScheduler, Waitress*

> Screenshots below come from a demo instance seeded with fictional staff and clients. Branding has been replaced, and no real client data appears anywhere.

| Login | Dashboard |
|---|---|
| ![Login](assets/referral-tracker/login.png) | ![Dashboard](assets/referral-tracker/dashboard.png) |
| **Referral card** | **Admin: employee management** |
| ![Referral card](assets/referral-tracker/referral-card.png) | ![Admin](assets/referral-tracker/admin.png) |

### Problem

A law firm exchanges client referrals with other firms in both directions and also takes in leads. Each referral has a case manager, may have an attorney, and moves through Pending, Accepted, Settled, or Rejected. Referrals that split fees with another firm need signed paperwork under California Rule of Professional Conduct 1.5.1, plus a referral letter or non-engagement letter depending on the outcome.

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

## GradCafe Admissions, Scrape to Model

*Johns Hopkins, Modern Software Concepts in Python · [Repository](https://github.com/cela-jh/jhu_software_concepts) · [Docs](https://cela-jh-jhu-software-concepts.readthedocs.io/en/latest/)*

![Portfolio projects page](assets/jhu-software-concepts/projects-page.png)

| Portfolio home | Contact page |
|---|---|
| ![Home](assets/jhu-software-concepts/home.png) | ![Contact](assets/jhu-software-concepts/contact.png) |

### Problem

GradCafe hosts tens of thousands of self-reported graduate admissions results, but the data is messy free text behind Cloudflare. Program and university names are spelled dozens of ways, GPAs and GRE scores use mixed scales, and dates are inconsistent. The course goal was to carry one real dataset through the full lifecycle of production software, from collection to a deployed model, with each stage tested, secured, and documented.

### Architecture

```mermaid
flowchart LR
    A[GradCafe] -->|Selenium scraper<br/>+ local LLM cleanup| B[(JSON, 40,008 results)]
    B --> C[(PostgreSQL)]
    C --> D[Flask analysis app<br/>raw SQL + SQLAlchemy]
    D --> E[Docker Compose<br/>web, RabbitMQ worker, Postgres]
    E --> F[AWS: S3, SageMaker, EC2]
    B --> G[Cleaning and EDA<br/>Pandas, SciPy]
    G --> H[K-Means on program names<br/>TF-IDF, PCA]
    H --> I[MLflow / W&B tracking]
    G --> J[Dash dashboard]
    G --> K[NumPy neural net]
    G --> L[Fine-tuned DistilBERT<br/>Flask prediction page]
```

The repository holds 13 self-contained modules, each with its own README, pinned requirements, and virtual environment. A Flask portfolio site (Module 1) loads every module's summary from a JSON file and renders one block per module, with a link to its folder.

| Stage | Modules | What it adds |
|---|---|---|
| Collect | 2 | Selenium scraper that respects robots.txt, deduplicates by URL, and standardizes names with a locally hosted LLM |
| Store and serve | 3 | PostgreSQL loader with environment-driven config, plus queries in raw SQL and the SQLAlchemy ORM on a Flask page |
| Test and document | 4 | Pytest suite with markers and fixtures, mocked browsers and subprocesses, and Sphinx on Read the Docs |
| Secure | 5 | psycopg query composition, a least-privilege database role, Snyk, and a CI pipeline |
| Deploy | 6, 7 | Docker Compose microservices with a RabbitMQ worker, then an S3 to SageMaker pipeline and EC2 deployment |
| Analyze | 8, 9, 10 | Cleaning and EDA, K-Means clustering of program names, and a Dash research dashboard |
| Model | 11, 12, 13 | MLflow and W&B tracking, a two-layer NumPy network, and a fine-tuned DistilBERT model |

### Results

- **Data.** Built a dataset of 40,008 unique admissions results with LLM-standardized program and university names on 40,006 of them. A date-parsing fix recovered 32,979 decision dates that had been empty.
- **Quality.** Modules 1, 4, and 5 hold 100% test coverage, with GitHub Actions enforcing it for Modules 4 and 5. Pylint scores were raised to 10.00 without global suppressions.
- **Security.** Removed raw database errors from HTTP responses, made debug mode opt-in, and set up Snyk scanning that fails the build on unaddressed findings.
- **Neural network from scratch.** The NumPy network reached 0.706 test accuracy against a 0.571 majority-class baseline on 32,116 applicants.
- **Language model.** The fine-tuned DistilBERT model reached 0.782 test accuracy and 0.733 F1. Outcome words in applicant comments were masked (6,247 of 17,804) so the model could not read the label, and validation loss came from a held-out slice of the training data, never the test set.
- **Clustering.** K-Means with k = 80, chosen by the elbow method, grouped thousands of free-text program names into related fields.
