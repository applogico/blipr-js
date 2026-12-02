# Changelog

## [0.3.0](https://github.com/applogico/blipr-js/compare/js-v0.2.3...js-v0.3.0) (2026-12-02)


### Features

* ask an open question with reply text ([#54](https://github.com/applogico/blipr-js/issues/54)) ([d46b355](https://github.com/applogico/blipr-js/commit/d46b3552301cc88cec51eaae364eccb9672099b8))

## [0.2.3](https://github.com/applogico/blipr-js/compare/js-v0.2.2...js-v0.2.3) (2026-11-20)


### Bug Fixes

* resume subscriptions from the last cursor after a reconnect ([#50](https://github.com/applogico/blipr-js/issues/50)) ([0760ee4](https://github.com/applogico/blipr-js/commit/0760ee49cbb4d18ea6a559c74cbc95bd0d4ed28a))

## [0.2.2](https://github.com/applogico/blipr-js/compare/js-v0.2.1...js-v0.2.2) (2026-11-17)


### Bug Fixes

* document the 5-option limit for choice asks ([#46](https://github.com/applogico/blipr-js/issues/46)) ([94e2e6f](https://github.com/applogico/blipr-js/commit/94e2e6f01bf57577c755cb6b31811eb701a285e7))

## [0.2.1](https://github.com/applogico/blipr-js/compare/js-v0.2.0...js-v0.2.1) (2026-10-25)


### Bug Fixes

* **deps:** bump source-map-js from 1.2.1 to 1.2.2 ([#35](https://github.com/applogico/blipr-js/issues/35)) ([2da26e1](https://github.com/applogico/blipr-js/commit/2da26e1e6763fd937a3636c2bf294d46733bf5e0))

## [0.2.0](https://github.com/applogico/blipr-js/compare/js-v0.1.2...js-v0.2.0) (2026-10-03)


### Features

* accept protected @handle/topic names ([#17](https://github.com/applogico/blipr-js/issues/17)) ([8f0d466](https://github.com/applogico/blipr-js/commit/8f0d466933deb03f6f8810eb1d116cf5ed43da63))

## [0.1.2](https://github.com/applogico/blipr-js/compare/js-v0.1.1...js-v0.1.2) (2026-08-30)


### Bug Fixes

* send a comma-separated topic list without the spaces around it ([#13](https://github.com/applogico/blipr-js/issues/13)) ([58d8e57](https://github.com/applogico/blipr-js/commit/58d8e57613e369fc1ca73bcbf42d7f5d4ac6fb7b))

## [0.1.1](https://github.com/applogico/blipr-js/compare/js-v0.1.0...js-v0.1.1) (2026-08-29)


### Bug Fixes

* say the topic must exist, and carry the server reason on a failure ([#8](https://github.com/applogico/blipr-js/issues/8)) ([334c8bd](https://github.com/applogico/blipr-js/commit/334c8bd8f4965fe4b61a752f85c909ab774edb32))

## 0.1.0 (2026-07-20)

### Features

* Initial release — zero-dependency publish/subscribe client for Blipr.
* `publish()` with the full `X-*` header contract (priority, tags, click, icon, markdown, reply/ask loop) and token support.
* `subscribe()` + `messages()` async-iterable over SSE with auto-reconnect and resume-from-last-message.
