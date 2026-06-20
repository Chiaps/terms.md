# Privacy Policy — kairoslabmkt (Reddit Devvit App)

**Last updated:** June 2026  
**App name:** kairoslabmkt  
**Operator:** Kairoslab / u/Ok_Paleontologist153

## 1. Overview

This policy describes how the **kairoslabmkt** Devvit app handles information when installed on a subreddit.

## 2. What we collect and process

When a moderator triggers sync (menu or scheduled task), the app may process:

- **Public post data** from configured subreddits (title, body, permalink, subreddit name, timestamps, and other fields exposed by Reddit Devvit APIs).
- **App configuration** stored in Reddit Install Settings (webhook URL, session identifiers, country/industry overrides, subreddit list).
- **Technical logs** on Reddit Devvit infrastructure (standard platform logging).

The app does **not** request Reddit user passwords and does not access private messages.

## 3. How data is used

Data is used solely to:

1. Format public posts as events for **social listening / market intelligence** in the moderator’s Kairos instance.
2. Operate and troubleshoot the app (error messages, sync counts).

## 4. Where data is sent

Public post events are sent via HTTPS **only to the webhook URL configured by the subreddit moderator** (`kairoslab_webhook_url`).  
The operator **does not** operate a central database of Reddit content for this app.

## 5. Retention

- **Reddit-side:** governed by Reddit Devvit platform policies.
- **Your webhook / Kairos:** retention is controlled by you on your server.

## 6. Sharing

We do not sell personal data. Data leaves Reddit only toward your configured webhook endpoint.

## 7. Your choices

Moderators can uninstall the app, clear Install Settings, or stop using the sync menu. Uninstall stops future syncs.

## 8. Security

Use HTTPS webhooks and protect your Kairos API. Optional shared secrets (`KAIROSLAB_WEBHOOK_SECRET`) may be configured on your backend.

## 9. Children

The app is not directed at children under 13.

## 10. Changes

We may update this policy. The current version is available at this URL.

## 11. Contact

Privacy questions: Reddit u/Ok_Paleontologist153 or via the Kairoslab project repository issues.
