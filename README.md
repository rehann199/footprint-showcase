<div align="center">

<img src="assets/branding/app-icon.png" alt="Footprint app icon" width="110" />

# Footprint

**A carbon footprint tracker covering home energy, travel, food and shopping, with a monthly view and practical ways to cut it.**

**Android**<br/>
Flutter · Dart · Riverpod · Firebase

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![For sale](https://img.shields.io/badge/Product-For%20sale-7C4DFF)

<table>
  <tr>
    <td><img src="assets/screenshots/footprint-home.webp" width="250" alt="Monthly footprint total with a breakdown by category" /></td>
    <td><img src="assets/screenshots/footprint-calculator.webp" width="250" alt="Calculator for items and a household energy form" /></td>
  </tr>
</table>
<sub>Google Play store graphics.</sub>

</div>

---

## Live App

<p>
  <a href="https://play.google.com/store/apps/details?id=co.fwglobal.carbonfootprint"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google%20Play-Get%20the%20app-414141?style=for-the-badge&logo=googleplay&logoColor=white" /></a>
</p>

On Google Play as **Footprint: Carbon Tracker**.

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying Footprint](https://futurewatch.co/contact?type=product&ref=footprint) or email [rehan@futurewatch.co](mailto:rehan@futurewatch.co). |
<!-- fw-sale:end -->

## Product at a Glance

|  |  |
|---|---|
| **What it is** | A personal carbon estimator and tracker |
| **Platform** | Android (Flutter) |
| **Areas** | Home, travel, food and shopping |
| **Start** | A short quiz gives a first estimate before anything is logged |
| **Factors** | Published sources including UK DESNZ 2025 and Our World in Data / Poore and Nemecek |
| **Languages** | 10 interface languages |
| **Code size** | About 33k lines of Dart, with 92 test files |


## Live Product Showcase

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/footprint-home.webp" width="220" alt="Monthly footprint total with a breakdown by category"/><br/><sub><b>Monthly view</b><br/>Total and categories</sub></td>
    <td align="center"><img src="assets/screenshots/footprint-calculator.webp" width="220" alt="Calculator for items and a household energy form"/><br/><sub><b>Calculator</b><br/>Look up an item</sub></td>
    <td align="center"><img src="assets/screenshots/footprint-reduce.webp" width="220" alt="Suggested actions with estimated yearly savings"/><br/><sub><b>Reduce</b><br/>Actions with estimates</sub></td>
    <td align="center"><img src="assets/screenshots/footprint-category.webp" width="220" alt="Home energy detail split into electricity, gas and LPG"/><br/><sub><b>Breakdown</b><br/>Drill into a category</sub></td>
  </tr>
</table>

## Key Features

- **First estimate.** A habits quiz fills the month before any entry exists.
- **Logging.** Bills, trips, food and purchases add to the month.
- **Calculator.** Check the footprint of a single item or journey.
- **Reduce.** Suggested actions with estimated savings, and goals.
- **Reports.** Monthly report and progress, with charts and PDF output.
- **Figures are estimates.** The app shows where numbers come from and treats them as estimates.

## Engineering Highlights

### Store quantities, compute on display
- **Problem:** emission factors are revised every year, so stored results would silently go out of date.
- **Approach:** only the quantities a user enters are stored; kg CO2e is computed from bundled factors when shown.
- **Outcome:** factor updates apply consistently without migrating user data.

### A calculation core with no UI dependencies
- **Problem:** arithmetic mixed into widgets is hard to verify.
- **Approach:** the calculation lives in pure Dart, documented in a methodology note and covered by tests.
- **Outcome:** the numbers can be checked independently of the interface.

### Useful before any logging
- **Problem:** an empty tracker gives no reason to come back.
- **Approach:** a short quiz about habits produces a labelled estimate that real entries replace.
- **Outcome:** a new user sees a meaningful view in the first minute.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Footprint system overview diagram" width="900" />
</p>

```mermaid
flowchart LR
    Q[Quiz] --> E[Estimate]
    L[Logged entries] --> S[Stored quantities]
    S --> C[Calculation core]
    F[Bundled factors] --> C
    C --> V[Month, categories, report]
    E --> V
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter / Dart, `flutter_riverpod`, `go_router`, `freezed` |
| Charts and reports | `fl_chart`, `pdf` |
| Firebase | Account and app services |
| Analytics | PostHog |
| Monetisation | In-app purchases |


## Documentation

| Read | For |
|---|---|
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | End-to-end write-up |
| [Architecture](docs/ARCHITECTURE.md) | Layers, flows and diagrams |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | Features and flows |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |


## Source Code

This repository is a portfolio showcase for a production application. Production source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
