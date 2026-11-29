# WeavOps

> 🔒 **Source code is confidential**
>
> WeavOps has been adopted by a textile company and is now covered by a
> non-disclosure agreement (NDA). For this reason the original repository has been made private.
> This page describes the project and my contribution without sharing any code or confidential data.

## The project

WeavOps is a web-based management system for textile companies. It covers day-to-day business
management and monitors fabric production, from order entry all the way to delivery and invoicing.

**Development period:** June 2026 – October 2026

## Key features

- **Loom monitoring**: real-time operational status (running, stopped, under maintenance) and assignment of orders to machines, with queue management.
- **Production tracking**: daily logging of the pieces and meters produced, with a full event history for each loom.
- **Production forecasting**: estimates when an order will be completed and suggests how many looms to assign to meet the delivery date.
- **Deadlines and calendar**: production and delivery deadlines, categorized events and notifications for late orders.
- **PDF documents**: loom work plans, operation history and an end-of-production summary.
- **Delivery notes and invoices** generated automatically from production data, based on a tiered price list with multiple pricing types.
- **Master data**: customers, contacts, delivery destinations and textile certifications (e.g. GRS, GOTS), with traceability of certified pieces.
- **Shop-floor access via QR code**: dedicated authorization to operate on a single loom from a mobile device.
- **Authentication and security**: JWT-based login, BCrypt password hashing, token invalidation when credentials change, and secure first-admin provisioning.

## Architecture

```text
Browser
  │
  ▼
Angular frontend  ──  API client generated from OpenAPI
  │  REST /api
  ▼
Spring Boot backend  ──  Spring Security + JWT
  │
  ▼
MongoDB (replica set, transactions)
```

- **API-first approach**: the OpenAPI contract is the single source of truth. Both the backend interfaces and the frontend TypeScript client are generated from it.
- **Layered backend**: controllers, services, repositories and mappers between API models and persisted entities.
- **MongoDB persistence** with multi-document transactions, unique indexes and automatic seeding of reference data.

## Tech stack

| Area | Stack |
|---|---|
| Frontend | Angular 21, Angular Material, TypeScript, RxJS, jsPDF, Vitest |
| Backend | Java 17, Spring Boot 3, Spring Security, Spring Data MongoDB, JWT, springdoc (Swagger) |
| Database | MongoDB (replica set) |
| Tooling | OpenAPI Generator, Maven, Spotless, Prettier, JUnit |

## My role

I designed and built the project on my own, end to end:

- gathered requirements with the company and modeled the domain (orders, loom set-ups, looms, production runs, fabrics, price list);
- designed the API contract and the frontend/backend architecture;
- developed the backend, including the production forecasting logic, price calculation and document generation;
- developed the web interface;
- wrote automated tests for business logic and security.

## Contact

I'm happy to discuss the project in an interview, within the limits allowed by the NDA.
