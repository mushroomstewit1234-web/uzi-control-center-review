# Uzi Control Center

Uzi Control Center is an independent local management dashboard for Minecraft Java Edition. It connects existing authenticated Uzi Client sessions to a Node service and provides an Express API, a React and TypeScript interface, WebSocket updates, and persistent local session records.

**Unofficial third-party application. Not approved by or associated with Mojang Studios or Microsoft.** See [Application review information](MOJANG-REVIEW.md) and [Privacy information](PRIVACY.md).

## Review package

Download [Uzi-Control-Center-Review.zip](Uzi-Control-Center-Review.zip) and extract it to inspect or run the application. It includes the server and frontend source, dependency lockfile, launch scripts, tests and a SHA-256 source manifest. Read [MOJANG-REVIEW.md](MOJANG-REVIEW.md) for the authentication flow, full automation disclosure and source map, [PRIVACY.md](PRIVACY.md) for data handling, and [RESUBMISSION-REVIEW.md](RESUBMISSION-REVIEW.md) for changes and validation limits. Local test success does not establish live API approval.

The repository owner maintains this application. Public application questions can be raised through this repository's Issues. Do not post credentials, codes, pairing links or private account data.

## Start

1. From this folder run `npm install` and `npm run build` if the dependencies or web build are missing.
2. Double-click **Start Control Center.cmd** to start the local service and open [Uzi Control Center](http://localhost:3000). You can also use `npm start` to run it in the terminal.
3. On first launch, open `data/setup-code.txt` locally. Enter its one-time code, an owner username, and your chosen password in the browser. The server stores salted password hashes and private session data locally. Keep the data folder private.

The server listens on the local loopback interface. Closing the browser leaves the service and connected game sessions running.

## Lightweight Modules

Double-click **Open Lightweight Modules.cmd** in this folder. It opens [Lightweight Modules](http://localhost:3000/#/lightweight) and can restart a verified older Control Center service. If Windows cannot identify the old listener, restart Windows once and open the file again. No JAR installation is needed.

1. Sign in to Control Center as the owner. Enter a Java player name, server and port and select **Save account**. Close the desktop session for that player before connecting. Use servers that permit automation.
2. Click **Connect**. If sign-in is needed, Firefox opens Microsoft. Pick the account that owns the Java profile and review the request before selecting **Continue** or **Accept**. If Firefox fails to open, use **Reopen Firefox** or **Open Microsoft sign-in here** on this PC. Each new lightweight session requests Microsoft sign-in; browser cookies may allow you to select your account and consent quickly. Microsoft and Minecraft tokens are held in the worker memory and are discarded when it exits. Remove a stopped profile to delete its settings, verification record and uploaded plan.
3. Confirm that the server operator permits the selected automation. Select a player, choose a job, review the settings and click **Run job**. Each profile remembers its settings for each module. Connections start paused. Control Center never launches these profiles automatically.

### Microsoft browser approval

Connect uses [Microsoft desktop browser approval](https://learn.microsoft.com/entra/identity-platform/scenario-desktop-acquire-token-interactive). A configured, authorized application ID is mandatory. Legacy authentication caches are not read, and there is no fallback to another application identity or offline login. Every new session verifies the selected Java profile and a Minecraft entitlement directly with the official services before opening any game connection. Verification failures block connection.

1. If you already registered the rejected application, update its display name to Uzi Control Center and resubmit the same application ID with the updated review information. Otherwise open [App registrations](https://aka.ms/AppRegistrations) and sign in with an account allowed to register applications in your Microsoft Entra directory. Select **New registration**, enter **Uzi Control Center**, then select **Personal Microsoft accounts only**. See [Microsoft's registration guide](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app) if this option is unavailable.
2. Set the platform to **Mobile and desktop applications** and the redirect URI to **http://localhost**. Leave the port off. Select **Register**. You can also add the platform under **Authentication** after registration.
3. In **Overview**, copy the **Application (client) ID**. Paste only that public ID into `data/microsoft-client-id.txt`. Lightweight Only on port 3001 uses `data/standalone-light/microsoft-client-id.txt`. The environment variable `MCC_MICROSOFT_CLIENT_ID` takes precedence. No client secret is needed.
4. [Request Minecraft Java API review](https://aka.ms/mce-reviewappid) for this app if needed. The registration and permission to access the game services are separate. Describe your project accurately.
5. Select **Check application ID** in Lightweight Modules. This checks the local file format only. Choose the player, click **Connect**, then select the correct Microsoft account in Firefox. Review the consent request. Microsoft may still require a password or multi-factor authentication. After you return, wait for the selected Java profile to be verified. The ID applies to all profiles, with a separate in-memory authentication session for each connection. The application must be approved by Mojang before the Java API can be used. An application ID format check is not an approval check.

### Available jobs

| Job | Use |
| --- | --- |
| AutoBuild | Upload an unrotated .litematic up to 8 MB. Enter its world placement origin or centre it on your player. The builder applies region offsets. Review the estimated materials, starting height, restocking and recovery options below. |
| EasyPlace | Choose a block ID such as piston, its target XYZ and desired facing. AutoBuild uses the same placement routine by default. The server determines whether placement succeeds. |
| AutoDig | Set two opposite corners of a box containing at most 65,536 blocks and specify which block IDs may be mined. Supply suitable tools. |
| AutoSell Stats | List allowed item IDs. This can also run alongside another job. It expects a six-row /sell menu with five empty input rows, one green confirmation pane and a supported dollar receipt. It can sell existing stacks. |

Use **Pause** to interrupt a job. **Emergency stop** also pauses lightweight jobs. **Stop session** disconnects and releases memory. The PC and Control Center must stay on. Closing the browser is fine.

### Lightweight AutoBuild

If the controls are missing, stop active lightweight sessions and reopen the same launcher. Type Y if prompted to restart the service, then reconnect your profile.

1. With the profile connected and paused, enter the destination block at foot level under **Walk to coordinates**. You can paste all three numbers into one field. Click **Walk here** and wait for arrival. **Stop walking** cancels the trip. Walking leaves the saved origin unchanged and uses no mining, scaffolding or home commands.
2. For a new build, select **AutoBuild**, upload your file and click **Centre on player**. This centres the occupied X/Z area, aligns the lowest planned layer with your feet and clears the starting Y override. Review the preview and click **Save** or **Run job**.
3. For a partial build, keep the original placement origin if you know it. Otherwise stand near the existing work, connect and pause the profile, select the same file and click **Find existing build**. Check the detected origin and footprint, then select **Run job**. Detection clears the starting height and disables resume so the first run checks everything from the bottom. Matching blocks are skipped and nearby gaps with a reachable support face get priority.
4. Leave **Use EasyPlace in AutoBuild** checked to search for a visible, orientation-compatible placement stance for directional blocks. If a legal view of the correct face cannot be achieved, the job defers the placement or pauses. No separate EasyPlace job is needed.

Detection reads loaded blocks up to 48 blocks away on X and Z and 24 on Y. It uses solid materials and their arrangement, so a missing water source or an unconfigured repeater can still be repaired in the build pass. The scanner only searches for translations of unrotated files with up to 300,000 solid blocks. If several positions fit, walk toward a distinctive corner or machine and scan again. The scan itself never places blocks or buys materials.

Try a small schematic and a low purchase limit first. Reupload older plans to see the materials preview. Counts estimate the whole file, including water buckets for waterlogging. Scaffolds, existing construction and overlapping regions can affect actual quantities.

- **Restocking** uses inventory first. The default /shop setting spends in-game currency on matching listings. /orders opens Your Orders, chooses an existing order and collects delivered items from Collect Items. Inventory only disables purchasing. The limit counts requests per run, including food and replacement totems. Zero allows unlimited requests. Overpriced offers default to declined.
- **Full inventory** prevents another purchase. Empty buckets can be sold before a refill and at layer completion. To allow a spare stack to be sold for space, list the allowed block IDs. Use a compatible six-row /sell menu with one green pane in the bottom row. The separate AutoSell option can sell every eligible stack on its list.
- **Scaffolding** prefers walking, then bridges or builds up with the selected material. Supports stay in place. A blueprint position is reserved unless it calls for that same material. The four choices are packed ice, cobblestone, netherrack and dirt.
- **Layers** start at the bottom or your chosen world Y. The current-layer button copies the player's Y. Resume saves progress per profile and rechecks the saved layer when the file, origin, start height and dimension match. Turn it off to rescan from your chosen start. The builder prioritizes dry leaves that need water, adjusts repeaters, comparators and levers, finishes other waterlogging and water sources, then places lava. It rechecks loaded positions before advancing.
- **Home recovery** defaults to off. Use existing /home 1 for stuck recovery or choose to replace home 1 on each layer. Replacement sends /delhome 1 and /sethome 1 from a clear spot on that layer, waits at least one second between commands and retries missing confirmations. Optional lava collection needs a reachable source at /home 2 and a safe return at /home 1.

- **Repairs** require a pickaxe. Verify the origin before running. Lightweight AutoBuild can mine an incorrect block at a planned position even if someone else placed it. It checks the target again after equipping, confirms removal and places the planned material. Air gaps, protected storage and unsafe mining targets are left alone. To check earlier layers for mistakes, turn off Resume and select the desired starting height.
- **View live** opens an owner-only, first-person preview for a connected Lightweight profile. It draws the nearby loaded blocks and labels the block under the crosshair. The simplified cubes omit entities, detailed shapes, menus and animations. The viewer sends no keyboard or mouse commands. **Hide live view** stops requesting frames while the job continues.

These clients use Mineflayer for Java 1.21.11. They have a text console, inventory and status display. Fabric mods and custom block entity data are unsupported. Menu titles, server permissions, block placement rules and confirmation messages can differ by server. An ambiguous purchase, unsafe route, protected target or unsupported block state can pause the job for review. Check the status before resuming.

### Lightweight AutoSell Stats

Choose **AutoSell Stats** and list the item IDs to sell. Auto-respawn is on by default for this standalone job. Enable **Use /home 1 after respawning** only if you have a suitable home set. Pausing or using emergency stop cancels a pending return.

The combined panel and **Account breakdown** use confirmed sale and payment receipts across saved profiles, including offline ones. Net is sales minus outgoing payments. Totals start when tracking is installed. They exclude unrelated transactions and AutoBuild cleanup sales. They persist through restarts and are removed with the corresponding profile. Pickups, sell clicks and elapsed time apply to the current or most recent run in a connected session.

**Send automatic payments** is off by default. To use it, enter a player name and amount or paste `/pay ExamplePlayer 500k` into **Pay player**. Review the command and the 30–300 second interval before starting. The first payment waits one interval. Subsequent transfers can use existing in-game funds even without new sales. Only a matching server receipt counts. An unconfirmed or rejected transfer pauses the seller. Check your balance before restarting. Pause the job to change the destination or disable payments.

## Connect Uzi Client

1. Launch Minecraft through your normal authenticated launcher account with Uzi Client installed.
2. Open the click GUI, select **Host**, and click **Connect Account**.
3. Paste the generated pairing URL into your browser on the same computer. Sign in to Control Center if needed, review the instance, and choose **Yes** to connect it.
4. Repeat for your other authenticated Minecraft instances. Each connection is identified independently and has its own pairing and companion credentials.

Pairing links expire. Companion connections report live status, so the dashboard can distinguish a game that is running from a server-disconnected or stopped session.

## Accounts and sessions

Register existing Prism Launcher profiles in the **Accounts** section. In Lightweight Modules, create a profile with the same Java name and select **Verify ownership without joining a server**. The resulting verified profile UUID and timestamp allow desktop launch, resume, remote input and commands for up to 24 hours. Reverify after expiration or application ID changes. Prism itself authenticates the launched game using its normal sign-in; Control Center never reads Prism credentials. Unverified paired sessions can be monitored or stopped.

Opening Control Center lists saved accounts without starting Minecraft. Only the dashboard owner can choose **Launch on PC** → **Start game** or restart a running game. Restart requires an installed Prism profile. Each open game uses its own memory, even at the main menu.

Use **Instances** → **Stop** → **Stop instance** to exit a game and keep its profile and pairing. Wait for **Stopped** to confirm exit. **Disconnect** leaves the world, **Hide on PC** hides the window and **Emergency stop** pauses automation. All three leave Minecraft open. **Remove** deletes the dashboard link.

The default setting for **Keep running on close** is off. Existing profiles receive the workspace default once when they next connect with a visible window. You can then change it per game under **Instances**. If you enable it, closing the window while paired hides the game and keeps using RAM.

After verifying Java ownership, use **Command Console** to select an individual session or broadcast a command. Commands go through the authenticated Minecraft client. Delivery means the client submitted the command. Minecraft servers do not universally provide an execution acknowledgement. Explicit permission or rejection feedback is reported where available and silent results remain unconfirmed.

## Live game view

Install the live-view Uzi JAR in each Minecraft profile, restart the game, and join a world. Sign in as the dashboard owner and open **Instances**. The game appears inside the card automatically. Use **Hide on PC** to hide its desktop window. Use the expand button for browser fullscreen, the preview's X to stop watching, or **View in browser** to reopen the preview. Restoring the desktop window requires selecting **Restore PC window** and confirming **Open on PC**. If the server was already running during an update, restart it before using live view.

The preview shows the game and its HUD, including visible chat and menus. Only the owner can view it. Frames travel in memory and are not saved. A visible preview requests up to about six frames per second at up to 960 × 540. Scrolling it out of view or switching browser tabs suspends streaming. The console and automation buttons still work separately.

The game still runs on the PC. Turn on **Background** before using the window close button to keep the game running. Explicitly quitting Minecraft or shutting down the PC ends the session. If Control Center becomes unreachable, the client restores its window automatically.

### Keyboard and mouse

Verify Java ownership first, then open **Instances** as the owner. Join a world and click inside the picture when it says **Click to control**. Allow pointer lock if prompted. The first click captures the mouse. The indicator changes to **Controlling**. Only one viewer can control a given instance at a time.

| Input | Action |
| --- | --- |
| W A S D, Space | Move and jump |
| Left Shift, R | Sneak and sprint |
| Mouse, left / right / middle buttons | Aim, attack or mine, use or place, pick block |
| Wheel or 1–9 | Select a hotbar slot |
| E | Open or close inventory. The white dot shows the in-game pointer. |
| F, Q | Swap hands and drop |
| Tab, F5 | Player list and perspective |
| Right Shift, backquote | Open the Uzi menu and close in-game menus |
| Escape | Release the mouse and keyboard back to the browser |

Use **Command Console** for chat or commands. The browser sends game actions only. Desktop keys, clipboard content and arbitrary typed text are excluded. If AutoBuild or AutoDig is running, taking control pauses it. Use **Resume** when you are done. Moving away from the view, losing the connection or pressing **Emergency stop** releases control. Manual control requests up to 20 frames per second, subject to game performance.

## Trusted friends

Create separate friend logins in **Settings** while signed in as the owner. Only users with valid credentials can enter the dashboard. The owner can revoke friend logins.

The default service remains local at localhost. For access from another computer, configure a private, authenticated HTTPS reverse proxy on the same computer as the service and supply its exact HTTPS origin through `MCC_TRUSTED_ORIGIN`. Keep the backend loopback-only and keep port 3000 off the public internet. Forward the original HTTPS host, enable WebSocket upgrades, and send X-Forwarded-Proto as https. The proxy must not forward access to the companion endpoints; they are intended for the local game. A localhost URL by itself is accessible only to browsers on the hosting computer.

## Development

- `npm run build` compiles the frontend.
- `npm run typecheck` checks the frontend TypeScript.
- `npm test` runs the backend checks.
- `MCC_PORT` selects an alternate loopback port.
- `MCC_DATA_DIR` selects a separate local data directory (useful for tests).
- `logs/server.log` and `logs/server-error.log` contain the service output when launched through start.ps1.

The Uzi networking companion is integrated into the installed Fabric mod and uses the local service. It does not need an additional Minecraft account handshake or direct browser control of the game.
