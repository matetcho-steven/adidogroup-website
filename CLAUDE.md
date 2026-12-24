# AdidoGroup website: Claude Code project instructions

A normal push to `main` publishes this website. For a change that must not publish, put `[skip ci]` in the commit message.

## New websites and subdomains on adidogroup.com

Restaurants on Adido Serve use names like `restaurant-name.adidogroup.com`. Before creating any new website or subdomain on adidogroup.com:

1. Check that the name does not clash with a restaurant name (in the Adido Serve Platform Admin) or with an address already in Cloudflare.
2. Add the name to the reserved list `FA_RESERVED` in the Adido Serve code, and release it so the list is live.
3. Never add a wildcard `*.adidogroup.com` route or DNS record. Add one exact address at a time.
