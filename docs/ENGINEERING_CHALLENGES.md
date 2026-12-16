# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. Store quantities, compute on display

**Problem**
Emission factors are revised every year, so stored results would silently go out of date.

**Engineering approach**
Only the quantities a user enters are stored; kg CO2e is computed from bundled factors when shown.

**Trade-offs**
Every view does some calculation, and updating factors changes historical figures.

**Outcome**
Factor updates apply consistently without migrating user data.

---

## 2. A calculation core with no UI dependencies

**Problem**
Arithmetic mixed into widgets is hard to verify.

**Engineering approach**
The calculation lives in pure Dart, documented in a methodology note and covered by tests.

**Trade-offs**
More plumbing between the core and the screens.

**Outcome**
The numbers can be checked independently of the interface.

---

## 3. Useful before any logging

**Problem**
An empty tracker gives no reason to come back.

**Engineering approach**
A short quiz about habits produces a labelled estimate that real entries replace.

**Trade-offs**
The first figure is coarse.

**Outcome**
A new user sees a meaningful view in the first minute.
