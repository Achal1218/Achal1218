<div align="center">
  <img width="100%" src="./portfolio-banner.svg" alt="Achal Bhujbal — Quality Engineering and SDET" />
</div>

<p align="center">
  <a href="https://github.com/Achal1218/CommerceIQ_selenium_Framework"><img src="https://img.shields.io/badge/Explore%20CommerceIQ-0E766E?style=for-the-badge&logo=github&logoColor=white" alt="Explore CommerceIQ" /></a>
  <a href="https://www.linkedin.com/in/achal-bhujbal-00683920a/"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn" /></a>
</p>

## About me

I'm a QA Automation Engineer at Capgemini with experience in banking applications. I enjoy building test automation frameworks, testing APIs and databases, and using CI/CD and AI tools to improve software quality.

## Featured project

### CommerceIQ · E-commerce Automation Framework

> A complete automation framework built with Java, Selenium, Cucumber BDD and TestNG. It includes its own demo e-commerce application and database for testing.

**[View project →](https://github.com/Achal1218/CommerceIQ_selenium_Framework)** | [Documentation](https://github.com/Achal1218/CommerceIQ_selenium_Framework/tree/main/docs) | [CI/CD workflows](https://github.com/Achal1218/CommerceIQ_selenium_Framework/tree/main/.github/workflows)

<table>
  <tr>
    <td width="50%" valign="top"><strong>🔗 UI, API &amp; Database Testing</strong><br/>Test checkout in the browser, verify the order through an API and confirm it in the database.</td>
    <td width="50%" valign="top"><strong>🧪 Framework Design</strong><br/>Reusable page objects, BDD scenarios, separate browser sessions and parallel test execution.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>🛡️ Advanced Test Scenarios</strong><br/>Check duplicate order requests, invalid inputs, API responses and performance limits.</td>
    <td width="50%" valign="top"><strong>🔍 AI-Assisted Failure Analysis</strong><br/>Use screenshots, Allure reports and optional AI suggestions to understand why tests failed.</td>
  </tr>
</table>

### How the checkout test works

```mermaid
flowchart LR
    A[Checkout in browser] --> B[Get order ID]
    B --> C[Check API]
    B --> D[Check database]
    C --> E{All checks match?}
    D --> E
    E -->|Yes| F[Test passes]
    E -->|No| G[Test fails]
```

### Run the project

Clone the [CommerceIQ repository](https://github.com/Achal1218/CommerceIQ_selenium_Framework). Install Java 17+ and Maven, then run:

```bash
mvn clean test -Papi
mvn clean test -Pbdd -Dcucumber.filter.tags="@smoke and not @demo"
```

[View Maven configuration](https://github.com/Achal1218/CommerceIQ_selenium_Framework/blob/main/pom.xml) · [View Jenkins pipeline](https://github.com/Achal1218/CommerceIQ_selenium_Framework/blob/main/Jenkinsfile) · [View test code](https://github.com/Achal1218/CommerceIQ_selenium_Framework/tree/main/src)

## My technical skills

| Test automation | API &amp; database | DevOps &amp; tools |
| :--- | :--- | :--- |
| Java · Selenium · TestNG | REST Assured · Postman | Jenkins · Maven · GitHub Actions |
| Cucumber · BDD · POM | SQL · MySQL · JSON Schema | Docker · Allure · JMeter |
| Playwright · TypeScript | API &amp; backend testing | Git · Jira · GitHub Copilot |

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

## What I'm learning

- Advanced Playwright automation, network mocking and parallel testing.
- Using AI tools to help analyze test failures.
- Improving test reliability and CI/CD automation.

---

<p align="center"><strong>Let's connect!</strong><br/> <a href="https://www.linkedin.com/in/achal-bhujbal-00683920a/">LinkedIn</a> · <a href="https://github.com/Achal1218?tab=repositories">My GitHub repositories</a></p>
