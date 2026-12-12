![ReconAI: Automated Web Reconnaissance](assets/banner.svg)

![Python](https://img.shields.io/badge/Python-a44a2a?style=for-the-badge&logo=python&logoColor=white) ![3 Targets](https://img.shields.io/badge/3_Targets-a44a2a?style=for-the-badge) ![6 Phases](https://img.shields.io/badge/6_Phases-a44a2a?style=for-the-badge) ![Claude AI](https://img.shields.io/badge/AI_Analysis-Claude-a44a2a?style=for-the-badge&logo=anthropic&logoColor=white)

**Contents:** [Overview](#overview) · [Targets](#targets) · [How It Works](#architecture) · [Phases](#phases) · [Models](#diagrams) · [Results](#results) · [Findings](#findings) · [Fixes](#fixes) · [Structure](#structure) · [Scope](#ethics)

<a name="overview"></a>

![Overview](assets/header-overview.svg)

**ReconAI** is a Python reconnaissance tool that maps the attack surface of several web applications in one run. It collects information passively and actively, uses what it finds to validate real vulnerabilities, and writes everything to a log file that is then analyzed with AI to turn raw output into clear findings.

The core idea is **recon first**: every test in the validation stage is based on something discovered during reconnaissance.

<a name="targets"></a>

![Targets](assets/header-targets.svg)

| Target | Address | Hosting | Stack |
| --- | --- | --- | --- |
| **OWASP Juice Shop** | `localhost:3000` | Local Docker (WSL 2) | Node.js / Angular single-page app |
| **DVWA** | `localhost:4280` | Local Docker (WSL 2) | Apache 2.4.25 (Debian) / PHP |
| **Altoro Mutual** | `demo.testfire.net` | Public demo site | Apache-Coyote 1.1 / JSP (Java) |

Using two local targets and one public target shows how reconnaissance behaves differently on private and internet-facing systems.

<a name="architecture"></a>

![How It Works](assets/header-architecture.svg)

The script runs from PowerShell, uses a `requests` session with automatic retries (3 attempts, back-off for 500/502/503/504) and a Chrome user agent, and logs every step to both the terminal and `recon_results.txt`.

<img src="images/01-recon-lifecycle.jpeg" width="820" alt="Recon-first lifecycle">

| Tool / Library | Used for |
| --- | --- |
| **Python 3** | Running every phase in sequence and logging the output |
| **socket** | Resolving domains to IP addresses |
| **Shodan InternetDB** | Passive lookup of open ports, hostnames, CPEs and CVEs |
| **Requests + urllib3** | HTTP requests, sessions, cookies and retries |
| **BeautifulSoup4** | Extracting links and reading DVWA's CSRF token |
| **Docker Desktop + WSL 2** | Running Juice Shop and DVWA locally in isolation |
| **Draw.io** | UML diagrams |
| **Claude AI** | Turning the raw log into an analyzed findings report |

<a name="phases"></a>

![Reconnaissance Phases](assets/header-phases.svg)

| Phase | Type | What it does |
| --- | --- | --- |
| **1 · DNS resolution** | Passive | Resolves each domain to an IPv4 address |
| **1b · Shodan / InternetDB** | Passive | Looks up public IPs only; skips private and loopback addresses |
| **2 · Fingerprinting** | Active | Reads `Server`, `X-Powered-By` and `Content-Type` headers and HTML clues |
| **3 · Directory discovery** | Active | Tests 10 common paths without following redirects |
| **4 · Google dorking** | Passive OSINT | Generates 5 site-scoped search queries per domain |
| **5 · Link extraction** | Active | Collects internal links from the landing page |
| **Validation** | Testing | Confirms SQL injection on all targets, plus extra checks on Altoro Mutual |

<a name="diagrams"></a>

![Models](assets/header-diagrams.svg)

**Sequence diagram:** the full run across passive recon, active recon, validation and reporting.

<img src="images/02-sequence-diagram.jpeg" width="720" alt="UML sequence diagram">

**Use cases and abuse cases:** six authorized use cases (UC-1 to UC-6) paired with four abuse cases (AC-1 to AC-4) that show how exposed recon artifacts could be misused.

<img src="images/03-use-and-abuse-cases.jpeg" width="760" alt="Use case and abuse case diagram">

<a name="results"></a>

![Results](assets/header-results.svg)

| Phase | Juice Shop | DVWA | Altoro Mutual |
| --- | --- | --- | --- |
| DNS | 127.0.0.1 | 127.0.0.1 | 65.61.137.117 |
| Shodan | Skipped (loopback) | Skipped (loopback) | Ports 80, 443, 8080 · Tomcat, Oracle JRE · no CVEs listed |
| Fingerprint | Headers hidden | Apache 2.4.25 · PHP | Apache-Coyote 1.1 · JSP/Java |
| Directories | 8 × 200 OK, 2 errors | 2 × 200 OK | 1 × 302 (`/admin/`) |
| Dorks | Not indexable | Not indexable | Publicly indexable |
| Links | 0 | 0 | 11 internal links |

<img src="images/04-results-by-target.jpeg" width="760" alt="Recon results by target">

> Juice Shop's 8 directory "hits" are mostly false positives: a single-page app returns its main page with 200 OK for almost any path.

The full, unedited run output is in [`results/recon_results.txt`](results/recon_results.txt).

<a name="findings"></a>

![Validated Findings](assets/header-findings.svg)

**SQL injection was confirmed on all three targets**, each in a different way:

- **Juice Shop:** a JSON login with `' OR 1=1--` returned an admin authentication token.
- **DVWA:** `?id=1' OR '1'='1` returned 288 more bytes than a normal request.
- **Altoro Mutual:** `uid=admin' --` bypassed the login form.

| Finding | Severity | Where |
| --- | --- | --- |
| SQL injection login bypass | 🔴 Critical | Altoro Mutual `/doLogin` |
| Reflected XSS | 🟠 High | Altoro Mutual `/search.jsp` |
| Insecure cookies (missing `Secure` / `HttpOnly`) | 🟡 Medium | `JSESSIONID`, `AltoroAccounts` |
| Public Swagger API docs | 🟡 Medium | `/swagger/index.html` |
| Public status page | 🔵 Low | `/status_check.jsp` |
| Missing security headers | 🔵 Low | CSP, X-Frame-Options, X-Content-Type-Options, HSTS |

The XSS and the cookie missing `HttpOnly` can be chained: a script injected through search could read the session cookie, turning two moderate issues into an account takeover.

<a name="fixes"></a>

![Defensive Fixes](assets/header-fixes.svg)

- Use **parameterized queries** to stop SQL injection.
- **Escape output** on `/search.jsp` to block reflected XSS.
- Set **`HttpOnly`, `Secure` and `SameSite`** on session cookies.
- **Restrict** `/swagger/index.html` and `/status_check.jsp`.
- Add **CSP, X-Frame-Options, X-Content-Type-Options and HSTS** headers.

<a name="structure"></a>

![Repository Structure](assets/header-structure.svg)

```text
ReconAI/
├── images/                # lifecycle, UML diagrams and results chart
├── results/
│   └── recon_results.txt  # full raw output of one run
├── assets/                # README artwork
└── README.md
```

<a name="ethics"></a>

![Legal and Ethical Scope](assets/header-ethics.svg)

Juice Shop and DVWA ran only inside a local Docker lab. Altoro Mutual (`demo.testfire.net`) is a public demo bank built specifically for practicing web security testing. No other systems were scanned.

![footer](assets/footer.svg)
