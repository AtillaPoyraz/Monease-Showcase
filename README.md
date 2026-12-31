<div align="center">

<img src="assets/monease-icon.png" alt="Monease official app icon" width="180" />

# Monease 2.0

### Manage your money. Stay in control.

![iOS](https://img.shields.io/badge/Platform-iOS-152238?style=for-the-badge&logo=apple&logoColor=white)
![Status](https://img.shields.io/badge/Status-Submitted%20for%20Review-D97706?style=for-the-badge)
![Local first](https://img.shields.io/badge/Data-Local%20First-166853?style=for-the-badge)

[English](README.md) · [Türkçe](README.tr.md) · [Development log](DEVLOG.md) · [Privacy policy](https://github.com/AtillaPoyraz/monease-site/blob/main/privacy-en.html) · [Support](https://github.com/AtillaPoyraz/monease-site/blob/main/support-en.html)

</div>

## Product overview

Monease 2.0 is an independently developed native iPhone application for organizing personal finances. The product combines manually recorded income and expenses, budgets, recurring obligations, cash-flow scenarios and spending insights in a single local-first experience.

The 2.0 implementation is a native SwiftUI application rather than the earlier Flutter implementation. Its design prioritizes transparency and user control: no bank connection is required, and estimates are calculated from the user's own records.

<div align="center">

| Supported ledger currencies | Forecast horizons | Application languages |
| :---: | :---: | :---: |
| **7** | **7 / 30 / 90 days** | **English / Türkçe** |

</div>

## Product capabilities

| Area | Experience |
| --- | --- |
| Transactions | Record, categorize, edit and review income and expenses; use custom categories and a quick-entry workflow. |
| Budget Intelligence | Track category limits and spending; identify near-limit and projected-over-limit categories when sufficient data exists. |
| Recurring bills & planning | Manage scheduled obligations, expected income and upcoming payment occurrences. |
| Smart Bill Matching | Suggest existing expenses that could correspond to a planned payment; link them after explicit user confirmation to avoid duplicate counting. |
| Cash-flow forecasting | Review conservative and expected-income scenarios over 7, 30 or 90 days, with a user-defined reserve and recorded cash profile. |
| Spending insights & Coach | Compare spending trends and receive local, rule-based signals about budgets and upcoming bills. |
| Multi-currency & language | Maintain separate local ledgers in TRY, USD, EUR, GBP, CHF, CAD and AUD; switch between Turkish and English. |
| Privacy & Premium | Access an in-app privacy center and optional Premium features, with purchase restoration and entitlement handling through RevenueCat and the App Store. |

## Engineering spotlight — Smart Bill Matching

A manually recorded expense can correspond to an upcoming recurring bill. Counting both as independent outgoing amounts would distort the cash-flow estimate. The application ranks matching candidates using amount, category and date; it does not create or confirm an actual bank payment.

```mermaid
flowchart LR
    A["Scheduled bill occurrence"] --> B["Candidate ranking"]
    C["Existing expense records"] --> B
    B --> D["Suggested matches"]
    D --> E{"User confirms?"}
    E -->|Yes| F["Persist occurrence-to-expense link"]
    E -->|No| G["Keep records unchanged"]
    F --> H["Avoid counting linked bill twice"]
```

Linking is user-controlled and reversible. The source separates candidate recommendations, occurrence matching and persisted links so that suggestions do not silently alter the financial ledger.

## Engineering spotlight — Cash-flow scenarios

The forecast engine brings together a recorded cash profile, transaction history, planned payments, expected income and confirmed payment matches. The **conservative** scenario excludes expected income; the optional **expected-income** scenario includes it. Both are estimates rather than verified account balances.

- 7-day forecast available without Premium; extended 30- and 90-day views follow the Premium access policy.
- A 30-day spending estimate subtracts planned obligations and the configured reserve without counting expected income.
- Currency ledgers are separate; switching currencies does not automatically convert or combine transactions.

## System architecture

The high-level design below reflects the current native development source and omits proprietary implementation details, service configuration and credentials.

```mermaid
flowchart TD
    A["SwiftUI · onboarding and five main tabs"] --> B["Transactions and budgets"]
    A --> C["Bills and income planning"]
    A --> D["Dashboard and insights"]
    A --> E["Settings and privacy center"]
    B --> F["SwiftData · isolated currency ledgers"]
    C --> F
    F --> G["Planning and payment matching"]
    F --> H["Forecast and budget engines"]
    G --> H
    H --> I["Swift Charts and calculated insights"]
    D --> I
    A --> J["RevenueCat SDK / App Store purchases"]
    J --> K["Entitlements and Premium access policy"]
    K --> A
```

| Layer | Implementation |
| --- | --- |
| Native interface | Swift, SwiftUI and Swift Charts; onboarding, dashboard, transaction list, planning, analysis and settings. |
| Data persistence | SwiftData model containers partitioned by currency; local transactions, budgets, recurring bills, expected income, cash profiles and payment links. |
| Monetary representation | Integer minor units for stored amounts, with decimal-aware parsing/formatting and guarded arithmetic in forecast calculations. |
| Planning & reconciliation | Calendar-driven recurring payment occurrences, candidate ranking and explicit payment-to-expense links. |
| Analytics | Separate budget, forecast, spending trend and rule-based Coach engines; calculation and presentation are kept modular. |
| Subscription layer | RevenueCat handles offerings, purchase and restoration flows; a separate access policy gates optional features and distinguishes test and production configuration. |
| Localization & privacy | Turkish/English localization, local preferences, a privacy manifest, native privacy center and HTTPS policy/support links. |

## Engineering quality and design decisions

- **Local-first records:** Financial entries are stored on the device; separate currency ledgers avoid mixing amounts with different units.
- **No bank integration:** The app does not verify bank transactions or automate payments. Financial estimates are based on manual inputs.
- **Separate billing and finance data:** RevenueCat handles subscription-related information, not the user's manually entered ledger records.
- **Explicit confirmation:** Suggested bill matches are never automatically treated as confirmed payments.
- **Verification:** The private development source includes independent regression checks around monetary arithmetic, persistence, forecast behavior, budget status, matching, custom categories, premium configuration, onboarding and release readiness. Their presence does not constitute a new independent test run of the current snapshot.

## Technology stack

![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white) ![SwiftUI](https://img.shields.io/badge/SwiftUI-007AFF?style=flat-square&logo=swift&logoColor=white) ![SwiftData](https://img.shields.io/badge/SwiftData-147EFB?style=flat-square&logo=apple&logoColor=white) ![Swift Charts](https://img.shields.io/badge/Swift%20Charts-152238?style=flat-square&logo=apple&logoColor=white) ![RevenueCat](https://img.shields.io/badge/RevenueCat-F2545B?style=flat-square&logo=revenuecat&logoColor=white) ![Python](https://img.shields.io/badge/Python%20%28release%20checks%29-3776AB?style=flat-square&logo=python&logoColor=white)

## Release status

As of 31 December 2026, the developer reports that the native iOS application has been submitted to App Store review. A public App Store listing or approval is not yet confirmed in this showcase. The current stage is recorded in the [development log](DEVLOG.md).

Monease is a personal recordkeeping and planning tool, not a banking service or a guarantee of future financial outcomes. See the published privacy and support pages for additional details.

## About this repository

This public product and engineering showcase documents the native application without distributing its source code, internal algorithms, billing configuration, credentials or personal financial records.

Developed by [Atilla Poyraz](https://github.com/AtillaPoyraz) — Computer Engineer, independent software developer and MSc student.

[LinkedIn](https://linkedin.com/in/atilla-poyraz-864406145/) · [Privacy](https://github.com/AtillaPoyraz/monease-site/blob/main/privacy-en.html) · [Support](https://github.com/AtillaPoyraz/monease-site/blob/main/support-en.html)
