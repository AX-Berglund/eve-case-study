<p align="center">
  <img src="assets/eve-icon.svg" width="96" height="96" alt="eve app icon">
</p>

<h1 align="center">eve</h1>

<p align="center">
  AI matchmaking app · eve AI AB, Stockholm · 2025–2026<br>
  Case study by <a href="https://github.com/AX-Berglund">Axel Berglund</a>, founding engineer
</p>

---

eve was an AI matchmaker that replaced swiping with three curated matches a day. I was the founding engineer. I built the iOS and Android app from the first commit and designed the matching system behind it.

| Role | Period | Team | Reach |
|---|---|---|---|
| Founding engineer | Nov 2025 – Sep 2026 | 4 founders, 2 writing most of the code | #1 Lifestyle, Swedish App Store |

eve AI AB wound down in September 2026, and the app was removed from the App Store on 24 September. The figures below come from App Store Connect, PostHog and our production BigQuery, and the technical details from the codebase. The code belonged to eve AI AB and is not public, so this repository contains only the write-up.

**Contents:** [Results](#results) · [Product](#the-product) · [My role](#my-role) · [Architecture](#architecture) · [Engineering notes](#engineering-notes) · [Tech stack](#tech-stack) · [How we worked](#how-we-worked)

## Results

Five months from first commit to #1 on the App Store.

| | Metric | Source |
|---:|---|---|
| **#1** | Lifestyle, free apps, Swedish App Store, ranked above Pinterest and Hinge | App Store, spring 2026 |
| **32.1K** | Downloads on the App Store | App Store Connect, 8 Jan – 17 Oct 2026 |
| **11.2K** | Monthly active users in May 2026, up from about 2K in February | PostHog |
| **35 of 37** | Weeks with day-7 retention above the 75th percentile of comparable apps | App Store Connect benchmarks, Jan – Sep 2026 |
| **32%** | Day-7 retention in our best week, 6–12 April. The peer 75th percentile was about 12%. | App Store Connect benchmarks |
| **17%** | Day-28 retention the same week. The peer 75th percentile was about 5%. | App Store Connect benchmarks |

<p align="center">
  <img src="assets/retention.svg" width="720" alt="Line chart of weekly day-7 retention, January to September 2026. eve mostly runs between 15% and 31%, peaking at 31.7% in the week of 6 April, while the 75th percentile of comparable apps stays flat around 12%. eve is above it in 35 of 37 weeks.">
</p>

Retention was the number we watched most, because swipe fatigue is the main complaint about dating apps. Apple compares every app with similar subscription apps in its categories, and eve sat in the top quarter almost every week it was live.

Day-7 retention beat the peer 75th percentile in 35 of 37 weeks, and day-28 retention in 31 of 36. In our best week, 6–12 April 2026, we kept 31.7% of new users at day 7 and 17.2% at day 28, against about 11.9% and 5.4% for the 75th percentile. Conversion to paid that week was 30.5%, against about 12.8%.

Our own PostHog cohorts showed the same thing. About a quarter of Stockholm users aged 18–30 were still active 12 weeks after signing up. Crash rate was the one benchmark where we were not ahead, at 0.16% in spring 2026, between the peer median and the 75th percentile.

<details>
<summary>All 37 weeks</summary>

Peer set: Social Networking apps with a subscription business model; the Lifestyle peer set gives the same result. Apple marks percentile values as approximate. The day-28 misses include the final weeks before shutdown.

| Week of (2026) | eve day 7 | Peer 75th pct | eve day 28 | Peer 75th pct |
|---|---:|---:|---:|---:|
| 5 Jan | 12.52% | ~11.62% | 4.82% | ~5.48% |
| 12 Jan | 20.67% | ~11.76% | 12.30% | ~5.30% |
| 19 Jan | 20.37% | ~11.76% | 11.00% | ~5.07% |
| 26 Jan | 16.79% | ~11.31% | 7.17% | ~5.22% |
| 2 Feb | 20.99% | ~11.20% | 12.39% | ~5.21% |
| 9 Feb | 14.79% | ~11.40% | 7.62% | ~5.26% |
| 16 Feb | 9.18% | ~11.10% | 2.38% | ~5.01% |
| 23 Feb | 22.51% | ~11.55% | 11.46% | ~5.25% |
| 2 Mar | 15.68% | ~11.82% | 14.23% | ~5.30% |
| 9 Mar | 24.87% | ~11.59% | 13.65% | ~5.06% |
| 16 Mar | 24.45% | ~11.91% | 16.51% | ~5.19% |
| 23 Mar | 26.25% | ~11.69% | 15.93% | ~5.03% |
| 30 Mar | 30.65% | ~11.66% | 16.83% | ~5.35% |
| 6 Apr | 31.66% | ~11.94% | 17.16% | ~5.38% |
| 13 Apr | 29.63% | ~12.17% | 15.83% | ~5.29% |
| 20 Apr | 27.20% | ~12.03% | 12.53% | ~5.54% |
| 27 Apr | 24.21% | ~12.07% | 10.59% | ~5.41% |
| 4 May | 28.53% | ~11.74% | 14.72% | ~5.34% |
| 11 May | 22.50% | ~12.09% | 11.15% | ~5.55% |
| 18 May | 24.86% | ~11.68% | 11.49% | ~5.39% |
| 25 May | 24.62% | ~11.86% | 11.75% | ~5.28% |
| 1 Jun | 22.09% | ~11.85% | 7.66% | ~5.28% |
| 8 Jun | 23.20% | ~11.91% | 9.65% | ~5.45% |
| 15 Jun | 24.63% | ~12.04% | 8.69% | ~5.38% |
| 22 Jun | 19.53% | ~11.48% | 9.85% | ~5.28% |
| 29 Jun | 23.33% | ~11.89% | 8.19% | ~5.35% |
| 6 Jul | 20.50% | ~11.94% | 5.65% | ~5.43% |
| 13 Jul | 18.21% | ~11.88% | 6.79% | ~5.32% |
| 20 Jul | 11.38% | ~11.45% | 4.12% | ~5.49% |
| 27 Jul | 26.60% | ~11.80% | 8.50% | ~5.22% |
| 3 Aug | 18.97% | ~11.68% | 7.65% | ~5.31% |
| 10 Aug | 23.66% | ~11.99% | 8.30% | ~5.25% |
| 17 Aug | 26.74% | ~11.45% | 8.52% | ~5.28% |
| 24 Aug | 24.80% | ~12.02% | 6.68% | ~5.39% |
| 31 Aug | 23.21% | ~12.20% | 2.48% | ~5.39% |
| 7 Sep | 23.95% | ~11.79% | 1.43% | ~5.28% |
| 14 Sep | 24.92% | ~12.00% | – | ~5.63% |
</details>

### Did people actually meet?

| Count | Unit | Outcome |
|---:|---|---|
| **63** | conversations | with a confirmed date |
| **38** | conversations | where a date most likely happened |
| **1,027** | conversations | moved off eve to another channel |
| **181** | users | deleted their account because they met someone on eve |

The first three come from the meet-detection pipeline I built (see [engineering notes](#measuring-whether-people-actually-met)), run over chats analysed between 12 June and 28 September 2026. The last is the reason users picked when deleting their account, counted from January 2026. The units differ, so they are not added together.

## The product

Dating apps had barely changed since Tinder made swiping the default in 2012. eve replaced the feed with a matchmaker.

- **A daily drop instead of a feed.** Every user got a small set of curated matches each day, released at 17:00. It became a habit: a fifth of all key actions in the app happened between 17:00 and 18:00. Built-in scarcity also meant a market needed roughly 500 active users in a demographic to work, instead of thousands.
- **eve builds your profile by chatting.** Instead of writing a bio, you talk to eve. It asks questions, picks up preferences and dealbreakers in plain language, and turns free-text answers into structured traits.
- **Every match explains itself.** Each match came with reasons drawn from what the two people actually have in common, a compatibility summary and a first-date suggestion, all generated per pair.
- **Feedback in your own words.** You could tell eve what you liked or disliked about a match in plain words, and it adjusted what you saw next. Changes to distance, age range or dealbreakers happened inside the same chat.
- **Dates, booked.** In Stockholm, eve could book real dates. You only spent a date token once both people had committed.

### Timeline

| When | What happened | |
|---|---|---|
| Aug 2025 | eve starts as a manual matchmaking service over email | |
| Sep 2025 | An Instagram agent sends matches by DM | |
| Oct 2025 | Web app, scaled to 1.5K users | |
| 5 Nov 2025 | I write the first commit of the native app | **me** |
| Jan 2026 | iOS app launches in Sweden | **me** |
| Feb 2026 | I design and build trait-cluster matching | **me** |
| Mar 2026 | Rebuilt onboarding flow and new algorithm ship | |
| Apr 2026 | **#1 in Lifestyle on the Swedish App Store** | |
| May 2026 | 11.2K monthly active users; I ship the Android build to Google Play | **me** |
| Jun – Jul 2026 | I build meet detection and rework paid date booking | **me** |
| Sep 2026 | eve winds down. Final release 4.1.4 ships on 3 Sep, and the app leaves the App Store on 24 Sep. | |

## My role

I joined as the founding engineer in a team of four founders. The code was written mainly by me and our COO, with the CEO contributing to some features. I set up the app and its dev/prod environments, built most of the first version on my own, and then owned the matching and AI systems as the product grew.

In the first two months I wrote 517 of the app's first 816 commits, and the app was in the App Store by January.

What I owned:

- **The mobile app, from zero** (Nov 2025 – Jan 2026). React Native and Expo with TypeScript. Environment switching, navigation, onboarding, chat, subscriptions, App Store submission and versioning. Native projects are generated with `expo prebuild` and kept out of git.
- **Matching engine** (Feb – Aug 2026). Trait extraction, per-trait embeddings, the PCA and HDBSCAN clustering jobs, cluster scoring, dealbreaker filters, and match reasons that cite the clusters two people share.
- **eve chat** (Dec 2025 – Aug 2026). The conversational agent behind onboarding and preference changes: Gemini function calling, a question buffer, deduplication and server-side validation of everything it extracts.
- **Meet detection** (Jun 2026). A pipeline that mirrors chat to BigQuery, flags likely meetings with heuristics and labels them with an LLM, checked against a hand-labelled gold set.
- **Android, payments and cost** (May – Jul 2026). Shipped the Google Play build. Reworked the paid date flow so nobody pays until both people commit. Traced a cloud cost spike to one trigger and fixed it.
- **Internal tools** (Jan – Aug 2026). A matchmaker console for reviewing and pushing matches by hand, a chat browser, a trust and safety review queue, a prompt lab and production hotfix scripts.

## Architecture

The app talks to Firebase directly for anything fast and low-risk, and goes through Cloud Functions for anything that touches money, AI or other users. Matching runs as a weekly batch over everyone's traits, and online workers turn the results into each person's daily matches. In the pitch we described it as three agents around one algorithm: one creates your profile, one learns your type, and one collects feedback on your matches.

```mermaid
flowchart TB
  subgraph client["Client"]
    APP["eve app, iOS and Android<br/>React Native 0.81 · Expo SDK 54 · Zustand"]
  end
  subgraph firebase["Firebase"]
    FS[("Firestore<br/>europe-north2")]
    CF["Cloud Functions Gen 2 · Node 22<br/>85 callables · 36 triggers · 26 schedules<br/>17 task workers and webhooks"]
    CT["Cloud Tasks<br/>match queue fills, 17:00 dates drop"]
  end
  subgraph ai["AI and data"]
    GEM["Gemini 2.5 Flash on Vertex AI<br/>eve chat · trait extraction · match reasons<br/>moderation · meet detection"]
    JOBS["Matching jobs<br/>Python on Cloud Run<br/>PCA · HDBSCAN · pair scoring"]
    BQ[("BigQuery<br/>trait embeddings · chat mirror · outcomes")]
    TV["Translate · Vision"]
  end
  subgraph services["Services"]
    SB["Sendbird<br/>user-to-user chat"]
    RC["RevenueCat<br/>subscriptions, date tokens"]
    PH["PostHog<br/>analytics, flags"]
    SE["Sentry<br/>errors, cron monitors"]
  end
  APP -- "Firestore SDK behind security rules" --> FS
  APP -- "callable functions" --> CF
  CF --> FS
  CF <--> CT
  CF -- "extract, explain, classify" --> GEM
  CF -- "translate, photo checks" --> TV
  CF -- "trait embeddings" --> BQ
  BQ -- "weekly" --> JOBS
  JOBS -- "candidate pools" --> FS
  SB -- "message mirror" --> BQ
  RC -- "webhooks" --> CF
  APP --> SB
  APP --> RC
```

### Matching on traits instead of whole profiles

The first matcher, which I also built, embedded each profile category with OpenAI and searched for candidates in Vertex AI Vector Search. In February 2026 I replaced it with trait-level clustering. Every extracted trait gets its own embedding, similar traits across all users are clustered, and a person becomes a set of cluster memberships. Two people match when they share clusters, and rare clusters count for more than common ones.

The weights for the nine match types live in Firestore, so we could tune them without a deploy. In April, once clustering was fully live, I removed the old vector-search pipeline, 22 files in all, and halved the memory of the trigger that had run it.

```mermaid
flowchart TB
  subgraph answer["Every answer · real time, Firestore triggers"]
    direction LR
    a1["Answer in eve chat<br/>usually Swedish"] --> a2["Translate<br/>cached per response"] --> a3["Extract traits<br/>Gemini 2.5 Flash, JSON mode<br/>8 buckets"] --> a4["Embed each trait<br/>text-embedding-004, 768-d<br/>into BigQuery"]
  end
  subgraph week["Every week · Python on Cloud Run"]
    direction LR
    w1["Reduce<br/>PCA 768 to 50 dims"] --> w2["Cluster<br/>HDBSCAN, duplicate<br/>concepts merged"] --> w3["Filter<br/>age, sex, distance, height<br/>both ways, dealbreaker vetoes"] --> w4["Score<br/>shared clusters, 9 match types<br/>best candidates per user"]
  end
  subgraph day["Every day · Cloud Tasks workers"]
    direction LR
    d1["Re-rank<br/>over-subscription, responsiveness,<br/>recent activity"] --> d2["Explain<br/>Gemini: 3 reasons, summary,<br/>first-date idea"] --> d3["Deliver<br/>the day's matches in the app"]
  end
  answer --> week --> day
```

New users get clusters in real time between batch runs, through `approximate_predict()` on the saved HDBSCAN model.

**Nine match types.** Four compare the same category like for like. Five compare one person's preferences with the other person's traits, and run in both directions. Dealbreakers are a hard filter.

| Person A | | Person B | Type |
|---|:---:|---|---|
| Specific traits | ↔ | Specific traits | like for like |
| Values and priorities | ↔ | Values and priorities | like for like |
| Personality | ↔ | Personality | like for like |
| Categorical traits | ↔ | Categorical traits | like for like |
| Preferences | → | Specific traits | preference to trait |
| Preferences | → | Values and priorities | preference to trait |
| Preferences | → | Personality | preference to trait |
| Preferences | → | Categorical traits | preference to trait |
| Preferences | → | Appearance | preference to trait |
| Dealbreakers | ✕ | any match | hard filter |

**How a pair is scored.** Every shared cluster adds to a pair's score, weighted by the match type and by how rare the cluster is, so a shared niche interest counts for more than a common one. The total is normalised per person, so people with many traits do not win by volume.

Negative preferences pull the score down, lifestyle preferences nudge it, and anything marked as a dealbreaker removes the pair entirely. Because the score is built from named clusters, the same data drives the match reasons the user reads.

**Scale at shutdown:** about 168 Cloud Functions, 115K lines of backend TypeScript plus 10K of Python, 106K lines of TypeScript in the app, and about 420 test files across backend, app and batch jobs.

## Engineering notes

Four problems I'd talk about in an interview.

### An onboarding agent you can trust with your data

*Dec 2025 – Aug 2026 · Gemini function calling, Firestore transactions, sv-SE and en-GB prompts*

eve chat replaced profile forms. It runs on Gemini 2.5 Flash with function calling: tools like `update_distance` and `update_age_range` show a card in the chat and save the preference. A background gap analysis keeps a buffer of the next best questions, so the agent asks about what it does not know yet.

Production showed the failure modes. The agent repeated questions, and extracted values were sometimes wrong. I added a deterministic deduplication backstop, server-side validation of every extracted value with an audit trail, and transactional aggregation of answers.

**Result:** profiles were built from conversation, in Swedish or English, and nobody had to write a bio.

### Measuring whether people actually met

*Jun 2026 · BigQuery, Gemini 2.5 Flash, gold-set evaluation, backfill*

Matches and messages are easy to count; dates are not. I mirrored all user-to-user Sendbird messages into BigQuery and computed deterministic per-message features. Cheap regex heuristics flag candidate conversations, and Gemini 2.5 Flash labels each one as a confirmed meeting, a likely meeting, a move to another channel, or none.

Before trusting it I scored the classifier against a hand-labelled gold set, with per-class precision, recall and F1 and inter-rater agreement. A dry-run mode skips every LLM call and write, so the historical backfill could be rehearsed safely.

**Result:** the first real-world outcome numbers eve had: 63 confirmed dates, 38 likely ones and 1,027 conversations moved off the app.

### Tracing a cloud cost spike to one trigger

*Apr – May 2026 · billing export, BigQuery SQL, caching*

In spring 2026 our cloud bill grew much faster than our user base. Cloud Translate was the largest line, and the billing export carries no resource labels for it, so it could not show which code was spending the money.

Grouping the cost by hour showed a large share of it landing in the two hours after the daily 17:00 match release. The cause was a trigger that re-translated a user's entire answer history every time they answered a new question. I replaced it with a per-response cache keyed by a SHA-256 of each question and answer, with cache misses batched into a single call.

**Result:** each answer is translated once instead of on every later update.

### Paid dates without charging for no-shows

*Jul 2026 · RevenueCat, state machine, scheduled sweeper*

The previous paid date flow took a token when someone asked a person out, before the other person had said yes. I reworked it into pay-on-mutual-commit. Asking out reserves nothing. Accepting reserves the receiver's token, and the sender confirming consumes both at once. A sweeper refunds the reservation if the sender does not confirm within 48 hours, and rejecting a request touches no money at all.

**Result:** no charge until both people commit, covered by 12 rewritten tests across the full ask, accept, confirm and expiry flow.

## Tech stack

| Layer | Tools |
|---|---|
| Mobile | React Native 0.81 · Expo SDK 54 with EAS Build and Submit · React 19 · TypeScript · Zustand · React Navigation · React Native Firebase · Sendbird Chat · RevenueCat · Jest · Maestro |
| Backend | Firebase Cloud Functions Gen 2 (Node 22, TypeScript) · Firestore · Firebase Auth with SMS · Cloud Tasks · Cloud Scheduler · Cloud Storage · Cloud Run jobs in Python · Mocha and Jest |
| AI | Gemini 2.5 Flash and Flash-Lite on Vertex AI (agent with function calling, structured extraction, multimodal photo attributes, moderation, classification) · text-embedding-004 · LangExtract · Cloud Translate v3 · Cloud Vision |
| Data and ML | BigQuery · scikit-learn PCA · HDBSCAN · pytest |
| Product and ops | PostHog analytics, feature flags and experiments · Sentry for app, functions and cron jobs · RevenueCat webhooks · GitHub Issues and Projects · Claude Code |
| Internal tools | React, Vite and Express dashboards: matchmaker console, chat analytics, prompt lab, match monitoring, trust and safety review |

## How we worked

- **Two environments.** Separate dev and prod Firebase projects. Git hooks switch environment with the branch, and secrets merge into generated env files that are never committed.
- **One source of types.** Shared TypeScript types live in the backend and sync into the app through a git hook. A type check runs before every deploy of either side.
- **Issue-driven delivery.** A branch per issue and pull requests into `dev`. Larger features ran on epic branches, so their parts could land one at a time.
- **Tested where it matters.** Integration tests against the dev project, unit tests for scoring and payments, pytest for the batch jobs, and Maestro flows driving onboarding in the simulator.
- **Observable by default.** Sentry in the app and in every function, cron monitors on the weekly jobs, and PostHog events for every step from exposure to outcome.
- **AI-assisted engineering.** Claude Code was part of the daily workflow, with a repo-level CLAUDE.md, custom skills for simulator QA and matchmaking, parallel git worktrees, and a VPS for long-running sessions.

---

<sub>Sources: App Store Connect analytics and peer benchmarks, PostHog, BigQuery, eve's seed decks (May and October 2026) and the eve git history. The codebase belonged to eve AI AB and is not public.</sub>
