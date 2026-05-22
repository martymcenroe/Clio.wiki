# Known Limitations

Clio does not claim to do what it does not do. This page lists the most relevant boundaries.

## Things Clio is *not*

- **Not a scraper for other users' content.** Clio reads conversations rendered in the active tab. The user must be logged in and viewing their own conversation. Clio does not enumerate, harvest, or batch-collect conversations the user is not actively viewing in a Clio 1.x release.
- **Not a circumvention tool.** Clio does not bypass rate limits, paywalls, authentication, or terms of service. It captures what the user is already authorized to see.
- **Not an export pipeline for the LLM provider.** The provider's terms govern what the user can do with their own conversation data. Clio assumes the user is exercising portability rights, not redistributing third-party content.
- **Not a legal evidentiary record.** The extracted JSON is unsigned and untimestamped. See [[Provenance and Auditability]] for what Clio does and does not claim about audit fidelity.
- **Not a substitute for the provider's privacy controls.** Clio's local copy does not affect the conversation's status on Google's, Anthropic's, or OpenAI's servers.

## Known functional limitations (current 1.x)

- **No batch enumeration.** Clio extracts one conversation at a time, the one the user is looking at. Bulk extraction across an account is on the roadmap for Clio 2.0 (epic labels: `epic:sidebar-harvest`, `epic:full-extraction`).
- **No long-term storage in the extension.** No IndexedDB, no `chrome.storage` use in the current release. Each extraction is a fresh ZIP file.
- **DOM-dependent.** Provider UI changes can break extraction until selectors are updated. The repository's lessons-learned and ADR docs reflect this maintenance cost. The trade-off is preserving the rendered view's fidelity (see [[Provenance and Auditability]]).
- **Cross-origin images may fail to download.** Clio fails open for images: errors are logged in `metadata.extractionErrors` and the run continues. The text is the primary artifact.

## Known issues being tracked

Open issues are visible in the repo. Bugs are labeled `bug`; pre-launch quality work is labeled `chrome-web-store` and `launch-blocker` where applicable.

## How to report a limitation you've found

- Functional or quality issue: file an [issue](https://github.com/martymcenroe/Clio/issues) using the bug-report template
- Security issue: see [SECURITY.md](https://github.com/martymcenroe/Clio/blob/main/SECURITY.md) for the private reporting channel — do not file publicly

## Related

- [[User Data Sovereignty]] — the framing that defines the project's scope
- [SECURITY.md](https://github.com/martymcenroe/Clio/blob/main/SECURITY.md) — security-out-of-scope items in formal language
- [PRIVACY.md](https://github.com/martymcenroe/Clio/blob/main/PRIVACY.md) — the user-facing privacy commitments
