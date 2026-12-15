# Changelog

## 2.1.0 (2026-12-15)

- Added `client.eval`: datasets, evals and runs for parse and extract.
- Saved configs: a response carries `etag` and `createdBy`; `update` and `delete` take `ifMatch` and throw `ConflictError` on a `409`.
- Tables: `effort` in the config. `tables.run` and `tables.getResult` throw `UnprocessableEntityError` on a `422`.
- `Problem` has `provider`.
- Webhook event names are one type, `WebhookEventName`. It replaces `CreateWebhookRequestEventsItem`, `UpdateWebhookRequestEventsItem`, `WebhookPostResponseEventsItem` and `WebhookResponseBaseEventsItem`, which are removed.

## 2.0.1 (2026-11-03)

- Added a README written for API version 2. No change to the code.

## 2.0.0 (2026-11-03)

- First release for API version 2. It replaces `pulse-ts-sdk` 1.x.
