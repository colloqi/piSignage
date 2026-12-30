# Release Notes for piSignage Server

This document covers releases for both server lines:

- **3.x.x** — legacy server
- **5.x.x** — modern rewrite (server2)

Most recent releases ship to both lines simultaneously and use a dual version notation (e.g. *"3.9.6/5.0.5 Server Release"*).

For player-side notes, see:
- [RELEASE NOTES - Player 5.x.x.md](<RELEASE NOTES - Player 5.x.x.md>) — Player2 (4.x.x and 5.x.x)
- [RELEASE NOTES - Player 3.x.x.md](<RELEASE NOTES - Player 3.x.x.md>) — Original Player (3.x.x and earlier)

---

#### 5.6.8   Server Release
1. Server credits: the server now keeps count of the credits an account has purchased, apart from the free signup and yearly credits
    - Credits bought, and credits added by piSignage support or by a reseller, count as purchased
    - Monthly charges use the free credits first; purchased credits are used only when the free ones are spent
    - The total credit balance and the monthly charges are unchanged
2. Resellers: only purchased credits can be added to a client account
    - The free signup and yearly credits stay with the reseller's own account
    - Credits taken back from a client return to the reseller as before
3. Monthly billing: a payment or credit change made at the moment an account is billed is always counted, and an account cannot be billed twice for the same month
4. Login: a sign-in request with a malformed email or password gets the usual sign-in error
5. Assets: a streaming link (`.tv`) that is not a YouTube address is now saved, without a thumbnail; before, it was not added
6. Playlists: a playlist can no longer be replaced or removed by an action on something else; updating is recommended for self-hosted servers
    - Renaming a playlist to the name of an existing playlist is refused
    - Uploading a file with the name of an existing playlist's file is refused
    - A notice name cannot start with `_`, and creating a notice with the name of an existing notice is refused
    - API: a playlist save whose `name` differs from the playlist in the URL is refused; use the rename call to rename a playlist
7. Resellers: a reseller account starts with a pool of player licenses for its clients, and gets one player license with every subscription it buys
    - An administrator can change a regular account into a reseller account
8. Self-hosted: the server can be installed with Docker
    - Three containers run with Docker Compose: the server, MongoDB and nginx as the single public port
    - The image is built on your own machine from the release files; see the "Docker install" section of the installation instructions
    - The release no longer installs development packages on the server

#### 5.6.7   Server Release
1. Security: stricter checks across the server; updating is recommended for self-hosted servers
    - File names in asset, playlist, link, custom template and download requests
    - Player serial numbers when a player registers or reports
    - Creating client and collaborator accounts under another account
    - Addresses the RSS feed service may fetch from
    - Pictures are checked by their content before a thumbnail is made, and uploaded SVG files are served with stricter browser restrictions (an SVG shown as a picture is unaffected)
    - A custom notice template may use only the fields and conditions of the default template
2. Login: one-time code emails are limited to one every 30 seconds and 10 an hour per account
    - A code already mailed keeps working during that time
    - Password reset emails are limited to one a minute and 3 an hour per account; a link already mailed keeps working
3. Signup: addresses at disposable mail domains are refused, also when signing up with Google or SAML
4. Weather: the weather service adds a 3-hour forecast for 5 days with the chance of rain or snow, for the App Store weather widgets
    - A request in another unit or language no longer gets a reply cached for a different one
5. Google Calendar: only the title, location, start and end time of an event are read into piSignage pages
6. Downloads: a new client account of a reseller, with no licenses yet, is no longer blocked on its first download
7. Raspberry Pi players: 5.6.5 is the player release for all screens
8. Self-hosted: the bundled New UI has the Update channel setting for Raspberry Pi screens (see 5.6.6)
9. Self-hosted: a server with a load balancer or CDN in front of nginx sets `TRUSTED_PROXY_HOPS=2` (the number of proxies in front of the server; default 1)
    - Without it, requests that are not signed in, such as weather and RSS from the players, are counted as coming from one address and can be refused
10. Self-hosted: the server creates a `_uploads` folder in the media folder at startup for files being uploaded
11. Stability: an incomplete message from a player, or a request that fails part-way, no longer disconnects other players from the server
    - The failing request gets an error reply and the failure is written to the server log

#### 5.6.6   Server Release
1. Raspberry Pi players: a test channel for player software updates
    - A screen can be set to the Test channel, to get new player releases before they are released to everyone
    - A screen on the Test channel installs a new test release by itself, usually within an hour, and restarts when it does
    - Test releases may be less stable: use the Test channel on screens that can be reached easily
    - Available for Raspberry Pi players on the current (Node 20) player build; all other screens stay on the Stable channel
    - The Update channel setting is in the screen's settings in the New UI on pisignage.com
    - Self-hosted: server side in this release; the setting comes with a later New UI release
    - Self-hosted: a test release is published from the server's own releases folder with a `package-p2-test.json` file next to `package-p2.json`
2. Player software updates: a player that was offline when a scheduled update ran is now updated when it is next online
    - Applies to accounts that have run a scheduled update; their players below that version are updated to it
    - Raspberry Pi players only; a player that does not take the update is asked again at most once a day
    - A scheduled update is not sent for a player release that is not in the server's releases folder
3. Playlists
    - Opening a playlist no longer removes a valid asset from it, and keeps the playlist's other details when an expired or deleted asset is removed
    - Saving a playlist keeps the groups it is visible in; a collaborator limited to certain groups can add or remove only those groups
4. Security: stricter checks on password reset and password change requests, on the groups a screen can be assigned to, and on zip files in a group export
5. Uploads no longer fail for accounts that have saved a Canvas brand kit
6. Interactive pages with a target group can be saved again
    - The page's QR code is removed from the group's screens when the page is deleted or moved to another group
7. Group export now unpacks zip assets as intended
8. Calendar and other Microsoft 365 and Google integrations identify themselves as `piSignage/1.0`
    - An Exchange Online organisation that allows applications by name adds `piSignage/*` to its list
9. Old web addresses such as `/players` and `/subscriptions` open the matching page of the New UI
10. Web players (PWA and preview) 5.6.6, Android player 5.6.5
11. Self-hosted: the upgrade script says when its package installation step is running (it prints nothing for several minutes), installs fewer packages, and stops with a clear message when files cannot be replaced or the package registry cannot be reached
    - Files in the install that belong to another user are found before the upgrade starts; volumes mounted inside the install and the players' synced folders are left alone

#### 5.6.5   Server Release
1. Google Drive: a connected Google account now gives piSignage access only to the files chosen for it, not to the whole Drive
    - Files are chosen in Google's own file picker, for assets that players download, for files synced to the asset library and for the App Store Drive app (up to 100 files in the app)
    - Google accounts connected earlier keep working as before; after such an account is reconnected, choose the files again in place of its folders. Until then the assets and the files on the players are kept, but are no longer updated
    - A chosen file that cannot be read for a while stays in the asset library and on the players; a file moved to the trash in Drive is removed
    - Reconnecting a Google account no longer removes Drive or Calendar access that the account already uses when a permission is left unticked; the account is left unchanged and the sign-in can be repeated
    - Server side in this release; choosing files needs a New UI release with the file picker
    - Self-hosted with its own Google client: add the `drive.file` scope, enable the Google Picker API and set `pickerApiKey` and `appId` under `apiKeys.googleDrive`
2. Canvas: designs made in the Canvas editor are stored on the server with the account, so they are available from any browser
    - Pictures used in a design count towards the account's storage
    - A brand kit of colours, fonts and a logo can be saved for the account
    - Server side in this release; the Canvas editor comes with the New UI
3. Self-hosted: the server can now be installed with Docker
    - The server and MongoDB run in separate containers, with a small nginx container in front so that everything is served on one port
    - The image is built on your own machine from the release zip; there is no image registry to connect to
    - Settings are a short `.env` file (the domain and a database password), and the install is `docker compose up -d --build`
    - The database, media, configuration and license are kept in folders next to the compose file; an upgrade is the new release zip and the same command
    - HTTPS is provided by your own reverse proxy or load balancer in front, which forwards to one port
    - A Docker install needs a license issued for the domain only, not for the machine; ask for one when you order or move to Docker
    - See "Docker install" in the installation instructions that come with the release
4. Self-hosted: installing or upgrading the server no longer installs development tools alongside it, so the install is smaller and faster

#### 5.6.4   Server Release
1. App Store apps with Google and Microsoft content (documents, folders, sheets, calendars, meeting rooms)
    - An app now holds a key for the one item it shows, instead of a link that covers the whole connected account
    - The content is shown only on the account's own players and in the editor of a signed-in user; a copy of the app's page opened anywhere else shows nothing
    - Apps saved earlier keep working; saving one again applies the protection
    - Disconnecting the Google or Microsoft account stops its apps from showing content
    - A deleted or trashed document or sheet is no longer shown from an earlier copy
2. Two-factor authentication: changing the method or the authenticator in the profile now takes effect only after the new code is entered, so the current setup keeps working until then; the new code must be entered within 30 minutes
3. Account deletion now also removes connected Google and Microsoft accounts, cloud folder syncs, App Store apps, interactive content, saved views and player locations
4. Audit log and server logs
    - Passwords, tokens and other credentials are now masked in the audit log wherever they appear in a request or response, including ones saved in settings (for example the player SSH password); the entry still shows that the setting was changed, by whom and when
    - Sign-in tokens and one-time codes are no longer written to the server logs
    - Self-hosted: a script, `redact-audit-logs.js`, masks the entries already stored; it shows a preview first and changes the entries when run with `--apply`
5. Collaborators: looking up usernames when adding a collaborator now needs a signed-in user
6. Microsoft 365: connecting an account now asks only for permission to read files; calendar and meeting-room permissions are asked for when those features are used, and the account shows which permissions it has
7. Upload: files can be uploaded and added to the asset library in one API request (`POST /api/files?postupload=1`)
8. Collaborators' uploads now follow the owner's asset storage setting
9. Deploy: players no longer request a custom layout file for playlists that do not use a custom layout
10. A player can now be registered up to 5 times before it is blocked (was 3)
11. Older UI: a "Switch to New UI" button in the top toolbar
12. Preview and web player: the slide countdown is shown, and the progress strip no longer covers the ticker
13. Terms of Service and Privacy Policy links point to the new pages at www.pisignage.com/legal
14. Server performance: fewer database reads each time a player reports in

#### 5.6.3   Server Release
1. Software update: an update is now sent only to players that can install it
    - Player2 releases after 5.5.4 need a player running Node 20; a player on the older Node 14 build is updated to 5.5.4, the last release for it, and stays there, instead of rebooting without installing a later release
    - A Player2 older than 5.4.0 on Debian 12 (Bookworm) or later is updated straight to the latest release; on an older OS it is first updated to 5.5.4, and updating it again afterwards reaches the latest release
    - When an update is not sent, the Software Update popup shows the reason
    - The update button is no longer shown for a Node 14 player that is already on 5.5.4
    - Self-hosted: keep the Player2 5.5.4 images in the releases folder, they are needed for the updates to 5.5.4 above
2. Disable touch: a new group setting, with a per-player override, makes players ignore touch and click input on the screen (mainly for Android players); available through the API in this release
3. Labels: a new account setting plays playlists and groups that have the same label as a player or its group as that player's additional playlists and groups; a label change takes effect on the next deploy. Off by default, available through the API in this release
4. Group deploy: a player's additional playlists and groups no longer affect what the other players of its group download and play
5. SAML: signing in with SAML now always starts from a signed-out session
6. API docs: the software update request, per-player settings overrides and the new settings are documented
7. Bundled: Player2 5.6.2 and 5.6.3 images

#### 5.6.2   Server Release
1. Player settings: resolution, orientation, dual screen mode, video player (with audio delay) and GPIO media control can now be set for a single player under Player Settings → Advanced. Each setting either follows the player's group or overrides it, and a change reaches a connected player straight away
2. Groups: select several groups in the group list to set sync playback, the TV on/off schedule, the daily reboot and the daily deploy time for all of them at once

#### 5.6.1   Server Release
1. Collaborators: owners can choose categories that are added automatically to every asset a collaborator creates
2. SAML: a changed SAML template can now be applied to existing collaborators that still use the previous template; collaborators with their own SAML settings are left unchanged
3. Self-hosted: a new option keeps the existing asset when a file with the same name is uploaded, and saves the new file with the uploader's name and the date added to its name; brand and welcome files are still replaced. Off by default
4. A newly deployed asset with a validity period now always reaches players with its dates
5. Google Calendar: connecting a Google account now asks only for permission to list calendars and read their events; accounts already connected keep working
6. Self-hosted: a server whose configuration leaves the API keys section empty no longer fails to start
7. Bundled: Player2 5.6.1 image

#### 5.6.0   Server Release
1. Groups can play in sync: with the new group setting, players with correct time show the same asset at the same moment
2. Week-of-month scheduling: a scheduled playlist can be limited to chosen weeks of the month (1st to 5th, or last), for example the 3rd Thursday or the last Friday; needs Player2 5.6.0, and older, Android and web players play on every matching weekday
3. Microsoft 365 and Google connections
    - Connect a Microsoft 365 (work, school or personal) or Google account once in Settings and use it in every integration; more than one account can be connected
    - Microsoft: Outlook calendar, OneDrive folders, Word, PowerPoint and Excel documents, meeting-room schedules, and live Excel data and PowerPoint in App Store apps
    - Google: Google Drive folders, Google Calendar, Google Sheets and Slides, and Google Slides in App Store apps
    - Find them under Assets → Connect an account
4. Calendar and meeting-room screens: Outlook and Google calendars and meeting-room panels (available / in use, next booking) can be added as assets and stay up to date on their own; the refresh interval can be set from 1 minute to 24 hours
5. Documents on screens: Word, PowerPoint, Excel, Google Slides and Google Sheets are shown one page at a time; a single document can be followed so the asset updates when the document changes
6. Cloud folders on screens
    - Sync a Google Drive or OneDrive folder into the asset library: the server checks it every 15 minutes, adds new and changed files as ordinary assets and removes files deleted from the folder; it works on every player, uses the account's storage, and never changes a playlist on its own, so new files are added to playlists when you choose
    - Only files the sync added are ever removed, and a sync that cannot read the folder reliably (lost access, an unusually large folder) makes no changes until it can
    - Advanced, Raspberry Pi players only: the player keeps its own copy of the folder, so new files appear on screen within about 15 minutes without a deploy and keep playing through an internet outage; the folder may use up to 80% of the player's storage
7. Power BI, cloud-folder and calendar links played by screens are now protected per report or per connected account, and screens of other accounts cannot use them; existing Power BI assets keep working, and saving one again applies the protection
8. Collaborators
    - Group rights (settings, default playlist, scheduled playlists, view only) and group access limits are now applied by the server to every group action, not only in the UI; a collaborator can always deploy a group they have access to
    - Owners can choose which of a collaborator's groups their uploads are assigned to
9. Sign-up protection: one-time sign-up codes are limited per email address, and reCAPTCHA gains a mode that blocks automated sign-ups while still letting through people whose browser could not run the captcha
10. YouTube: the YouTube Live app in the App Store shows a channel's current live stream, and YouTube videos inside App Store apps now play in playlist preview
11. Self-hosted
    - When more players report than the licence allows, the extra players are disabled (newest and unregistered first) instead of the whole server locking; a freed licence re-enables the oldest disabled player automatically
    - The browser (PWA) player can carry your own name, colours, icons and splash screen
    - An unlicensed server now shows the licence notice instead of an error page
12. Daily scheduled deploys are paused quietly for accounts whose subscription has expired and resume on renewal
13. Offline players again show when their last screenshot was taken
14. The hardware-mismatch email for players older than 5.5.0 now advises updating the player instead of a key reset those players cannot use
15. Security: API rate limits can no longer be bypassed by changing the letter case or adding a trailing slash to a URL
16. Bundled: Player2 5.6.0 image, refreshed PWA and preview players

#### 5.3.5   Server Release
1. Improved server performance on large installations
2. Disabled or deleted players now clear their local log files after upload instead of letting them grow
3. Event retention
    - Old events are now deleted in small paced batches with a time limit per run
    - Billing events (licence, credit, storage and download changes) are now kept for the life of the account and are never removed by the clean-up
    - Player connect/disconnect events, which make up most of the stored events and only feed the recent-uptime view, are now kept for 60 days; all other events keep the 400-day retention
4. Player connect/disconnect events and online/offline alerts
    - A disconnect is now recorded only when a player has been offline for five minutes or more, and at most one connect/disconnect pair is recorded per player every 15 minutes; brief network drops no longer clutter the events report, and a player that keeps dropping shows as one outage covering the unstable period
    - Accounts with two or fewer licences no longer record connect/disconnect events
    - Online/offline alert emails are sent at most once every 15 minutes per account and now cover every player reliably; a player that drops and returns within the same 15 minutes does not generate an email, and a "back online" email is sent only after an "offline" email for that player
5. Remote shell and playlist-change events
    - Remote shell is limited to 30 commands per five minutes per account; commands that need to run regularly should be scheduled on the player itself
    - An identical shell command sent repeatedly to the same player is logged once every 15 minutes, with a count of the repeats, so the events report stays readable
    - A playlist change is recorded when the playlist stays for at least five minutes, plus the final state of each hour; a repeated "change" to the playlist already playing is no longer recorded, and very rapid switching no longer floods the events report
6. Location TV on/off schedules: special days
    - An on/off row can now be limited to a date range, for holidays and special events: on a day that falls inside a dated row, the dated rows take over from the regular weekly schedule; on every other day they are ignored
    - A row can be marked "TV off all day" for its selected weekdays
    - The dates are sent to the player, which applies them by its own local calendar and clock each day, so a special day takes effect without a deploy on that day; deploy once after editing the schedule
    - A location's TV-off period now takes priority over a group playlist scheduled for the same time; previously the playlist could keep the TV on
7. Players and locations can carry map coordinates, shown on a map view in the new UI
8. Players with two wifi radios (onboard plus USB) no longer trigger a hardware-mismatch notice when the reported wifi address swaps between boots; the server accepts either address once it has seen both
9. USB export now includes a ready-to-import configuration file for player2, so an exported group can be loaded onto a player from USB without the player rebuilding its configuration; older players ignore the extra file
10. Saving purely visual preferences (column and view toggles on the playlists, screens, assets and groups pages) no longer triggers a redeploy of every group in the account
11. Collaborators: assigning a subset of groups or locations to another collaborator now stores exactly the requested subset
12. Licence release is limited to the account that owns the player, and releasing a player that never held a licence no longer creates a stray licence record
13. Self-hosted licence administration (issuer accounts only): issued licences can be archived, restored, or permanently deleted after archiving; an archived licence keeps working on the customer's server
14. Photos taken in portrait on phones and cameras now display upright; the image and its thumbnails follow the photo's orientation. Photos uploaded earlier that appear sideways need to be uploaded again
15. Bundled: Player2 5.5.4 images, PWA and preview player 5.5.3, refreshed classic UI

#### 5.3.4   Server Release
1. Email deliverability overhaul
    - Recipients who mark an email as spam, unsubscribe, or whose address no longer exists are automatically excluded from future notification emails
    - Every recurring notification email (welcome messages, reminders, status alerts) now carries a standard one-click unsubscribe; account-critical messages such as password resets, one-time codes and receipts are unaffected and always delivered
    - Outgoing email is categorised so any delivery problem can be traced to the exact type of message that caused it
    - Payment reminders arrive at most once per two weeks, even when the server is catching up after downtime
2. Sign-up protection
    - Closed a loophole that allowed automated (bot) sign-ups with unverified email addresses; every self-service sign-up now completes email verification, and SSO (SAML) sign-ups must supply a valid SSO configuration
    - Sign-up endpoints are rate-limited per network address, and reCAPTCHA v3 support has been added to the sign-up flow (enabled per server)
3. Power BI screens no longer depend on an external content network: the display library is served by the signage server itself, and if it still cannot be loaded the screen shows a clear message instead of going dark
4. Collaborators: restrictive rights (asset restriction, view-only groups and locations) can now be granted by non-owner collaborators under safe rules — tightening access is always allowed, loosening it only by someone who holds the broader access themselves
5. Self-hosted configuration: new options for the sign-up captcha and for receiving email delivery events; see the detailed notes in the server package for setup

#### 5.3.3   Server Release
1. Player enrollment security, continued from 5.3.2
    - The hardware check now correctly handles randomised network addresses and skips older players that cannot enrol, ending false-alarm emails; enrollment-capable players are verified from their first check-in
    - If a player's enrollment key no longer matches (typically after an SD card swap), the account owner is now notified by email with clear guidance, and support can reset the player's enrollment so it re-enrols automatically on its next check-in
    - Fixed a timing problem seen during the 5.5.3 player rollout: when a player reconnected several times in quick succession, it could be left holding a key the server had already replaced, and stayed offline until support intervened. Keys are now issued one at a time per player and are given time to settle before they can be replaced, and the mismatch email waits out that window so a self-correcting reconnection no longer raises an alert
2. Sign-in fixes for accounts migrated from the previous server: Google Authenticator codes are accepted with the same time tolerance as before, and usernames containing hyphens work again
3. Players no longer download or retain content past its validity period (with a grace margin so no screen goes blank across time zones)
4. Server stability on large installations
    - Fixed a memory leak in the handling of player connections: records for closed connections were not always released, so on a server with many thousands of players memory use grew over several days until the operating system intervened. This was behind the brief interruptions on pisignage.com earlier this month
    - A single server process running out of memory no longer restarts the entire server; it is restarted on its own while the rest keep serving players
    - After a restart, players are now spread evenly across the server's processes instead of concentrating on the first one available
5. Quieter and more accurate server logs: standing conditions — a player whose group has been deleted, or a long-running hardware-check notice — are now reported periodically rather than on every check-in, a request for a file that no longer exists returns a normal "not found" response instead of a server error, and several messages that reported failures inaccurately have been corrected
6. Self-hosted installation
    - New: install on RHEL and Oracle Linux 8/9, alongside the existing Debian/Ubuntu support
    - Installer fixes: newer-kernel compatibility (MongoDB 8.2), a single admin prompt, better error reporting, and memory defaults suited to typical self-hosted hardware
    - Memory limits are now applied per server process rather than inherited from the main process; see the comments in the bundled service file to raise them or to enable single-process recovery on newer systemd
7. Collaborators: saved rights templates can be applied when adding a collaborator, and a collaborator can no longer change their own rights
8. Accounts can be required to change their password after first sign-in (per-server setting)
9. New per-user UI defaults for screens, groups and assets views; bundled player releases updated to 5.5.3

#### 5.3.2   Server Release
1. Player enrollment security
    - Every player joining an account is now issued a unique enrollment key, the foundation for stronger player authentication; a matching player software update rolls out next, and existing players continue to work unchanged in the meantime
    - For enrollment-capable players, the server verifies the reported hardware details on every check-in; if a registered player's hardware appears to have changed, the account admin is notified by email. Randomised network addresses are recognised and do not raise false alarms, and older players that cannot enrol are not checked
2. Self-hosted licensing: admins can download a license file directly from the server instead of retrieving it from email
3. Self-hosted install: the offline install kit now includes all Ansible playbooks and the installation instructions, and the instructions are updated for the scripted install flow

#### 5.3.1   Server Release
1. Announcements: admins can broadcast a message to all users on the server; each user sees it until they dismiss it
2. Self-hosted installation made much easier
    - Guided installer scripts (machine details, license, one-command install) with a step-by-step installation guide
    - License tooling, Ansible playbooks, and the license public key are now bundled inside the release zip
    - Modernized TLS configuration (faster handshakes on Raspberry Pi and Android players) and Let's Encrypt certificate tooling
3. Payments: invoice payments are now recorded reliably after an API change; a backfill tool covers the affected window
4. Fixes: location settings and deletion are correctly scoped per account, location creation no longer produces duplicates, archived accounts no longer generate daily deploy errors, and background workers no longer flood the logs

#### 5.3.0   Server Release
1. Self-hosted licensing upgraded
    - New cryptographically signed license format (Ed25519) for self-hosted servers; existing licenses continue to work, with a smooth upgrade path
    - Automatic renewal reminder emails as license expiry approaches, and an admin overview of issued licenses
2. Self-hosted distribution: release bundles are smaller
3. Self-hosted servers now use the partner's own branding and support address in all customer-facing emails and messages
4. Android player: over-the-air update support for sideloaded (non-Play-Store) installations
5. v2 UI login fixes for deployments without per-account subdomains

#### 5.2.1   Server Release
1. Getting-started reminder: accounts that haven't registered a player within a week of signing up receive a friendly reminder email with a one-click link to their players page and step-by-step setup guidance
2. Collaborator permissions: a collaborator granting rights now gets the rights they are allowed to assign applied, instead of the whole request being rejected when it includes something beyond their own permissions
3. Playlist deploy fix: playlists using standard layouts no longer send an unnecessary template file to players
4. Renaming an account now updates its login-page image links automatically
5. Account settings now include purchased-license details for linked accounts

#### 5.2.0   Server Release
1. USB export of group assets
    - Export a group's deployed content (media, playlists, layouts) as a zip archive for offline loading onto players
    - Works on both filesystem and S3 storage accounts, with reliable progress reporting, automatic cleanup of old archives, and clean recovery from interrupted exports
2. Self-hosted release distribution
    - Self-hosted/white-label customers now download server releases directly from pisignage.com, authenticated with their white-label license — no more shared-drive links
    - Optional email notification to license holders when a new release is published
    - Example setup kit and deployment scripts included for new self-hosted installations
3. SAML/SSO improvements
    - Login failures now redirect to a proper error page instead of a blank response
    - More reliable user matching across identity providers (Entra ID, Okta, and others)
    - Restored compatibility with IdPs that sign only the SAML response (e.g. ADFS/Shibboleth) — the assertion-signing requirement introduced in 5.1.4 is relaxed; either a signed response or a signed assertion is accepted
    - SAML settings can now be viewed and updated from the UI
    - Accounts auto-created on first SSO login now land on the v2 UI when signing in from it
4. Forgot-password and change-password flows moved to the v2 UI
5. Reports fix: accounts with a large number of players (~120+) no longer hit a "Request-URI Too Large" error when generating reports
6. Billing accuracy: license usage counts stay correct at the license limit, and accounts at exactly zero balance are no longer blocked from deploying or configuring players
7. Reliability fixes from production: occasional worker crashes under concurrent downloads, statistics/reports aggregation errors, player check-in errors on multi-domain setups, playlist preview (custom layouts, portrait mode), plain HTML assets in layouts, contact-form ticket attribution, archived-account notices, and playlist deletion now correctly removing the playlist from associated assets
8. Clearer session-expiry messages, reduced log verbosity, early rejection of common vulnerability-scanner probes, and hardened login endpoints against malformed requests
9. v2 UI updated to build 1.0.8

#### 5.1.4   Server Release
1. Security-hardening release
    - Payment integrity: webhook signature verification and server-side order verification across Stripe, Razorpay, and PayPal
    - Stricter file-path validation and cross-account access checks on asset and player endpoints
    - SSO, signup, and collaborator-permission hardening
    - Abuse protection for the public RSS proxy
2. Collaborator rights templates
    - Save and reuse named permission presets when adding collaborators (up to 3 per account)

#### 5.1.3   Server Release
1. Access control: per-account ownership is now enforced consistently on all object endpoints (groups, labels, locations, players and player commands, appstore); admin and reseller cross-account access is preserved
2. Scheduled deploys now include notice images and custom-layout background images, matching manual deploys
3. Custom layout uploads automatically receive the player library, so playlist zones render inside the layout without manual editing
4. AppStore data is now included when an installation migrates between domains/servers
5. New public health endpoint (`/api/healthstatus`) for load-balancer and liveness checks
6. Improved multi-core worker scaling for larger servers

#### 5.1.2   Server Release
1. AppStore
    - Collaborator read/write permissions for AppStore access
    - Admin and reseller visibility across their client installations
2. Payments: PayPal capture made robust against non-standard buyer profile data, so a successful payment always 
      results in credits/licenses
3. SAML login on multi-domain deployments now redirects the user to the correct server automatically
4. New `defaultToV2` partner flag to land all visitors on the v2 UI without per-user opt-in
5. Stability: cluster process-communication hardening and a fix for first-time OTP login

#### 3.10.0/5.1.1   Server Release
1. AppStore
    - Unified backing store for v2 UI grid-builder layouts and reusable custom HTML widgets, listable together or filtered by type
    - Export app pages as HTML assets that drop straight into playlists; appstore and assets-list cards share the same thumbnail
2. Power BI — error visibility on integration failures
    - Every PBI HTTP failure path now logs the Microsoft response body (token fetch, refresh, embed) instead of swallowing it
    - On-screen error page renders a short stage + errorCode diagnostic (e.g. `GenerateToken · PowerBINotAuthorizedException`); existing tailored 403/404 copy unchanged
3. SAML — template-based collaborator provisioning
    - Parent accounts can stash a SAML config (`entryPoint`/`issuer`/`cert`) and invite collaborators onto it without the parent itself being on SAML; template fields validated together so partial saves can't be persisted
4. Collaborator invitations no longer rewrite the target user's `role` or `parentAccount` — the prior `strictCollaborators` side-effect that mutated an unrelated account's identity is removed; the invite itself is unaffected
5. Default landing flipped to v2 UI 
    - Anonymous visitors now land on `/v2/<path>` 
    - For logged-in traffic, beta opt-in changed from "user OR installation" to "user AND installation" — tenants that opted in on only one side must set the other to stay on v2; existing fully-opted-in tenants are unaffected
    - Partners can suppress v2 entirely via `partnerConfig.disableBetaUi`
   6. Android player 5.4.6 - Support Over the Air Updates(OTA) for devices that do not have access to Play Store
   
#### 3.9.9/5.1.0/5.0.9  Server Release
1. Power BI dual-mode integration
    - new **delegated-user** "Sign in with Microsoft" OAuth mode (user-owns-data, ~$10/mo licensing)   
       alongside the existing **service-principal** mode (app-owns-data, ~$750/mo+); shared multi-tenant Entra app for the OAuth flow
    - Optional **Row-Level Security** (username/roles)
    - Silent in-place token refresh in the player template a few minutes before expiry, with the 60-minute full-page reload kept only as a safety net
    - Secrets at rest: new AES-256-GCM `crypto-vault` for SP secret and OAuth tokens
    - Page selection: an admin can pin a report to a single page or rotate through a chosen subset of pages, instead of splitting a report into separate sub-reports
2. Android OTA update endpoint for the sideloaded APK channel 
3. Location update scoped to installation: `updateLocation` previously ran across all installations 
4. Schedule end date: default the hour to 24 (end of day) when no hour is present, instead of treating it as 0
5. Self-hosted server bundles with beta UI and preview support
6. Beta UI fixes mainly related to self-hosted, collaborators, anonymous logins

#### 3.9.8/5.0.8   Server Release
1. Player status change tracking
    - New `statusChangeTime` field on each player records when its state last meaningfully changed (connect/disconnect, CEC TV on/off, playlist on/off)
2. Beta UI (v2) for self-hosted and white-label
    - Beta UI redirect now works on non-piSignage partner deployments
    - Login/signup on host-mapped third-party domains correctly redirect to `/v2/` when the user has opted in
    - Fix: anonymous visitors on a host-mapped domain were landing on the marketing homepage instead of the app
3. v2ui frontend
    - Next.js and React major-version upgrade
    - Login/signup redirect fix, playlist-in-other-zones rendering fix, guard checks for missing settings

#### 3.9.7/5.0.7   Server Release
1. Reseller account management: 
    - server-enforced allocation of licenses, server credits, storage to child clients with adjustments against the reseller
    - clients are now created with zero initial licenses/storage/credits
    - Ability to hide subscription tab for the client
    - Reseller access from child account can be removed if needed
2. Collaborator deletion
   - when a parent removes a pure collaborator (not another user) the underlying user record (and associated data) is deleted 
3. Group/player listing fix
   - collaborator listings no longer fall back to "all groups" when the filter array contains no group entries
4. Playlist rename fix
   - writing the renamed playlist JSON now targets the original filename so renames don't leave orphaned files
5. Self-hosted Server 
   - Redirect unauthenticated requests to the configured home page
   - Beta UI integration for self-hosted instrallations
6. 4K video support: 
   - when `enable4kSupport` is on, transcoding is skipped for all formats (not just mp4/mkv); 
   - `enable4kSupport` is now propagated from the parent installation to collaborator sessions
7.  PWA 5.4.3 release: new offline fallback page, centered welcome screen layout, settings button fix
8.  Preview 5.4.3: matching offline page,aspect ratio preserve
   
#### 3.9.6/5.0.5 Server Release
1. SAML IdP-initiated SSO: extract Issuer from SAMLResponse when RelayState is missing, add idpCert for newer passport-saml
2. Delayed delete improvements: free up email and player cpuSerialNumber on soft-delete, hide deleted users from collaborator lists
3. Preview app: in-browser preview of playlists based on new PWA
4. Location-based access control for collaborators: assign specific locations to collaborators with view-only option
5. Turkish language support (tr_TR locale)
6. Lazy-load playlist thumbnails with infinite scroll for unassigned playlist items
7. Defer payment scripts (Razorpay/Stripe/PayPal) to subscriptions page instead of loading globally
8. Android/PWA Player2 updates: 
   - settings page fixes
   - missing webpage options
   - PWA release
   - settings button fix
   - YouTube/video autoplay fixes 
   - Welcome notice change
   - New PDF.js package
   - resolution watch removal
   - Fixed - Android disconnect issue occuring every 3 minutes
9. WebSocket connection stability fix (reverted aggressive timeout increase)
10. Player2 installation procedure documentation updates
11. Server2 specific
    - Exclude player images from bundle to reduce size
    - OpenAPI documentation: YAML specs for all major APIs (auth, assets, playlists, groups, players, locations, reports, settings, subscriptions, template designer)
    - autoIndex enabled for self-hosted deployments based on systemd service detection 
    - FFmpeg error fix in file processing
    - Webpack config updates for hosted server build
    - Ansible deployment improvements: SSL/Certbot playbook, git and acl package installation
    - Fix workers crashing due to null keyValue in locations controller

#### 3.9.5/5.0.3 Server Release    
     
1. SAML login improvements: Fixed issues with few of the providers    
   - identifier-based login for returning users  
   - issuer-based org lookups  
2. Video transcoding enhancements: H.264 level/bitrate checks, rounded FPS for Pi compatibility, improved FFmpeg parameters
3. 4K video support: optional per-user setting to skip transcoding for 4K mp4/mkv files
3. Login branding: custom logo, colors, and auth images per user on login/signup pages
4. Plus-addressing email validation (RFC 5233) for availability checks during signup
5. Soft-delete for user accounts with 7-day TTL before permanent removal
6. Strict collaborator enforcement: restrict collaborators to same email domain 
7. Self-remove as collaborator: users can remove themselves from accounts they collaborate on
8. Credit notes support in invoices: fetch and display Zoho credit notes alongside invoices
10. Google login and signup: email/username availability checks during OAuth signup flow
11. PowerBI report page navigation and scroll support with zod validation
12. PayPal API integration updates
13. Categories management: refactored rename/delete with installation filter support
14. Introducing Location rights for collaborators
14. PWA updates for player2
15. New website routing and homepage restructuring
16. Prev/next navigation implementation for New-UI
17. Player URL path normalization: fix double slashes in player URLs
18. Logout handling fixes: cookie clearing and crash prevention
19. 404 page added for unmatched routes

#### 3.9.4 Server Release

1. Add collaborator rights for collaborators, which can be used for adding/editing other collaborators. 
2. Email change in profile settings requires OTP verification during next login. 
3. Multiple rows of TV on/off support in the location tab. 
4. Change playlist name when the playlist file name is changed. 
5. Favicon change 
6. Fix for getting the playlist emoji and description (getPlaylist)
7. Changing the default group color for the new UI.

#### 3.9.0-3.9.3 Server Releases
1. Support for recent mongodb versions by replacing mongoose callback with promise 
2. Migration to ES6 and later node version support
3. Support for multiple region support and migration support for new server code implementation
4. Japanese Language addition
5. Ongoing feature additions/improvements and bug fixes

#### 3.8.0   Server Release
1. Fix for repeated downloads and deletes in group players when some of the players have additional groups or playlists

#### 3.7.1   Server Release
1. Avoid location verification and disable GMail support for white label customers
2. Add validity field for asset download list

#### 3.7.0   Server Release
1. Added support for SAML based SSO signup and login
2. Power BI reports support added - use PowerBI type asset link under add assets button
3. Fixed issues of empty login error message and other minor issues

#### 3.6.0   Server Release
1. Features added needed for upcoming New-UI and Interactive features

#### 3.5.0   Server Release
1. Security features added - **Please make sure you are able to access the email ID registered with your account, 
   otherwise write to support to update your email ID**

#### 3.4.1   Server
1. Added upload/download statistics 
2. Added number of players under Groups tab, total duration of playlist under playlists screen
3. Fixed issue with multiple playlist assignments under assets screen
4. Feature to add duration and modify option for multiple assets under playlists screen
5. Show players selected in Reports screen for reports
6. Added new feature to manage locations for players (for e.g. TV OFF/ON based on location)
7. UI improvements to show more info - player notes, creation date etc.

#### 3.4.0   Server 
1. Added Two Factor authentication with email OTP or Google Authenticator support
2. Rememeber me option while login
3. Ability to change email, username or password under profile settings page
4. Help while renewing subscription - minimum needed for next month and value for next 1 year
5. Ability to add invoice details during purchase
6. Avoid playlist corruption 

#### 3.3.1   Server 
1. Fix server crashes when playlist is corrupted
2. Package UI to speed up loading of server UI
3. Create billing entry for player disable/enable
4. Avoid playlist corruption while drag and drop 
5. Convert RazorPay to INR from USD

#### 3.3.0  Server Only
1. Use mangodb aggregator for report generation instead of deprecated mapReduce

#### 3.2.7   Server 
1.Avoid unnecessary downloads to player on player poweron
1. Including .htm extension for html files

#### 3.2.2 server-only release
1. Automatically adding duration and thumbnail for the YouTube links
2. Log of user activity available for last 7 days - see under settings tab, show log activity
3. Account getting locked after adding emergency playlist - fixed
4. Auto invoice generation for online payment

#### 3.2.1 server-only release
1. Asset or playlist renaming - update Groups and Playlists as needed
2. Asset or playlist deletion - update Groups and Playlists as needed
3. Group deletion - allow only when there are no players attached, update otherGroups assocaited with players
4. Group rename - update Player groups and otherGroups as needed
5. Update playlists during get operation for deleted and validity expiration of assets
6. Allow validity provisioning during upload of assets
7. Added emergency playlist and emergency message feature to deploy to all players across installation under Groups
8. Add validity to multiple assets at once
9. invert display option in player2 orientation

#### 3.2.0a server-only release
1. Dual display support UI under Group settings for player2 4.7.0 release onwards
2. Fixed issue of playlist search and categories bar missing
3. Increased limit of schedulable playlists to 150 (from 100)

---

*Note: Older server changes that were published jointly with player releases (e.g. "3.2.6 Server + Player release", "3.2.0", etc.) are kept alongside the player notes in [RELEASE NOTES - Player 3.x.x.md](<RELEASE NOTES - Player 3.x.x.md>).*
