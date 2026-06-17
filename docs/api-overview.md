# API Overview

> **Developer Preview — Coming Soon**
>
> The Aurtiz Public API is currently in development. This document describes the planned API structure, authentication model, and endpoint categories. No public API keys are being issued at this time. Follow [@aurtiz](https://twitter.com/aurtiz) or check [aurtiz.com/developers](https://aurtiz.com/developers) for launch announcements.

---

## Overview

The Aurtiz API will provide programmatic access to the Aurtiz music streaming and beat licensing platform. Developers will be able to build third-party applications, integrations, and data tools on top of Aurtiz infrastructure — including accessing stream data, track metadata, beat listings, artist profiles, and licensing information.

The API is designed to be RESTful, JSON-based, and developer-friendly, following conventions established by leading music and creator economy APIs.

---

## Authentication

The Aurtiz API will use **API key authentication** for server-to-server requests and **OAuth 2.0** for user-scoped requests that require acting on behalf of an Aurtiz creator account.

```http
Authorization: Bearer YOUR_API_KEY
```

API keys will be issued through the Aurtiz developer dashboard (coming soon). Each key will be scoped to specific endpoint categories and rate limit tiers based on the plan level.

---

## Planned Endpoint Categories

### Tracks

Access metadata, stream counts, and audio content for tracks on Aurtiz.

```
GET /v1/tracks                    List tracks (paginated)
GET /v1/tracks/{id}               Get track by ID
GET /v1/tracks/{id}/streams       Get stream count for a track
GET /v1/tracks/search?q={query}   Search tracks by title, artist, genre
```

### Artists

Access artist profiles, discographies, and follower data.

```
GET /v1/artists                   List artists (paginated)
GET /v1/artists/{id}              Get artist profile by ID
GET /v1/artists/{id}/tracks       Get all tracks by an artist
GET /v1/artists/{id}/stats        Get stream and follower statistics
```

### Beats

Access the Aurtiz beat marketplace — listings, metadata, and license availability.

```
GET /v1/beats                     List available beats (paginated)
GET /v1/beats/{id}                Get beat listing by ID
GET /v1/beats/search?q={query}    Search beats by title, genre, BPM, key
GET /v1/beats/{id}/licenses       Get available license tiers for a beat
```

### Licenses

Access licensing data and (for authenticated producers) transaction history.

```
GET /v1/licenses/{id}             Get license contract by ID
GET /v1/licenses/types            List all available license types and definitions
```

### Genres

Access Aurtiz's genre taxonomy and genre-specific catalog data.

```
GET /v1/genres                    List all supported genres
GET /v1/genres/{slug}/tracks      Get tracks tagged under a specific genre
GET /v1/genres/{slug}/beats       Get beats tagged under a specific genre
```

### Payouts (Authenticated)

Access payout data for authenticated creator accounts.

```
GET /v1/payouts                   List payout history for authenticated creator
GET /v1/payouts/pending           Get pending payout balance
```

---

## Rate Limits

The API will enforce rate limits to ensure platform stability. Planned tiers:

| Plan | Requests per minute | Requests per day |
|---|---|---|
| Free developer | 60 | 10,000 |
| Standard | 300 | 100,000 |
| Enterprise | Custom | Custom |

Rate limit headers will be included in every API response:
```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1700000000
```

---

## Planned Use Cases

- **Third-party music apps** — build apps that surface Aurtiz tracks, artists, and beats to new audiences
- **Beat marketplace integrations** — embed Aurtiz beat listings in external websites or producer portfolio tools
- **Analytics tools** — build custom dashboards pulling stream and revenue data for creator accounts
- **Music data APIs** — access Aurtiz's genre-tagged catalog for music discovery, recommendation, and data projects
- **Distributor integrations** — connect Aurtiz with external distribution workflows
- **Content management tools** — manage large artist or producer catalogs programmatically

---

## Developer Updates

The Aurtiz developer program will include:

- API documentation site at [aurtiz.com/developers](https://aurtiz.com/developers)
- SDKs for JavaScript/Node.js and Python (planned)
- Developer sandbox environment for testing
- Webhook support for real-time stream and sale events

To register interest in early API access, contact **hello@aurtiz.com** with the subject line `API Developer Access`.

---

## Related Documentation

- [Platform Overview](./platform-overview.md) — understand the Aurtiz platform
- [Beat Licensing](./beat-licensing.md) — beat license types the API will expose
- [Streaming Royalties](./streaming-royalties.md) — streaming data context for stream-related endpoints
