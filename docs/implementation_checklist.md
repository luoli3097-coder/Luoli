# Native Aniyomi extension implementation checklist

The catalog is not a native source. A working Aniyomi source requires an Android extension module and a compatible repository publishing pipeline.

- [ ] Pin the exact stable Aniyomi release and matching extension API/library.
- [ ] Confirm the provider's terms permit the proposed automated access.
- [ ] Confirm a stable public catalog/search/detail interface exists.
- [ ] Keep anime and manga modules separate where their APIs require it.
- [ ] Implement search, pagination, details, and episode/chapter listings.
- [ ] Use only media URLs the provider lawfully exposes to the account/user.
- [ ] Do not bypass authentication, subscriptions, DRM, geoblocks, or anti-bot controls.
- [ ] Exclude any content involving minors or ambiguous ages.
- [ ] Build and sign APKs with a reproducible CI workflow.
- [ ] Test install, source browsing, playback/reading, and updates on the target stable app.
- [ ] Publish a repository index only after the APKs and index validate.

If a provider does not expose a permitted stable interface, retain its official website link in the catalog instead of scraping protected pages.