# QuoteNudge

**Every quote deserves a follow-up.**

QuoteNudge is a lightweight browser-based quote tracker for independent cleaners and home-service businesses.

## Current MVP
- Track customers, services, quote amounts, sent dates, email addresses, notes and statuses.
- Dashboard for open quote value, follow-ups due, won value and win rate.
- Flags Sent quotes after three days.
- Draft friendly, value-reminder, final and review-request messages.
- Copy a message or open a pre-filled email draft (you send it yourself).
- Export quote records to CSV.
- Export and restore a portable JSON backup.
- Stores data in browser localStorage; no account or backend required.

## Run locally
Open `index.html` in a modern browser. No build step or dependencies.

## Important limitations
This is an early MVP, not a production SaaS. Data is stored only in the current browser/device and is not synced or backed up automatically. Use the manual JSON backup regularly; clearing browser data can remove quotes. It does not send email or SMS automatically, process payments, provide multi-user access, or offer cloud storage. Use test data until privacy, security, backup, and legal requirements have been reviewed.

## Hosting
The repository root contains the static site entry point, `index.html`. It can be deployed as a static site with no build command and publish directory `.`.
