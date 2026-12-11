# Privacy Policy

**Last updated:** December 11, 2026

This policy explains what Torrin collects, why, and what we do with it. We try to collect as little as possible.

## What we collect

When you create an account we store:
- Your **email address**.
- An **API key** (`tr_...`) for authentication.
- Optionally, a **password** (stored only as a salted hash) and, if you enable them, **two-factor (TOTP)** and **passkey** credentials.
- Your **plan, subscription status, and wallet (Merk) balance**.
- Your **referral code** and, if you signed up via a referral, the referring account.

Your email is used to link your payments to your account, for account recovery and security notices, and for occasional service messages.

## Security and abuse logging

We log account-level actions (account creation, plan changes, email/password changes, credential add/remove) with timestamps, and we record the **IP address used at signup** and for sensitive actions. IP addresses are also processed in the moment to rate-limit requests, prevent abuse, and route your streams to the nearest server. These are:
- Used only for security, fraud prevention, and routing.
- Not used to profile your browsing or viewing behavior.
- Not sold or shared for advertising.

We do not write client IP addresses into our general service logs.

## What we don't collect

- No third-party analytics, trackers, pixels, or fingerprinting.
- No advertising or cross-context behavioral tracking.
- No cookies for tracking (the web app uses local storage to hold your API key).
- No browsing history.

## Content and downloads

When you add a magnet link or NZB, we store the **content hash, file names, and file sizes** so we can manage your downloads and serve streaming URLs. All downloads happen on our servers, so **your IP is never exposed to peers or usenet providers**.

Cached content lives on our servers and is deleted automatically based on activity:
- Never watched: removed after about 7 days.
- Watched 1–9 times: removed after about 14 days of inactivity.
- Watched 10+ times: removed after about 45 days of inactivity.
- When storage is full, the oldest content is evicted first.

## Cairn archives

If you choose to **cairn** a release, we keep an encrypted archive of it so it can be restored later even after normal cache eviction. Cairn archives are shared and searchable by content hash across users, so another user may restore the same archive. A cairn is kept until you remove it or your account is deleted. We may still lose or remove cairned data (see Terms); keep your own copies of anything important.

## Third-party credentials

Torrin supports optional integration with services you already use. If you connect them, we store the credentials (encrypted at rest) and use them on your behalf:
- **Debrid / cache services** (for example Real-Debrid, AllDebrid, TorBox): your API key, used to check cache availability and fetch content. Where supported, your library hashes may be synced periodically to improve cache matching.
- **Usenet** (NNTP provider and/or indexer): your host, username, and password/key, used to connect on your behalf.

You can remove any stored credential at any time from Settings. Removal is immediate.

## Bring your own storage

If you connect your own cloud storage, we store the credentials needed to reach it (access keys, OAuth tokens, or logins), encrypted at rest, and — if you enable encryption — your encryption passphrase. Content written to your storage is encrypted before it leaves our servers, so the provider only sees scrambled files and names. Because we stream it back to you decrypted, we hold the key: the encryption protects your content from the storage provider, not from Torrin. You can disconnect and remove these credentials at any time from Settings.

## Referral program

Each account has a referral code. If someone signs up through your link, we record the link between accounts (referrer, referee, and whether they went paid) solely to calculate referral rewards. Opening a referral link sets a `torrin_ref` cookie (30 days) so the credit can be applied at signup; the click is logged with a hashed IP, never your raw address.

## Payments

Payments are handled by third-party processors (**Utop**, **Bachs**, and **NowPayments**). **We do not store card numbers, billing addresses, or payment details** — we only receive what's needed to credit your account (such as your email, amount, and subscription status).

## Anti-abuse (Turnstile)

Signup and login may use **Cloudflare Turnstile** to block bots. Turnstile processes limited technical signals to decide whether you're human; see Cloudflare's privacy terms.

## Stremio addon, API, WebDAV, Telegram

- **Stremio addon / Comet:** your API key is included in the addon configuration URL. View counts are tracked per content hash (not per user) for cache retention only.
- **API & WebDAV:** authenticated with your API key; no extra data is collected.
- **Telegram:** if you link the Telegram bot, we store the mapping between your Telegram account and your Torrin account to deliver notifications you request.

## Content delivery (CDN)

Cached media is served through **Cloudflare** (our CDN and, optionally, a Cloudflare R2 edge cache). To route you to the nearest server we use the coarse location Cloudflare derives from your IP. Streaming URLs are short-lived and signed.

## Data storage

Account data is stored on servers in the EU. Media is stored separately and served through the CDN. All connections use HTTPS. Backups are encrypted and stored separately.

## Data sharing

We do not sell, rent, or trade your personal information. Third parties are used only for payment processing, email delivery (Sendi), content delivery and bot protection (Cloudflare), hosting, and the integrations you choose to connect.

## Open source

The core engine, caching layer, and protocol clients are open source at [github.com/torrin-app/torrin](https://github.com/torrin-app/torrin), so you can audit how your data is handled.

## Your rights

At any time you can:
- View and manage your account and plan (Settings).
- Remove stored third-party credentials (Settings).
- Delete your account and associated data (Settings).
- Request a data export by emailing us.

## Changes

If we update this policy we'll post it here with a new date. We won't quietly reduce your protections.

## Contact

Questions about privacy? Email [contact@torrin.app](mailto:contact@torrin.app).
