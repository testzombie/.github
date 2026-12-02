<h1 align="center">TestZombie AI – AI Test Automation &amp; Self-Healing</h1>

<p align="center"><strong>🧟 Keep your tests alive.</strong></p>

<p align="center">
  More test coverage. Less test maintenance. Full transparency.<br>
  AI-powered test automation for Web, Mobile and Windows Desktop applications.
</p>

<p align="center">
  <a href="https://testzombie.ai/"><img src="https://img.shields.io/badge/Website-testzombie.ai-8A2BE2?style=for-the-badge" alt="TestZombie AI test automation platform"></a>
  <a href="https://testzombie.ai/developer"><img src="https://img.shields.io/badge/Developer_Hub-Quickstarts-181717?style=for-the-badge&amp;logo=github" alt="TestZombie integration guides and example projects"></a>
  <a href="https://testzombie.ai/demo"><img src="https://img.shields.io/badge/Live_Demos-Watch-8A2BE2?style=for-the-badge" alt="TestZombie self-healing test automation demos"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Selenium-Java-43B02A?logo=selenium&amp;logoColor=white" alt="Selenium Java test automation">
  <img src="https://img.shields.io/badge/Playwright-TypeScript-2EAD33" alt="Playwright TypeScript test automation">
  <img src="https://img.shields.io/badge/Appium-Android%20%26%20iOS-662D91?logo=appium&amp;logoColor=white" alt="Appium mobile test automation">
  <img src="https://img.shields.io/badge/Windows-WPF-0078D4" alt="Windows WPF desktop test automation">
  <img src="https://img.shields.io/badge/Robot_Framework-FlaUI%20%26%20RPA.Windows-000000?logo=robotframework&amp;logoColor=white" alt="Robot Framework with FlaUI and RPA.Windows">
  <img src="https://img.shields.io/badge/Python-UIAutomation-3776AB?logo=python&amp;logoColor=white" alt="Python Windows UI Automation">
</p>

<p align="center">
  <a href="https://testzombie.ai/register"><strong>Get started for free</strong></a>
  &nbsp;·&nbsp;
  <a href="https://testzombie.ai/pilot"><strong>Request a pilot</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/orgs/testzombie/repositories"><strong>Explore example projects</strong></a>
</p>

---

## AI-powered test automation that evolves with your application

**[TestZombie AI](https://testzombie.ai/) is an AI-powered test automation platform that helps QA teams discover application behavior, identify testing gaps between releases, design new business test cases, generate framework-specific automation code and maintain existing UI tests through intelligent self-healing and optional automatic code updates.**

A changing application creates two challenges: existing tests can break, and new functionality can remain untested. TestZombie addresses both — helping teams reduce repetitive maintenance while expanding meaningful test coverage.

Keep your existing test frameworks, source code and execution environment. TestZombie adds an intelligence layer rather than requiring you to replace your automation stack.

## The continuous test automation lifecycle

```mermaid
flowchart TD
    A[Discover application context] --> B[Analyze release changes and coverage gaps]
    A --> C[Design business test cases]
    B --> C
    C --> D[Generate automation code]
    D --> E[Review and run tests in your existing environment]
    E --> F[Self-heal eligible locator failures]
    F --> G[Apply optional source code updates]
    E --> H[Review test results and insights]
    G --> H
    H --> A
```

Start with an existing test suite or a website URL. Each capability can also be used independently — you do not need to adopt the entire workflow at once.

[Explore the end-to-end test automation lifecycle](https://testzombie.ai/test-automation-lifecycle).

## Core capabilities

### 🔍 Application Discovery

Use application context instead of generating tests from a generic prompt alone.

- Explore a reachable web application from a website URL.
- Capture supported UI states, elements and interactions during existing automated test runs with Discovery enabled.
- Reuse the collected application knowledge when designing new tests or comparing releases.

[Learn how website discovery turns a URL into test case suggestions](https://testzombie.ai/website-to-test-cases).

### 🎯 AI Testing Gap Analysis

**What changed in the latest release — and what is not covered by existing tests?**

Compare two Discovery runs from different versions of the same application to identify technical UI changes and possible changes to business workflows. TestZombie considers available existing tests and automation coverage, highlights potential gaps and suggests new or updated business test cases.

```text
Release A / Discovery A  ─┐
                          ├─> AI gap analysis
Release B / Discovery B  ─┘         │
                                    v
                          Changes + existing coverage
                                    │
                                    v
                          Potential missing test cases
                                    │
                                    v
                          Business tests -> automation code
```

Coverage assessments depend on the available Discovery and test data and should be reviewed by the QA team.

[Discover AI-powered testing gap analysis and release comparison](https://testzombie.ai/ai-gap-analysis).

### 🧠 AI Test Designer

Turn discovered application behavior into structured, human-readable business test cases with test objectives, steps and expected results.

Generate suggestions for happy paths, negative scenarios, input validation, boundary values, navigation and other relevant test types. Review the proposed cases and select which ones should become automated tests.

[Explore the AI Test Designer](https://testzombie.ai/ai-test-designer).

### 💻 AI Test Code Generation

Convert selected business test cases into framework-specific automation code using available application context.

Supported target stacks include Selenium Java, Playwright TypeScript, Appium Java for Android and iOS, and Windows/WPF automation with Robot Framework or Python UIAutomation.

Inspect, adapt and integrate the generated code into your existing repository. Code generation is not a successful test execution: generated tests must be reviewed and run in the target environment.

[Learn about AI test code generation](https://testzombie.ai/ai-test-code-generation).

### 🛠️ Intelligent Self-Healing

When a UI locator fails, TestZombie evaluates available element information and context to find a suitable replacement. Depending on the framework, this can include text, accessibility properties, identifiers, attributes, UI hierarchy and structural information.

```text
Original locator fails
        |
Analyze available UI context
        |
Evaluate alternative elements
        |
Suitable match? -- no --> Report failure
        |
       yes
        |
Apply healing and record the result
```

Healing behavior is configurable. The goal is to recover from suitable locator changes, not to bypass failed assertions or hide actual application defects.

[Learn how AI self-healing works for automated UI tests](https://testzombie.ai/self-healing-test-automation).

### ♻️ Automatic Code Update

**Heal at runtime. Fix the source for future runs.**

With optional Automatic Code Update, eligible successful locator repairs can be written back to supported test source files. This reduces repeated healing of the same locator and allows teams to review changes through their normal source-control process.

Illustrative Selenium example:

```diff
- driver.findElement(By.id("checkout-v1")).click();
+ driver.findElement(By.cssSelector("[data-testid='checkout']")).click();
```

Enable code updates explicitly where supported, and review the resulting changes before committing them.

[Explore automatic test code updates](https://testzombie.ai/automatic-code-update).

### 📊 Root Cause Analysis, Automation Insights & ROI

Understand where test maintenance effort goes. Use test-run information, healing records and analysis to investigate failures, identify maintenance hotspots and evaluate the impact of your automation improvements.

- [AI root cause analysis for automated tests](https://testzombie.ai/ai-root-cause-analysis)
- [Test automation ROI calculator](https://testzombie.ai/test-automation-roi)

## Supported test automation frameworks and examples

| Platform | Framework / language | Integration guide | Example / package |
| --- | --- | --- | --- |
| Web | Selenium · Java | [Selenium quickstart](https://testzombie.ai/developer/selenium) | [GitHub example](https://github.com/testzombie/testzombie-example-selenium-java) |
| Web | Playwright · TypeScript | [Playwright quickstart](https://testzombie.ai/developer/playwright) | [GitHub example](https://github.com/testzombie/testzombie-example-playwright) |
| Android | Appium · Java | [Appium quickstart](https://testzombie.ai/developer/appium) | [Android example](https://github.com/testzombie/testzombie-example-appium-android) |
| iOS | Appium · Java | [Appium quickstart](https://testzombie.ai/developer/appium) | [iOS example](https://github.com/testzombie/testzombie-example-appium-ios) |
| Windows / WPF | Robot Framework · FlaUILibrary | [Windows integration](https://testzombie.ai/windows-wpf) | [PyPI package](https://pypi.org/project/testzombie-windows/) |
| Windows / WPF | Robot Framework · RPA.Windows | [Windows integration](https://testzombie.ai/windows-wpf) | [PyPI package](https://pypi.org/project/testzombie-windows/) |
| Windows / WPF | Python · uiautomation | [Windows integration](https://testzombie.ai/windows-wpf) | [PyPI package](https://pypi.org/project/testzombie-windows/) |

Windows/WPF integration is available for evaluation and pilot projects. Feature availability and integration behavior can depend on the framework, adapter and project configuration.

## Quickstart: integrate TestZombie into your existing tests

1. [Create a TestZombie account](https://testzombie.ai/register) and configure a project.
2. Obtain your project API key and account email from the dashboard.
3. Choose your framework in the [Developer Hub](https://testzombie.ai/developer) and follow its integration guide.
4. Execute an existing automated test or one of the public examples.
5. Review test results, healing decisions and available Discovery data in TestZombie.

### Selenium and Appium (Java)

The Java integration is distributed through Maven Central. Use the framework-specific guide and sample repository for dependency versions, driver initialization and project setup.

[Maven Central: com.testzombie:testzombie-lib-java](https://central.sonatype.com/artifact/com.testzombie/testzombie-lib-java)

### Playwright (TypeScript)

```bash
npm install @testzombie/playwright
```

Follow the [Playwright integration guide](https://testzombie.ai/developer/playwright) to configure credentials and use the TestZombie adapter in your tests.

### Windows / WPF (Robot Framework and Python)

Install the adapter in the Python environment that runs your Windows UI tests. Configure project credentials and application/window information as described in the [Windows package documentation](https://pypi.org/project/testzombie-windows/).

Robot Framework with FlaUILibrary:

```powershell
python -m pip install "testzombie-windows[flaui]"
python -m testzombie_windows.run_robot --backend FLAUI -- tests.robot
```

Robot Framework with RPA.Windows:

```powershell
python -m pip install "testzombie-windows[rpa]"
python -m testzombie_windows.run_robot --backend RPA_WINDOWS -- tests.robot
```

Python with `uiautomation`:

```powershell
python -m pip install testzombie-windows
python -m testzombie_windows.run_python tests.py
```

Windows UI tests require an interactive Windows desktop session. Store API credentials securely in environment variables or your CI secret store, not in source control.

## Your frameworks. Your code. Your AI.

TestZombie is designed for professional QA teams, SDETs, test automation engineers and developers who want to keep control of their existing test infrastructure.

- **Framework compatibility:** continue to use your existing test runners, repositories and CI/CD workflows.
- **Transparency:** review healing decisions and generated test cases before accepting changes.
- **AI choice:** choose from supported AI configurations, including OpenAI, Google Gemini, Mistral and Bring Your Own AI, depending on your setup.
- **Controlled maintenance:** enable healing and code updates according to your project requirements.

## Frequently asked questions

### Does TestZombie replace Selenium, Playwright, Appium or Robot Framework?

No. TestZombie extends supported test frameworks with additional automation intelligence. Your automated tests continue to execute in your own test environment.

### Can I generate test cases without an existing automated test suite?

Yes, for web applications you can start with a reachable website URL and use the Discovery results to generate business test case suggestions. For existing automation, Discovery can reuse captured application context.

### How is testing gap analysis different from self-healing?

Self-healing addresses suitable locator failures in existing tests. Gap analysis compares application versions and available coverage to suggest missing or changed test scenarios. Together, they help maintain existing automation and expand it where needed.

### Does TestZombie automatically change my source code?

Automatic Code Update is optional and applies to eligible locator repairs in supported integrations. Generated test code and source changes should be reviewed and executed before adoption.

### Does self-healing guarantee that every test passes?

No. Self-healing is intended to address suitable locator failures. Missing functionality, failed assertions, ambiguous matches and other test failures still require investigation. A healed test does not by itself prove business correctness.

## Resources and contact

- [TestZombie AI – AI test automation platform](https://testzombie.ai/)
- [Developer Hub – integration guides and quickstarts](https://testzombie.ai/developer)
- [Live self-healing demos](https://testzombie.ai/demo)
- [Public example repositories](https://github.com/orgs/testzombie/repositories)
- [Request a TestZombie pilot with your existing test suite](https://testzombie.ai/pilot)
- [Contact the TestZombie team](mailto:contact@testzombie.ai)

---

<p align="center"><strong>🧟 Keep your tests alive.</strong></p>
<p align="center">Discover more. Test smarter. Heal intelligently. Maintain less.</p>
<p align="center"><a href="https://testzombie.ai/register"><strong>Get started with TestZombie AI</strong></a></p>
