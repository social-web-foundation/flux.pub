# Changelog

<!-- markdownlint-configure-file { "MD024": { "siblings_only": true } } -->

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.6.0] - 2026-12-28

### Added

- Add and test the `FluxBot.handlesPublic` getter. It returns `true` to opt in
  to queued delivery of public activities.
- Configure the Docker image's public fanout workers with `FANOUT_PUBLIC`
  (default 1) and per-bot delivery workers with `DELIVER_PUBLIC` (default 2).
- Add `npm run lint` to run ESLint with neostandard on JavaScript and
  markdownlint-cli2 on Markdown. Run both checks before tests on `main` and
  version tags. Share one Markdown configuration between the CLI and VS Code.

### Changed

- Update the `@evanp/activitypub-bot` development dependency and Docker base
  image.

### Fixed

- Prevent slow public activity handlers from causing inbox timeouts. Actor
  and shared inboxes now return HTTP 202 after queueing public activities,
  without waiting for `FluxBot.onPublic()` to finish.
- Honor zero worker counts and the `--allow-private` flag in the Docker
  image's `activitypub-bot` command.

## [0.5.0] - 2026-12-27

### Added

- Serve the default ap-components stylesheet at `GET /css/default.css`.
- Render more Activity Streams activity, actor, and object types in profile
  feeds through ap-components.

### Changed

- Update the @evanp/activitypub-bot development dependency and Docker base image.
- Refresh profile pages with the default ap-components theme, including light
  and dark colour schemes, and normalize content through JSON-LD models.
- Update locked transitive development dependencies: ap-components, DOMPurify,
  http-message-sig, and structured-headers.

### Fixed

- Improve profile and feed layouts, Activity Streams type selection, icon
  rendering, and link handling, including Mention and Hashtag destinations.
- Reuse embedded collection pages without fetching them again and avoid
  duplicate card borders.

## [0.4.0] - 2026-12-17

### Added

- Accept incoming Ed25519 RFC 9421 HTTP Message Signatures through the updated
  activitypub-bot Docker base image.
- Support remote RSA and Ed25519 Multikey public keys for signature verification.

### Changed

- Update @evanp/activitypub-bot, @evanp/activitypub-nock, and activitystrea.ms,
  and the Docker base image.

### Fixed

- Verify incoming HTTP signature body digests against the exact received bytes.
- Prefer populated objects over ID-only references when resolving remote
  objects with duplicate IDs.
- Bundle missing FEP JSON-LD contexts for offline use.

## [0.3.3] - 2026-11-24

### Changed

- Upgrade `@evanp/activitypub-bot`, `@evanp/activitypub-nock`, `activitystrea.ms`,
  and the Docker base image.

### Fixed

- Move source discovery and follow reconciliation to `initializeNetwork()` so
  startup federation runs after the HTTP server starts listening.

## [0.3.2] - 2026-11-24

### Fixed

- Fix the external Follow test to validate the embedded Follow in outgoing
  `Accept` activities, including its ID, type, actor, and target.

## [0.3.1] - 2026-11-24

### Changed

- Upgrade `@evanp/activitypub-bot` and the Docker base image.

## [0.3.0] - 2026-11-23

### Changed

- Upgrade `@evanp/activitypub-bot` and the Docker base image.

## [0.2.0] - 2026-11-18

### Changed

- Upgrade `@evanp/activitypub-bot` and the Docker base image from 0.56.3 to
  0.57.1, including automatic bot profile synchronization and HTTP signature
  interoperability fixes.

## [0.1.2] - 2026-11-15

### Fixed

- Announce the object of public `Create` activities and deduplicate by that
  object's ID, allowing Mastodon to recognize boosts of locally authored Notes.
- Ignore public `Create` activities with no object without throwing an exception.

## [0.1.1] - 2026-11-15

### Changed

- Upgrade `@evanp/activitypub-bot` to deal with some signature errors.

## [0.1.0] - 2026-11-15

### Added

- `FluxBot`, built on `@evanp/activitypub-bot`, with configurable source actors
  and delivery of announcements to followers.
- Source reconciliation on initialization and restart: retain configured
  accepted and pending follows, follow new sources, and undo follows for removed
  sources.
- Support for WebFinger addresses, including the optional `acct:` scheme, and
  HTTPS ActivityPub actor IDs in the same source list.
- Integration tests covering initialization, restart with the same database,
  external follows, activity delivery, source formats, quiet public activities,
  and announcement loops, using RFC 9421 message signatures.
- README documentation for the `FluxBot` interface, milestone user stories, and
  Mermaid class and sequence diagrams.
- Docker image based on `activitypub-bot`, with `FluxBot` available at
  `/opt/flux.pub/fluxbot.js` and a mountable bots configuration at
  `/etc/bots.js`.
- GitHub Actions workflow that tests `main` and version-tag pushes, builds
  multi-platform images in GHCR tagged by commit SHA, smoke tests `/readyz`, and
  promotes the tested image to semantic version tags.

### Changed

- Announce incoming public activities by their activity IDs, including `Create`,
  `Update`, `Delete`, `Announce`, and `Like` activities.
- Use temporary SQLite files by default in integration tests.

### Fixed

- Skip quiet public activities with `Public` in `cc` and absent from both `to`
  and `audience`.
- Skip activities the bot has already announced.
- Prevent announcement loops whose `Announce` chain contains one of the bot's
  own announcements.

[Unreleased]: https://github.com/social-web-foundation/flux.pub/compare/v0.6.0...HEAD
[0.6.0]: https://github.com/social-web-foundation/flux.pub/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/social-web-foundation/flux.pub/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/social-web-foundation/flux.pub/compare/v0.3.3...v0.4.0
[0.3.3]: https://github.com/social-web-foundation/flux.pub/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/social-web-foundation/flux.pub/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/social-web-foundation/flux.pub/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/social-web-foundation/flux.pub/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/social-web-foundation/flux.pub/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/social-web-foundation/flux.pub/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/social-web-foundation/flux.pub/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/social-web-foundation/flux.pub/releases/tag/v0.1.0
