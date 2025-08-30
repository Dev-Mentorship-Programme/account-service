# Account Service

## 📌 Overview

The Account Service is responsible for generating and managing customer bank accounts. It acts as the system of record for account ownership, balances, and ledger entries, ensuring all money movement across the platform is tracked accurately.

This service supports both primary customer accounts and virtual accounts (for payments, collections, or merchant-specific use cases). It integrates tightly with the User Service (to link accounts to verified users), Transaction Limit Service (to enforce tier-based limits), and Payments/Wallet Service (to process inflows and outflows).


## 🚀 Service Requirements
- Language/Framework: (Node.js / Python / Java / .NET / PHP / Go)
- Database: (PostgreSQL, Redis, etc.)
- Messaging: (Kafka, RabbitMQ, gRPC, REST)
- Other Dependencies: (External APIs, bill aggregators, payment gateways)

## 🛠️ High-level Documentation
- Handles customer bank accounts business logic
- Interacts with Transaction Limit Service, Transaction service.
- Integrates with 3rd party APIs if any

## 📂 Code Structure

Example:

```
/src
/controllers
/models
/services
/tests
/config
/docs
```

## 🧩 Design Documentation
- Pattern(s) used: e.g. Factory, Observer, Strategy
- Key abstractions/interfaces
- Error handling strategy
- Logging and observability setup

## 🔌 API Specification
- gRPC proto files → `/proto`
- REST API docs → `/docs/openapi.yaml`

## 📦 Third-Party Dependencies
- Payment Provider: Paystack / Flutterwave
- Bill Aggregator: XYZ
- Notification: Twilio / SendGrid

## 🧪 Testing
- Unit tests: `npm test` / `pytest` / `dotnet test`
- Integration tests: details
- CI/CD pipeline: GitHub Actions / GitLab CI

## ▶️ Running Locally
```bash
# Install dependencies
npm install

# Start dev server
npm run dev
```