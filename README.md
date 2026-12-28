<div align="center">

<img src="assets/monease-icon.png" alt="Monease official app icon" width="180" />

# Monease

### Manage your money. Stay in control.

![iOS](https://img.shields.io/badge/Platform-iOS-152238?style=for-the-badge&logo=apple&logoColor=white)
![Status](https://img.shields.io/badge/Status-Release%20Preparation-D97706?style=for-the-badge)
![Local first](https://img.shields.io/badge/Data-Local%20First-166853?style=for-the-badge)

[English](README.md) · [Türkçe](README.tr.md) · [Privacy policy](https://github.com/AtillaPoyraz/monease-site/blob/main/privacy-en.html) · [Support](https://github.com/AtillaPoyraz/monease-site/blob/main/support-en.html)

</div>

## Product overview

Monease is an independently developed personal finance tracker for iOS. It helps users organize manually entered financial information, understand spending and plan upcoming obligations in one place.

Its local-first approach keeps manually entered financial records on the device rather than requiring a connection to a bank account.

## Core capabilities

| Area | Experience |
| --- | --- |
| Transactions | Record income and expenses and organize them into categories. |
| Budgeting | Define budgets and review recorded spending. |
| Recurring bills | Plan recurring obligations and expected income. |
| Cash-flow overview | Track cash balance snapshots and review estimates based on recorded information. |
| Premium access | Optional subscription features, purchase verification and entitlement restoration. |

## Engineering overview

This functional diagram describes the publicly documented product behavior, not the application's proprietary implementation.

```mermaid
flowchart TD
    A["Monease iOS"] --> B["Income, expense and budget entries"]
    A --> C["Scheduled bills and expected income"]
    B --> D["On-device SwiftData storage"]
    C --> D
    D --> E["Spending summaries and cash-flow estimates"]
    A --> F["Apple in-app purchases"]
    F --> G["RevenueCat"]
    G --> H["Premium entitlement status"]
    H --> A
```

| Component | Purpose |
| --- | --- |
| SwiftData | On-device persistence for financial entries, budgets and related records |
| iOS application | Recording, organization and presentation of financial information |
| Apple in-app purchases | Subscription purchases and management |
| RevenueCat | Subscription verification, purchase restoration and entitlement management |

## Product design decisions

- **Local-first financial records:** manual financial entries are stored on the device.
- **No bank connection:** the documented application does not connect to bank accounts.
- **Separation of financial records and billing:** financial entries are not transmitted to RevenueCat; subscription services handle purchase-related data independently.
- **Transparent estimates:** cash-flow summaries depend on recorded information and are not guaranteed future outcomes.

See the published [privacy policy](https://github.com/AtillaPoyraz/monease-site/blob/main/privacy-en.html) for the complete data-handling description.

## Availability

Monease is in release preparation. A public App Store listing has not yet been confirmed for this showcase.

## About this repository

This repository is a public product and engineering showcase. It does not contain the application's source code, private configurations, implementation algorithms, personal financial records or credentials.

Developed by [Atilla Poyraz](https://github.com/AtillaPoyraz) — Computer Engineer, software developer and MSc student.

[LinkedIn](https://linkedin.com/in/atilla-poyraz-864406145/) · [Privacy](https://github.com/AtillaPoyraz/monease-site/blob/main/privacy-en.html) · [Support](https://github.com/AtillaPoyraz/monease-site/blob/main/support-en.html)
