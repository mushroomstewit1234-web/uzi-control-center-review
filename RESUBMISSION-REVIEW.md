# Local resubmission review

The rejection email lists review criteria and does not name a specific failing feature. These changes do not establish approval.

The review checked the configured application identity, browser callback, entitlement check before game connection, desktop ownership gates, lightweight job permission confirmation, and disclosure documents. Existing code requires a configured app ID, uses Microsoft browser approval, checks Java identity and entitlements, keeps authentication tokens in worker memory, and prevents unverified gameplay controls. These were existing controls, not newly installed in this update.

The callback now rejects duplicate authorization codes, duplicate errors or client information, contradictory error/code parameters and empty responses. Invalid responses leave the legitimate approval pending. The regression test verifies that a valid response still completes afterward.

MOJANG-REVIEW.md now maps functionality to actual source files and explicitly documents the desktop companion, 24-hour ownership proof and limits of owner attestation. PRIVACY.md explains recipients, retention, deletion and local operating-system limits. Lightweight automation is included. No normal Uzi client JAR or module source was changed.

Validation passed 45 Node tests, TypeScript checking and the production frontend build. Authentication tests use simulated services. Actual Microsoft/Minecraft authorization and the application's allow-list status were not validated through a live login.

The source review repository is https://github.com/mushroomstewit1234-web/uzi-control-center-review. The current source package is Uzi-Control-Center-Review.zip. Extract it to inspect the files listed in MOJANG-REVIEW.md. SOURCE-MANIFEST.json records the SHA-256 of each packaged source file. The package excludes private data, logs, tokens, generated frontend assets, installed dependencies and normal Uzi Client JAR files. Repository publication and the local code checks do not constitute Mojang approval.
