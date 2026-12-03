# Technical spec

## Backend

Build the Viceroy backend on Java 25. The backend owns the time-credit ledger, earning rules, and spending grants, and will expose the shared activity API as integrations arrive.

## Activity API

Define a documented, versioned activity interface that any supported app or adapter can use. Each event carries an activity type, completion time, relevant measurements such as duration or distance, and a stable source event ID. Viceroy applies the earning rule to turn a qualifying activity into credits. Buddy allocations and integration earnings both appear in the ledger with their source.

Provide one ingestion contract for apps that can submit activities directly and for adapters that translate provider APIs or webhooks into that contract. Publish the event schema, an example request, and the expected responses for accepted, invalid, and duplicate events. Keep provider-specific code in adapters so adding an app does not require changing the ledger.

## Authorization and duplicate events

Use OAuth 2.0 Authorization Code with PKCE for direct clients that act on a user's behalf. Request an activity-submission scope, use short-lived access tokens, rotate refresh tokens, and let users revoke connections. For provider adapters, follow the provider's authorization flow and verify webhook authenticity where applicable. Resolve the destination account from the authorized connection. Deduplicate by account, source app, and event ID so retries cannot credit the same activity twice.
