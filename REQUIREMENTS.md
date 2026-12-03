# RSS Downloader Requirements

**Repository:** `riyazamra1/RSS-Downloader`
**Backend:** RSS Core (production API) with RAY worker for media processing
**Purpose:** Native RSS Downloader app for authorized social-media/direct-media downloads and lawful movie catalogue/source discovery.

This file is the current requirements source of truth. Requirements must reflect actual implementation status; do not mark a feature complete unless it has been tested end-to-end.

## Product and platform
- Preserve RSS Downloader's own UI, branding, navigation, and product scope.
- Deliver a native Android application and installable APK builds. Do not substitute a web app for the Android app.
- Connect to RSS Core for authentication, account entitlements, downloader APIs, and pricing.
- Keep API contracts consistent across Android, RSS Core, and RAY. Avoid hardcoded or invented response data.

## Core download workflow (highest priority)
1. User pastes or enters an HTTP(S) media URL; support automatic clipboard URL detection/paste when permitted by Android.
2. Analyze the URL through RSS Core/RAY and show the detected media title/thumbnail and actual available media options.
3. Display real format and quality choices supplied by the backend. Do not show selectable fake formats/qualities.
4. User selects an available option and presses Download.
5. Create a real backend download job; show accurate queued/processing/progress/completed/failed/cancelled states.
6. Poll the canonical RSS Core download-jobs endpoint and handle transient status errors without falsely failing the job.
7. Retrieve the completed file using the actual file-stream endpoint and save it to Android Downloads or the user's selected folder.
8. Show useful errors from the API/worker; no generic success toast before a job is actually created.

### Reliability and validation
- Resolve download 404s by tracing the complete Android → RSS Core → RAY → file-stream route.
- Confirm API paths, authorization headers, request payloads, response schemas, job IDs, MIME type, and filenames against backend code.
- Include duplicate prevention, cancellation where supported, and download history/job status.
- Test at least one authorized direct-media URL and one supported social-media URL through the full file-save flow before claiming the core workflow is fixed.
- Report build status separately from runtime/end-to-end verification.

## Movie catalogue
- Movie tabs must load real catalogue results and must not remain stuck on “Loading category…”.
- Search and catalogue tabs should have functional loading, empty, error, and result states.
- Movie cards/details may display real metadata (title, year, synopsis, poster, etc.).
- Metadata-only search is not a download source. Current RAY search implementation uses Wikipedia metadata and returns empty media options; therefore movie downloads are **not implemented** until an authorized media provider/source integration exists.
- Only provide download options from lawful, authorized sources (e.g. public-domain/open-license catalogues, provider-authorized links, or user-provided URLs). Never fabricate source URLs or enable unauthorized copyrighted movie downloads.
- A movie Download action must be disabled or clearly indicate source unavailable when no authorized media option is present.

## Account, registration, and verification
- Support RSS Core account registration and login using the shared RSS account standard.
- New email registration must not fail merely because email verification delivery is unavailable or the user has not verified yet.
- Permit the newly registered user to enter the app while displaying a clear “Email verification pending” notice and a route to resend verification.
- Verification status must be accurately reflected from RSS Core; do not falsely mark an account verified.
- Login and registration errors must expose actionable server responses rather than generic errors.
- Forgot-password flow must request and verify a real reset code via RSS Core/email service.

## Free and Premium
- Add a dedicated Free / Premium page in the app.
- Link pricing and entitlement data to RSS Core pricing; do not hardcode stale prices or bypass server-side entitlement checks.
- Premium purchase choices: **Yearly** and **One Time (lifetime)**.
- Clearly show the selected plan, pricing, benefits, and purchase/restore state based on RSS Core's actual supported purchase flow.
- Premium entitlements must be validated by RSS Core. UI selection alone must not unlock premium features.

## UI and navigation
- Download screen must include working URL input/paste, analyze action, available format/quality selectors, and Download action.
- Movie tabs, search, movie detail, Download History, Account, and Free/Premium navigation must be functional.
- Use proper loading, empty, success, and error states. No placeholder buttons or perpetual loading indicators.
- Preserve app settings and selected download destination as applicable.

## RSS Core / RAY integration
- RSS Core is the account, pricing, and API gateway source of truth.
- RAY handles media analysis, authorized download job processing, and completed-file streaming.
- Follow the canonical routes and contracts implemented by RSS Core; Android should not call undocumented/obsolete paths.
- Keep secrets and worker credentials out of the Android APK and public repository.
- Maintain backend authentication, URL validation, and safe filename/content handling.

## Build, test, release, and completion criteria
- Android CI must compile and package an APK successfully.
- Check relevant RSS Core/RAY deploy workflows when backend changes are required.
- Validate endpoint responses and real app behavior; APK build success alone is not proof of a working download.
- Release APK artifacts through GitHub Releases with a clear build identifier.
- Track known failures and unimplemented features explicitly.
- A feature may be called “fixed” only after its required real test passes. State precisely what was verified and what remains unverified.

## Current known implementation gaps (verified during repository review)
- Movie search currently returns Wikipedia metadata only, with empty `mediaOptions`; authorized downloadable movie-source integration is outstanding.
- The native download status polling path was updated to resolve job records via the canonical `/api/downloader/downloads` list endpoint (commit `e28a1fdfd3ef1734ce9355940ba3e89654e25a81`). End-to-end Android file-save verification is still required before declaring the download flow fully working.
