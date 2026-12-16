# Technical Case Study: Footprint

A carbon footprint tracker covering home energy, travel, food and shopping, with a monthly view and practical ways to cut it. It is based on read-only inspection of the project. No source is reproduced; descriptions are deliberately high level.

## 1. Context

Footprint turns everyday habits into an estimate of carbon emissions, shows which areas weigh most and suggests changes. It is an estimator, not an audit.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Honesty | Estimates are labelled and sources are shown |
| Maintenance | Factors can be updated without data migration |
| Testing | Calculations are verifiable without the UI |
| Reach | 10 interface languages |


## 3. Architecture

The main parts, from the interface down: Screens; State; Calculation core; Storage. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### Store quantities, compute on display

Emission factors are revised every year, so stored results would silently go out of date. So only the quantities a user enters are stored; kg CO2e is computed from bundled factors when shown. Every view does some calculation, and updating factors changes historical figures.

### A calculation core with no UI dependencies

Arithmetic mixed into widgets is hard to verify. So the calculation lives in pure Dart, documented in a methodology note and covered by tests. More plumbing between the core and the screens.

### Useful before any logging

An empty tracker gives no reason to come back. So a short quiz about habits produces a labelled estimate that real entries replace. The first figure is coarse.

## 5. Technology

| Layer | Technology |
|---|---|
| App | Flutter / Dart, `flutter_riverpod`, `go_router`, `freezed` |
| Charts and reports | `fl_chart`, `pdf` |
| Firebase | Account and app services |
| Analytics | PostHog |
| Monetisation | In-app purchases |
