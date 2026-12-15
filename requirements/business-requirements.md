# Business Requirements: Interbank Transfer via NAPAS (synthetic)

> Synthetic document for the Architecture Operating Platform pilot. Bank names, people, amounts and
> identifiers are fictional. "Bank A" is the bank building the product; "Bank B" is any other bank
> reached through the NAPAS switch.

## 1. Purpose

Bank A wants retail customers to send money from a Bank A account to an account at another bank
from the Bank A mobile app, settled through the NAPAS interbank switch, 24/7.

## 2. Stakeholders and actors

| Actor | Kind | Notes |
|---|---|---|
| Retail customer | Person | Holds a Bank A current account and uses the mobile app. |
| NAPAS switch | External system | Routes the payment to Bank B and returns the result. |

## 3. Business requirements

### BR-01 Transfer to another bank

A retail customer can transfer money to an account at another bank by entering the receiving bank,
the account number and the amount. Funds must arrive within seconds when Bank B is online.

### BR-02 Beneficiary name inquiry

Before confirming, the app shows the account holder name returned by the receiving bank, so the
customer can check that the account is correct.

### BR-03 Transfer limits

Each transfer is checked against the customer's per-transaction and daily limits. A transfer over
either limit is rejected before any money moves.

### BR-04 Fraud screening

Each transfer is scored for fraud risk. High-risk transfers are rejected and the customer is told
to contact the call centre.

### BR-05 Strong authentication

The customer confirms each transfer with a one-time password (OTP).

### BR-06 Notification

The customer receives an SMS when a transfer completes or fails.

### BR-07 Transfer status

The customer can see the status of a transfer they made (pending, completed, failed).

## 4. Out of scope

Scheduled transfers, transfers to cards, and corporate customers.
