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
