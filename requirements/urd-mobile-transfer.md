# User Requirements: Mobile Interbank Transfer (synthetic)

> Synthetic URD for the Architecture Operating Platform pilot. Banks, people and amounts are
> fictional. It refines the business requirements of 01-business-requirements.md for the mobile app.

## 1. Purpose

What a Bank A retail customer does in the mobile app to send money to another bank through NAPAS.

## 2. User requirements

### UR-01 Choose the receiving bank

The customer picks the receiving bank from a list of NAPAS member banks.

#### Acceptance criteria

- AC-01 The list can be searched by bank name.
- AC-02 Only banks that are online are selectable.

### UR-02 Enter the account number

The customer types the receiving account number. The app shows the account holder name returned by
the receiving bank before the customer goes on.

#### Acceptance criteria

- AC-03 An unknown account shows an error and the customer cannot go on.
- AC-04 A closed account shows its own error.

### UR-03 Enter the amount and a message

The customer enters the amount and an optional message of up to 140 characters.

### UR-04 Confirm with OTP

The customer confirms the transfer with a one-time password sent by SMS.

### UR-06 Save the beneficiary

After a completed transfer, the customer can save the receiving account as a beneficiary.

## 3. Glossary

- **NAPAS member bank:** a bank reachable through the NAPAS switch, 24/7.
