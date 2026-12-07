# Screen Team Tracker

Multilingual, mobile-friendly daily work counters. Public frontend source only.

The static site receives its worker list, screen configuration, historical totals and save responses from an authenticated external API. No employee roster, production data, invitation tokens, admin credentials or database files belong in this repository.

## Hosting

GitHub Pages publishes `docs/` from `main`. Until the separate authenticated backend is deployed and verified, `docs/config.js` deliberately contains an empty API endpoint. The public page is not the production service and cannot save data in this state.

The API endpoint is public configuration; a team invitation supplies access via a URL fragment, which is removed from the URL and kept in browser session storage. The token is sent only in the Authorization header to the configured HTTPS API. Keep invitation tokens out of Git.

The private backend must enforce authentication, date bounds, idempotency, nonnegative counts, and exact allowed origins. The manager report and any live data are not part of this site. Keep the previous production system running until migration and readback are complete.
