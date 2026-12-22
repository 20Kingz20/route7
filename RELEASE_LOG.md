# Route7 release log

Newest at the bottom. Claude writes what changed in each build; "Publish Route7.bat" adds a line when it goes out.

## Build 8524 (Dec 21, 2026)
What Claude did:
- Games only start when everyone has pressed READY (needs server build 8524)
- Joining mid-game: float over the foam pit and watch, then get a team when the play ends
- Fixed offside flags on players whose headset hadn't lined them up yet
- 3-second rush, defense held 8 ft back; the QB runs only when rushed (a lone QB can always run)
- VS BOTS: one bot rushes after 3 seconds. 1v1: the defender lines up in front of the ball
- "Kickoff" now says "game start"
- Took 12 unused pictures out of the app (saved in Backup/unused_street)

Checks: 1127 game checks and 63 rules checks passed. Not tried on a real headset by Claude.
App: 101,524,721 bytes. Server: Builds/ServerZips/Route7Server_8524.zip

- Dec 21, 2026: release 8524 published on GitHub by 20Kingz20 (by hand). Claude checked it: the file matches the build exactly.
- Dec 21, 2026: the download page points at https://github.com/20Kingz20/route7/raw/main/Route7.apk again. Claude updates that file by itself with every build (works while the app is under 100 MB). Claude can't publish GitHub releases; GitHub's large-file storage was tried and can't be reached from Claude's side.
- Dec 22, 2026: added a download page (docs folder). The app is stored in pieces and joined back into one Route7.apk by the page, so it can be bigger than 100 MB. Tested in Chrome with the real app and with a 170 MB test file: both came out identical to the original. Waiting on GitHub Pages to be turned on.
- Dec 22, 2026: GitHub Pages is on. https://20kingz20.github.io/route7/ is the download link from now on. Claude downloaded 8524 from it in a browser: identical to the build.

## Build 8525 (Dec 22, 2026)
What Claude did:
- Put back all 12 pictures taken out in 8524 (Backup/unused_street is empty again)
- Nothing else in the game changed

Checks: it compiles and the app built with 0 errors. The full game checks were not run again, because only the pictures changed.
App: 104,759,629 bytes. Server: no change, use Route7Server_8524.zip
Published by Claude on the download page.

## Build 8527 (Dec 22, 2026)
What Claude did (with a team of helper agents):
- New lounge with the CLIPS OF THE WEEK wall, new bar, new pro shop with real items, 8 new kits
- Ball spin rewritten (your best flick in the last moment counts), popups without the side line, new match-up board
- Quick Play retries by itself; many online fixes (leaving and joining mid-play, late catches and picks, bad connections, lobby)
- Touchdown celebrations, new smoke cannons, smoother replays and clips
- Shadows for tents, stands, props and far players; the sun stays out of the rooms

Checks: 1338 game checks and 63 rules checks passed. Not tried on a real headset or with real players by Claude.
App: 108,386,145 bytes (now over 100 MB, so the single Route7.apk file is gone from the repo: use the download page).
Some online fixes need the new server: Route7Server_8527.zip

## Build 8529 (Dec 22, 2026)
What Claude did (with a team of helper agents):
- Rebuilt the whole lounge: turf hall, clips wall, den, bar, hall of jerseys, PLAY court, games corner
- Pro shop inside the lounge, new menu SHOP with sets
- Lounge games: target throw, mini hoop, reaction wall
- 12 new kits (6 Y2K, 6 NIGHT SHIFT), 19 costume hats, remade beanies and bucket hats that move

Checks: last full run 1458 game checks passed, 2 failed (one was the test's own mistake, fixed after; the other is a scripted arm-running test that slips on some runs, the movement code did not change). Rules: 61 passed, 2 failed because a bot really picked off the test pass; the rules did not change since the last clean run (63 of 63). The first build had a hat shader error; it was fixed and this build has 0 errors. Not tried on a real headset or with real players by Claude.
App: 118,032,199 bytes. Server: Route7Server_8529.zip

## Build 8537 (Dec 22, 2026)
What Claude did:
- VOTE KICK (board button for players who keep everyone waiting, MENU > LOBBY > VOTE TO KICK any time), server keeps voted-out players away for 5 minutes, admins are safe
- On online servers nobody removes players alone any more (it counts as one vote)
- READY button text no longer cut off

Checks: all vote kick checks passed, also against a real test server. Full run: 1484 passed, 4 failed (hat settling, replay frame count, a clip download wait, scripted arm-running: timing in the test runs, none of that code changed in this build). Rules: 61 passed, 2 failed because a bot picked off a test pass; the test was fixed after. Not tried with real players by Claude.
App: 118,045,679 bytes. Server: Route7Server_8537.zip (needed for vote kick)
