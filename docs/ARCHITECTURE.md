# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[Screens]
    L1[State]
    L2[Calculation core]
    L3[Storage]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Bundled Data]
    L3 --> X1[Cloud]
    L3 --> X2[Store]
```

## 2. Main flow

```mermaid
flowchart LR
    Q[Quiz] --> E[Estimate]
    L[Logged entries] --> S[Stored quantities]
    S --> C[Calculation core]
    F[Bundled factors] --> C
    C --> V[Month, categories, report]
    E --> V
```

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| Screens | Home, log, calculator, reduce, report |
| State | Riverpod providers and go_router navigation |
| Calculation core | Pure Dart factors and formulas |
| Storage | User quantities and settings |


## 4. Connected systems

| System | Used for |
|---|---|
| Bundled Data | Published emission factors, Methodology notes |
| Cloud | Firebase, Product analytics |
| Store | Play Billing purchases |
