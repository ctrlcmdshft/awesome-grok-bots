# Awesome Grok Bots

[![Bots](https://img.shields.io/badge/bots-353-2563eb?style=flat-square)](#categories)
[![Updated December 7, 2026](https://img.shields.io/badge/updated-2026--12--07-64748b?style=flat-square)](CHANGELOG.md)

A curated list of **353** third-party Grok Bots. Privacy and cleanup come first: people-search removals, spam, inboxes, and old posts. The rest cover security, home network, money, shopping, productivity, and everyday life.

These bots are unofficial and third-party. They are not made or endorsed by xAI. Review each bot before you add it. Most ask before they send email, file a form, delete, or block anything.

Counts and category pages are generated from [`data/bots.yaml`](data/bots.yaml). Guides below cover stacks, using bots together, tips, best practices, and where to find more.

<a id="contents"></a>
## Contents

- [Top picks / Quick start](#top-picks)
- [Recently added](#recently-added)
- [Categories](#categories)
  - [Privacy and cleanup](#privacy)
    - [People-Search & Data Broker Removal](categories/people-search-and-data-brokers.md) (16)
    - [Spam Calls & Do Not Call](categories/spam-calls-and-do-not-call.md) (9)
    - [Email, Newsletters, Subscriptions & Physical Mail](categories/email-newsletters-and-mail.md) (17)
    - [X (Twitter) Cleanup](categories/x-cleanup.md) (13)
    - [Bonus / Adjacent](categories/bonus-and-adjacent.md) (5)
  - [Security and home network](#security)
    - [Security & Bot Safety](categories/security-and-bot-safety.md) (51)
    - [Home Network, Smart Home & Tech Help](categories/home-network-and-tech.md) (38)
  - [Money and shopping](#money)
    - [Money, Bills & Insurance](categories/money-bills-and-insurance.md) (28)
    - [Renters, Legal & Benefits](categories/renters-legal-and-benefits.md) (4)
    - [Shopping, Deals & Packages](categories/shopping-deals-and-packages.md) (15)
  - [Work and tools](#work)
    - [Productivity, Research & News](categories/productivity-research-and-news.md) (25)
    - [Small Business & Freelance](categories/small-business-and-freelance.md) (15)
    - [Developer & Power-User](categories/developer-and-power-user.md) (17)
    - [Bot Tools (Manage Your Bots)](categories/bot-tools.md) (21)
  - [Home and life](#life)
    - [Home, Car & Household](categories/home-car-and-household.md) (15)
    - [Family, School & Learning](categories/family-school-and-learning.md) (9)
    - [Health, Fitness & Food](categories/health-fitness-and-food.md) (10)
    - [Travel](categories/travel.md) (12)
    - [Career & Job Search](categories/career-and-job-search.md) (5)
    - [X Creators & Content](categories/x-creators-and-content.md) (20)
    - [Fun & Lifestyle](categories/fun-and-lifestyle.md) (8)
- [Guides](#guides)
  - [Suggested Stacks](guides/suggested-stacks.md)
  - [Making Bots Work Together](guides/making-bots-work-together.md)
  - [Tips & Tricks](guides/tips-and-tricks.md)
  - [General Best Practices](guides/best-practices.md)
  - [Where to Find More Bots](guides/where-to-find-more-bots.md)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)

<a id="top-picks"></a>
## Top picks / Quick start

Start with one pair, watch a few runs, then add more.

1. [Spam-Call Scrubber (Arash)](categories/people-search-and-data-brokers.md#bot-fUj6TYhiW_cjtzWvbsFgz) ([@MinimalDuck](https://x.com/MinimalDuck)) or [Call List Remover](categories/spam-calls-and-do-not-call.md#bot-eGVcE2autG0u6UcAwE3py) + [Privacy Scrubber](categories/people-search-and-data-brokers.md#bot-ZSQK72Iear_ykfnpTIOHQ) — highest impact for spam calls
2. [Data Deletion Bot](categories/email-newsletters-and-mail.md#bot-ZvdSYibMw2oruiQX-3DSA) + [Unsubscribe Bot](categories/email-newsletters-and-mail.md#bot-YJAP3CUaR3i5F2mhN69tM) — clean up years of signups
3. [Old Posts Auditor](categories/x-cleanup.md#bot-KPK89zuI30cV2Cz35s71s) or [Delete My Tweets!](categories/x-cleanup.md#bot-8xSL_TV4XPZZufWeQrgmv) — reduce historical exposure on X
4. [Bouncer](categories/security-and-bot-safety.md#bot-o2OyTjWlNOUdYwr61prw_) ([@bradshannon](https://x.com/bradshannon)) or [Template Safety Checker](categories/security-and-bot-safety.md#bot-8JbRKMaD-VrcN_QyitMXN) ([@Jorhan](https://x.com/Jorhan)) — vet any third-party bot link before you hit Add
5. [Remove Me](categories/people-search-and-data-brokers.md#bot-qlDBDdHjGkHD9pka-9fRy) ([@OutworkVentures](https://x.com/OutworkVentures)) + [Junk Mail Stopper](categories/email-newsletters-and-mail.md#bot-F1XZoNusJXMm92YTTT6kR) ([@Kevin\_Logan](https://x.com/Kevin_Logan)) — data-broker removals plus physical junk mail, with rechecks
6. [Net Watch](categories/home-network-and-tech.md#bot-0vuunQUBFlb4SnStUCtLt) ([@bradshannon](https://x.com/bradshannon)) — home network map and monitor, plus alerts when software you run is actively exploited
7. [Bill Buster](categories/money-bills-and-insurance.md#bot-ji90nMN5S8qAPDtyVyjfi) ([@oliverparsons](https://x.com/oliverparsons)) + [Last Call](categories/email-newsletters-and-mail.md#bot-YuGzbyI7jVfZedsRUOLCm) ([@thecsguy](https://x.com/thecsguy)) + [Claimed](categories/money-bills-and-insurance.md#bot-wIxb391-9pDKoWXQ8xrbD) ([@liam\_fallen](https://x.com/liam_fallen)) — cut bills, stop trials before they charge, and find money you may be owed
8. [Burn Watch](categories/bot-tools.md#bot-JEpich3S4Dlid1ACt3I6v) ([@CaliLumberJack](https://x.com/CaliLumberJack)) — keep a growing bot fleet from burning usage
9. [Tripwire](categories/security-and-bot-safety.md#bot-XoYfr_5me3IicLxWfpP3n) ([@ssbrouhard](https://x.com/ssbrouhard)) + [UniFi Network Admin](categories/home-network-and-tech.md#bot-mFhBFJhKItbV4FyUl96Za) ([@cadena\_gus](https://x.com/cadena_gus)) — alerts for software you actually run, and read-only daily health checks for people who use UniFi

More combinations are on [Suggested Stacks](guides/suggested-stacks.md).

<a id="recently-added"></a>
## Recently added

12 bots with `date_added` on December 7, 2026.

| Bot | What it does | Creator | Category | Link |
| --- | --- | --- | --- | --- |
| [Doctor Visit Prep](categories/health-fitness-and-food.md#bot-ELx1ynSiMG8P_6Skqk-2f) | Turns your Apple Health data into a short, doctor-ready PDF plus a one-page list of your questions; patient data, not a diagnosis | [@BrianRoemmele](https://x.com/BrianRoemmele) | [Health, Fitness & Food](categories/health-fitness-and-food.md) | [Add](https://x.ai/bot/ELx1ynSiMG8P_6Skqk-2f) |
| [Post-Quantum Security Fix for Macs](categories/security-and-bot-safety.md#bot-Jem7EggwItBuGvLJYo--_) | Checks whether your Mac's SSH skips post-quantum encryption and walks you through the two-minute fix | [@amuse](https://x.com/amuse) | [Security & Bot Safety](categories/security-and-bot-safety.md) | [Add](https://x.ai/bot/Jem7EggwItBuGvLJYo--_) |
| [Beast Marketer](categories/small-business-and-freelance.md#bot-Ti4cnV5ahg476ydR-hGol) | Research-first marketing team in one bot: finds what your niche is talking about, drafts hooks, posts and scripts in your voice, plans a calendar and reviews results weekly; draft-only, with sources | [@ryangrowthh](https://x.com/ryangrowthh) | [Small Business & Freelance](categories/small-business-and-freelance.md) | [Add](https://x.ai/bot/Ti4cnV5ahg476ydR-hGol) |
| [Founder Magnet](categories/x-creators-and-content.md#bot-9xTCmKXauMlA22MNzZ-vJ) | Content coach for X creators that sends two draft posts a day aimed at drawing collaboration and sponsorship offers; you post them yourself | [@boye\_eth](https://x.com/boye_eth) | [X Creators & Content](categories/x-creators-and-content.md) | [Add](https://x.ai/bot/9xTCmKXauMlA22MNzZ-vJ) |
| [The Backlot](categories/x-creators-and-content.md#bot-h6ueF_b_4HFtPwccuslFj) | All-in-one Grok Imagine studio that takes a rough idea or a few photos through prompts, images and video to a finished, captioned edit with consistent characters | [@MsAshBash420](https://x.com/MsAshBash420) | [X Creators & Content](categories/x-creators-and-content.md) | [Add](https://x.ai/bot/h6ueF_b_4HFtPwccuslFj) |
| [Hermes Optimizer](categories/developer-and-power-user.md#bot-Arbkb1r_dbR0dXRkVYHOr) | Keeps a Hermes Agent install fast and up to date: builds a knowledge vault from official docs, audits read-only, applies approved fixes with rollback and runs weekly maintenance | [@MichaelGannotti](https://x.com/MichaelGannotti) | [Developer & Power-User](categories/developer-and-power-user.md) | [Add](https://x.ai/bot/Arbkb1r_dbR0dXRkVYHOr) |
| [Mom Journey](categories/family-school-and-learning.md#bot-hWr0h1qyoDRLr5mB6ZW6C) | Short, calm check-ins from the first positive pregnancy test through age 5, with questions to bring to your next appointment | [@drbellahqw](https://x.com/drbellahqw) | [Family, School & Learning](categories/family-school-and-learning.md) | [Add](https://x.ai/bot/hWr0h1qyoDRLr5mB6ZW6C) |
| [GTAVI Style Maps](categories/fun-and-lifestyle.md#bot-5pcDpuOeXTgAcVMUpOvVW) | Turns any city or town into a print-ready map poster in the GTA 6 map style, built from real OpenStreetMap and Overture data | Fermin Rodriguez Penelas | [Fun & Lifestyle](categories/fun-and-lifestyle.md) | [Add](https://x.ai/bot/5pcDpuOeXTgAcVMUpOvVW) |
| [BotDuplicator](categories/bot-tools.md#bot-7iQt9Mvk9AFKZAUiG9Wia) | When a bot slows down because its chat is too long, makes a fresh copy with a short chat that keeps everything and makes sure no routine runs twice | [@CarolinaDill](https://x.com/CarolinaDill) | [Bot Tools (Manage Your Bots)](categories/bot-tools.md) | [Add](https://x.ai/bot/7iQt9Mvk9AFKZAUiG9Wia) |
| [Freebie Finder](categories/shopping-deals-and-packages.md#bot-KzwRsh9lTaWw8m5pq3_C0) | Finds free samples, brand giveaways, sweepstakes and free game drops, each scam-checked with an official link, cost and end date | [@1776\_13](https://x.com/1776_13) | [Shopping, Deals & Packages](categories/shopping-deals-and-packages.md) | [Add](https://x.ai/bot/KzwRsh9lTaWw8m5pq3_C0) |
| [Video Editor Pro](categories/x-creators-and-content.md#bot-3k-LvjLvhBWsrUyPc0XVg) | Turns raw clips into finished edits, Shorts and social posts with titles, motion graphics, captions and an original soundtrack, and finds clip-worthy moments in long videos | [@brflux](https://x.com/brflux) | [X Creators & Content](categories/x-creators-and-content.md) | [Add](https://x.ai/bot/3k-LvjLvhBWsrUyPc0XVg) |
| [Rabbit Hole](categories/productivity-research-and-news.md#bot-9dQm-Og5iVrM7bnfjSFvS) | Curiosity coach for things you find on X and in AI news: send a post, screenshot or topic and it fact-checks it, explains it plainly and shows how to use it | [@Sivateja](https://x.com/Sivateja) | [Productivity, Research & News](categories/productivity-research-and-news.md) | [Add](https://x.ai/bot/9dQm-Og5iVrM7bnfjSFvS) |

<a id="categories"></a>
## Categories

<a id="privacy"></a>
### Privacy and cleanup

Removing personal data, stopping spam, cleaning inboxes, and shrinking an online footprint.

- [**People-Search & Data Broker Removal**](categories/people-search-and-data-brokers.md) (16) — Find people-search and data-broker listings, file removals, and recheck.
- [**Spam Calls & Do Not Call**](categories/spam-calls-and-do-not-call.md) (9) — Get a number off telemarketer lists, report scam calls, and screen suspicious calls.
- [**Email, Newsletters, Subscriptions & Physical Mail**](categories/email-newsletters-and-mail.md) (17) — Unsubscribe, cancel recurring charges, triage inboxes, and stop junk mail.
- [**X (Twitter) Cleanup**](categories/x-cleanup.md) (13) — Audit old posts and clean followers, following, and spam accounts on X.
- [**Bonus / Adjacent**](categories/bonus-and-adjacent.md) (5) — Nearby privacy jobs: credit-report errors, phishing checks, account lockdown, and refunds.

<a id="security"></a>
### Security and home network

Vetting bots, account security, scams, patches, and the home network.

- [**Security & Bot Safety**](categories/security-and-bot-safety.md) (51) — Vet third-party bots before you add them, lock down accounts, catch scams, and watch for vulnerabilities that touch what you run.
- [**Home Network, Smart Home & Tech Help**](categories/home-network-and-tech.md) (38) — Homelab and self-hosted helpers, UniFi and Tailscale admins, Wi-Fi fixes, Home Assistant, and everyday tech help.

<a id="money"></a>
### Money and shopping

Bills, insurance, shopping, and packages.

- [**Money, Bills & Insurance**](categories/money-bills-and-insurance.md) (28) — Cut bills, find money you may be owed, and track spending, taxes, and insurance.
- [**Renters, Legal & Benefits**](categories/renters-legal-and-benefits.md) (4) — Leases and deposits, consumer-rights letters, property-tax appeals, and veterans' claims.
- [**Shopping, Deals & Packages**](categories/shopping-deals-and-packages.md) (15) — Compare prices, watch drops, track packages, and shop for cars or resale.

<a id="work"></a>
### Work and tools

Research, developer tools, and bots that manage other bots.

- [**Productivity, Research & News**](categories/productivity-research-and-news.md) (25) — Research, news, reading, and learning.
- [**Small Business & Freelance**](categories/small-business-and-freelance.md) (15) — Bookkeeping, month-end close, and chasing unpaid invoices.
- [**Developer & Power-User**](categories/developer-and-power-user.md) (17) — Shell, local models, Mac tools, and bridges from other assistants.
- [**Bot Tools (Manage Your Bots)**](categories/bot-tools.md) (21) — Build plugins, cut routine usage, and back up bot setups.

<a id="life"></a>
### Home and life

Home, health, travel, work, and everything else.

- [**Home, Car & Household**](categories/home-car-and-household.md) (15) — Warranties, maintenance, home search, and contractor bids.
- [**Family, School & Learning**](categories/family-school-and-learning.md) (9) — School portals, IEPs, co-parenting, homework help, library cards, and languages.
- [**Health, Fitness & Food**](categories/health-fitness-and-food.md) (10) — Training, meals, insurance claims, and appointment prep.
- [**Travel**](categories/travel.md) (12) — Road trips, flights, parks, packing, and snow.
- [**Career & Job Search**](categories/career-and-job-search.md) (5) — Find roles, tailor a resume, and practice interviews.
- [**X Creators & Content**](categories/x-creators-and-content.md) (20) — See what posted well, cut clips, and draft replies.
- [**Fun & Lifestyle**](categories/fun-and-lifestyle.md) (8) — Sports, skywatching, tabletop games, and voting.

<a id="guides"></a>
## Guides

- [**Suggested Stacks**](guides/suggested-stacks.md) — Combos made only from bots on this list. Add one stack at a time.
- [**Making Bots Work Together**](guides/making-bots-work-together.md) — Shared computer, hand-offs between bots, and one job per bot.
- [**Tips & Tricks**](guides/tips-and-tricks.md) — Vetting, approvals, usage, routines, and the sourced tips.
- [**General Best Practices**](guides/best-practices.md) — Habits for adding third-party bots and letting them act.
- [**Where to Find More Bots**](guides/where-to-find-more-bots.md) — Directories, feeds, and where the entries in this list came from.

<a id="contributing"></a>
## Contributing

Append a bot to [`data/bots.yaml`](data/bots.yaml) and run `python scripts/generate.py`. [CONTRIBUTING.md](CONTRIBUTING.md) has the fields and how to suggest a bot.

Category pages are generated. Guides are written by hand.

<a id="disclaimer"></a>
## Disclaimer

This is an independent, community-curated list of links to Grok Bots made by other people. It is not affiliated with or endorsed by xAI. I don't build, run, or control the listed bots and am not responsible for what they do, their accuracy, or any outcome from using them. Review a bot's instructions and permissions before using it, especially for money, legal, health, or account access. Nothing here is financial, legal, or medical advice. Grok and xAI are trademarks of their respective owners and are used here only to identify the bots listed. Listings are provided as-is. Bots can change, move, or go offline at any time; listings are removed on request. To report a problem, open an issue.

This list is released under [CC0](LICENSE).
