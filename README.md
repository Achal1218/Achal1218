<div align="center">
  <img width="100%" src="./portfolio-banner.svg" alt="Achal Bhujbal — Quality Engineering and SDET" />
</div>

<p align="center">
  <a href="https://github.com/Achal1218/CommerceIQ_selenium_Framework"><img src="https://img.shields.io/badge/Explore%20CommerceIQ-0E766E?style=for-the-badge&logo=github&logoColor=white" alt="Explore CommerceIQ" /></a>
  <a href="https://www.linkedin.com/in/achal-bhujbal-00683920a/"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn" /></a>
</p>

## Beyond the test script

I'm a QA Automation Engineer at Capgemini working in the BFSI domain. I build automation that verifies **business outcomes across the UI, API and database**, not just whether a page loads. I’m interested in SDET roles where framework design, test reliability and continuous delivery overlap.

## Featured engineering project

### CommerceIQ · AI-assisted e-commerce quality engineering

> A self-contained, reproducible automation sandbox built with Java 17, Selenium 4, Cucumber BDD, TestNG and an isolated H2 database. No dependency on public demo stores, real payments or production data.

**[Explore the source code →](https://github.com/Achal1218/CommerceIQ_selenium_Framework)**  |  [Architecture & documentation](https://github.com/Achal1218/CommerceIQ_selenium_Framework/tree/main/docs)  |  [CI workflows](https://github.com/Achal1218/CommerceIQ_selenium_Framework/tree/main/.github/workflows)

<table>
  <tr>
    <td width="50%" valign="top"><strong>🔗 Cross-layer validation</strong><br/>One checkout, three independent checks: the Selenium UI, REST Assured order response and persisted SQL order/line items.</td>
    <td width="50%" valign="top"><strong>🧪 Reliability by design</strong><br/>Scenario-scoped fixtures, isolated browser sessions, parallel BDD execution and reusable page objects.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>🛡️ Concurrency &amp; contracts</strong><br/>Duplicate-request idempotency, changed-payload conflicts, negative paths and latency budgets.</td>
    <td width="50%" valign="top"><strong>🔍 Actionable failure evidence</strong><br/>Allure reporting, failure screenshots and opt-in AI triage with deterministic fallback; no automatic assertion changes.</td>
  </tr>
</table>

### One transaction. Three layers of evidence.

```mermaid
flowchart LR
    A[Checkout via UI] --> B[Order ID]
    B --> C[REST API validation]
    B --> D[SQL validation]
    C --> E{Consistent outcome?}
    D --> E
    E -->|Yes| F[Pass]
    E -->|No| G[Fail with evidence]
```

### Try the framework

Clone [CommerceIQ](https://github.com/Achal1218/CommerceIQ_selenium_Framework) and use its documented Maven commands with JDK 17+ and Maven installed:

```bash
mvn clean test -Papi
mvn clean test -Pbdd -Dcucumber.filter.tags="@smoke and not @demo"
```

[Inspect the Maven configuration](https://github.com/Achal1218/CommerceIQ_selenium_Framework/blob/main/pom.xml) · [Review the Jenkins pipeline](https://github.com/Achal1218/CommerceIQ_selenium_Framework/blob/main/Jenkinsfile) · [Explore the test source](https://github.com/Achal1218/CommerceIQ_selenium_Framework/tree/main/src)

## Engineering toolkit

| Browser &amp; framework | API &amp; data | Delivery &amp; diagnostics |
| :--- | :--- | :--- |
| Java · Selenium · TestNG | REST Assured · Postman | Jenkins · Maven · GitHub Actions |
| Cucumber · Gherkin · POM | SQL · MySQL · JSON Schema | Docker · Allure · JMeter |
| Playwright · TypeScript | Contract &amp; backend testing | Git · Jira · GitHub Copilot |

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square" alt="Java" />
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white" alt="Selenium" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" alt="Playwright" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Cucumber-23A76D?style=flat-square&logo=cucumber&logoColor=white" alt="Cucumber" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white" alt="Postman" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white" alt="Jenkins" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

## What I'm exploring next

- Modern Playwright automation, network mocking and resilient test execution.
- AI-assisted failure diagnosis that supports, rather than replaces, engineering judgment.
- Faster feedback through API contract checks, CI quality gates and trustworthy regression suites.

---

<p align="center"><strong>Interested in my approach to test architecture?</strong><br/> <a href="https://www.linkedin.com/in/achal-bhujbal-00683920a/">Let's connect on LinkedIn</a> · <a href="https://github.com/Achal1218?tab=repositories">Browse my repositories</a></p>
