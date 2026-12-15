# Use Case Specification: Interbank Transfer (synthetic)

## UC-01 Transfer to another bank

- **Primary actor:** Retail customer
- **Supporting actor:** NAPAS switch
- **Requirements:** BR-01, BR-02, BR-03, BR-04, BR-05, BR-06
- **Main flow:** see "Interbank transfer main flow" in the transfer sequence document.

The customer picks the receiving bank, enters the account number and amount, checks the account
holder name, confirms with OTP, and sees the result. The NAPAS switch routes the payment to the
receiving bank and reports the result.

## UC-02 Check transfer status

- **Primary actor:** Retail customer
- **Requirements:** BR-07
- **Main flow:** see "Transfer status flow" in the transfer sequence document.

The customer opens a past transfer in the app and sees its current status.
