# MeterFlow

**A usage-based billing platform that lets a software business explain every charge on a customer’s invoice.**

MeterFlow tracks subscriptions, accepts usage from a business’s software, and turns that usage into monthly invoices. Billing teams can trace a charge back to the events that produced it. Customers can estimate their next bill and ask about a specific invoice line from their own portal.

**Portfolio project** · Java 21 · Spring Boot · PostgreSQL · React · TypeScript

## Demo Video

**Video walkthrough coming soon.**

Follow a usage event from Harborline Messaging’s ledger to a ₱699 invoice, then see how MeterFlow handles notifications reported after the invoice closes.

<!-- When the video is ready, replace the coming-soon line with this link and delete this comment.
[Watch the MeterFlow walkthrough on YouTube](YOUTUBE_VIDEO_URL)
-->

![MeterFlow billing workspace overview](screenshots/billing-overview.png)

## The billing problem

A messaging provider can report the same usage event twice after a timeout or send a delivery report after the month has closed. The billing team still needs to explain the amount on the issued invoice and account for any later correction. MeterFlow keeps accepted events, issued invoice lines, and approved adjustments available for that review.

## A customer asks why their bill is ₱699

Amara Valdez Studio subscribes to Harborline Messaging. Its plan costs **₱499 per month** and includes **1,000 notifications**. By the time the billing period closes, Harborline has reported 1,200 notifications.

| Invoice line | Calculation | Amount |
| --- | --- | ---: |
| Monthly subscription | Includes the first 1,000 notifications | ₱499 |
| Additional notifications | 200 × ₱1 | ₱200 |
| **Invoice total** | | **₱699** |

Now suppose a delivery report arrives after the invoice has been issued. It contains another 50 notifications from the same period. In MeterFlow, a billing specialist can open the original invoice, find the late event, and review the additional ₱50. An owner can approve it with a reason. On the next invoice, the customer sees the ₱50 as a separate adjustment and can follow it back to the original bill.

### Usage history

The workspace’s usage ledger shows accepted notification counts and the individual events behind them. The late delivery report is marked **Received late**, so a billing specialist can identify it while reviewing the event list.

![Harborline Messaging usage history with a late delivery report marked in the event log](screenshots/usage-history.png)

### Billing reconciliation

On Amara’s invoice, the reconciliation panel compares the issued charges with the original usage ledger. It separates the **1,200 originally recorded notifications** from the **50 received late** and shows the **PHP 50.00** additional charge for review.

## The workspace and the customer portal

| User | A typical task |
| --- | --- |
| Workspace owner | Publish a plan price, invite billing staff, issue a usage API key, or approve an adjustment. |
| Billing specialist | Activate a subscription, investigate a gap in usage reporting, answer an invoice question, or export month-end balances. |
| Customer | Check the current bill estimate, explore how extra usage would affect it, enable allowance alerts, or compare two issued billing periods. |

Access follows workspace membership. A person can own one business and work as billing staff for another. In the customer portal, an account sees invoices and subscriptions for its linked customer record.

### Subscription management

The subscription screen shows the current billing period and the plan’s included usage. Billing staff can review the usage behind a subscription and schedule plan changes or cancellations at the period boundary.

![Subscription cards with billing dates and controls to change a plan or schedule cancellation](screenshots/subscription-management.png)

### Customer invoice

<img src="screenshots/paid-invoice-mobile.png" alt="Paid invoice shown in MeterFlow’s mobile customer view" width="320">

*Customer invoice view. Settlement in the local demo uses a simulated payment provider.*

## Backend design decisions

### Count a retried usage report once

A producer sends a stable external event ID to `POST /api/machine/usage-events` using a workspace-scoped API key. If the response gets lost, the producer can submit the same event again. MeterFlow recognizes the equivalent retry and returns the accepted record. A customer’s bill therefore does not depend on how many times the producer had to send its request.

### Close each billing period in one transaction

An owner and the scheduler can both start an invoice run. Each candidate period is processed in its own PostgreSQL transaction. The core locks the subscription and period, checks whether the period is still eligible, then writes the invoice, its lines, the period closure, and an outbound event together. A uniqueness constraint protects against duplicate invoices. If one period fails, it can be retried independently of the others.

### Deliver email after the invoice commits

The core saves the event in an outbox alongside the invoice. A publisher sends committed events to RabbitMQ. A separate Spring Boot service handles email delivery and tracks its attempts in its own database. This lets the billing team distinguish an invoice that failed to issue from an issued invoice whose email still needs attention.

```mermaid
flowchart TD
    UI["React workspace and customer portal"] --> Core["Spring Boot billing core"]
    Producer["Usage producer"] --> Core
    Core --> DB[("Billing database and outbox")]
    DB --> Publisher["Outbox publisher"]
    Publisher --> Queue["RabbitMQ"]
    Queue --> Worker["Notification service"]
    Worker --> Mail["SMTP"]
    Worker --> Jobs[("Delivery records")]
```

## What the billing team can investigate

- **A customer expects a higher bill.** The portal estimates the current UTC month using accepted usage and the applicable plan. The customer can model extra units and enable in-portal alerts at 80% and 100% of their allowance.
- **An integration stops reporting.** Staff can configure the expected reporting interval per subscription. A gap appears in the attention queue, and the next accepted event clears it.
- **A customer disputes one charge.** They can attach a question to the invoice line. Staff respond from the workspace, and the customer sees the reply on the same invoice.
- **Finance needs to close the month.** A CSV export brings together opening balances, issued charges, applied credits, payments, and closing balances for a completed UTC month.

## Stack and verification

| Area | Implementation |
| --- | --- |
| Billing API | Java 21, Spring Boot, PostgreSQL, Flyway migrations |
| User interface | React, TypeScript, Vite |
| Messaging | Transactional outbox, RabbitMQ, SMTP worker, Mailpit for local email |
| Automated checks | Java unit and architecture tests, PostgreSQL integration tests with Testcontainers, Vitest, and Playwright |
| Packaging and operations | Docker Compose, GitHub Actions, single-host HTTPS configuration, database backup and restore rehearsal |

The CI workflow exercises the packaged backend, browser journeys, invoice and payment email delivery, and a restore into a disposable database. The browser checks cover cases such as a staff member opening an owner-only page and an owner trying to open a different workspace.

## About this showcase

This repository documents MeterFlow’s billing workflows, architecture, and local demo. To present the walkthrough, start with **Usage** in Harborline Messaging, then open **Invoices → Amara Valdez Studio → View billing breakdown**. That sequence shows how an event in the ledger becomes an adjustment a billing team can explain.

## Project status

MeterFlow runs locally as a portfolio project with fictional businesses and customers. The implementation includes a single-host deployment configuration and a recovery guide. Payments in the demo are simulated. The core uses in-memory sessions, so users sign in again after a restart.

### Source Code Availability

The complete MeterFlow application is maintained in a separate GitHub repository. The source includes the Spring Boot billing API, React workspace and customer portal, PostgreSQL schema and Flyway migrations, and the RabbitMQ notification service. It also includes the local payment simulator, automated test suites, Docker Compose configuration, and GitHub Actions workflows.

**Source-code review or a technical walkthrough can be arranged upon request.**

---

## 🎯 Project Purpose

MeterFlow is a personal portfolio project focused on Java backend engineering. I built it to explore how a software business can meter usage, generate an invoice, and explain a charge when the underlying reports arrive late or are submitted more than once.

The project gave me a way to practice:

1. Designing Spring Boot REST APIs for both browser users and machine integrations.
2. Enforcing workspace membership, staff roles, and customer ownership in a multi-tenant application.
3. Using PostgreSQL transactions and constraints to coordinate usage ingestion and invoice issuance.
4. Making usage submissions safe to retry and keeping issued charges traceable to their original records.
5. Processing invoice and payment notifications asynchronously through a transactional outbox and RabbitMQ.
6. Verifying billing workflows with PostgreSQL integration tests and Playwright browser tests.

---

## 👨‍💻 Developer

**Bryan — Aspiring Java Backend Developer**

**GitHub** [@IT-BRYYY](https://github.com/IT-BRYYY)

**Primary technologies** Java · Spring Boot · Spring Security · PostgreSQL · React · REST APIs
