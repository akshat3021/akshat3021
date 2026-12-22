<div align="center">
  <img src="assets/header.svg" width="100%" alt="Akshat Aswal — software developer, open to software internships" />
  <br/>
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;size=17&amp;duration=3000&amp;pause=1200&amp;color=60A5FA&amp;center=true&amp;vCenter=true&amp;width=620&amp;lines=Backend+engineering+%26+distributed+systems;Databases%2C+networking+%26+concurrency;Full-stack+development+%26+problem+solving" alt="Backend engineering, distributed systems, databases, networking and full-stack development" />
  <br/>
  <p align="center">
    <a href="https://akshat3021.github.io/">
      <img src="https://img.shields.io/badge/PORTFOLIO-7C3AED?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Portfolio"/>
    </a>
    <a href="https://www.linkedin.com/in/akshat-aswal-3021m">
      <img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn"/>
    </a>
    <a href="mailto:akshataswal84@gmail.com">
      <img src="https://img.shields.io/badge/EMAIL-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email"/>
    </a>
    <a href="https://github.com/akshat3021?tab=repositories">
      <img src="https://img.shields.io/badge/REPOSITORIES-238636?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Repositories"/>
    </a>
  </p>
</div>

## About me

I'm a software developer and Computer Science undergraduate who enjoys building things from the ground up.

My work spans full-stack development, backend systems, database architecture, concurrency, and algorithmic problem-solving. I'm particularly interested in understanding how software works beyond the interface — how it handles requests, manages data, and scales.

I learn by building, experimenting, breaking things, and making them better.

## Featured systems projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/akshat3021/TaskForge"><img src="assets/taskforge.svg" width="100%" alt="TaskForge — API submissions enter a PostgreSQL queue, which independent workers claim" /></a>
      <h3>TaskForge</h3>
      <p>A PostgreSQL-backed distributed background job engine with independent workers, transactional scheduling and a local operations dashboard.</p>
      <p><b>Engineering detail:</b> Concurrent job claims using <code>SKIP LOCKED</code>, renewable leases, idempotent submission, bounded retries and crash recovery.</p>
      <p><code>Python</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>React</code></p>
      <p><a href="https://github.com/akshat3021/TaskForge"><b>Repository ↗</b></a> · <a href="https://github.com/akshat3021/TaskForge/blob/main/ARCHITECTURE.md">Architecture</a> · <a href="https://github.com/akshat3021/TaskForge#operations-console">Console</a></p>
      <sub>Release candidate · local and isolated container operation</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/gateflow.svg" width="100%" alt="GateFlow — HTTP requests pass through a reverse proxy to selected upstream services" />
      <h3>GateFlow</h3>
      <p>An HTTP reverse proxy and API gateway built in Go, with routing and load balancing across upstream services.</p>
      <p><b>Engineering detail:</b> Round-robin and least-connections routing, API-key authentication, rate limiting and upstream failure handling.</p>
      <p><code>Go</code> <code>HTTP</code> <code>Networking</code> <code>Concurrency</code></p>
      <p><sub>Repository link will be available when public.</sub></p>
      <!-- When the repository is publicly accessible, replace the line above with:
      <p><a href="https://github.com/akshat3021/GateFlow"><b>Repository ↗</b></a></p>
      -->
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/akshat3021/AtlasDB"><img src="assets/atlasdb.svg" width="100%" alt="AtlasDB — persistent write-ahead log and in-memory key-value index" /></a>
      <h3>AtlasDB</h3>
      <p>A persistent, single-node key-value database built from scratch in C++17, with a binary-safe protocol and concurrent TCP clients.</p>
      <p><b>Engineering detail:</b> Checksummed write-ahead logging, crash recovery, key expiration and immutable SSTable checkpoints with offline compaction.</p>
      <p><code>C++17</code> <code>CMake</code> <code>TCP</code> <code>Storage engines</code></p>
      <p><a href="https://github.com/akshat3021/AtlasDB"><b>Repository ↗</b></a> · <a href="https://github.com/akshat3021/AtlasDB/blob/main/ARCHITECTURE.md">Architecture</a> · <a href="https://github.com/akshat3021/AtlasDB#measured-performance">Benchmarks</a></p>
      <sub>Local portfolio database · Windows and Linux test evidence</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/akshat3021/LedgerCore"><img src="assets/ledgercore.svg" width="100%" alt="LedgerCore — one atomic journal records balanced debit and credit postings" /></a>
      <h3>LedgerCore</h3>
      <p>A simulated financial transaction-processing engine with double-entry accounting, atomic transfers and reconciliation.</p>
      <p><b>Engineering detail:</b> Database-enforced balanced journals, concurrency-safe balances, durable idempotency, compensating reversals and a transactional outbox.</p>
      <p><code>Java 21</code> <code>Spring Boot</code> <code>PostgreSQL</code> <code>Flyway</code></p>
      <p><a href="https://github.com/akshat3021/LedgerCore"><b>Repository ↗</b></a> · <a href="https://github.com/akshat3021/LedgerCore/blob/main/ARCHITECTURE.md">Architecture</a> · <a href="https://github.com/akshat3021/LedgerCore#dashboard-walkthrough">Dashboard</a></p>
      <sub>v0.1.0 · local simulator, no real-money processing</sub>
    </td>
  </tr>
</table>

## Selected applications

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/medislot.svg" width="100%" alt="Medislot — CONCURRENCY / HEALTHCARE" />
      <h3>Medislot</h3>
      <p>Hospital appointment scheduling with a multithreaded C++ backend and role-based access for doctors, patients and administrators.</p>
      <p><b>Engineering detail:</b> Concurrent booking requests, semaphore-based scheduling and database constraints to prevent conflicting bookings.</p>
      <p><code>C++17</code> <code>React</code> <code>PostgreSQL</code></p>
      <a href="https://medislot-self.vercel.app/">Live application ↗</a> · <a href="https://github.com/akshat3021/Medislot">Source code</a>
    </td>
    <td width="50%" valign="top">
      <img src="assets/smartseat.svg" width="100%" alt="SmartSeat — ALGORITHMS / AUTOMATION" />
      <h3>SmartSeat</h3>
      <p>Exam seating automation that converts student and classroom data into seating plans and downloadable admit cards.</p>
      <p><b>Engineering detail:</b> A custom C++ solver for seat allocation with branch-separation constraints, integrated with a Flask application.</p>
      <p><code>C++</code> <code>Flask</code> <code>JavaScript</code></p>
      <a href="https://smartseat-d3zt.onrender.com/">Live application ↗</a> · <a href="https://github.com/akshat3021/SmartSeat">Source code</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/aegis.svg" width="100%" alt="Aegis Intelligence V2 — TYPESCRIPT / ARCHITECTURE" />
      <h3>Aegis Intelligence V2</h3>
      <p>A second iteration of my intelligence platform, rebuilt in TypeScript.</p>
      <p><b>Engineering detail:</b> Moving to a typed codebase to improve maintainability and type safety.</p>
      <p><code>TypeScript</code></p>
      <a href="https://github.com/akshat3021/Aegis-Intelligence-V2">Source code ↗</a>
    </td>
    <td width="50%" valign="top">
      <img src="assets/bookmyslot.svg" width="100%" alt="BookMySlot — BOOKING / PAYMENTS" />
      <h3>BookMySlot</h3>
      <p>A full-stack booking platform with customer and admin portals, payment integration and analytics.</p>
      <p><b>Engineering detail:</b> Slot locking, JWT authentication, rate limiting, Stripe checkout and payment webhooks.</p>
      <p><code>React</code> <code>Node.js</code> <code>PostgreSQL</code> <code>Stripe</code></p>
      <a href="https://book-my-slot-mu.vercel.app">Live application ↗</a> · <a href="https://github.com/akshat3021/BookMySlot">Source code</a>
    </td>
  </tr>
</table>

### Other projects

| Project | What it does | Links |
| :--- | :--- | :--- |
| **CivicFix** | Civic issue reporting, upvoting and administrative resolution workflows. | [Live](https://civicfix-r2if.onrender.com/) · [Code](https://github.com/akshat3021/CivicFix) |
| **Cloud File Storage** | File uploads, downloads, authentication and role-based access using Supabase. | [Live](https://filedalokhiseb.netlify.app/) · [Code](https://github.com/akshat3021/cloud-file-storage) |
| **WindDesk** | Evaluates UK wind power forecasts against actual generation and visualizes half-hourly data. | [Live](https://aksasw.vercel.app/) · [Code](https://github.com/akshat3021/jksaawr) |

## Tech stack

<table>
  <tr><td><b>Languages</b></td><td><img src="https://skillicons.dev/icons?i=cpp,go,java,py,c,js,ts" alt="C++, Go, Java, Python, C, JavaScript, TypeScript" /></td></tr>
  <tr><td><b>Backend</b></td><td><img src="https://skillicons.dev/icons?i=fastapi,spring,nodejs,express,flask" alt="FastAPI, Spring Boot, Node.js, Express, Flask" /><br/><sub>Also: Java Servlets, REST APIs</sub></td></tr>
  <tr><td><b>Frontend</b></td><td><img src="https://skillicons.dev/icons?i=react,nextjs,html,css,vite" alt="React, Next.js, HTML, CSS, Vite" /></td></tr>
  <tr><td><b>Data &amp; tools</b></td><td><img src="https://skillicons.dev/icons?i=postgres,sqlite,supabase,firebase,docker,git,github,cmake,maven,githubactions" alt="PostgreSQL, SQLite, Supabase, Firebase, Docker, Git, GitHub, CMake, Maven, GitHub Actions" /><br/><sub>Also: Alembic, Flyway, Stripe</sub></td></tr>
</table>

## GitHub activity

<div align="center">
  <a href="https://github.com/akshat3021?tab=overview"><img src="https://github-readme-activity-graph.vercel.app/graph?username=akshat3021&amp;bg_color=111b29&amp;color=93c5fd&amp;line=70d8be&amp;point=e2e8f0&amp;area=true&amp;hide_border=true&amp;radius=10" alt="GitHub contribution activity over the last 31 days" width="100%" /></a>
  <br/>
  <a href="https://github.com/akshat3021"><img src="https://streak-stats.demolab.com?user=akshat3021&amp;theme=transparent&amp;hide_border=true&amp;ring=60a5fa&amp;fire=70d8be&amp;currStreakLabel=60a5fa&amp;currStreakNum=8996a8&amp;sideNums=8996a8&amp;sideLabels=8996a8&amp;dates=8996a8" alt="GitHub contribution streak" width="70%" /></a>
</div>

## Currently exploring

- Distributed job scheduling, failure recovery and execution guarantees
- Network routing, load balancing and storage engine internals
- Transaction consistency, concurrency control and database design
- Data structures and algorithms in C++

---

<div align="center">
  <sub>More about my projects on my <a href="https://akshat3021.github.io/">portfolio</a>. For internships and collaborations, feel free to <a href="mailto:akshataswal84@gmail.com">get in touch</a>.</sub>
</div>
