# MILICORP Link Privacy Policy

Last updated: 31 December 2026

## Who we are

MILICORP Link ("the app") is a free app for Windows and Linux made by MILICORP, a player organisation
in the game Star Citizen, for its members. MILICORP's Command staff are responsible for the app and
for the data described here. You can reach them in the MILICORP Discord server.

This policy covers the app, and your account on CIC, MILICORP's fleet board, which the app opens.
The MILICORP Discord bot has its own privacy policy.

## In short

- The app works on your own PC. It has no account of its own, no analytics, no tracking and no
  advertising.
- None of your readings leave your PC by default. You choose what to share, one thing at a time: with
  your fleet in an event on CIC, and with the rest of MILICORP on any day. A distress call goes out
  only when you press its button.
- The app does ask CIC for MILICORP's events, UEX for trade prices and GitHub for updates, whether
  or not you joined a fleet. "What leaves your PC, and when" says what each of them sees.
- We never sell your data, or share it with anyone outside MILICORP.

## What stays on your PC

The app reads the following on your PC and keeps it there, in the app's own folder. None of it is
sent to MILICORP or anyone else, except what you choose to share: "What leaves your PC, and when"
says what that can be.

- **Game readings:** your ship, on-foot and turret readings (such as hull, shields, fuel, health and
  oxygen), and in Star Citizen 5.0 your quantum travel, location, contract progress and CrimeStat.
  They come from the telemetry Star Citizen offers on your PC, which you turn on in the game's
  options.
- **Your game's telemetry passphrase:** read from the game's own settings files, or pasted by you.
  It is only ever given back to the game on your PC. From the same files Link reads whether you have
  the game's telemetry, and actions by apps, switched on.
- **Server list and encounters:** the last game servers (shards) you joined, your
  ships that were destroyed and those you destroyed, with the other player's in-game name, read from
  the game's own log file. Fights between other players aren't kept.
  Server addresses are never read out.
- **Early Warning's list of ships:** the kind of every ship that was met, the game's number for it,
  how often and when. No player's name is in it.
- **Your own data in the app:** settings, stats totals (with the aUEC you earned and spent), timers,
  your button deck, the keys of phones you have paired, the fleets you joined, with the name of the
  last event in each and your handle there, and the quantum destinations the app has learnt, with when
  you last landed at each. The power pip estimate is kept in memory only, while the app runs.
- **Your wallet and play log:** payments between you and other players with their in-game names, what
  you bought in shops, what each change of your balance was for, when you played, and the stations and
  towns you landed at with the times you came and left, read from the game's own log file and telemetry. If you import a file from VerseTracker, the same kinds of records
  in it are kept as well, and nothing else from it. The balance itself is kept in memory only. You can
  export these as files on your PC. On Windows the records are encrypted for your Windows account:
  another PC, or Windows set up afresh, can't open them, so export them before you change either.
- **Your contracts:** the contracts you accepted, were sent, completed or gave up, and
  those that failed or ran out of time, what they paid, the
  blueprints you received, and what you ticked in the lists, read from the game's own log file, or from
  a VerseTracker file you import. Contract titles can have names from the game in them. Only on your
  PC, and encrypted on Windows as the wallet is. The one exception is the title of the contract you
  track, if you choose to show it on the map.
- **Your trading:** the runs you track, what you bought and sold for them as the game's own log file
  says it, your trade ship and loop, and the last place you were at. If you used the Trade Terminal
  app, Link copies what that kept the first time it starts; runs can be imported from VerseTracker
  too. Only on your PC, except the trades you choose to share as prices.
- **Your UEX key, if you paste one:** in your desktop's keyring on Linux, and encrypted for your
  Windows account on Windows. It is only ever sent to UEX, and never shown again.
- **Your fleet key:** a key the app makes on your PC, to sign what it asks of CIC and to join fleet
  events. Its secret half never leaves your PC; CIC gets only the public half, to recognise you.
- **Sign-ins in the app's web views:** your sign-ins to CIC and Erkul are kept in the app's own
  browser storage on your PC, as a browser would keep them.

Your in-game name is kept with these records on your PC, to tell your sessions and money apart. Your
aUEC balance is never shared with a fleet.

Of what other members share, the app keeps only the org's prices, without names, until you untick
**Org prices**. Their ships, places and calls are in memory only.

## What leaves your PC, and when

- **Fleet events on CIC, only if you join one with a connection code.** In **Settings → Sharing**, you
  choose each reading the fleet may see, such as your ship, hull, shields and health; nothing is
  ticked at first. The app sends only the readings you ticked, and leaves out those that CIC says
  nobody needs. With a reading about yourself, such as health or oxygen, it also sends whether you're
  up, down or dead. If you also tick them, it shares your server (shard), your location, with whether
  that is an armistice zone, and your CrimeStat on the fleet's Live board.
  - **Who sees it:** the people in the event who may see your card. Your server, location and
    CrimeStat can also be seen by the event's admiral and CIC's admins. MILICORP's Discord bot can ask
    CIC how many in a fleet are up, down or offline, never who.
  - **How long:** CIC keeps it in memory only and never stores it. Your server, location and CrimeStat
    go within a minute of the app stopping sending. Your last other readings stay, marked as offline,
    until you leave the event, or until nobody is connected to it or has its Live board open.
  - **Broadcasts:** while you are in an event, the app also asks CIC for commander broadcasts, and
    sends the broadcasts you write if you lead. Those go to the units you write to, with your in-game
    handle. CIC keeps them in memory only, for 15 minutes.
- **Sharing with MILICORP on any day, only what you tick.** These are in **Settings → Sharing**, under
  "With the org, on any day". Each is off until you tick it, and works once you have joined a fleet
  from the app. What the app sends is signed with your fleet key, so CIC knows whose it is.
  - **Friendly ships:** the game's two numbers for each ship you fly or bring to your hangar and, when
    one is destroyed, whether that was in a fight. Members who tick this too get the numbers, never
    whose they are, and their Early Warning stays quiet about your ships. CIC keeps the numbers with
    your account, the public half of your fleet key and the day you last used the ship, until the ship
    is destroyed or 10 days after that day.
  - **Tell me when one is shot down near me** (a second tick under Friendly ships): your server and
    place. CIC compares them, to tell members when an org ship is destroyed where they are. It shows
    them to nobody and forgets them about a minute after the app last sent them.
  - **Org prices:** the goods, shop, price, amount and time of each trade you make from then on, and
    whether you bought or sold. Members who tick this too get the prices, never whose they are. CIC
    keeps them with your account and the public half of your fleet key, for 7 days at most.
  - **Members on the map:** for MILICORP's Star Map app. What you tick there goes to CIC: where you
    are, your jumps, what you're doing (also that you're down), your ship, the title of the contract
    you track, and your server. Every member who shares their own place sees it, with your in-game
    handle. CIC keeps it in memory only. It goes as soon as you hide or untick it, and within a minute
    if the app just stops.
  - **Danger alerts:** when Early Warning calls out an Idris, Polaris, Perseus, Kraken or Odin: the
    kind of ship, the game's number for it, your place and your server. Every member who shares their
    own place sees them, with your in-game handle, unless the ship is known to be the org's. CIC keeps
    them in memory only, for 2 hours. You can't take one back before that.
  - **Danger marks** you place in Star Map, only when you press its button, and only while **Members on
    the map** is on and you share your place: the kind of danger, the place you mark and your server.
    Every member who shares their own place sees them, with your in-game handle. Who presses "Still
    there" on a mark is named on it too, until somebody else does. CIC keeps a mark in memory only,
    until 2 hours after somebody last said it's there. You can remove your own in Star Map before that,
    while **Members on the map** is on.
- **When you untick one of these,** or choose **Share nothing**, CIC deletes what it has of yours from
  it, except danger alerts and danger marks. If CIC can't be reached just then, the app keeps asking until it has. If
  your account is linked to Discord, CIC also asks MILICORP's Discord bot about once a day whether
  you're still in the server. If you have left, it deletes all of this.
- **Distress call, only when you press the button:** your place and your server, also if you share
  nothing else. Every member who shares their own place sees them, with your in-game handle. Whoever
  answers that they're on the way is named on the call. It ends when you or somebody on the way ends
  it, when you die for good or leave the game, or when CIC hasn't heard from your app for 2 minutes.
  **Share nothing** doesn't end it. CIC keeps a call in memory only, and never for more than a day.
- **Look up:** if you choose it beside a player in Encounters, CIC gets that player's in-game name and
  asks MILICORP's Discord bot about them. The bot also gets your Discord ID, so it knows who asked.
- **Signing in to CIC:** the Fleet tab opens CIC, which signs you in with Discord (see "Your CIC
  account" below).
- **The events calendar:** when it starts, every five minutes and when you open the calendar (sooner
  again if CIC couldn't be reached), the app asks CIC for MILICORP's upcoming events, for the "Next
  event" pill and its calendar. The request is signed with your fleet key, the one that joins fleets,
  so CIC knows it's you without a password; it sends nothing else. CIC answers with each event's name,
  time, length and description, how many have signed up, and your own place if you're in. It doesn't
  say who else is in, except your pilot if you're the copilot of a fighter. The app keeps the answer
  in memory only. Most ops are made and signed up for in Discord, and their links in the calendar open
  the Discord event.

- **Trade prices:** while it runs, the app asks UEX (uexcorp.space) for its public prices every few
  minutes, and for the past prices of what you look at. UEX sees your internet address, the app's name
  and version, and which goods and shops were asked for; nothing about you, your runs or your game.
  With your own UEX key, UEX also sees whose key it is.
- **Updates of the app:** when it starts and every few hours, the app asks GitHub whether there is a
  newer version, and downloads it if you choose to. GitHub sees your internet address and the app's
  name and version, as with any download, and nothing about you or your game.

In the Erkul and fleet board views, a file you click to save goes to your Downloads folder; one that
the site tries to save by itself is stopped. The app downloads nothing else.

Like any web service, the servers that run CIC (at our hosting provider) keep routine technical logs
for a short time to run and protect the service, such as the IP address a request came from, the
number of an account that signs in, and a short form of your fleet key when your app joins a fleet.
We don't use them to track anyone.

## Your CIC account

CIC signs you in with Discord. It asks Discord for your Discord user ID, username and your roles in
the MILICORP server, to check you may use it. About you it keeps:

- your Discord ID, to find your account next time, a username made from your Discord one, the in-game
  handle you type the first time, and when and how the account was made;
- the public half of your fleet key, once you have joined a fleet from the app;
- your time zone and clock, if you set them;
- for each event you signed up for, in CIC or in Discord: your unit, seat and role, the Live board
  layout you saved, and a note if you took your name off or were removed. All of that goes 7 days
  after the event ends;
- if you stay signed in on a phone or tablet: the kind of device, when you signed in and when it was
  last used. The sign-in ends after 7 days, and CIC clears the entry some time after that.

An account made with Discord has no password. If Command staff set one up for you, CIC keeps it only in
a form that can't be turned back into it. For its admins CIC also keeps the secret of their
authenticator app.

CIC's admins can see your account. In an event, your unit, the event's leads and the units you lead
see your in-game handle, your place in it and whether you're connected. The event's admiral and CIC's
admins see everyone who signed up.

Your account stays until it is deleted. Ask Command staff in the MILICORP Discord server or, if it has
a password, delete it yourself on CIC's Account page. That also takes you out of every event, and the
ships and prices you shared go within the hour.

Whoever signs up for an op in Discord without a CIC account is kept with that op too, by Discord ID and
role, until 7 days after it ends. So if you delete your account, take your name off the op in Discord
as well.

## Things you choose to connect

- **Phone view:** if you turn it on and pair a phone, that phone can see your readings, stats and
  timers, your in-game name, the servers you joined, your encounters with the other players' names, and
  your trade runs with their profits. In an event it also sees commander broadcasts and the fleet
  members you can see. It can plan and track runs, and use your button deck. All of it goes over your
  own home network. Your aUEC balance and your UEX key are not sent to it. This never goes through
  MILICORP. That traffic isn't encrypted, so only use the phone view on a network you trust, such as
  your home Wi-Fi. You can unpair phones or turn the phone view off at any time.
- **Erkul:** the Erkul tab shows erkul.games, an independent ship-loadout site. Anything you do
  there, including signing in, is between you and Erkul, under its own privacy policy.
- **Discord:** signing in to CIC uses Discord, under Discord's own privacy policy.

## Why we use your data (UK and EU GDPR)

What you share, with a fleet or on any day, is shared because you chose to share it (your consent).
You can stop at any time by unticking it or choosing **Share nothing**. Danger alerts you already sent
run out within 2 hours, danger marks 2 hours after somebody last said they're there, and a distress call
is ended on its own card. Everything else is used only to
run the app and MILICORP's fleet tools for members (our legitimate interests).

## How long data is kept

- **On your PC:** until you clear it in the app (stats, timers, phones and scans each have their own
  control), or delete the MILICORP Link folders in `%APPDATA%` and `%LOCALAPPDATA%` (on
  Linux, `~/.config/milicorp-link`). Payments between you and other
  players, your shop list, your play log with the places you landed at, the trades read from the log, the server list with its
  encounters, the quantum destinations, and Early Warning's list of ships can't be cleared in the
  app, only by deleting those folders. When it updates itself, the app first copies its settings files,
  with your stats, timers and server list, into the same folder. That copy stays until the next update
  replaces it, also if you clear something in the app. A UEX key on Linux isn't in those folders: it is
  kept until you unlink it in the app.
- **Live fleet readings on CIC:** in memory only. Your server, location and CrimeStat for under a
  minute, your last other readings at most until everybody has left the event's fleet and Live board.
- **What you share on any day, on CIC:** ships until 10 days after you last used them, and prices until
  7 days after the trade, both on CIC's disk. In memory only: your place while you share it, danger
  alerts for 2 hours, danger marks until 2 hours after somebody last said they're there, and a distress
  call until it has ended.
- **Your CIC account:** until it is deleted, and what belongs to an event until 7 days after that ends.
- **Backups:** a backup of CIC can hold your account and events for longer. CIC's own backups leave out
  the ships and prices you share; a copy of the whole server has them until that copy is deleted.

## Keeping it safe

- The app's own pages are only reachable from your PC and need a secret that changes each launch.
- A phone can only pair by scanning the QR code on your PC, which works once and only for 5 minutes.
  Each paired phone is recognised by its own key and must pair again after a while.
- Everything the app sends to CIC is encrypted, and your fleet key proves that it comes from you.
- The app can't eject, self-destruct, unlock doors or send other risky commands to the game.

## Children

The app is for MILICORP members and isn't aimed at children. It collects no more about anyone than
is described here.

## Your rights

If you're in the UK or EU, you can ask for a copy of your data, its correction or its deletion, or
object to how it is used. Almost everything the app keeps is already on your own PC, under your
control. What you share on any day goes when you untick it, danger alerts within 2 hours. Danger marks
you remove yourself in Star Map; otherwise they go 2 hours after somebody last said they're there. For
your CIC account, ask Command staff in the MILICORP Discord server. You can also
complain to your data protection authority; in the UK, that's the Information Commissioner's Office
(ico.org.uk).

## Changes

If the app starts using data in a new way, we will update this policy and its date before that
version is released, and say so in the release notes.

## Contact

Questions about this policy or your data: Command staff, in the MILICORP Discord server.

MILICORP Link is fan-made and is not affiliated with or endorsed by Cloud Imperium Games. Star
Citizen is a registered trademark of Cloud Imperium Rights LLC.
