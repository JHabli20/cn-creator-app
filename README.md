<p align="center">
  <img src="assets/banner.svg" alt="CN Creator App" width="100%">
</p>

<p align="center">
  <a href="https://creatorapp.devignlb.com/"><img src="https://img.shields.io/badge/Website-creatorapp.devignlb.com-0F766E?style=for-the-badge" alt="Website"></a>
  <a href="https://apps.apple.com/app/id6797711295"><img src="https://img.shields.io/badge/App_Store-v1.2.1-111827?style=for-the-badge&logo=apple&logoColor=white" alt="App Store"></a>
  <a href="https://play.google.com/store/apps/details?id=com.devignlb.creatorplatform"><img src="https://img.shields.io/badge/Google_Play-live-3DDC84?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native">
  <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Laravel_12-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 12">
  <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white" alt="MariaDB">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

One app where a TikTok LIVE agency keeps its roster, pay rules, rewards, targets and monthly results. Owners, agents and creators each get their own view of the same private workspace. I designed it, built it and ship it at Devign LLC.

> [!NOTE]
> The source is private because it is client work. This page covers what the product does and how I build and release it.

<table align="center">
  <tr>
    <td align="center"><b>30+</b><br>agencies</td>
    <td align="center"><b>10+</b><br>TikTok regions</td>
    <td align="center"><b>27</b><br>app languages</td>
    <td align="center"><b>iOS + Android</b><br>live since August 2026</td>
  </tr>
</table>

<p align="center">
  <img src="hero/hero.gif" width="260" alt="Short walkthrough of the app">
</p>

<p align="center">
  <img src="screens/01-month-standing.webp" width="23%" alt="A creator's month: diamonds, valid days and LIVE hours">
  <img src="screens/02-level-progress.webp" width="23%" alt="Progress to the next level">
  <img src="screens/05-roster.webp" width="23%" alt="Agency roster">
  <img src="screens/06-operations.webp" width="23%" alt="Operations view">
</p>

<p align="center"><sub>Screens from the public store listing and website. All data is demo data.</sub></p>

## What it does

- Shows the roster with each creator's monthly diamonds, valid days, LIVE hours and level.
- Pay rules by level or by diamonds, with a formula builder, a live preview, per-creator overrides and a payout ledger. The app only shows figures. It never pays anyone.
- Levels, targets and diamond tiers, with the exact days and hours each creator still needs for the next level.
- Staff roles, plus agents who only see the creators assigned to them.
- Invitations by link, agency code or TikTok sign-in, with an approval queue.
- Announcements, events, boosts, PK match requests, referrals and a leaderboard.
- Points rewards (an in-app unit with no cash value), lessons, spreadsheet import and CSV export.
- Pro and Elite plans with free trials, extra agent seats and extra regions as add-ons.

## How it is built

```mermaid
flowchart LR
  subgraph clients [Clients]
    A["Mobile app<br/>React Native + Expo"]
    B["Web console<br/>React"]
  end
  A --> API
  B --> API
  API["Laravel 12 API<br/>role-based access"]
  API --> DB[("MariaDB<br/>one database per agency")]
  API --> R[("Redis")]
  API --> BILL["Billing<br/>Apple, Google, Stripe"]
  API --> SYNC["Roster and monthly figures<br/>TikTok data or spreadsheet"]
  API --> AI["Opt-in AI features<br/>with spend limits"]

  classDef client fill:#DBEAFE,stroke:#3B82F6,color:#0B1220
  classDef core fill:#DCFCE7,stroke:#22C55E,color:#0B1220
  classDef data fill:#FEF3C7,stroke:#D97706,color:#0B1220
  classDef ai fill:#F3E8FF,stroke:#A855F7,color:#0B1220
  class A,B client
  class API core
  class DB,R,BILL,SYNC data
  class AI ai
```

A few decisions that shaped it:

- **One database per agency.** Each agency's data lives in its own database, so agencies never share tables.
- **Roles and agent books.** Owner, staff, agent and creator are different seats with different views. An agent's book limits them to the creators assigned to them.
- **One plan state across three billing systems.** A subscription can start in the App Store, on Google Play or on the web. The backend keeps a single plan state per agency, so limits and add-ons behave the same everywhere.
- **Each workspace belongs to one TikTok region,** so market rules stay separate. Rosters and monthly figures come from the agency's own TikTok data, or from a spreadsheet when that is easier.
- **27 languages and right-to-left Arabic.** A missing translation falls back to English line by line, so a screen is never blank. Messages the server sends, like limit notices, are translated on the server too.
- **Tests on a real database.** The backend suite runs against MariaDB instead of an in-memory stand-in, because tenant databases and generated columns only behave the same way on the real engine.
- **Usage records have a stated retention period** that a scheduled job enforces. No ads, no public creator directory, no cross-app tracking.

## How I ship it

- iOS builds go to TestFlight first, Android builds go out through Google Play, and a release is only done when both are checked.
- Every change goes to a testing update channel and gets tried on a real phone. It reaches production only after an explicit go-ahead, because a production update reaches every phone within minutes.
- Each runtime version is its own update lane. I publish to every lane in use, on both platforms, then ask the update server what a phone on each lane would receive.
- Every release has a way back: over-the-air updates keep the previous update ready to republish, and server changes are made with a backup and a rollback script written beforehand.
- One script runs the backend, console and mobile checks for the files a change touches, before every release.

## AI features

All of them are optional and sit behind a consent screen, and "Not now" turns nothing on.

- An AI setup assistant that turns pay rules written in plain words into real pay rules.
- An AI coach for agencies and creators.
- Automated weekly and monthly creator reports.
- An AI design assistant for the agency logo and colours.

Some of these are part of the Elite plan. Spending is capped by a daily and monthly limit across the platform, daily limits per agency and weekly action limits for staff. Every feature has an off switch, and a refused request comes back with a clear message in the user's language.

<p align="center">
  <sub>Built by <a href="https://www.linkedin.com/in/jad-habli/">Jad Habli</a> · <a href="https://github.com/JHabli20">More work</a></sub>
</p>
