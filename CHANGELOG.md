# Changelog

All notable changes to this project are documented in this file. The project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.3.4] - 2026-12-09

The connector's code and its runtime dependency (Axios) are unchanged from 1.3.3. This release updates development tooling only, so upgrading is optional for users of the package.

### Security

- Development tooling only: the `minimatch` override floor is raised to `^11.0.10`, and the lockfile now resolves `minimatch` 11.0.10 (CVE-2026-141514, GHSA-3924-r96c-gp9w). The advisory is rated low severity: a prototype key could bypass cache-key weighting in minimatch's shared matcher cache.

## [1.3.3] - 2026-12-02

The connector's code and its runtime dependency (Axios) are unchanged from 1.3.2. This release updates development tooling only, so upgrading is optional for users of the package.

### Security

- Development tooling only: `minimatch` and `glob`, pulled in by Jest, are forced to patched major versions through `overrides` (GHSA-g3hv-75wg-m249, GHSA-3g3m-2fjr-6pw4), and the lockfile is refreshed.
- Development tooling only: the `overrides` floors are raised and the lockfile now resolves `glob` 14.0.6 (GHSA-qxr8-q827-836c), `minimatch` 11.0.9 (GHSA-cf2h-pxjq-68xw, GHSA-c859-jr93-m5j4, GHSA-hqmv-qgp3-jx75), and `cross-spawn` 7.1.2 (GHSA-ghv9-86vm-4v8m, Windows only). `cross-spawn` is reached through Jest's `jest-changed-files` and is now overridden as well.

## [1.3.2] - 2026-11-15

### Fixed

- With `stopOnError: false`, `pages()`, `iterate()`, and `getAll()` treated a canceled request (`AbortSignal`) as a failed page: it was logged, reported as skipped, and pagination continued until `maxConsecutiveErrors` was reached. A cancellation now ends pagination immediately with the `DaktelaError` (`isCanceled === true`).
- With `stopOnError: false`, invalid arguments such as a malformed endpoint or `retry` option are thrown immediately as `TypeError` instead of after `maxConsecutiveErrors` attempts.

## [1.3.1] - 2026-11-15

### Security

- Raised the Axios floor to 1.21.1, which requires `follow-redirects` 1.16.2 or newer. `follow-redirects` 1.16.0–1.16.1 could forward credential headers on cross-origin redirects (GHSA-q3jh-wrc6-jgq8, GHSA-8r9p-f939-6h3c, GHSA-mrwp-f3q8-3g9p). The connector's own credentials were not exposed, because its redirect guard already removed `X-AUTH-TOKEN`, `Cookie`, and `Authorization` headers on cross-origin redirects; the upgrade fixes the underlying redirect handling and clears dependency scanners. Projects with an existing lockfile should update `follow-redirects` to 1.16.2 or newer.

### Fixed

- `getAll()` with `stopOnError: false` reports pages skipped after a request failure. Previously only application errors were collected, so a failed page silently disappeared from the result while `hasErrors()` returned `false`. Each such page now adds `{type: 'skippedPage', message, code, status, skip, take}` to `errors`.
- `pages()` and `iterate()` log a `warn` entry through the configured `logger` for every page skipped after a request failure.
- Logger contexts contain only the endpoint path. Query strings passed as part of the endpoint, which can hold filter values, are no longer logged.
- The TypeScript declarations use `export =` to match the CommonJS module. They previously declared a `default` export that does not exist at runtime, which misled TypeScript under `node16`/`nodenext` and in projects without `esModuleInterop`. Named, namespace, `require()`, and `esModuleInterop` default imports are unchanged. Added the `SkippedPageError` type.

### Changed

- Added a GitHub Actions workflow that publishes to npm through trusted publishing (OIDC) when a GitHub release is published, after verifying the tag matches `package.json` and running the audit, test, type-check, and package-declaration gate.
- CI now also runs on Node.js 26, checks the packed declarations with `@arethetypeswrong/cli` (`npm run test:package`), pins every action to a commit SHA on its current major version, and checks out without persisted credentials.
- Added Dependabot version updates for npm and GitHub Actions, and a manual workflow that runs the live integration suite against a test instance.
- Upgraded dotenv to 18 (development only).

### Upgrade notes

- TypeScript projects that use a default import (`import Daktela from '@daktela/daktela-connector'`) without `esModuleInterop` or `allowSyntheticDefaultImports` now get error TS1259. Switch to named imports (`import {DaktelaConnector} from '@daktela/daktela-connector'`) or enable `esModuleInterop`. Such imports only worked at runtime through bundler interop; under plain CommonJS they resolved to `undefined`.
- `getAll()` with `stopOnError: false` now reports pages skipped after a request failure: `hasErrors()` returns `true` and `errors` contains `SkippedPageError` objects. Code that expects only API errors in `errors` should check `entry.type === 'skippedPage'`.

## [1.3.0] - 2026-10-06

### Security

- Access tokens are no longer forwarded on cross-origin redirects. Previously the default `X-AUTH-TOKEN` header was sent to any host a Daktela response redirected to. The connector now strips `X-AUTH-TOKEN`, `Cookie`, and `Authorization` headers when a redirect leaves the instance origin, and configures Axios's `fetch` adapter to reject redirects.
- `DaktelaError` no longer discloses the access token when it is logged, serialized with `JSON.stringify`, or inspected. Credential headers and the `accessToken` query parameter in the wrapped error's request config are redacted, and the raw `request` object is non-enumerable.
- Raised the Axios floor to 1.20.0, which fixes 12 advisories affecting 1.0.0–1.19.0 (GHSA-vh66-26gq-q6x8, GHSA-9fr6-4gfg-395g, GHSA-r4gj-5m52-g5wh, and others). CI now fails on production dependency advisories of moderate severity or higher.
- Access tokens are validated: they must be non-empty strings without control characters, and cookie authentication rejects tokens with whitespace, commas, or semicolons.

### Added

- `maxConsecutiveErrors` pagination option (default `3`): with `stopOnError: false`, a run aborts after that many consecutive failed pages instead of issuing up to 999 failing requests.
- `DaktelaConnector#origin` exposes the configured instance origin.
- Logger warning when query helper options (`fields`, `sort`, `pagination`, `filters`, `filter`) are ignored because `params` is supplied.

### Fixed

- `iterate()` throws a `DaktelaError` when a page contains application errors and `stopOnError` is `true`, instead of ending as if the data were complete.
- `getAll()` reports application errors from every skipped page, not only the last page.
- Reaching the default 999-page safety limit while data remains throws `DaktelaError` with code `ERR_PAGINATION_LIMIT` instead of silently truncating results at 99,900 records with the default page size. An explicit `maxPages` still caps a run without an error.
- General retries respect `Retry-After` (bounded by `retry.maxDelayMs`).
- `DaktelaError#message` includes the API's application error text, e.g. `Request failed with status code 400: Ticket title is required`. Application errors raised by pagination use the code `ERR_DAKTELA_APPLICATION`.
- A custom `axiosInstance` now keeps its own `defaults.timeout` when `timeout` is not passed; 1.2.0 overrode it with no timeout.

### Changed

- Requests now time out after 60 seconds by default instead of waiting indefinitely. Pass `timeout: 0` to restore the previous behavior, or any other non-negative integer.
- An invalid `timeout` (e.g. a string or negative number) now throws `TypeError` instead of silently disabling the timeout.
- Upgraded Jest to 30 and dotenv to 16.6 (development only).

### Upgrade notes

- Long-running requests that take more than 60 seconds need an explicit `timeout`.
- The constructor now throws `TypeError` for an empty-string or non-string access token (watch for patterns such as `process.env.TOKEN || ''`), and for cookie-mode tokens containing whitespace, commas, or semicolons. Pass `null` or omit the token for unauthenticated use.
- `timeout` values such as `null`, strings, negative numbers, and non-integers now throw `TypeError`; in 1.2.0 they silently disabled the timeout.
- With `stopOnError: false`, `pages()`, `iterate()`, and `getAll()` now throw after 3 consecutive failed pages instead of returning partial data. Raise `maxConsecutiveErrors` to tolerate longer failure streaks.
- With Axios's `fetch` adapter, all redirects (including same-origin ones) are now rejected.
- `DaktelaError#message` can now contain server-supplied error text; review log handling if API errors may echo personal data.
- Code that matches exact `DaktelaError#message` strings should switch to `status`, `code`, or `errors`.
- Code that relied on `iterate()` ending quietly on an application error, or on reading more than 999 pages without setting `maxPages`, now receives a `DaktelaError`.
- Node.js 18 and 20 are end-of-life. They remain supported in 1.x; a future major release will require Node.js 22 or newer.

## [1.2.0] - 2026-08-20

### Security

- Raised the Axios dependency floor to 1.19.0 and regenerated the lockfile so supported production dependency resolutions include current security fixes.
- Restricted connector endpoints to the configured Daktela instance. Absolute URLs, protocol-relative URLs, credentials in instance URLs, and relative path traversal segments are rejected before authentication is attached.
- Protected the connector URL, method, payload, query parameters, and authentication credentials from per-request Axios configuration overrides.

### Added

- Added a centralized public `request()` pipeline used by all HTTP verb helpers.
- Added opt-in retries with bounded exponential backoff, jitter, configurable status codes, and connection-error handling. Automatic retries default to idempotent methods only.
- Added independent HTTP 429 handling with `Retry-After` support, bounded waits, and cancellation.
- Added `pages()` and `iterate()` async generators plus `getAll()` aggregation for large paginated datasets.
- Added `ping()` and detailed `healthCheck()` helpers.
- Added optional structured logging, `axiosConfig`, and custom `axiosInstance` support.
- Added per-request Axios configuration and `AbortSignal` cancellation.
- Added response headers, application errors, and `isSuccess()`, `hasErrors()`, and `isEmpty()` helpers.
- Added richer `DaktelaError` metadata: `cause`, `code`, `errors`, `headers`, `retryAfter`, `isRateLimit`, and `isCanceled`.
- Added bundled TypeScript declarations, package exports, and CommonJS/ES module consumer coverage.
- Added the Apache 2.0 license file.

### Fixed

- Preserved explicit `http://` instance URLs for local development instead of producing malformed `https://http://...` URLs.
- Validated authentication methods instead of silently sending unauthenticated requests for invalid values.
- Stopped query construction from mutating caller-owned parameter and filter arrays.
- Made response and error parsing safe for empty, bodyless, and non-object responses.
- Corrected package imports in documentation and tests to use `@daktela/daktela-connector` or the package root.
- Awaited rejection assertions and removed accidental global test state.
- Stopped pagination at the API-reported total, including exact page-size boundaries, and made a zero item limit return without an API request.
- Prevented HTTP 429 responses from receiving both a rate-limit wait and a general retry delay.

### Changed

- Split the implementation into connector, response, query, and constants modules while preserving the existing root exports and CRUD signatures.
- Declared Node.js 18 or newer as the supported runtime.
- Added a versioned Node.js User-Agent by default, with full replacement and suffix options.
- Replaced state-changing live tests as the default suite with deterministic mocked transport tests. Live tests now run only through `npm run test:integration` with credentials.
- Added Docker-based CI across Node.js 18, 20, 22, and 24 with TypeScript declaration checks and coverage reporting. Added package-consumer smoke tests and dependency audits to release verification.

No existing public CRUD method signatures or exports were removed. The deprecated `cookieAuth` option remains functional for backward compatibility.

## [1.1.0]

- Added `X-AUTH-TOKEN` header authentication as the default.
- Added the `authMethod` option with `header`, `cookie`, and `query` values.
- Deprecated `cookieAuth` while keeping it functional for backward compatibility.

## [1.0.1]

- Updated the README.

## [1.0.0]

- Initial version of the library.

[Unreleased]: https://github.com/Daktela/daktela-v6-js-connector/compare/1.3.4...HEAD
[1.3.4]: https://github.com/Daktela/daktela-v6-js-connector/compare/1.3.3...1.3.4
[1.3.3]: https://github.com/Daktela/daktela-v6-js-connector/compare/1.3.2...1.3.3
[1.3.2]: https://github.com/Daktela/daktela-v6-js-connector/compare/1.3.1...1.3.2
[1.3.1]: https://github.com/Daktela/daktela-v6-js-connector/compare/1.3.0...1.3.1
[1.3.0]: https://github.com/Daktela/daktela-v6-js-connector/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/Daktela/daktela-v6-js-connector/compare/1.1.0...1.2.0
