# Privacy information

Uzi Control Center is independent of Mojang Studios and Microsoft. It runs on the owner's computer. This document describes the source distributed with this application.

Microsoft handles account passwords, consent and multi-factor authentication in its browser sign-in pages. Control Center receives an authorization code through a local callback and exchanges it through MSAL using PKCE. The session worker holds Microsoft, Xbox and Minecraft credentials in memory. Stopping the worker ends that memory session. The application does not read launcher credential stores. Operating-system crash dumps, swap and browser history are outside this application's retention controls.

Microsoft and Xbox services receive authentication requests. Minecraft services receive profile and entitlement requests. The chosen game server receives the player's authenticated connection, gameplay actions, chat and commands. These services have their own privacy policies. Each connection must use an account that owns Minecraft Java Edition.

The private data directory retains dashboard usernames, salted password hashes, dashboard sessions, pairing credentials in hashed form, account labels, Java names and UUIDs, ownership verification time and application ID, server addresses, uploaded schematics, progress, preferences, command and event history, and sale statistics. Command text and game previews may contain personal information. Do not publish this directory or logs. The dashboard's owner can view these records and authorize friend access. Desktop previews are owner-only and are not recorded by the application.

Removing a stopped lightweight profile deletes its saved profile, ownership record and uploaded plan. Historic dashboard events and command records may remain. To delete all locally retained application data, stop the service and remove its private data directory, including the standalone-light directory if used. Locally retained copies and backups must be removed separately. Disconnecting from a server does not delete stored dashboard history.

The listener binds to the loopback interface. Configuring an external proxy exposes the service beyond the local computer and requires appropriate owner-managed HTTPS and access controls. Keep the host account and local data private. Do not post account tokens, passwords, setup codes or pairing URLs in GitHub issues. Use the repository's maintainer contact for application questions, and disclose security details privately through a contact the maintainer provides.
