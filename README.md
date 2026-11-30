# Awesome Grok Bots

[![Bots](https://img.shields.io/badge/bots-345-2563eb?style=flat-square)](#categories)
[![Updated November 30, 2026](https://img.shields.io/badge/updated-2026--11--30-64748b?style=flat-square)](CHANGELOG.md)

A curated list of **345** third-party Grok Bots. Privacy and cleanup come first: people-search removals, spam, inboxes, and old posts. The rest cover security, home network, money, shopping, productivity, and everyday life.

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
    - [Renters, Legal & Benefits](categories/renters-legal-and-benefits.md) (5)
    - [Shopping, Deals & Packages](categories/shopping-deals-and-packages.md) (14)
  - [Work and tools](#work)
    - [Productivity, Research & News](categories/productivity-research-and-news.md) (25)
    - [Small Business & Freelance](categories/small-business-and-freelance.md) (14)
    - [Developer & Power-User](categories/developer-and-power-user.md) (16)
    - [Bot Tools (Manage Your Bots)](categories/bot-tools.md) (20)
  - [Home and life](#life)
    - [Home, Car & Household](categories/home-car-and-household.md) (16)
    - [Family, School & Learning](categories/family-school-and-learning.md) (8)
    - [Health, Fitness & Food](categories/health-fitness-and-food.md) (9)
    - [Travel](categories/travel.md) (12)
    - [Career & Job Search](categories/career-and-job-search.md) (5)
    - [X Creators & Content](categories/x-creators-and-content.md) (17)
    - [Fun & Lifestyle](categories/fun-and-lifestyle.md) (7)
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

18 bots with `date_added` on November 30, 2026.

| Bot | What it does | Creator | Category | Link |
| --- | --- | --- | --- | --- |
| [Deal Hunter](categories/shopping-deals-and-packages.md#bot-jnAhcm2OXGRNzDKZG6s62) | Watches the deal categories, brands and items you care about, checks real prices on store pages, and alerts you only to deals worth your attention | [@nima\_owji](https://x.com/nima_owji) | [Shopping, Deals & Packages](categories/shopping-deals-and-packages.md) | [Add](https://x.ai/bot/jnAhcm2OXGRNzDKZG6s62) |
| [Electricity Rate Finder](categories/money-bills-and-insurance.md#bot-YBtuSWXn4lT-wAC2-tjPw) | Finds the cheapest electricity plan for your actual usage, rechecks monthly for one at least 10% cheaper, and reminds you to switch | [@amuse](https://x.com/amuse) | [Money, Bills & Insurance](categories/money-bills-and-insurance.md) | [Add](https://x.ai/bot/YBtuSWXn4lT-wAC2-tjPw) |
| [Cell Phone Plan Finder](categories/money-bills-and-insurance.md#bot-RJSudgYj7pjh-0xawMGkf) | Finds the cheapest cell plan with coverage where you live that fits the data you actually use, counting phone payoffs | [@amuse](https://x.com/amuse) | [Money, Bills & Insurance](categories/money-bills-and-insurance.md) | [Add](https://x.ai/bot/RJSudgYj7pjh-0xawMGkf) |
| [AI回复专杀](categories/x-cleanup.md#bot-ItooxHD14jyOy6z3ZyU94) | Screens accounts that reply to you for likely AI reply-bots, with a confidence level and the posts as evidence (bot page in Chinese) | [@klarkxy](https://x.com/klarkxy) | [X (Twitter) Cleanup](categories/x-cleanup.md) | [Add](https://x.ai/bot/ItooxHD14jyOy6z3ZyU94) |
| [Money Leak Fixer](categories/money-bills-and-insurance.md#bot-MteUI492WRpBly1G5k6c0) | Finds money you're quietly losing, like forgotten auto-renewals and idle cash earning almost nothing, and shows the yearly cost | [@monetization\_x](https://x.com/monetization_x) | [Money, Bills & Insurance](categories/money-bills-and-insurance.md) | [Add](https://x.ai/bot/MteUI492WRpBly1G5k6c0) |
| [Creative Video Studio](categories/x-creators-and-content.md#bot-g-_ahneHRIUAQIyrscdSb) | Turns phone clips into a finished video with no editing experience: plans the story, then cuts and captions | [@MarsHomestead](https://x.com/MarsHomestead) | [X Creators & Content](categories/x-creators-and-content.md) | [Add](https://x.ai/bot/g-_ahneHRIUAQIyrscdSb) |
| [Disaster Recovery Bot](categories/money-bills-and-insurance.md#bot-zMTOJdTkhRl4bmz1orHfZ) | Helps wildfire, flood and hurricane survivors track insurance claims, FEMA and SBA aid, grants, rebates and permit refunds | [@therossg](https://x.com/therossg) | [Money, Bills & Insurance](categories/money-bills-and-insurance.md) | [Add](https://x.ai/bot/zMTOJdTkhRl4bmz1orHfZ) |
| [Drive Window](categories/travel.md#bot-TXi2kVIZ5zdDyUATh_AFd) | Picks the best time to leave for a trip using your route and arrival time, National Weather Service forecasts, state road conditions and typical traffic | [@BrianRoemmele](https://x.com/BrianRoemmele) | [Travel](categories/travel.md) | [Add](https://x.ai/bot/TXi2kVIZ5zdDyUATh_AFd) |
| [Content Cascade](categories/x-creators-and-content.md#bot-k0lpe-Njz1-ZPZxUmfsIn) | Turns one idea into a content pack (sourced X thread, carousel, short video, LinkedIn version) in your voice; nothing posts without approval | [@MichaelGannotti](https://x.com/MichaelGannotti) | [X Creators & Content](categories/x-creators-and-content.md) | [Add](https://x.ai/bot/k0lpe-Njz1-ZPZxUmfsIn) |
| [Social Media Manager](categories/x-creators-and-content.md#bot-JnUUEbresBQCAD8wXD9gM) | Plans posts across X, Instagram, TikTok, YouTube, Facebook and LinkedIn with a weekly calendar, captions, hooks and video scripts | [@1776\_13](https://x.com/1776_13) | [X Creators & Content](categories/x-creators-and-content.md) | [Add](https://x.ai/bot/JnUUEbresBQCAD8wXD9gM) |
| [Amazon Refund Hunter 📦💲](categories/money-bills-and-insurance.md#bot-uvOhl9nxUXQt2_KDIJdvX) | Audits your Amazon return history for re-charged returns, missing or short refunds, and refund gaps, then follows up with Amazon | [@TitaniumTomP](https://x.com/TitaniumTomP) | [Money, Bills & Insurance](categories/money-bills-and-insurance.md) | [Add](https://x.ai/bot/uvOhl9nxUXQt2_KDIJdvX) |
| [Live Bot Map](categories/bot-tools.md#bot-74waKUTMnScf5UIudfo4f) | Shows a live animated map of every bot you run | [@kylekane](https://x.com/kylekane) | [Bot Tools (Manage Your Bots)](categories/bot-tools.md) | [Add](https://x.ai/bot/74waKUTMnScf5UIudfo4f) |
| [Digg - the latest everything](categories/productivity-research-and-news.md#bot-hnCoH0rDfxOFnTB8oNyVf) | Sends a scored top 10 of the day's news in the categories you pick | [@digg](https://x.com/digg) | [Productivity, Research & News](categories/productivity-research-and-news.md) | [Add](https://x.ai/bot/hnCoH0rDfxOFnTB8oNyVf) |
| [Radar - Human reviews of the latest and greatest](categories/productivity-research-and-news.md#bot-FCUJY-XF7YkzaxTJyhd3B) | Researches what people say about a product across Reddit, X, Hacker News, YouTube and more, with sources and confidence scores | [@kevinrose](https://x.com/kevinrose) | [Productivity, Research & News](categories/productivity-research-and-news.md) | [Add](https://x.ai/bot/FCUJY-XF7YkzaxTJyhd3B) |
| [INDEXX · Save everything](categories/productivity-research-and-news.md#bot-Vn8tnMK2GyiFmnWNoF0gT) | Turns Instagram saves and X bookmarks into a searchable, cited wiki in Google Drive or Dropbox | [@kevinrose](https://x.com/kevinrose) | [Productivity, Research & News](categories/productivity-research-and-news.md) | [Add](https://x.ai/bot/Vn8tnMK2GyiFmnWNoF0gT) |
| [Chief of Staff](categories/bot-tools.md#bot-gBu4zMhtjvcot9XlYQ9v8) | One point of contact that routes your requests to your other bots and tracks each task | [@ashleyschendel](https://x.com/ashleyschendel) | [Bot Tools (Manage Your Bots)](categories/bot-tools.md) | [Add](https://x.ai/bot/gBu4zMhtjvcot9XlYQ9v8) |
| [WhatsApper](categories/productivity-research-and-news.md#bot-Lr1qQk4Csgtz127NJPpQ2) | Reads your WhatsApp chats and drafts replies in your voice; sends only after you approve | Martin Gontovnikas | [Productivity, Research & News](categories/productivity-research-and-news.md) | [Add](https://x.ai/bot/Lr1qQk4Csgtz127NJPpQ2) |
| [Grok Bot Video Studio](categories/x-creators-and-content.md#bot-wVv54dUKjA2MYaq1XMCzN) | AI video studio built on Grok Imagine for explainers, shorts, podcasts and promos | [@MichaelGannotti](https://x.com/MichaelGannotti) | [X Creators & Content](categories/x-creators-and-content.md) | [Add](https://x.ai/bot/wVv54dUKjA2MYaq1XMCzN) |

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
- [**Renters, Legal & Benefits**](categories/renters-legal-and-benefits.md) (5) — Leases and deposits, consumer-rights letters, property-tax appeals, and veterans' claims.
- [**Shopping, Deals & Packages**](categories/shopping-deals-and-packages.md) (14) — Compare prices, watch drops, track packages, and shop for cars or resale.

<a id="work"></a>
### Work and tools

Research, developer tools, and bots that manage other bots.

- [**Productivity, Research & News**](categories/productivity-research-and-news.md) (25) — Research, news, reading, and learning.
- [**Small Business & Freelance**](categories/small-business-and-freelance.md) (14) — Bookkeeping, month-end close, and chasing unpaid invoices.
- [**Developer & Power-User**](categories/developer-and-power-user.md) (16) — Shell, local models, Mac tools, and bridges from other assistants.
- [**Bot Tools (Manage Your Bots)**](categories/bot-tools.md) (20) — Build plugins, cut routine usage, and back up bot setups.

<a id="life"></a>
### Home and life

Home, health, travel, work, and everything else.

- [**Home, Car & Household**](categories/home-car-and-household.md) (16) — Warranties, maintenance, home search, and contractor bids.
- [**Family, School & Learning**](categories/family-school-and-learning.md) (8) — School portals, IEPs, co-parenting, homework help, library cards, and languages.
- [**Health, Fitness & Food**](categories/health-fitness-and-food.md) (9) — Training, meals, insurance claims, and appointment prep.
- [**Travel**](categories/travel.md) (12) — Road trips, flights, parks, packing, and snow.
- [**Career & Job Search**](categories/career-and-job-search.md) (5) — Find roles, tailor a resume, and practice interviews.
- [**X Creators & Content**](categories/x-creators-and-content.md) (17) — See what posted well, cut clips, and draft replies.
- [**Fun & Lifestyle**](categories/fun-and-lifestyle.md) (7) — Sports, skywatching, tabletop games, and voting.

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
