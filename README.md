### Hi, I'm David Romero 👋

Software developer (Java, Kotlin). I care about software that stays correct under pressure: money that never goes out of
balance, decisions written down, tests first, and architecture whose boundaries are enforced by the build. I also
build with AI agents — and measure what they actually contribute.

#### Featured projects

| Project | What it shows |
|---|---|
| [**SEPA Ledger**](https://github.com/dromero001/sepa-ledger) | Desktop banking app (Kotlin, Compose Desktop): double-entry append-only ledger, SEPA credit transfers, ISO 20022 pain.001 validated against the official XSD, idempotency, audit log, hexagonal modules guarded by architecture tests, installers for Windows, macOS and Linux. Optional, provider-neutral AI assistant that only suggests. |
| [**Ten Seconds**](https://github.com/dromero001/ten-seconds) | SEPA instant payments between two simulated banks: verification of payee, explainable fraud rules, and money that arrives or comes back within ten seconds. Checked to the cent with thousands of payments while messages get lost and processes die. Java 25, Spring Boot, PostgreSQL, Kafka and an accessible Angular web app in four languages. |
| [**Last Euro**](https://github.com/dromero001/last-euro) | Card purchases that arrive all at once: two shops ask for the last euro and one gets it. CI runs three copies in Kubernetes, sends 20,000 purchases while it kills the service, Redis and PostgreSQL, and checks every account to the cent. Java 21, Spring Boot, jOOQ, Redis, Spock, Prometheus and Grafana. |
| [**Good Until**](https://github.com/dromero001/good-until) | Currency exchange with a price guaranteed for thirty seconds: what happens to a yes that arrives late, why a customer can hold only one promise, and rounding that never makes money appear, checked with 100,000 random round trips. Java 21, PostgreSQL, jOOQ, Redis. |
| [**SQL Gateway MCP**](https://github.com/dromero001/sql-gateway-mcp) | MCP server that gives an AI assistant read-only access to any SQL database over JDBC: read-only enforced in three layers (SQL classifier, a read-only transaction always rolled back, a read-only account checked at start-up), server-side limits, column masking, secrets by reference and an audit log. Attacked with a corpus of hostile statements and tested in CI against PostgreSQL, MySQL, MariaDB and SQL Server. |
| [**claude-code-skills**](https://github.com/dromero001/claude-code-skills) | A development kit for AI coding agents: skills for planning, test-first work and reviews, a hexagonal-architecture checker, an MCP server for project knowledge, and an evaluation harness that measures whether each skill really helps — results published as measured, including the negative ones. |
| [**flight-aggregator**](https://github.com/dromero001/flight-aggregator) | Flight aggregation and caching system: three legacy GDS formats (JSON, XML, CSV) ingested, deduplicated and priced, keyset-paginated search API, metrics and a real-time dashboard. Hexagonal, Java/Spring. |
| [**Watt If**](https://github.com/dromero001/watt-if) | Which electricity tariff would have cost you less, with your own hourly consumption? React 19 and TypeScript 7, entirely in the browser: the file never leaves the page, and the content security policy enforces it. Exact amounts, days with 23 and 25 hours, and official prices from the Spanish grid operator. |
| [**Before You Wire**](https://github.com/dromero001/before-you-wire) | Is your international transfer about to go wrong? Born from a real case: lira sent to an account in euros. Checks currency, IBAN, charges and working days on both sides, reads the messages banks send each other (ISO 20022 pacs.008 and MT103), and writes what to ask in three languages. React 19 and TypeScript 7; nothing leaves the browser. |
| [**Against the Clock**](https://github.com/dromero001/against-the-clock) | Four live-coding interview exercises in Java about concurrency, with tests that run on your own solution, two solved ones for each, and an honest list of the bugs those tests do not catch. |
| [**ListaCompra**](https://github.com/dromero001/ListaCompra) | Family grocery app for Android: a handwritten list from a photo, shopping mode, AI-read receipts, price history, offline-first sync. |
| [**RetroColeccion**](https://github.com/dromero001/RetroColeccion) | Android app to catalogue a physical retro game collection: photos, condition, market value, statistics. Kotlin + Jetpack Compose. |
| [**PintaMundo**](https://github.com/dromero001/PintaMundo) | Colouring app for kids (Android, tablet-first): tap-to-fill zones, 1,000 drawings, age profiles, photo to line art — all on the device. |
| [**Bingo de las Rimas**](https://github.com/dromero001/BingoRimas) | Bingo caller for Android with a Spanish rhyme for every number. One phone hosts the game and up to 60 people play from their own browser over Wi-Fi: no internet, no accounts, nothing to install. Tested with several browsers playing together against the server inside the APK. |

#### How I work

- **Design first, in writing**: a design document and ADRs before code; a glossary so code, UI and docs use the same words.
- **Test-first**, one behaviour at a time; architecture rules as tests, not as conventions.
- **AI agents with guard rails**: they plan, implement and review in small steps, and every claim they make is
  checked against the code, the tests or a measurement.

<sub>🇪🇸 Desarrollador de software (Java, Kotlin). Proyectos con diseño escrito, decisiones de arquitectura, pruebas primero y
agentes de IA medidos. Varios proyectos tienen un `LEEME.md` en español.</sub>
