# Luoli — Legal Adult Media Directory for Aniyomi

This repository is an **official-site directory starter**, not yet an installable Aniyomi extension repository. It contains curated links to official publishers and streaming services, plus metadata and a validation workflow.

## Current status

- [x] Public GitHub repository created
- [x] Official-site catalog added
- [x] Policy and implementation notes added
- [ ] Native Aniyomi anime/manga source modules
- [ ] APK build and device testing
- [ ] Signed extension package and repository index

**Do not add this repository URL to Aniyomi as an extension store yet.** Aniyomi expects a generated extension index (such as `index.min.json`) and installable APKs. Those are not present until a real source module is implemented, built, signed, and tested.

## Official destinations

See [catalog/official_sources.json](catalog/official_sources.json) for the structured list. Current entries include FAKKU, Irodori Comics, Project-H, AnimeFesta, and Prime Video.

## Safety and access rules

- Official publisher/service destinations only.
- Adult-only content; exclude anything involving minors or ambiguous ages, including fictional depictions.
- No scraping unlicensed mirror sites.
- No bypassing subscriptions, logins, DRM, geoblocks, or anti-bot protections.
- Follow each provider's terms and local law.

A provider will only receive a native Aniyomi adapter if it permits automated access and exposes a stable, lawful catalog and media interface. Otherwise it remains an external link.

## Development

See [docs/implementation_checklist.md](docs/implementation_checklist.md). The catalog JSON is checked by GitHub Actions on each push.

## Disclaimer

This project is independent and is not affiliated with Aniyomi or any listed provider. Listing a service does not guarantee that it offers adult content in every country or that every title is available in every region.