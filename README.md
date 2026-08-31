# .github

<p align="center">
  <img src="https://testzombie.ai/favicon.ico" width="96" alt="TestZombie AI Logo">
</p>

<h1 align="center">TestZombie AI</h1>

<p align="center">
  <strong>Keep your tests alive.</strong>
</p>

<p align="center">
  AI-powered self-healing for automated UI tests.<br>
  Built for Selenium and Appium.
</p>

<p align="center">
  <a href="https://testzombie.ai">
    <img src="https://img.shields.io/badge/Website-testzombie.ai-8A2BE2?style=for-the-badge" alt="TestZombie AI - keep your tests alive">
  </a>
  <a href="https://github.com/TestZombieAI">
    <img src="https://img.shields.io/badge/GitHub-Examples-181717?style=for-the-badge&logo=github" alt="GitHub">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Selenium-supported-43B02A?logo=selenium&logoColor=white" alt="Selenium">
  <img src="https://img.shields.io/badge/Appium-supported-662D91?logo=appium&logoColor=white" alt="Appium">
  <img src="https://img.shields.io/badge/Web-supported-blue" alt="Web">
  <img src="https://img.shields.io/badge/Android-supported-3DDC84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/iOS-supported-black?logo=apple&logoColor=white" alt="iOS">
</p>

---

## Your UI changed. Your test doesn't have to fail.

Automated UI tests are powerful — until a selector changes, an element moves or the application evolves.

**TestZombie adds a self-healing layer to your existing test automation.**

When a locator can no longer find its element, TestZombie analyzes the current UI, identifies the most likely intended element and allows your test to continue.

```text
UI changes
    ↓
Locator fails
    ↓
TestZombie analyzes the current UI
    ↓
Matching element found
    ↓
Test continues
```

The goal is simple:

> **Spend less time repairing tests and more time testing your application.**

---

## 🧟 Why TestZombie?

### 🔧 Self-healing locators

Recover automatically when selectors, attributes or UI structures change.

TestZombie uses multiple signals to identify the element your test originally intended to interact with.

### ⚡ Minimal integration

Keep your existing test stack.

TestZombie is designed to work alongside established automation frameworks instead of replacing them.

### 🧠 Choose your AI

Use the AI model that fits your requirements and infrastructure strategy.

Supported options include:

- OpenAI
- Google Gemini
- Mistral
- Bring Your Own AI

### 🔍 Healing you can understand

A healed test should not become a black box.

TestZombie keeps track of matching and healing decisions so teams can understand **what changed and why an alternative element was selected**.

### 🌍 Web & Mobile

One healing approach across your UI automation stack:

| Platform | Framework |
|---|---|
| 🌐 Web | Selenium |
| 🤖 Android | Appium |
| 🍎 iOS | Appium |

---

## How it works

TestZombie learns information about the UI elements used by your automated tests.

When the original locator stops working, multiple properties of the previous and current element are compared.

```text
Original element
     │
     ├── ID / locator
     ├── text
     ├── accessibility information
     ├── DOM / UI hierarchy
     ├── attributes
     └── structural information
              │
              ▼
        TestZombie Matching
              │
              ▼
       Best matching element
              │
              ▼
         Test continues
```

This makes tests more resilient against common UI changes without hiding failures that actually matter.

---

## 🚀 Built for existing test suites

You don't need to start over.

TestZombie is designed to integrate into the tools developers and QA teams already use.

### Selenium

```java
WebElement button = driver.findElement(By.id("checkout-button"));
button.click();
```

Your tests continue to look and feel like Selenium tests — with TestZombie providing the healing layer behind them.


### Appium

```java
WebElement button = driver.findElement(By.id("checkout_button"));
button.click();
```

TestZombie extends the concept to native and hybrid mobile applications on Android and iOS.

---

## 🧪 Example projects

Want to see TestZombie in action?

Our example repositories demonstrate typical integrations and healing scenarios for:

- **Selenium + Java**
- **Appium + Android**
- **Appium + iOS**

👉 **[Explore the TestZombie repositories](https://github.com/testzombie?tab=repositories)**

---

## What happens when the UI changes?

Imagine a test contains:

```java
driver.findElement(By.id("login-button")).click();
```

A frontend refactoring changes the element to:

```html
<button id="sign-in-button">
    Login
</button>
```

Normally:

```text
NoSuchElementException ❌
```

With TestZombie:

```text
Original locator failed
        ↓
UI analyzed
        ↓
Matching element detected
        ↓
Healing applied
        ↓
Test continues 🧟
```

---

## 🎚️ You're in control

Self-healing should never mean blindly accepting every change.

TestZombie allows healing behavior to be configured so teams can decide how aggressively changes should be tolerated.

This makes it possible to use different strategies for different environments and test suites.

```text
Strict                         Adaptive
  │                               │
  ├── Detect only                 │
  ├── Conservative healing        │
  ├── Balanced healing            │
  └───────────────────────────────┤
                         Flexible healing
```

---

## 🔐 AI choice & infrastructure

AI infrastructure requirements are different for every organization.

That's why TestZombie is designed around **choice rather than lock-in**.

```text
                    ┌───────────────┐
                    │  TestZombie   │
                    └───────┬───────┘
                            │
             ┌──────────────┼──────────────┐
             │              │              │
             ▼              ▼              ▼
          OpenAI         Gemini         Mistral
                                           
                            │
                            ▼
                     Bring Your Own AI
```

Teams can choose the model and setup that best fits their technical, privacy and infrastructure requirements.

---

## 💜 What we believe

UI automation should help teams ship software — not create another maintenance project.

We are building TestZombie around three principles:

**Resilience**  
Tests should survive reasonable application changes.

**Transparency**  
Teams should understand when and why healing happened.

**Compatibility**  
Existing test suites and established frameworks should remain useful.

---

## 🧟 Keep your tests alive

<p align="center">
  <strong>Stop fixing selectors. Start testing.</strong>
</p>

<p align="center">
  <a href="https://testzombie.ai"><strong>🌐 testzombie.ai</strong></a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <a href="mailto:contact@testzombie.ai"><strong>✉️ Contact us</strong></a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <a href="https://github.com/TestZombieAI?tab=repositories"><strong>💻 Examples</strong></a>
</p>

<p align="center">
  <sub>TestZombie AI — Keep your tests alive.</sub>
</p>
