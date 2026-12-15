# Service Catalogue: Transfer Domain (synthetic)

## 1. Services

All services below run on the Digital Banking Platform and are active.

| Service | Domain | Capabilities provided |
|---|---|---|
| Transfer Service | payments | Initiate interbank transfer; Get transfer status |
| Beneficiary Service | payments | Look up beneficiary account |
| Limit Service | risk | Check transfer limit |
| Fraud Check Service | risk | Score transfer risk |
| NAPAS Gateway Service | integration | Submit NAPAS payment; Inquire NAPAS account |
| OTP Service | security | Verify OTP |
| Notification Service | customer-communication | Send transfer notification |

## 2. Service interactions

| Caller | Callee | Pattern | Protocol |
|---|---|---|---|
| Transfer Service | Limit Service | sync | HTTPS/JSON |
| Transfer Service | Fraud Check Service | sync | HTTPS/JSON |
| Transfer Service | OTP Service | sync | HTTPS/JSON |
| Transfer Service | NAPAS Gateway Service | sync | HTTPS/JSON |
| Transfer Service | Core Banking System | sync | not documented |
| Beneficiary Service | NAPAS Gateway Service | sync | HTTPS/JSON |
| NAPAS Gateway Service | NAPAS Switch | sync | HTTPS (mutual TLS) |

The Transfer Service places a hold on the customer's account in the Core Banking System before
submitting to NAPAS. The protocol of that call is not documented yet.
