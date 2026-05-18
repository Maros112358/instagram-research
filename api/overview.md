# Instagram API Research

Last updated: May 2026

---

## Current State

Instagram's API landscape has consolidated significantly. As of December 2024, the **Basic Display API was retired** — personal accounts are no longer supported via any public API. The **Instagram Graph API** (v22.0 as of 2026) is now the only official interface.

### Key constraint
Only **Instagram Business and Creator accounts** can use the Graph API. Personal accounts have no programmatic access. The business account must also be **linked to a Facebook Page**, because permissions flow through Meta's app framework.

---

## Authentication

- **Protocol**: OAuth 2.0
- **Token types**: User Access Token (short-lived, 1h) → Long-lived token (60 days) → refresh cycle
- **App review**: Meta requires app review before accessing most production permissions
- **Scopes**: `instagram_basic`, `instagram_content_publish`, `instagram_manage_comments`, `instagram_manage_insights`, `pages_read_engagement`

---

## Core API Capabilities

### Content Publishing
- Post images, carousels, Reels, and Stories via API
- Two-step flow: create a media container → publish it
- Supports scheduling via delayed publish
- Reels supported since mid-2022, Stories since 2023

### Analytics & Insights
- **Profile-level**: reach, impressions, profile views, follower growth
- **Media-level**: likes, comments, shares, saves, plays (Reels)
- **Audience demographics**: age, gender, country, city
- Note: Several metrics deprecated January 2025 (see Deprecations section)

### Comment Management
- Retrieve, reply to, hide, and delete comments
- Moderate comments on both organic posts and ads (ad comment retrieval changed May 2025)

### Messaging (DM API)
- Read and send direct messages programmatically
- Limit: 200 automated DMs per hour per account

### Hashtag Search
- Fetch recent public posts tagged with a specific hashtag
- This is the **only** public content search allowed by the API

### Mentions
- Get media where the account is tagged or @mentioned

---

## Rate Limits

| Scope | Limit |
|-------|-------|
| Graph API calls | 200 requests/hour per Instagram account |
| Automated DMs | 200/hour per account |
| Hashtag searches | 30 unique hashtags per account per 7 days |

---

## Deprecations (2024–2026)

| Feature | Status | Date |
|---------|--------|------|
| Basic Display API | Retired | Dec 4, 2024 |
| `video_views` (non-Reels) | Deprecated | Jan 8, 2025 |
| `email_contacts` time series | Deprecated | Jan 8, 2025 |
| `profile_views` metric | Deprecated | Jan 8, 2025 |
| `website_clicks` metric | Deprecated | Jan 8, 2025 |
| Ad comment retrieval (old method) | Changed | May 20, 2025 |

---

## Developer Setup Checklist

1. Create a Meta Developer account at [developers.facebook.com](https://developers.facebook.com)
2. Create a Meta App (type: Business)
3. Add the **Instagram Graph API** product to the app
4. Connect a Facebook Page linked to a Business/Creator Instagram account
5. Generate a User Access Token with required scopes
6. Exchange for a long-lived token (valid 60 days, refreshable)
7. Submit for App Review to access production permissions

---

## Resources

- [Instagram Graph API Docs](https://developers.facebook.com/docs/instagram-api)
- [Instagram Platform Changelog](https://developers.facebook.com/docs/instagram-platform/changelog/)
- [Graph API v22.0 Changelog](https://developers.facebook.com/docs/graph-api/changelog/version22.0/)
- [Instagram API Updates Dec 2025](https://developers.facebook.com/blog/post/2025/12/03/instragram-api-updates/)
- [Basic Display API Deprecation Guide](https://www.getphyllo.com/post/instagram-basic-display-api-deprecation-what-it-is-for-developers-and-businesses)
