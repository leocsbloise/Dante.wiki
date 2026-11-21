# Dante

Dante is the server for a personal finance manager. A person signs in, keeps accounts, and writes down the money that moves between them. The server does not connect to a bank, a card, or an open-banking provider. Every register comes from the caller. Sign-in asks for a username and a password only.

This wiki is the technical reference. The product description stays in the repository [README](https://github.com/leocsbloise/Dante#readme).

## Pages

- [[Running locally]]
- [[HTTP API]]
- [[Architecture]]
- [[Configuration]]
- [[Tests]]

The checked-in contract is [`docs/dante.openapi.yaml`](https://github.com/leocsbloise/Dante/blob/master/docs/dante.openapi.yaml). A Postman collection lives under [`postman/collections/Dante`](https://github.com/leocsbloise/Dante/tree/master/postman/collections/Dante).
