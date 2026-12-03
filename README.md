# viceroy
Viceroy Temporal Financial Services (VTFS) is a "time bank" service allowing you to earn and spend time coins in exchange for minutes of your favoured vice (ie instagram/yt shorts).

## Later roadmap

### Deposits from productivity apps

Let users connect supported productivity apps and authorize them to deposit earned time into their Viceroy time bank. Start with [Quiet Carriage](https://github.com/alexandermfish/quiet-carriage) as the first client, depositing time from completed focus sessions.

Use OAuth 2.0 Authorization Code with PKCE and explicit user consent. Issue short-lived access tokens with a deposit-only scope, rotate refresh tokens, and let users revoke a connection. Validate the token and scope on each request and derive the destination account from the authorization grant. Record the source app, completed duration and timestamp, and a stable session ID. Enforce idempotency per account, app, and session so retries cannot credit time twice.
