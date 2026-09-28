# IdeaPOS

Retail checkout, stock receipt and supplier finance connected through Flutter and native PHP.

This is a documentation and visual showcase. The application source code is not included. Technical descriptions and earlier test results come from the prepared project documentation; those application tests were not repeated for this export.

**Portfolio:** [English](https://ideabat.com/portfolio/ideapos-pos-business-platform/) · [Türkçe](https://ideabat.com/tr/portfolio/ideapos-pos-business-platform/) · [العربية](https://ideabat.com/ar/portfolio/ideapos-pos-business-platform/)

**Case study:** [English](https://ideabat.com/case-study/ideapos-unified-retail-operations/) · [Türkçe](https://ideabat.com/tr/case-study/ideapos-unified-retail-operations/) · [العربية](https://ideabat.com/ar/case-study/ideapos-unified-retail-operations/)

**Product:** [English](https://ideabat.com/product/ideapos/) · [Türkçe](https://ideabat.com/tr/product/ideapos/) · [العربية](https://ideabat.com/ar/product/ideapos/)

![English owner dashboard showing synthetic sales and catalog totals](screenshoots/01-07-flutter-app-owner-en-ltr-dark-web-dashboard.png)

## Ragıp Mullamusa’s contribution

I developed the Flutter application, native PHP API, MySQL/MariaDB workflows, public website, system administration and owner portal. My work includes transactional checkout, procurement, role-aware interfaces and English/Arabic localization. The prepared attribution associates this engineering work with Ideabat; the commercial ownership arrangement and release date are not asserted.

## At a glance

| Area | Scope |
|---|---|
| Domain | Retail and branch operations |
| Roles | Owners, managers, cashiers, accountants and suppliers |
| Client | Flutter/Dart with Provider controllers and HTTP services |
| Server | Native PHP, mysqli, MySQL/MariaDB; session-based web portals |
| Languages | English/Arabic application; Turkish is website editorial content |
| Runtime evidence | Web and macOS opened locally; other targets are configuration, not release proof |

## Three events, three responsibilities

A purchase order is an instruction to acquire goods. Receiving those goods changes inventory and creates an amount payable. Paying the supplier reduces that liability and may move branch cash. Keeping these events distinct allows a partial payment without pretending that only part of the shipment arrived.

```mermaid
flowchart LR
    PO[Purchase order] --> Receipt[Goods receipt]
    Receipt --> Stock[Branch stock]
    Receipt --> Payable[Supplier payable]
    Payment[Supplier payment] --> Payable
    Payment --> Wallet[Branch wallet movement]
```

This conceptual diagram describes the implemented separation of records. Similarly, checkout asks the server for calculated totals and connects the saved order, item lines, payment and stock effects. A repeat identifier resolves to the existing checkout result in the documented serial checks; that evidence is narrower than a general concurrency guarantee.

IdeaPOS demonstrates an operational software problem: related events need to share context without being treated as the same event. A purchase order expresses intent. A goods receipt changes inventory. A supplier payment changes the payable balance. The system developed by Ideabat represents these stages explicitly.

## Context and objectives

The intended setting is a retail business with branch stock, staff, customers and suppliers. Cashiers need a clear selling flow; owners need operational visibility; suppliers need access to the records addressed to them. The implementation provides a shared model across a Flutter client, native PHP API, system administration and owner portal. This is an implementation case study, not a customer interview or measured impact study.

## The sale path

The Flutter POS screen selects a branch, attaches an open cash session, builds a cart and requests a server-calculated preview. Checkout persists the order, items, payments and related stock effects. A scoped checkout UUID allows a repeated request to return its existing order.

The local demonstration completed a sale in the UI and reopened its paid, completed order. Four separate serial replay checks returned their existing IDs. Those checks do not establish crash recovery or all concurrent behavior.

## Procurement and finance

The goods-receipt path locks the product row, records the received quantity and posts a supplier payable. A later supplier payment records a debit; cash payments also create a branch wallet movement. The ledger balance includes its opening balance plus credits minus debits.

In the synthetic scenario, a receipt represented 12 coffee units at a total of $72. A $40 supplier payment left $32 payable. These values explain the workflow and are not customer results.

## Architecture and interface decisions

PHP core modules share authentication, company/branch scope, POS, subscription and procurement logic. The Flutter app uses Provider controllers and an HTTP service layer. The owner portal and system administration use server-rendered pages and sessions. The database keeps operational documents and ledger records separately. One Flutter application serves multiple roles rather than claiming separate products for each role.

English and Arabic resources define actual LTR/RTL behavior. The light/dark switch is implemented in the app. Role menus support task focus, while server checks enforce access independently of navigation.

## Constraints and integrations

Apple/Google subscription lifecycle handlers, SMTP, scanning, receipt generation and scale adapters have implementation boundaries. This showcase does not verify live store purchases, SMTP delivery or physical devices. Offline checkout, AI and the customer portal remain unavailable.

## Delivered capability and evidence

Local verification connects product creation, sales, replay handling, receiving stock and supplier finance to persisted records and visible screens. Web and macOS interfaces were opened, and the existing Flutter suite passed 32 tests. No launch date, testimonial or quantified business improvement is asserted.

Discuss your operational workflow with [Ideabat](https://ideabat.com).

## Screen walkthrough

These real application captures come from the project’s prepared publication material. Demonstration records are synthetic; a screen illustrates the interface, not a production deployment or a permission test.

### 01 — English owner dashboard showing synthetic sales and catalog totals

![English owner dashboard showing synthetic sales and catalog totals](screenshoots/01-07-flutter-app-owner-en-ltr-dark-web-dashboard.png)

### 02 — Saved coffee sale with items, cash payment and completed status

![Saved coffee sale with items, cash payment and completed status](screenshoots/02-09-flutter-app-owner-en-ltr-dark-web-order-detail.png)

### 03 — Arabic owner dashboard in the built-in light theme and RTL layout

![Arabic owner dashboard in the built-in light theme and RTL layout](screenshoots/03-11-flutter-app-owner-ar-rtl-light-web-dashboard.png)

### 04 — Checkout preview with payment fields and calculated totals

![Checkout preview with payment fields and calculated totals](screenshoots/04-08-flutter-app-owner-en-ltr-dark-web-checkout.png)

### 05 — Received purchase order for the fictional Cedar Supply Demo supplier

![Received purchase order for the fictional Cedar Supply Demo supplier](screenshoots/05-13-flutter-app-owner-en-ltr-light-web-purchase-detail.png)

### 06 — Native macOS supplier dashboard in Arabic showing receipt, payment and payable totals

![Native macOS supplier dashboard in Arabic showing receipt, payment and payable totals](screenshoots/06-12-flutter-app-supplier-ar-rtl-dark-macos-dashboard.png)

## Evidence and availability

Implementation and historical validation descriptions above are supported by the project’s prepared documentation. The application tests were not rerun for this documentation export. The screenshots demonstrate the captured version, not current service availability, customer adoption or measured commercial outcomes.

## Ownership and technical review

This repository contains documentation and approved visual material, not an application source release. Presentation through Ideabat does not transfer a client’s ownership. For employment, collaboration or technical-review inquiries, contact Ragıp Mullamusa through Ideabat. Access to client-owned source requires prior permission from the project owner and compliance with applicable confidentiality requirements. Requests are reviewed individually; source access is not guaranteed. No software license or redistribution permission is granted by this showcase.

## Contact

Ragıp Mullamusa is the founder of [Ideabat](https://ideabat.com/). For relevant engineering, employment or collaboration inquiries, use [the contact page](https://ideabat.com/contact-us/) or [info@ideabat.com](mailto:info@ideabat.com).
