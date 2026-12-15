# Notification Design (synthetic)

## 1. Notification Service

The Notification Service sends transfer SMS messages. It subscribes to Transfer completed and
Transfer failed and accepts requests on the `notification.requests` queue (messaging, version 1.0).
Capability: **Send transfer notification**.

## 2. SMS provider

SMS messages are delivered through the external SMS Gateway Provider. Whether the provider call is
synchronous or asynchronous is not documented; the vendor contract is still under review.
