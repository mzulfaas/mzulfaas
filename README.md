# Hi, I'm Muhamad Zulfa 👋

> **Software Engineer & Distributed Systems Builder.**  
> Focused on high-concurrency data pipelines, scraping infrastructure, RFC-compliant network protocols, and local-first software architectures.

[![GitHub](https://img.shields.io/badge/GitHub-mzulfaas-black?logo=github&logoColor=white)](https://github.com/mzulfaas)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Muhamad%20Zulfa-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mzulfaas)
[![Upwork](https://img.shields.io/badge/Upwork-Top%20Rated%20Specialist-14A800?logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~0117ea8e90576cfded)
[![Status](https://img.shields.io/badge/Status-Shipping%20Production%20Systems-10B981)](#-featured-production-software)

---

## 🚀 Featured Production Software

Production-grade open-source systems built with empirical benchmarks, strict RFC compliance, and zero AI-slop:

| System | Tech Stack | Architectural Mechanics | Key Impact & Benchmarks | Repository |
| :--- | :--- | :--- | :--- | :---: |
| **crawl-cost-optimizer** | `Python 3` • `SQLite WAL` • `RFC 9110` | **Scraping Infrastructure Cost Optimizer**. Implements HTTP 304 conditional validation (`ETag`/`If-Modified-Since`), semantic DOM noise sanitization, and Bayesian adaptive backoff. | **-80.6% proxy bandwidth reduction**<br>**3.27x latency speedup** | [crawl-cost-optimizer](https://github.com/mzulfaas/crawl-cost-optimizer) |
| **resilient-entity-resolver** | `Python 3` • `RFC 8942` • `SQLite WAL` | **Multi-Factor Identity Disambiguation Engine**. Solves people-search and business registry false positives using token-sorted similarity, geographical radius, age brackets, and co-occurrence graphs. | **Eliminates ~30% false positive pollution** in CRM/enrichment pipelines | [resilient-entity-resolver](https://github.com/mzulfaas/resilient-entity-resolver) |
| **viral-hook-intelligence** | `Python 3` • `Statistical Modeling` | **Video Hook Performance & Outlier Engine**. Evaluates short-form video engagement relative to creator median baselines, quarantines unrepresentative giveaway anomalies, and calculates statistical creative lift. | **Identifies 38x lift factors** across opening 1–3s hooks for video ads & reels | [viral-hook-intelligence](https://github.com/mzulfaas/viral-hook-intelligence) |
| **SafePDF** | `Vue 3` • `Vite` • `PDF.js` • `pdf-lib` | **100% In-RAM Client-Side PDF Engine**. Decodes, downsamples, and rebuilds PDFs off-main-thread via Web Workers. 0 outbound network packets. | **Zero server bandwidth cost**<br>100% data privacy guarantee | [safe-pdf](https://github.com/mzulfaas/safe-pdf) |
| **QuickInvoice** | `Flutter Web` • `Dart` • `pdf` | **Client-Side Vector Invoice Compiler**. Compiles crisp vector PDFs in ~150ms directly inside browser RAM. Zero database, zero accounts required. | **150ms compile time** in browser RAM | [quick-invoice](https://github.com/mzulfaas/quick-invoice) |

---

## 🛠️ Architectural Principles

1. **Protocol Coherence over Brute Force**: Heavy headless browsers are often an expensive workaround for poorly understood network layers. Enforcing RFC 8942 Client Hints (`Sec-Ch-Ua`, `Sec-Fetch-*`) and RFC 9110 conditional validation achieves higher throughput with 1/15th of the RAM and bandwidth.
2. **Deterministic Heuristics before Expensive LLMs**: Naive pipelines immediately pipe messy unstructured data to LLMs at \$0.02 per record. In production, deterministic mathematical heuristics (token-sorting, geospatial radius, and schema sanitization) must filter 95% of candidates before any AI inference.
3. **Local-First & Hardware-First**: Consumer laptops and edge instances have ample CPU/RAM to process documents, compress media, and run streaming queues locally. No need to rent bloated cloud instances for workloads that fit in RAM.
4. **Resilience & State Persistence**: Long-running extraction pipelines cannot live in volatile memory. Everything runs against atomic SQLite WAL queues that resume from the exact last uncommitted row without duplicating proxy costs.

---

## 💻 Core Technology Stack

* **Systems & Data Engineering**: Python 3, SQLite (WAL mode), PostgreSQL, Pandas, HTTP/2 & RFC Protocols, Scrapy, Headless Automation (Playwright)
* **Frontend & Client-Side**: Flutter (Dart), Vue 3 (Composition API), TypeScript, HTML5 Canvas, Tailwind CSS
* **Infrastructure & Automation**: Linux, Git, Docker, Cloudflare, GitHub Actions, Android Debug Bridge (ADB)
* **Testing & Quality Assurance**: Automated unit testing (`unittest`, `pytest`), empirical benchmarking, zero-telemetry architectures

---

## 📬 Let's Connect

* **LinkedIn**: [linkedin.com/in/mzulfaas](https://www.linkedin.com/in/mzulfaas)
* **GitHub**: [github.com/mzulfaas](https://github.com/mzulfaas)
* **Upwork**: [Hire on Upwork](https://www.upwork.com/freelancers/~0117ea8e90576cfded)
* **Open for**: Global software engineering roles (EU Blue Card / Remote US/EU), data infrastructure consulting, and high-concurrency pipeline development.
