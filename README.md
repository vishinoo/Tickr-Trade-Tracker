# Tickr

**A trading journal that keeps you honest.** Log a market call before you make
it — the asset, the direction, how confident you are and why — and Tickr marks it
against the real price when it resolves. Over time it shows you what your
confidence is actually worth.

**7,500+ downloads and 3M+ organic views**, grown without paid acquisition.

## What it does

- **Log a call in seconds:** asset, long or short, a confidence score, your
  reasoning, and the entry price filled in for you.
- **Resolve it against the market:** prices come from Yahoo Finance, so the
  outcome is recorded, not remembered.
- **Analytics on your own judgement:** every call keeps its confidence and its
  outcome side by side, so you can see whether your conviction is earning its keep.
- **A goal to work towards:** set a profit target and track progress on a
  customisable home screen.

## How it's built

| | |
|---|---|
| App | React Native (Expo), shipped with EAS |
| Backend | Supabase: Postgres with row-level security, so each user can read only their own predictions |
| Auth | Supabase magic link / one-time code — no passwords stored |
| Market data | Yahoo Finance |
| Privacy | Preferences stay on the device; nothing is sold or used for advertising |

This repository hosts Tickr's public site and [privacy policy](privacy-policy.html).

## Why I built it

Most trading apps record what you did. Very few record what you *thought* before
you did it, which is the only way to find out whether your judgement is improving
or you just had a good month.
