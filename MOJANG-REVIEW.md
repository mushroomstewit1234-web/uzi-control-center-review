# Uzi Control Center — Application review information

**Independent third-party application. Not approved by or affiliated with Minecraft, Mojang Studios or Microsoft.**

## Purpose and scope

Uzi Control Center is a locally hosted dashboard for managing Minecraft Java Edition sessions. It uses React, Node.js, Express, WebSockets, Mineflayer and the Microsoft Authentication Library. It is designed for the owner of the computer and explicitly authorized dashboard users.

It manages saved profiles, views session activity, connects eligible lightweight clients, launches existing Prism profiles, and provides a remote command console and owner-only live view with keyboard and mouse control for paired desktop instances. Each session uses the identity and permissions of its own Minecraft account. Closing a browser does not terminate a session on the host computer.

## Authentication and ownership

- The owner configures the application's own public Microsoft Entra application ID. There is no default or borrowed app ID.
- Microsoft sign-in uses the official personal-account authorization endpoint, the authorization code flow with PKCE, and an isolated loopback callback with a random state value. Sign-in, consent and any MFA are handled by Microsoft in the browser.
- Each new lightweight connection obtains a Minecraft Java access token via the official Microsoft/Xbox/Minecraft services. It verifies the Java profile name, profile UUID and a Minecraft entitlement through the official Minecraft services before opening a game connection. Failed or missing verification prevents a connection.
- The app never prompts users to enter their Microsoft password, MFA code, recovery information, access token, cookies or app secret. It holds Microsoft authentication and Minecraft game tokens in the session worker's memory only. It does not read launcher credentials, legacy session caches or alternative authentication services.
- Only the non-secret verified Java identity, configured application ID and verification timestamp are retained to establish ownership for desktop controls. A matching account must be verified within 24 hours. Unverified desktop telemetry may still be monitored or stopped. Launch, game input, command execution and resuming automation require verified ownership. Prism Launcher independently handles its own normal account authentication.
- Application ID configuration alone does not indicate Minecraft API approval. The application must receive Mojang approval before it can use the restricted API.

## Automation capabilities

The application's lightweight mode deliberately includes automated gameplay features. These must be reviewed as part of the application rather than described merely as account monitoring.

- AutoBuild reads uploaded Litematica schematics, scans loaded blocks, navigates, builds temporary scaffolds, places or corrects blocks, applies directional placement, waterlogs and configures supported redstone components. It can purchase or collect materials through server menu interfaces, sell empty buckets, restock food and totems, and optionally use server home commands.
- EasyPlace assists with block orientation by choosing a visible, orientation-compatible placement stance. It checks the actual view ray and will defer a placement if the desired orientation and visible face cannot be achieved together.
- AutoDig mines user-selected block types in a bounded area.
- AutoSell Stats sells selected inventory items, tracks confirmed in-game receipts, can respawn and optionally sends authorized in-game payments.
- Lightweight navigation can walk to specified coordinates and locate a partially built schematic. The lightweight viewer is view-only.
- A separate Uzi Client desktop integration exposes status, remote keyboard/mouse input, broadcast commands, session/window controls and pause/resume of externally installed automation. The companion can pause and resume the desktop AutoBuild and AutoDig modules; the desktop client also includes automatic cleanup, selling, directional placement and combat-related modules such as Aim Assist, Trigger Bot and Hitbox. These game modifications are available in the separate Uzi Client project and are outside this application's source distribution. Remote game input may interact with that separate client as it would with its desktop window. No approval for those modules is implied by this application request.

The owner must confirm that the selected server permits automation before lightweight jobs or navigation can run. Desktop automation resume requires a matching authorized server profile and ownership verification. The confirmation is an owner attestation, not an authoritative server permission check. Server administrators retain control over commands, restrictions and enforcement. The application provides emergency pause, explicit stop, bounded job settings and server response reporting. It pauses automated work on recognized server restrictions, bounds home confirmation retries and uses ordinary delays instead of artificial item-use recovery probes. It does not offer account theft, phishing, griefing, server crashing or enforcement bypass as features. Do not use automation where the server operator prohibits it. Mojang may require additional review of the capabilities above.

## Data handling and intellectual property

The dashboard listens on a loopback address by default. Access is restricted by local owner/friend authentication, session cookies, CSRF checks and explicit pairing with random per-session companion credentials. The owner controls access to live game previews. Game frames are streamed in memory, not saved. The project stores local account labels, verification records, server information, configuration, uploaded schematics, command history, events and job statistics. These can include personal information and should remain in the private data directory.

Removing a stopped lightweight profile removes its saved configuration, ownership record and schematic. Stopping its worker discards its in-memory authentication credentials. The application uses third-party libraries; it does not bundle a copy of Minecraft itself or distribute official, unofficial or third-party capes. It uses independent branding.

For source review, provide the project's source files and dependency manifest, this document and the README, excluding private data, logs, credentials, generated test artifacts, and uploaded user schematics. The dashboard's localhost address is not publicly accessible to a reviewer.

## Source review guide

The review includes the lightweight automation implementations, not only their descriptions. Start with these files.

| Area | Source |
| --- | --- |
| Application identity and Microsoft URL validation | `server/light/sign-in.mjs` |
| PKCE sign-in, isolated callback, Java entitlement check | `server/light/browser-auth.mjs` |
| Verified identity before server connection | `server/light/session.mjs` |
| Profile ownership records and owner-only job controls | `server/light/manager.mjs` |
| Desktop ownership checks and command permissions | `server/control-center.mjs` |
| AutoBuild and EasyPlace | `server/light/build-loop.mjs`, `server/light/jobs.mjs`, `server/light/target.mjs` |
| Walking, scaffolding and checkpoint recovery | `server/light/navigation.mjs`, `server/light/recovery.mjs` |
| Server purchases, inventory transfers and selling | `server/light/supplies.mjs`, `server/light/autosell.mjs` |
| Privacy and retention | [PRIVACY.md](PRIVACY.md) |

The application does not determine whether a server operator actually permits automation. Owner confirmation is an attestation. The 24-hour ownership record for desktop controls is a cached identity check, not a live check of the launcher's current session. The desktop companion is a separate installation. Its game modules are not modified by this review update and are not represented as approved. Lightweight automation remains included for review.

The latest local update rejects duplicate or contradictory OAuth callback parameters without consuming the pending approval. This is a security improvement, not an identified reason for Mojang's previous rejection. The rejection email did not identify a specific failing criterion. Review tests simulate authentication and server responses. They cannot establish production API allow-list approval or a successful live Microsoft sign-in.

## Resubmission form draft

**Application name**  
Uzi Control Center

**Associated website or domain**  
Use a real, reviewer-accessible URL for the clean source repository or documentation. If none exists, create or publish a reviewable repository or page first. Do not use a private localhost address as a publicly accessible source.

**Justification**  
Uzi Control Center is an independent local dashboard for Minecraft Java player sessions. We request access to the Java authentication, ownership and profile services to verify that the user owns Minecraft Java Edition and to connect each authorized lightweight client with its own Microsoft-authenticated account. The dashboard offers account/session management, monitoring, permitted commands, and optional automated gameplay tools including schematic building, directional placement, bounded digging, inventory selling and navigation. These features are detailed in the accompanying review documentation. Server operators must permit automation. The application uses its own application identity and official Microsoft browser sign-in, checks Java entitlements and identity before gameplay, and does not use offline authentication or borrowed IDs. The optional desktop companion connects to a separate modified Uzi Client with additional automation and combat-related features, disclosed in the review documentation. We understand that automation may need additional review.

**Additional information**  
Following the previous rejection, we removed the legacy authentication-cache fallback, added explicit entitlement and Java profile verification before connecting, restricted desktop gameplay controls to recently verified matching accounts, implemented session-only token storage, and added owner confirmation of server permission for automation. We changed the public branding to Uzi Control Center and disclose the complete automation and desktop integration capabilities. We are requesting review of our own registered application ID; no approval or official affiliation is claimed.

## References

- Minecraft Usage Guidelines: https://www.minecraft.net/en-us/usage-guidelines
- Minecraft EULA: https://www.minecraft.net/en-us/eula
- Microsoft authorization code flow: https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow
