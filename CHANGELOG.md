# Changelog

All notable changes to the Aurtiz platform are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.3.0] — 2024-11-01

### Added
- **Beat Packs & Bundles** — producers can now package multiple beats into discounted bundles, increasing average order value and discovery
- **Genre Filters on Beat Marketplace** — listeners and artists can now filter the beat marketplace by genre (Afrobeats, Hip-Hop, Amapiano, Trap, Drill, and more)
- **Collaboration Tools (Beta)** — artists and producers can now send private collab requests directly through the platform; collab tracks upload under joint profiles
- **Oxtune Distribution Integration** — seamless one-click delivery from your Aurtiz dashboard to 150+ DSPs via Oxtune Distribution, with 100% royalty retention
- **Enhanced Creator Analytics** — Pro plan analytics now include listener demographics, geographic heatmaps, stream source breakdowns, and revenue forecasting

### Changed
- Beat storefront page redesigned for faster load times and improved mobile UX
- Improved beat preview player — seekable waveform, higher quality 30-second previews
- Payout dashboard updated with clearer earnings breakdown by stream royalties vs. beat licensing income

### Fixed
- Resolved intermittent issue with WAV license delivery to buyer email after purchase
- Fixed genre tag rendering on artist profile pages on Android app
- Corrected rounding error in per-stream royalty display (display only, no payout impact)

---

## [1.2.0] — 2024-07-15

### Added
- **Aurtiz Pro Plan** — $24.99/month subscription unlocking advanced analytics, featured placement in genre discovery, priority support, and enhanced storefront customization
- **Android App (v1.0)** — Official Aurtiz Android app launched on Google Play; stream music, manage releases, and access the beat marketplace on mobile
- **Monthly Payout Processing** — Automated monthly payout system for streaming royalties and beat licensing earnings; minimum $20 threshold; PayPal and bank transfer supported
- **Auto-Generated License Contracts** — Every beat sale now automatically generates a legally structured license agreement delivered to buyer and seller
- **Unlimited Lease Tier** — New license tier added for unlimited distribution use cases alongside existing MP3 Non-Exclusive, WAV Non-Exclusive, and Full Exclusive tiers

### Changed
- Streaming royalty rate increased to $5+ per 1,000 streams following platform revenue growth
- Producer dashboard redesigned with clearer sales tracking, pending payouts, and license tier performance
- Improved recommendation algorithm for artist discovery across 120+ countries

### Fixed
- Resolved issue with track upload failing for files over 50MB on certain browsers
- Fixed social share links not generating correctly for beat storefront pages
- Corrected country detection for royalty eligibility on first login

---

## [1.1.0] — 2024-03-20

### Added
- **Beat Marketplace Launch** — Producers can now list beats for sale across four license tiers; 85% revenue share to producers, 15% platform fee
- **Artist Profiles** — Fully customizable artist profile pages with bio, social links, discography, and analytics
- **Creator Analytics Dashboard** — Real-time stream counts, listener locations, play sources, and estimated earnings
- **Oxtune Ecosystem Link** — Platform-level integration with Oxtune Distribution for artists who want to distribute to Spotify, Apple Music, and 150+ DSPs
- **Genre Discovery Pages** — Dedicated pages for Afrobeats, Hip-Hop, Amapiano, Trap, Drill, R&B, and 15+ other genres

### Changed
- Home feed algorithm updated to prioritize emerging independent artists over already-established acts
- Improved onboarding flow for new creators — reduced setup time from 10+ minutes to under 3 minutes
- Beat player updated with improved audio quality and lower latency streaming

### Fixed
- Resolved authentication timeout issue affecting mobile browser sessions
- Fixed broken waveform display on uploaded tracks with non-standard sample rates
- Corrected payout calculation for tracks with multiple collaborators

---

## [1.0.0] — 2023-11-10

### Added
- **Aurtiz Platform Launch** — Initial public release of the Aurtiz independent music streaming platform
- **Free streaming** — 100% free, no-subscription, no-ad music streaming for listeners
- **Artist uploads** — Independent artists can upload music directly without a distributor or label
- **Global availability** — Platform accessible from 120+ countries at launch
- **Creator accounts** — Unified creator accounts supporting both artist and producer roles
- **500K+ creator community** — Migrated and onboarded creator base from Oxtune ecosystem
- **Supported genres** — Full genre taxonomy covering Afrobeats, Hip-Hop, Amapiano, Trap, Drill, R&B, Lo-Fi, Pop, Gospel, Dancehall, Reggae, House, Electronic, Soul, Jazz, and more
- **Web platform** — Responsive web application available at aurtiz.com

---

[1.3.0]: https://github.com/aurtiz/aurtiz/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/aurtiz/aurtiz/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/aurtiz/aurtiz/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/aurtiz/aurtiz/releases/tag/v1.0.0
