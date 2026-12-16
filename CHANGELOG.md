# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [2.0.0] - 2026-12-16

### Removed (breaking)
- `checkBreach(email)` and its types (`BreachData`, `RiskInfo`, `PasswordExposure`), removed on 2026-12-16: the terms of the upstream breach data source do not allow it for us. hackmyip.com retires its email breach check and `GET /api/breach` with it, so `checkBreach()` in 1.x stops working too. There is no replacement in this client; every other method is unchanged.
- README: the Email Breach Checker row, the `checkBreach()` example, method row and error notes, the breach line in "Terms of use" and the breach cache line in "Why HackMyIP?". The site's tool count goes from 48 to 47 (its /tools page lists 48 tools, the breach check among them).
- package.json: the `breach` and `email-breach` keywords; the description no longer mentions breach checking.

Note: 1.3.0 was never published to npm (npm has only 1.1.0); 2.0.0 is the first release with the 1.2.0 and 1.3.0 changes below.

## [1.3.0] - 2026-12-16

### Changed
- README: new "Terms of use" section. The HackMyIP API is free for commercial use with a link back to hackmyip.com; lookups of other IPs use DB-IP Lite (CC BY 4.0), so credit "IP Geolocation by DB-IP" where you show them. Breach and blocklist data keep their providers' terms.
- README: accurate tool descriptions from the live site (DNS resolver check, torrent checklist, "What can your ISP see?"), UTM-tagged links.

### Added
- Types: `source`, `attribution` and `db_version` on lookup and bulk answers, `source` on `getMyIP()` (the API returns them since 2026-12-16).

Note: 1.2.0 was never published to npm; 1.3.0 is the first release with the CLI from 1.2.0.

### Changed
- README: synced the tool count from "35 tools" to "50+ tools" to match the live site (llms.txt, /tools, and ai-plugin.json all report 50+)
- README + JSDoc: documented that `checkBreach()` throws `API request failed with status 503` when the breach database is temporarily unreachable, and that this means "unknown", not "no breaches" (matches the 503 response in the live /openapi.json)
- README: synced to the live site's 2026-10-25 wording. The tool count is now 48 (the site's /tools page, llms.txt and ai-plugin.json all say 48); "no tracking" and "no persistent logging" are replaced by the site's own privacy line (Google Analytics is used; breach results are cached 24 h under a SHA-256 hash); the torrent row is now the "Torrent IP Leak Checklist" (the page can't see a torrent client); DNSLeakTest and ipleak.net are no longer listed as tools HackMyIP replaces, since it has no DNS leak test
- README + JSDoc: documented the `/api/breach` hourly limit. After 5 fresh checks from one IP in an hour, `checkBreach()` throws the API's "Breach check limit reached for this hour" message (HTTP 429, `Retry-After: 3600`); answers served from the 24 h cache don't count
- README: removed two inaccurate "Why HackMyIP?" claims. "No usage limits" was wrong (the API is rate-limited per IP; the API docs now linked there give the limits), and "vs 1-2 per competitor" did not hold up (some alternatives offer many tests)

## [1.2.0] - 2026-06-30

### Added
- `npx hackmyip` CLI (`bin/cli.js`) — run the toolkit straight from the terminal, no install and no API key
  - Commands: `hackmyip` (summary), `ip`, `json`, `proxy`, `lookup <ip>`, `dns <domain> [type]`, `blacklist <ip>`, `whois <domain>`, `help`
  - Dependency-free (Node 18+ global fetch), colorized on a TTY, auto-plain when piped or `NO_COLOR` is set, non-zero exit on error
- Terminal demo (`assets/demo.svg`) embedded at the top of the README
- README "Use it from your terminal (curl)" and "CLI (`npx hackmyip`)" sections documenting the curl toolkit and CLI

## [1.1.0] - 2026-05-21

### Added
- `dnsLookup(domain, type)` — DNS records (A, AAAA, CNAME, MX, NS, TXT, SOA, SRV, CAA, PTR)
- `whois(domain)` — WHOIS / RDAP registration data
- `reverseDns(ip)` — reverse DNS (PTR) lookup
- `checkBlacklist(ip)` — DNSBL reputation check across 12 blocklists
- `checkSite(url)` — website up/down checker with response time
- `bulkLookup(ips)` — look up up to 50 IPs in one call
- TypeScript definitions for all new methods
- Client-side input validation for IPs, domains, and emails

## [1.0.0] - 2026-04-21

### Added
- Initial release
- `getMyIP()` — IP lookup with geolocation, ISP, and privacy scoring
- `lookup(ip)` — Look up any IP address
- `checkBreach(email)` — Email breach checking
- `getPrivacyScore()` — IP cleanliness and VPN detection
- Full TypeScript type definitions
- ESM and CommonJS dual module support
