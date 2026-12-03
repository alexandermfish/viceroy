# viceroy
Viceroy Temporal Financial Services (VTFS) is a "time bank" service allowing you to earn and spend time coins in exchange for minutes of your favoured vice (ie instagram/yt shorts).

## Standalone use

Viceroy works as a buddy system. Buddies can allocate time credits to each other and spend them through the time bank. Connected apps are optional.

## Later roadmap

### Earn credits through connected apps

Define a documented, versioned activity interface that any supported app or adapter can use. Start with [Quiet Carriage](https://github.com/alexandermfish/quiet-carriage) reporting completed focus sessions. A future Strava adapter could report completed runs. Each event carries an activity type, completion time, relevant measurements such as duration or distance, and a stable source event ID. Viceroy applies the earning rule to turn a qualifying activity into credits. Buddy allocations and integration earnings both appear in the ledger with their source.

Provide one ingestion contract for apps that can submit activities directly and for adapters that translate provider APIs or webhooks into that contract. Publish the event schema, an example request, and the expected responses for accepted, invalid, and duplicate events. Keep provider-specific code in adapters so adding an app does not require changing the ledger.

Use OAuth 2.0 Authorization Code with PKCE for direct clients that act on a user's behalf. Request an activity-submission scope, use short-lived access tokens, rotate refresh tokens, and let users revoke connections. For provider adapters, follow the provider's authorization flow and verify webhook authenticity where applicable. Resolve the destination account from the authorized connection. Deduplicate by account, source app, and event ID so retries cannot credit the same activity twice.
