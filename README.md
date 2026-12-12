# Ticket resale check (Node liveness, JavaScript)

A small Node liveness project (JavaScript) for this. Ties a resold ticket to the new holder at the door.

The reseller re-registers the ticket with a selfie, matched again at entry.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Getting started

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Notes

There is no auth on this endpoint. Put it behind something before you expose it.

## Full pipeline

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Rough edges are mine; let me know and I'll patch them.
