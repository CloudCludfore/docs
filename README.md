# Mobile Banking: architecture documents (synthetic)

Business requirements, user requirements and architecture notes for the Mobile Banking
interbank transfer system. Everything here is fictional: no real bank, host, account or customer.

The system is split over several repositories:

| Repository | Stack | Role |
|---|---|---|
| `transfer-service` | Java Spring | Accepts interbank transfers, calls the account service and the NAPAS sandbox |
| `account-service` | Java Spring | Looks up accounts over REST and gRPC |
| `notification-service` | Java Spring | Sends a notification when a transfer completes |
| `fraud-check` | Python FastAPI | Scores transfers for fraud |
| `web-portal` | Next.js | Web banking portal and its backend for frontend |
| `deploy` | Docker Compose, Kubernetes | Runs the services with their databases and a Kafka broker |

## Contents

- `requirements/business-requirements.md`: business requirements (BR-xx)
- `requirements/urd-mobile-transfer.md`: user requirements (UR-xx, AC-xx)
- `architecture/`: use cases, system context, service catalogue, transfer API, events, data model, notification design
