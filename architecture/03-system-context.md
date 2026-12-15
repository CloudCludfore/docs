# System Context: Interbank Transfer (synthetic)

## 1. Systems in scope

| System | Owner | Internal / external | Category | Status |
|---|---|---|---|---|
| Digital Banking Platform | Bank A digital team | Internal | Business | Active |
| Core Banking System | Bank A core team | Internal | Business | Active |
| NAPAS Switch (synthetic) | NAPAS | External | Integration | Active |
| SMS Gateway Provider (synthetic) | Third-party vendor | External | Integration | Active |

The Digital Banking Platform hosts the mobile app, all transfer-related services and their data
stores. The Core Banking System keeps customer accounts and balances.

## 2. Context diagram

```mermaid
flowchart LR
  customer([Retail customer]) --> dbp[Digital Banking Platform]
  dbp --> core[Core Banking System]
  dbp --> napas[NAPAS Switch]
  napas --> bankb[(Bank B)]
  dbp --> sms[SMS Gateway Provider]
```

Bank B is shown for orientation only; it is not modelled.
