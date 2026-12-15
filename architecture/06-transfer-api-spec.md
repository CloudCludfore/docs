# Transfer Service API (synthetic)

Version 1.0. REST over HTTPS, JSON bodies. Base path `/v1`.

## 1. POST /v1/transfers

Capability: **Initiate interbank transfer**. Called by the mobile app after OTP verification.

```yaml
requestBody:
  transferId: string        # client-generated UUID
  sourceAccount: string     # e.g. ACC-TEST-0001
  receivingBankCode: string # e.g. BNKB
  receivingAccount: string  # e.g. ACC-TEST-9001
  amount: number            # VND
  description: string
responses:
  "202": { transferId: string, status: PENDING }
  "422": { error: LIMIT_EXCEEDED | RISK_REJECTED | OTP_INVALID }
```

## 2. GET /v1/transfers/{transferId}

Capability: **Get transfer status**. Returns `PENDING`, `COMPLETED` or `FAILED`.

```yaml
responses:
  "200": { transferId: string, status: string, updatedAt: string }
  "404": { error: NOT_FOUND }
```
