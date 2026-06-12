# Privacy Policy

**Last updated:** June 12, 2026

## What we collect

When you create an account, we store your email address. We generate a random API key (`tr_...`) for authentication. We do not use passwords.

Your email is used for:
- Linking your payment to your Torrin account
- Account recovery (if we add it in the future)

## Audit and security logging

We log account-level actions (account creation, plan changes, email changes, credential additions/removals) with timestamps and IP addresses for security and fraud prevention purposes. These logs are:
- Used only for security investigations and dispute resolution
- Not shared with third parties
- Not used for tracking browsing or viewing behavior

## What we don't collect

- No analytics or tracking scripts
- No cookies (we use localStorage for your API key only)
- No browsing history
- No third-party trackers, pixels, or fingerprinting

## Content and downloads

When you add a magnet link or NZB file, we store the content hash, file names, and file sizes in our database. This is necessary to manage your downloads and serve streaming URLs.

All torrent and usenet downloads happen on our servers. Your IP address is never exposed to peers or providers.

Cached content is stored in the EU and automatically deleted based on our retention policy:
- Unwatched content: deleted after 3 days
- Low traffic content (1-9 views): deleted after 14 days of inactivity
- Popular content (10+ views): deleted after 45 days of inactivity
- Large files (50GB+): retained for up to 45 days regardless of views
- Storage cap: oldest content evicted first when exceeded

## Third-party credentials

Torrin supports optional integration with third-party services. If you choose to provide credentials:

- **Usenet (NNTP provider + indexer):** Your host, username, and password are stored to connect to your provider on your behalf.
- **Real-Debrid:** Your API key is stored and used to check cache availability and download content. Your RD library hashes are synced periodically to improve cache matching.
- **Premiumize:** Your API key is stored and used to check cache availability and download cached content.
- **TorBox:** Your API key is stored and used to check cache availability and download cached content. Your TorBox library hashes are synced periodically to improve cache matching.

You can remove any stored credentials at any time from the Settings page. Removal is immediate and permanent.

## Referral program

Each account has a unique referral code. When someone signs up using your referral link, we record the relationship between accounts. This data is used solely to calculate referral rewards.

## Payments

Payments are processed by a third-party payment provider. We do not store credit card numbers, billing addresses, or any payment details. We only receive your email, subscription status, and license key.

## Stremio addon

When you use the Torrin Stremio addon, your API key is included in the addon configuration URL. Stream requests are processed on our servers. View counts are tracked per content hash (not per user) for cache retention purposes only.

## WebDAV

The WebDAV service provides read-only access to your cached content. Authentication uses your API key. No additional data is collected through WebDAV connections.

## Data storage

Your account data is stored on servers in the EU. Cached media files are stored separately and served through a global CDN. All connections are encrypted via HTTPS. Database backups are encrypted and stored in a separate location.

## Data sharing

We do not sell, rent, or share your personal information with anyone. Third-party services are used only for payment processing, content delivery, and uptime monitoring.

## Open source

The core download engine, caching layer, and protocol clients are open source at [github.com/torrin-app/torrin](https://github.com/torrin-app/torrin). You can audit how your data is processed at any time.

## Your rights

You can at any time:
- View your account details and manage your plan (Settings page)
- Remove any stored third-party credentials (Settings page)
- Delete your account and all associated data (Settings page)
- Request data export by contacting us

## Changes

If we update this policy, we'll post the changes here with a new date. We won't reduce your privacy protections without notice. All changes are tracked via git history.

## Contact

Questions about privacy? Email us at [contact@torrin.app](mailto:contact@torrin.app).
