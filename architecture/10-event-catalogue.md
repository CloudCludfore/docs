# Event Catalogue: Transfer Domain (synthetic)

## 1. Transfer events

Domain events published by the Transfer Service on the message broker topic `transfer.events`.

| Event | Published when | Subscribers |
|---|---|---|
| Transfer initiated | A transfer order is created. | none yet |
| Transfer completed | NAPAS reports success. | Notification Service |
| Transfer failed | The transfer is rejected or NAPAS reports failure. | Notification Service |

## 2. NAPAS payment result

Integration event published by the NAPAS switch as an HTTPS callback to the NAPAS Gateway Service.
Carries the NAPAS reference and the result code. The NAPAS Gateway Service subscribes to it.
