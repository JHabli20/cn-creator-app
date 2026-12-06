# CN Creator App

A multi-agency management app for TikTok LIVE agencies, live on iOS and Android. I designed, built and ship it at Devign LLC.

**At a glance**

- **What it is:** one app where agency owners, agents and creators share a private workspace for the roster, pay rules, rewards, targets and monthly results.
- **Who uses it:** agency owners and staff, agents (who see only their own creators), and creators who join an existing agency.
- **Reach:** rolled out to 30+ agencies across 10+ TikTok regions, not only MENA, live since August 2026. 27 app languages.
- **Stack:** React Native with Expo, TypeScript, Laravel 12, MariaDB, Redis, Docker, and a React web console.
- **Links:** [Website](https://creatorapp.devignlb.com/) | [App Store](https://apps.apple.com/app/id6797711295) | [Google Play](https://play.google.com/store/apps/details?id=com.devignlb.creatorplatform)

![Short demo of the app](hero/hero.gif)

<p>
<img src="screens/01-month-standing.png" width="23%" alt="screen 1">
<img src="screens/02-level-progress.png" width="23%" alt="screen 2">
<img src="screens/05-roster.png" width="23%" alt="screen 3">
<img src="screens/06-operations.png" width="23%" alt="screen 4">
</p>

Screenshots are from the public store listing and website. All data shown is demo data.

## What I built

- Roster with each creator's monthly diamonds, valid days, LIVE hours and level.
- Pay rules by level or by diamonds, with a formula builder, a preview, per-creator overrides and a payout ledger. The app shows figures only; it never pays anyone.
- Levels, targets and diamond tiers, with the exact days and hours left to the next level for each creator.
- Roles and agent books: staff roles, and agents who see only the creators assigned to them.
- Invitations by link, agency code or TikTok sign-in, with an approval queue.
- Announcements, events, boosts, PK match requests, referrals and a leaderboard.
- Points rewards (an in-app unit with no cash value), lessons, spreadsheet import and CSV export.
- Pro and Elite plans with free-trial handling, extra agent seats and extra regions as add-ons.
- Account tools: sessions, support contact and permanent account deletion inside the app.

## Key technical decisions

- **One database per agency.** Each agency's data lives in its own database, which keeps each agency's data apart.
- **Role-based access with agent books.** Owner, staff, agent and creator are different seats with different views. An agent's book limits them to the creators assigned to them.
- **Billing across Apple, Google and Stripe.** Subscriptions can start in the App Store, on Google Play or on the web. The backend keeps one plan state per agency whichever store the purchase came from, so limits and add-ons work the same everywhere.
- **Backstage data sync and imports.** Rosters and monthly figures come from the agency's own TikTok data, or from a spreadsheet when that is easier. Each workspace belongs to one TikTok region, so market rules stay separate.
- **27 app languages and right-to-left Arabic.** A missing translation falls back to English line by line, so a screen is never blank. Messages the server sends, such as limit notices, are translated on the server too.
- **Privacy and account deletion.** No ads, no public creator directory and no cross-app tracking. Usage records have a stated retention period that a scheduled job enforces.
- **Tests on a real database.** The backend suite runs against MariaDB, not an in-memory stand-in, because tenant databases and generated columns only behave the same way on the real engine.

## How I ship safely

- **Store releases.** iOS builds go to TestFlight first. Android builds go out through Google Play. Both platforms are checked before a release counts as done.
- **Testing channel first.** Every change goes to a testing update channel and is tried on a real phone. It reaches the production channel only after an explicit go-ahead, because a production update reaches every phone within minutes.
- **Over-the-air updates by lane.** Each runtime version is its own lane. I publish to every lane that is in use, on iOS and on Android, then ask the update server what a phone on each lane would receive.
- **A rollback plan for every release.** Over-the-air updates keep the previous update ready to republish. Server changes are made with a backup of what they replace and a rollback script written before the release.
- **Release checks.** One script runs the backend, console and mobile checks for the files a change touches. There is no hosted CI, so the script runs by hand before every release.

## AI features

All AI features are optional and sit behind a consent screen. "Not now" turns nothing on.

- **AI setup assistant:** turns rules written in plain words into pay rules.
- **AI coach** for agencies and creators.
- **Automated creator reports**, weekly and monthly.
- **AI design assistant** for the agency logo and colours.

Some of these are part of the Elite plan.

Guardrails: a daily and monthly spending limit across the platform, per-agency daily limits, weekly action limits for staff, and an off switch for every feature. A refused request comes back with a clear message in the user's language. The AI model provider varies by app.

## Links

| | |
|---|---|
| Website | https://creatorapp.devignlb.com/ |
| App Store | https://apps.apple.com/app/id6797711295 (current iOS version 1.2.1) |
| Google Play | https://play.google.com/store/apps/details?id=com.devignlb.creatorplatform |

## What I'd do next

- Add Android screenshots. The images here come from the iPhone store listing.
- Refresh the screenshots, since the Home screen design changed after they were taken.
- Add more automated checks on a real device for the screens shown at launch.

Not affiliated with TikTok or ByteDance.

## Contact

[Jad Habli on LinkedIn](https://www.linkedin.com/in/jad-habli/)

Case study only, source code is private.
