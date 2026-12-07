---
title: Mobile architecture with Jornaval
parent: App architecture
---

# Starting Jornaval with TeloPromo as a Flutter reference

TeloPromo lets a promoter collect visit evidence offline. In Jornaval, tapping **Registrar salida** asks the server to close a worker’s shift at server time. That difference determines what the app can promise when the network drops. Start a fresh Android and iOS project in `app/` once the native contract is agreed. Reuse TeloPromo’s startup, navigation and testing patterns.

This guide draws on the supplied 4 December 2026 source review of TeloPromo 1.7.2+40 at `179f26e6` and Jornaval at `139c7a5`. Contract observations below refer to those revisions. Jornaval’s mobile specification (18), session design (19) and development backlog (12) govern implementation. The review covers source and tests. Device behavior and production outcomes still need independent verification. [TeloPromo source](https://github.com/juparave/TeloPromo/tree/179f26e6/app) · [Release history](https://github.com/juparave/TeloPromo/blob/179f26e6/app/changelog.md)

## Follow one attendance action through the app

| Owner | Responsibility |
|---|---|
| Entry point and startup widget | Install framework and platform error handlers, create the Riverpod scope and render immediately. Restore the bound session and any unresolved command before enabling attendance. Show a retry action on temporary startup failure. Optional telemetry can initialize independently. |
| Router | Drive GoRouter redirects from shared session state. Begin with Hoy and account access. Scope worker providers and pending navigation to the signed-in identity. Gate additional screens on mounted routes and server capabilities. |
| Feature presentation and controller | Group each feature’s screen, controller and repository together. Hoy renders the server’s allowed actions. A deliberate tap submits once and enters a pending state. The UI displays the receipt time in the company timezone. |
| Attendance repository and API adapter | Assemble a typed request with the expected revision and idempotency key. Save the identity-bound command before dispatch. Parse the server’s receipt or typed failure and expose it to the controller. |
| Session coordinator and vault | Own the access token, refresh rotation and identity binding. Inject the transport and vault so tests can interrupt either one. Feature widgets never handle credentials. |

Choose Riverpod, GoRouter, Dio and Flutter localization for the foundation. Lock versions against the project’s Flutter SDK and commit the app lockfile. Add DTO generation if it simplifies the agreed wire format. Introduce secure storage when session work begins. TeloPromo’s PocketBase auth store, analyzer overrides and Drift evidence queue address different requirements. [Startup](https://github.com/juparave/TeloPromo/blob/179f26e6/app/lib/src/routing/app_startup.dart) · [Router](https://github.com/juparave/TeloPromo/blob/179f26e6/app/lib/src/routing/app_router.dart) · [Dependencies](https://github.com/juparave/TeloPromo/blob/179f26e6/app/pubspec.yaml)

## Restore a session across restart and account changes

At the reviewed revision, login accepts `clientKey` and nests tokens under `user`. Refresh accepts `refreshToken` and `clientKey`. Document 19 proposes another shape. Agree fixtures with the Go API and exercise them from Dart before implementing the adapter. Keep legacy authentication messages separate from structured business errors.

Generate a client key per login. Keep the access token in memory and persist the rotating refresh credential, client key and identity binding together in an injectable secure vault. Use a single bearer header. When concurrent reads receive eligible 401s, let them await one refresh. Persist the rotation before releasing waiters, replay each eligible request at most once, and discard late results from a previous login.

A definitive refresh rejection leads to sign-in. A timeout or 5xx preserves credentials and gives the worker a retry path. Local sign-out clears private state even if remote revocation cannot be confirmed. The feature handles a permission 403, maps a 422 to field feedback, and respects Retry-After with a bounded retry for eligible operations. [TeloPromo auth repository](https://github.com/juparave/TeloPromo/blob/179f26e6/app/lib/src/features/authentication/data/pocketbase_auth_repository.dart) · [Transport interceptor](https://github.com/juparave/TeloPromo/blob/179f26e6/app/lib/src/providers/dio_provider.dart)

## Recover an attendance command

| What happened | What the worker sees and what the app does |
|---|---|
| The worker left at 17:10 without sending an exit. Connectivity returns at 18:00. | Show the open shift and offer a correction for 17:10. Sending an exit now would record the later server time. |
| The worker sent an exit and the response was lost. | Show the submission as unresolved. Retain the encrypted original body, revision, idempotency key and session binding. Recover the receipt under the agreed server contract. |
| Another client changed the journey and the server returns 409. | Fetch the current journey, display the allowed actions and require a new deliberate choice. |
| The app restarts hours later with a pending command. | Restore it only for its bound identity. Resolve by receipt lookup or the server’s agreed bounded replay rule. An unreceived command replayed hours later could create a late punch. A changed journey alone cannot prove that this command succeeded. |

Two server decisions gate production capture. The reviewed handler stamps events as `WEB`, so agree trusted native provenance and regression-test existing web events. Settle receipt lookup or bounded replay (decision D12) before enabling recovery. Journey, own events, effective timeline and corrections were mounted at review time. Weekly decisions, device registration and session listing need their own contracts.

## Add permissions and diagnostics at the feature boundary

The reviewed attendance schema accepts omitted location or `NOT_REQUESTED`. The first release can run a whole shift with location disabled. If A07 introduces location, explain the employer policy at the action, share one foreground permission prompt, bound the fix timeout and distinguish denied, disabled and stale results. Preserve the original capture on retry. A map adds a separate widget lifecycle to test. TeloPromo’s regression involved a camera update after replacing the map controller. [Location service](https://github.com/juparave/TeloPromo/blob/179f26e6/app/lib/src/services/location_service.dart) · [Permission tests](https://github.com/juparave/TeloPromo/blob/179f26e6/app/test/services/location_service_permission_test.dart)

Render actionable Mexican Spanish messages. Route unexpected failures through one reporter and allowlist operational fields such as failure category and request ID for both events and breadcrumbs. Keep worker identity, coordinates, request bodies, credentials and raw exceptions out of user-facing diagnostics. Review telemetry redaction before adding crash reporting. Introduce push with device registration. [TeloPromo error handlers](https://github.com/juparave/TeloPromo/blob/179f26e6/app/lib/src/exceptions/error_handlers.dart) · [Expected-error tests](https://github.com/juparave/TeloPromo/blob/179f26e6/app/test/src/exceptions/error_logger_test.dart)

## Acceptance evidence by milestone

| Milestone | Demonstration |
|---|---|
| Foundation (F14/F15 → M01) | Freeze auth and error fixtures. Analyze, run tests, check generated sources if used, and build both platforms. Launch with a slow or unavailable API and retry startup. |
| Session (M02) | Expire two reads at once. Interrupt rotation, fail a vault write, restart the process and switch accounts during a response. Verify credential preservation on transient failure and private-state cleanup on sign-out. |
| Attendance (M03) | Start on the phone, resume on the web and finish the same shift. Race two starts and assert one committed event. Kill the app after dispatch and recover the original receipt. |
| History and corrections (M04) | Run both 17:10 exit cases above with location disabled. Inspect the reviewed correction on the timeline and confirm the lost-response case creates one event. |
| Later capabilities and distribution (M05–M06) | Exercise secure storage, weak signal and process death on real Android and iOS devices. Add weekly reviews and notifications as their server dependencies land. Distribute a signed test build independently of the web pilot. |

Use provider tests for deterministic races and integration tests for worker-visible outcomes. Jornaval’s web attendance and corrections specs supply the vocabulary for cross-platform parity. [TeloPromo reconnect tests](https://github.com/juparave/TeloPromo/blob/179f26e6/app/test/services/sync_queue_reconnect_test.dart) · [Integration suite](https://github.com/juparave/TeloPromo/tree/179f26e6/app/integration_test) · [Android signing](android.md) · [Distribution](publishing.md)
