# Logical Data Model: Transfer Domain (synthetic)

## 1. Entities and owners

| Entity | Owner service | Key attributes |
|---|---|---|
| Transfer Order | Transfer Service | transfer_id (pk), beneficiary_id (fk), amount, status |
| Beneficiary | Beneficiary Service | beneficiary_id (pk), bank_code, account_number, holder_name |
| Transfer Limit | Limit Service | customer_id (pk), per_transaction_limit, daily_limit |
| Risk Assessment | Fraud Check Service | assessment_id (pk), transfer_id (fk), score, decision |
| NAPAS Message | NAPAS Gateway Service | message_id (pk), transfer_id (fk), direction, napas_reference |
| OTP Challenge | OTP Service | challenge_id (pk), transfer_id (fk), expires_at |

## 2. Entity relationships

```mermaid
erDiagram
  BENEFICIARY ||--o{ TRANSFER_ORDER : "pays to"
  TRANSFER_ORDER ||--|| RISK_ASSESSMENT : "assessed by"
  TRANSFER_ORDER ||--o{ NAPAS_MESSAGE : "exchanged as"
  TRANSFER_ORDER ||--|| OTP_CHALLENGE : "authorised by"
```
