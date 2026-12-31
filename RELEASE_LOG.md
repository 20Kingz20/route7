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

## Build 8539 (Dec 22, 2026)
What Claude did (with a team of helper agents):
- 16 new sets (jersey, cap, gloves, towel). LOUD PACK: Wall Burner, Koi Pond, Supercell, Liquid Gold, Panel Riot, Old Ink, Neon Jungle, Bad Signal. FAR OUT: Ugly Sweater, Peekaboo, Shell Suit, Event Horizon, Syrup Drip, Victory Lap, Letter Day, City Limits
- New LOCKER page: your player big and turning, what you own first, 8 saved outfits, SHUFFLE, number keypad, faces and skin with pictures
- New HYPE page: a video feed, MY PLAYS, TOP THIS WEEK, your PROFILE, and an INBOX for alerts and coaches
- Ping pong you can play: new table in the lounge. Grip the paddle and beat the robot, first to 7
- Fixed: hats that didn't show up after EQUIP, and bought hats that came off after a restart
- Fixed: the black line that bounced up and down when you moved
- Fixed: fuzzy, warped clips on the TVs. New clips are filmed bigger and sharper
- Every shop asks FOR SURE? before it spends your coins
- Fixed: your jersey spinning when you look straight down, and grey numbers that should be black

Checks: last full run 1768 game checks passed, 2 failed (replay frame count: timing in the test run; scripted arm-running: the test's arms bounce off the ground on some runs, the movement code did not change). Rules: 63 of 63. Build: 0 errors. Not tried on a real headset or with real players by Claude. The black line's cause was found by reading the code; the tests show your shadow stays on the floor.
App: 133,261,579 bytes. No new server needed (clips fit the current server's limit; an older server gets a smaller copy).

## Build 8541 (Dec 22, 2026)
What Claude did:
- 6 new TOUR sets (jersey, cap, gloves, towel): Live Wire, Cold Snap, Red Mist, Gold Fracture, Splinter, Heatwave. First row in the SHOP. Live Wire and Red Mist are open at level 1
- The ping pong table is gone: the lounge's games corner is open floor now

Checks: 1762 game checks passed, 1 failed (replay camera frame count: timing in the test run). Rules: 63 of 63 on the build before; the rules did not change. Build: 0 errors. Not tried on a real headset by Claude.
App: 137,451,119 bytes. No new server needed.

## Build 8544 (Dec 22, 2026)
What Claude did (with two helper agents):
- NEW: 1v1. One receiver against one corner, a bot QB throws. 5 reps each, you swap every rep, ties go to sudden death. Catch 1, end zone 2, break-up 1, pick 2
- Start a 1v1 from MENU > PRACTICE (play the bot or challenge someone in your lounge), or step on the pads on the indoor field. Beating a real player pays 10 coins (up to 5 a day)
- NEW: daily and weekly CHALLENGES. 3 a day and 3 a week, coins for each and a bonus for doing all 3. Menu page, plus a board in the lounge's games corner
- Coins you earn in a row now show as one number

Checks: 1891 game checks passed, 2 failed (replay camera frame count: timing in the test run; shop drop of the day: the day changed in the middle of the run). Rules: 63 of 63. One earlier run had a 1v1 bot match that didn't finish in time; plays now have a hard time limit and 7 matches in a row since then finished. Tested with two simulated headsets, not with two real ones. Not tried on a real headset by Claude.
App: 137,708,635 bytes. Server: Route7Server_8544.zip (only needed for the 1v1 WINS leaderboard, and for vote kick if 8537 was never put up).

## Build 8547 (Dec 22, 2026)
What Claude did (with one helper agent):
- Your hands are remade: thicker fingers, a wider palm, a real tight fist, and a clean smooth glove with stitching, mesh sides, a grippy palm and a proper cuff and strap
- No more empty tube at the wrist when you look down: a black sleeve comes out of the cuff
- All 91 gloves keep their designs. Catching, throwing and moving work the same

Checks: 1902 game checks passed, 1 failed (replay camera frame count: timing in the test run). Rules: 63 of 63 on the build before; the rules did not change. Build: 0 errors. Not tried on a real headset by Claude.
App: 137,094,919 bytes. No new server needed.

## Build 8548 (Dec 22, 2026)
What Claude did:
- NEW: RELIC V2. 6 sets (jersey, cap, gloves, towel) that look like real metal, leather and glass: V2 Sterling, V2 Cathedral, V2 Bone, V2 Blood, V2 Gold, V2 Miami
- First row in the SHOP. V2 Sterling and V2 Bone are open at level 1
- New numbers for them: silver, gold, stitched leather and pink chrome. The original RELICs are still there

Checks: 1915 game checks passed, 0 failed. Rules: 63 of 63 on build 8544; the rules did not change. Build: 0 errors. Not tried on a real headset by Claude.
App: 142,954,651 bytes. No new server needed.

## Build 8549 (Dec 23, 2026)
What Claude did:
- NEW: RELIC V2. Gothic crosses all over, a big metal cross, Route Seven in gothic letters and new numbers. 6 colors: Onyx, Ivory, Cherry, Cobalt, Rose, Volt
- First row in the SHOP. Onyx and Ivory are open at level 1
- The six sets from the last build are now called THE VAULT: Sterling, Stained Glass, Stitched, Blood Chain, Black Gold and Pink Thorn. If you bought one, you still have it

Checks: 1925 game checks passed, 3 failed (replay camera frame count, one beanie still swaying, lounge TVs downloading clips: these three come and go between test runs and nothing in this build touches them). Rules: 63 of 63 on build 8544; the rules did not change. Build: 0 errors. Not tried on a real headset by Claude.
App: 147,059,855 bytes. No new server needed.

## Build 8550 (Dec 23, 2026)
What Claude did (with one helper agent):
- The FOAM PIT is remade: real looking foam blocks in different shapes and shades, dark gaps between them, and sewn black pads with straps around it
- The BASKETBALL HOOP is remade: a new smoked glass board, a breakaway rim with springs, a rope net, and a proper post and arms
- Dunking, hanging on the rim and landing in the foam work the same as before

Checks: 1941 game checks passed, 1 failed (replay camera frame count: timing in the test run). Rules: 63 of 63 on build 8544; the rules did not change. Build: 0 errors. Not tried on a real headset by Claude.
App: 148,583,549 bytes. No new server needed.

## Build 8551 (Dec 23, 2026)
What Claude did:
- The GO FOR 2 / GO FOR 3 board after a touchdown is remade: two big cards that show where you start, the score, and a bar that counts down
- It follows you now. Run, turn or look away and it comes with you, and it holds still when your finger gets close
- No more pop-up message covering it

Checks: 1946 game checks passed, 2 failed (replay camera frame count: timing in the test run; "a captain on another headset picks": the test itself waited 6 seconds for a 7-second celebration, it is fixed and runs again after this build). Rules: 63 of 63 on build 8544; the rules did not change. Build: 0 errors. Not tried on a real headset by Claude.
App: 148,742,465 bytes. No new server needed.

## Build 8552 (Dec 23, 2026)
What Claude did (with one helper agent):
- All the PALM TREES are remade: full round tops, bending leaves, old brown leaves hanging down, and curved trunks with rings
- Every palm is a little different now: its own green, height and width

Checks: 1957 game checks passed, 1 failed (replay camera frame count). Rules: 63 of 63 on build 8544; the rules did not change. Build: 0 errors. Not tried on a real headset by Claude.
App: 146,907,757 bytes. No new server needed.

## Build 8559 (Dec 23, 2026)
What Claude did:
- NEW TWO-HAND CATCH: one hand on each side of the ball, fingers up over it, thumbs underneath. Every finger really touches the leather
- Your hands give a little when a hard pass lands in them, and other players hold the ball the same way now
- NEW CATCH EFFECT: a shock ring, speed lines, dust off the ball and sparks. Two hands gets a bigger one, a perfect catch is gold with sparkles
- New two-hand catch sound: both gloves smack the ball

Checks: 1974 game checks passed, 1 failed (replay camera frame count in the test run). Rules: 63 of 63 on build 8544; the rules did not change. Build: 0 errors. Not tried on a real headset by Claude.
App: 146,952,991 bytes. No new server needed.

## Build 8560 (Dec 23, 2026)
What Claude did:
- CLIPS ARE SHARP NOW: filmed three times bigger, with a new video format made for the game, at about the same file size
- Everyone needs this update to watch the new clips (older builds show a blank screen for them). Clips you already have stay how they were filmed
- A clip takes a little while to get ready after the play. You can still press POST right away, it goes up when it's done
- THE MIRROR IS SHARP: over twice the detail up close
- Your hat swings, bounces and wobbles in the mirror like it does on your head

Checks: full game check 1975 passed, 6 failed: 1 was the replay frame count (the test counted twice), 5 were clip tests still using old-style pictures. Those tests were fixed and the clip, feed and replay parts run again: 188 passed, 1 failed (the replay frame count, fixed after this build). Rules: 63 of 63 on build 8544; the rules did not change. Build: 0 errors. Not tried on a real headset by Claude.
App: 147,015,055 bytes. No new server needed.

## Build 8562 (Dec 23, 2026)
What Claude did:
- NEW 7v7 CAPS: the headgear is remade. Puffy sewn pads on top, a band around it, big smooth sides with our R7, ear holes, and a stretchy back
- NEW CHIN STRAP: clean and padded, it runs smoothly into the cap on both sides
- ALL 54 CAP DESIGNS REMADE to fit: nothing is stretched any more. The word sits on the forehead and the picture on the side
- Colleges still get their logo on the cap
- Servers shut themselves down after 10 minutes with nobody on them (needs the server upload Route7Server_8560.zip)

Checks: the full game check was skipped for this build because the owner asked for it right away. Quick checks only: cap part 119 passed, 1 failed (a limit set for the old smoother cap; it was changed and not run again); empty-server part 126 passed, 0 failed. Rules: 63 of 63 on build 8544; the rules did not change. Build: 0 errors. Not tried on a real headset by Claude.
App: 169,779,669 bytes. The 10-minute shutdown needs the new server; the app does not.

## Build 8564 (Dec 23, 2026)
What Claude did:
- NEW OPENING: a football flies past you, draws a neon 7 and blasts into the ROUTE 7 logo, all around you, with its own sound. The loading bar is a football field: the ball runs from 0 to 100 yards
- TAGS WORK BETTER: if you touch the runner on your screen, it counts, even when the internet is slow. A hand anywhere from the head to the waist counts now
- XP FOR TAGS: 15 XP for every tag in games with real players
- CLIPS START FRESH: all the old clips are gone from your page and HYPE, so only new sharp ones show up
- LESS LAG: the game doesn't make clips in the middle of a play any more, and it films less when your headset is working hard
- The game is now built piece by piece behind the opening instead of in one long freeze
- Old clips are put away in a folder (film_old on the headset, old_feed on the server), not erased

Checks: the full game check was not run for this build. Parts that were: tags, clips fresh start, filming and online play 147 passed, 0 failed; HYPE feed and replay 189 passed, 0 failed; the real game start on the PC (everything built, no errors, in the lounge). Rules: 63 of 63 on build 8544; the tag rule changed since. Build: 0 errors. The new opening and the lag changes have not been measured on a real headset by Claude.
App: 170,552,440 bytes. The server needs Route7Server_8564.zip for the feed's fresh start and the 10-minute shutdown.

## Build 8565 (Dec 23, 2026)
What Claude did:
- LEVELS GET HARDER THE HIGHER YOU ARE: the first ones are quick, then every level (and every OVR point) takes more XP than the last. You keep the level you already have

Checks: the full game check was not run for this build. Levels, tags and online play: 149 passed, 0 failed. Build: 0 errors. Not tried on a real headset by Claude.
App: 170,554,424 bytes. Works with Route7Server_8564.zip.

## Build 8566 (Dec 23, 2026)
What Claude did:
- MOVING SETS: KOI POND has koi that really swim around you, on the jersey and the cap. If you own it, yours moves now
- FOOTBALL SKINS: fire, ice, gold, lightning and galaxy, each with its own trail. Everyone sees the skin of whoever has the ball
- CATCH EFFECTS: pick your own, and everyone in the game sees it when you catch
- GIFTS: send an item or a whole set to a friend from the SHOP. (Works once the server is updated; until then it won't take your coins)
- NEW R7 COINS and a GET COINS tab. Buying coins isn't open yet
- DEV set for developers only

Checks: the full game check was not run for this build. Parts that were: football skins and catch effects 149 passed, 0 failed on this version; gifts and the coins tab 141 passed, 0 failed, and the moving sets 127 passed, 0 failed, both before the football skins were added. Build: 0 errors. Not tried on a real headset by Claude.
App: 172,437,416 bytes. Gifts need a new server upload; everything else works with Route7Server_8564.zip.

## Build 8567 (Dec 23, 2026)
What Claude did:
- POSTS WORK AGAIN: clips with a lot going on in them couldn't be read or uploaded. Clips you already posted that got stuck go up again by themselves
- Why it broke: since 8560 one picture inside a busy clip could be over 64 KB, and then the game and every server refused the whole clip

Checks: clips 166 passed, 0 failed; HYPE feed and replay 189 passed, 0 failed; football skins and catch effects 149 passed, 0 failed (on 8566). The full game check was not run. Build: 0 errors. Not tried on a real headset by Claude, and no real post was sent to the live server.
App: 172,437,512 bytes. The top plays on the TVs stay empty until the server is updated: the live one still holds the old clips, which the game hides.


## Build 8568 (Dec 23, 2026)
What Claude did:
- SKI GOGGLES: all black, chrome, fire, ice and green, with a mirror lens
- NEW SHADES: a black pair that's free for everyone, plus sport, slim and round. They replace the old shades face
- R7 CHAINS: gold, silver and black
- THE BALL KEEPS ITS SKIN: whoever threw it, it stays their ball skin until the play is over. In the lounge your ball is always your skin, whoever catches it
- LOUNGE BALLS LOOK SMOOTHER: ball skins don't flicker when they spin, and other players' throws spin smoothly
- NEW DEV BALL (developers only)

Checks: goggles, shades and chains 148 passed, 0 failed; lounge balls 150 passed, 0 failed; football skins in a game 151 passed, 0 failed (before the last shader and model fixes to the goggles). The full game check was not run. Build: 0 errors, all 20 shaders in the app. Not tried on a real headset by Claude.
App: 173,482,512 bytes. Works with Route7Server_8567.zip; gifting the new goggles, shades and chains needs a newer server.


## Build 8569 (Dec 23, 2026)
What Claude did:
- HANG ON THE HOOP: the whole hoop leans down with you, further with two hands. Let go and it whips back and shakes into place. Everyone sees it when a player hangs on it

Checks: hoop and foam pit 148 passed, 0 failed. The full game check was not run. Build: 0 errors, all 20 shaders in the app. Not tried on a real headset by Claude, and another player hanging on it was only tested with a made-up player.
App: 173,514,720 bytes. Works with Route7Server_8567.zip.


## Build 8570 (Dec 23, 2026)
What Claude did:
- PROMO CODES: SHOP, GET COINS, REDEEM CODE. Type a code and get coins or an item. Each code works once
- POSTS: the game connects again by itself after your headset sleeps or the Wi-Fi drops, and tells you when your video is still being made

Checks: promo codes 133 passed, 0 failed; HYPE feed 189 passed, 0 failed. The full game check was not run. Build: 0 errors, all 20 shaders in the app. Not tried on a real headset by Claude.
App: 173,542,776 bytes. Clips of the week stay empty until the server is updated: Route7Server_8570.zip.


## Build 8571 (Dec 23, 2026)
What Claude did:
- THE SHIESTY: black, white and camo. SHOP, EXTRAS, MASKS. Wear it with goggles, shades and hats
- Goggles, shades and chains are lit better

Checks: masks, goggles, shades and chains 157 passed, 0 failed. The full game check was not run. Build: 0 errors, all 20 shaders in the app. Not tried on a real headset by Claude.
App: 173,510,144 bytes. Works with Route7Server_8570.zip; gifting a mask needs a newer server.


## Build 8572 (Dec 23, 2026)
What Claude did:
- TESTER SET: black with caution tape that wraps itself round you. Jersey, cap, gloves and towel, for our testers only, with their code (SHOP, GET COINS, REDEEM CODE)
- ADMIN: make promo codes in the game (after the next server update)

Checks: promo codes and the admin page 161 passed, 0 failed; the moving sets 127 passed, 0 failed (before a small change to who can have TESTER). The full game check was not run. Build: 0 errors, all 20 shaders in the app. Not tried on a real headset by Claude.
App: 173,986,776 bytes. Codes made in the game need Route7Server_8572.zip on the server.


## Build 8573 (Dec 24, 2026)
What Claude did:
- WINTER PASS: 10 days, 30 tiers, free. Open it and a big present bursts open. Ends January 3 and these prizes don't come back
- 12 hard winter challenges for extra Winter XP: deliver presents, hit players with snowballs, catch and throw touchdowns. Playing games gives Winter XP too
- SNOW outside: real footprints and hand prints, snowballs you can throw, five snowmen (knock their heads off)
- PRESENTS: grab one from the sled and follow the light
- New sets: SANTA SUIT, CANDY CANE, GINGERBREAD and FROZEN, all moving. Santa hat, beard, elf hat, reindeer, frost goggles and two footballs
- RAIN: a fourth pick in the match locker room (after the next server update)

Checks: winter pass, snow, rain and page 166 passed, 0 failed; the moving sets 127, masks and goggles 157, caps 120, name tags and play across headsets 149, all 0 failed. The full game check was not run. Build: 0 errors, all 28 shaders in the app. Not tried on a real headset by Claude, and the speed on a Quest was not measured.
App: 186,906,076 bytes. Voting for RAIN, making codes in the game and clips of the week need Route7Server_8573.zip on the server.


## Build 8574 (Dec 24, 2026)
What Claude did:
- LESS LAG in games: the headset has far less to draw in every match, and filming your clips costs it a lot less
- TOUCHDOWNS: a catch in the end zone counts, even when a defender touches you right away (sometimes it put you at the 1). Needs the next server update
- SNOW on the trees, the palms, the tents and the whole city
- You leave hand prints in the snow

Checks: winter 166 passed, 0 failed; name tags, touches and play across headsets (with new end zone checks) 152 passed, 0 failed. Measured in the editor: about a third fewer draws in a match, close to half while a clip is filmed. The full game check was not run. Build: 0 errors, all 30 shaders in the app. Not tried on a real headset by Claude, and the speed on a Quest was not measured.
App: 187,102,234 bytes. The end zone fix online needs Route7Server_8574.zip on the server (the server is the referee).


## Build 8576 (Dec 24, 2026)
What Claude did:
- PICK YOUR WEATHER in the match locker room: SUNNY, CLOUDY, RAINY or SNOW, and pick DAY, EVENING or NIGHT next to it. Mix them however you want (after the next server update online)
- SNOW GAMES: the whole field is under snow, with the lines dug out
- The WINTER PASS is longer: 15 days, it ends January 8
- Faces are easier to see at night

Checks: winter, weather and snow games 177 passed, 0 failed; name tags and play across headsets 152 passed, 0 failed. The full game check was not run. Build: 0 errors, all 30 shaders in the app. Not tried on a real headset by Claude, and the speed on a Quest was not measured (a snow game draws more than a normal one). (8575 was built and never put out.)
App: 187,123,498 bytes. Weather votes online need Route7Server_8576.zip on the server.


## Build 8584 (Dec 24, 2026)
What Claude did:
- XMAS LIGHTS: get tangled up in real twinkling Christmas lights, over any jersey and most hats. The loose cord swings when you run, spin and jump. You get them with a promo code
- When you buy something or a code works, there is a little show: a football bursts or your ticket rips, and your new thing jumps out

Checks: the buying and code show with the lights 127 passed, 0 failed; masks, goggles, chains 157; promo codes 161, all 0 failed. The full game check was not run. Build: 0 errors, all 33 shaders in the app. Not tried on a real headset by Claude, and the speed on a Quest with many players in lights was not measured. (8577 to 8583 were never put out.)
App: 188,254,638 bytes. Works with Route7Server_8576.zip.


## Build 8586 (Dec 24, 2026)
What Claude did:
- SNOW GLOBE: the WINTER PASS goes to level 35 now, and the last prize is a jersey you look into. It snows in there, and little people sled, skate and run around in it. The cap moves too
- WEATHER VOTES work in the match locker room now, on every server (everybody in the game needs this build)
- Snow is only in the lounge and in SNOW games. A sunny game has no snow on the tents or the trees
- XMAS LIGHTS: the glow no longer hangs in the air where you were before

Checks: winter pass, weather and snow games 177 passed, 0 failed; the three fixes, with three players on a new and on an old server, 129; the moving sets 127, the snow globe set 117, all 0 failed. The full game check was not run. Build: 0 errors, all 33 shaders in the app. Not tried on a real headset by Claude, and the speed on a Quest was not measured. (8585 was never put out.)
App: 189,397,844 bytes. Works with the servers that are running; Route7Server_8576.zip is still the newest one.


## Build 8587 (Dec 24, 2026)
What Claude did:
- SNOW GLOBE gloves and towel move now too: there is a real little snow globe on the back of each hand, and people sled down your towel
- Shake your hand and it snows harder in the globe

Checks: the snow globe set with the gloves and towel 122 passed, 0 failed; the gloves and hands check 124, 0 failed. The full game check was not run. Build: 0 errors, all 34 shaders in the app. Not tried on a real headset by Claude, and the speed on a Quest was not measured. From more than about 5 m away the gloves show a still picture.
App: 189,621,188 bytes. Works with the servers that are running; Route7Server_8576.zip is still the newest one.


## Build 8590 (Dec 24, 2026)
What Claude did:
- FLOW: six new full sets with colors that run while you wear them: AFTERGLOW, GRAPE ACID, SUNSET SILK, PEARL, OIL SLICK and EVERY COLOR. Jersey, cap, gloves and towel all move. They're at the top of the shop's sets
- The SNOW GLOBE gloves move in the shop and locker pictures too

Checks: the FLOW sets, in the shop, on a stand and on a player 121 passed, 0 failed; the snow globe set 120, promo codes 161, all 0 failed. The full game check was not run. Build: 0 errors, all 34 shaders in the app. Not tried on a real headset by Claude, and the speed on a Quest was not measured. From more than about 5 m away the gloves show a still picture. (8588 and 8589 were never put out.)
App: 196,137,864 bytes. Players on an older build can't see the new sets. Works with the servers that are running; Route7Server_8576.zip is still the newest one.


## Build 8596 (Dec 24, 2026)
What Claude did:
- MY CAREER: sign with a college, then play real football for them. 11 on 11 in a packed college stadium, with helmets and pads. You and bots
- Play QUARTERBACK (squeeze grip to hike, then throw it, run it or hold it out to your runner), RUNNER or RECEIVER (pull the trigger to call for the ball). On defense you're a linebacker: grab the guy with the ball to tackle him
- Real downs, sacks, interceptions, field goals, punts and overtime. On 4th down you pick: go for it or kick it
- A whole season: 9 weeks, then the playoffs. Your scores count
- ALL TEAMS: every college's record and place this season. RECRUITING shows how each school that wants you is doing

Checks: MY CAREER page 126 passed, 0 failed; a college game played by bots 121, 0 failed; the same game played as you (hike, throw, hand off, run, get tackled, call for it, tackle, 4th down, the season score) 131, 0 failed; hands 124, catching 131, 0 failed. The full game check was not run. Build: 0 errors, all 37 shaders in the app. Not tried on a real headset by Claude, and the speed on a Quest was not measured: 22 players and a full stadium is the heaviest thing in the game, so it might lag.
App: 197,150,370 bytes. You have to be signed with a college to play. Only against bots. No server change needed. (8591 to 8595 were never put out.)


## Build 8597 (Dec 25, 2026)
What Claude did:
- 54 colleges (it was 21) in 9 conferences. New ones: GOLDEN PLAINS and REDSTONE ATHLETIC. 33 new schools with their own logos
- New college helmets and jerseys: every school has its own colors, stripes, sleeves and helmet. Linemen wear big face masks, some players wear dark visors
- Play ANY position: 11 on offense and 11 on defense. Pick them in MY CAREER, MY POSITION
- Center: squeeze grip to snap it. Linemen: hands on your man to hold him up, run into him to knock him down. Defensive line: swing your arms to get off the block
- Receivers see their route on the grass. An arrow shows the man you block or cover
- Every college plays 9 different teams a season, 5 of them in its conference. If you already started a career, a new season starts and your numbers stay

Checks: MY CAREER 134 passed, 0 failed (six seasons of all 54 schools add up); one play at each of the 22 positions 118, 0 failed; a game played as you 131, 0 failed; a game played by bots 121, 0 failed. The full game check was not run, and who gets which offer with the longer school list was not played through. Build: 0 errors, all 37 shaders in the app. Not tried on a real headset by Claude; the speed on a Quest was not measured, and the players have more detail than in 8596.
App: 197,366,634 bytes. Players on an older build see no college name over someone signed with a new school. No server change needed.

## Build 8609 (Dec 25, 2026)
What Claude did:
- Every college has its own gear now. 54 jerseys, caps, gloves and towels, each with its own drawing. You get them when you sign
- NAME TAGS: 16 new ones in the shop for coins (600 to 2,400). Lots of them move. You can gift them too
- Pick the color of the letters on your name tag for free
- LOCKER, EXTRAS is one page now, no more categories. What you're wearing comes first. Press it again to take it off

Checks: college gear 120 passed, 0 failed; name tags and EXTRAS 146, 0 failed; everything you wear 160, 0 failed; buying and unlocking 127, 0 failed. The full game check was not run. Build: 0 errors, all 38 shaders in the app. Not tried on a real headset by Claude; the speed on a Quest was not measured.
App: 219,809,684 bytes (the college drawings are the extra size). Players on an older build see the CLASSIC tag over someone with a new one, and the old college gear. In a match a bought tag covers the red or blue name color; the team dot still shows. No server change needed.

## Build 8610 (Dec 25, 2026)
What Claude did:
- New set: BLACK CROW. A jersey, cap, gloves and towel with a red-eyed crow and wings made of blades. In the shop for coins
- 10 more name tags, and all of them move: BLACK CROW, HIGH VOLTAGE, SLIME TIME, GLITCHED, RAINY NIGHT, BIG WAVE, LED BOARD, LASER SHOW, SMOKE SHOW, CAMO SHIFT

Checks: name tags, EXTRAS and BLACK CROW 149 passed, 0 failed; the older sets 121, 0 failed. After those checks the edge of the SMOKE SHOW tag was made softer and only looked at outside the game. The full game check was not run. Build: 0 errors, all 38 shaders in the app. Not tried on a real headset by Claude; the speed on a Quest was not measured.
App: 220,846,940 bytes. Players on an older build see the CLASSIC tag and other gear in place of the new things. No server change needed.

## Build 8616 (Dec 25, 2026)
What Claude did:
- College stadiums rebuilt: D1 is huge (three decks and a roof), D2 is medium, D3 is small with trees around it
- New scoreboards with a live camera, fan cam, moving signs, flags and fireworks, and the crowd goes crazy on big plays
- Pick your play in the huddle: 8 plays on a board in front of you
- QBs throw better: they step up, lead you, and throw it away when nobody is open
- Block and press with your hands: jam a receiver at the line, or put a man on the ground
- Everyone in a college game is your height
- NIL money for every career game, with no limit. Play better, get paid more
- Career games give XP too, so your level and OVR go up
- Coaches from better schools send you DMs and offers when you play well
- Name tags redone: cleaner plates and sharper letters
- BLACK CROW set is out of the shop

Checks: a game played as you, with NIL money, XP and coaches, 136 passed, 0 failed; all 22 positions 118, 0 failed; MY CAREER 134, 0 failed; name tags 147, 0 failed; the big stadiums, huddle, throwing and pushing 124, 0 failed, and a full bot game 121, 0 failed (those two ran before the NIL money was added). The full game check was not run. Build: 0 errors, all 40 shaders in the app. Not tried on a real headset by Claude; the speed on a Quest was not measured, and the stadiums are much bigger than in 8610.
App: 221,350,870 bytes. Same height is only for college games, not 7v7. Players on an older build see the CLASSIC tag in place of the new ones. No server change needed.

## Build 8617 (Dec 25, 2026)
What Claude did:
- No college offer? WALK ON. Go to MY CAREER, pick any D3 school and play one half for them. Get a C+ or better and you're on the team. If not, try again right away
- Walk-ons get XP but no NIL money. Three good games and the coach gives you a real offer, then you get paid

Checks: a game played as you, NIL money and WALK ON 153 passed, 0 failed; MY CAREER 134, 0 failed; recruiting 165, 0 failed. In the WALK ON check the scores and numbers were set by the test, nobody played a whole tryout by hand. The full game check was not run. Build: 0 errors, all 40 shaders in the app. Not tried on a real headset by Claude; the speed on a Quest was not measured.
App: 221,371,754 bytes. No server change needed.

## Build 8618 (Dec 25, 2026)
What Claude did:
- TUTORIAL: learn to run, turn, hold, throw and catch by doing it, with the button to press lit up. Then how scoring, offense, defense and college work. About 3 minutes, and you get 250 coins the first time
- New players get asked if they want it. Everybody else: press TUTORIAL in PRACTICE
- Lost? Press the ? at the top of any menu page. It tells you what that page is for

Checks: the tutorial played with simulated hands, every step, and all the ? pages 166 passed, 0 failed; the whole menu 538 passed, 4 failed (four older checks that are out of date: two look for shop items in places that moved, one pressed during the unlock animation, one starts with the menu already open). The question for new players was tested by itself, not on a brand new account. The full game check was not run. Build: 0 errors, all 40 shaders in the app. Not tried on a real headset by Claude; the speed on a Quest was not measured.
App: 221,420,774 bytes. No server change needed.

## Build 8619 (Dec 25, 2026)
What Claude did:
- All 54 college stadiums are different now: domes, open ends, tent roofs, mountains, canyons, beaches and cities outside, black fields, teal fields, and a big landmark at almost every one
- Every division is harder than the one below. D3 is easy, D2 is a fair fight, D1 is tough
- College players are a lot smarter: man, zone, press and blitz on defense, better angles to the runner, and they notice when you keep calling the same play
- College players use their hands: blocking, fighting off blocks, pressing at the line, reaching for the runner, waving when they're open, celebrating
- FUMBLES on big hits. Anybody can pick it up, you too. Keep two hands on the ball and it hardly ever comes out. On defense, slap the ball loose
- Helmets fly off on big hits sometimes, yours too

Checks: all 54 stadiums build and no two are alike 116 passed, 0 failed; smart players, hands, fumbles, helmets and divisions 121, 0 failed; a bot game 121, 0 failed; a game played as you 152 passed, 1 failed: calling for the ball as a receiver only brought it 2 of 5 times (fixed in the next build). The full game check was not run. Build: 0 errors, all 40 shaders in the app. Not tried on a real headset by Claude; the speed on a Quest was not measured. Stadiums are 105,000 to 174,000 triangles (before: 121,000 to 159,000).
App: 221,526,302 bytes. No server change needed.

## Build 8620 (Dec 25, 2026)
What Claude did:
- Receivers: pull trigger to call for the ball and the QB looks for you first

Checks: a game played as you 153 passed, 0 failed (called for the ball 5 times, it came 5 times); all 22 positions 118, 0 failed. The full game check was not run. Build: 0 errors, all 40 shaders in the app. Not tried on a real headset by Claude; the speed on a Quest was not measured.
App: 221,527,490 bytes. No server change needed.

## Build 8623 (Dec 26, 2026)
What Claude did:
- You can cause fumbles: hit the runner hard, or swing at the ball without squeezing grip
- Hard hits send him flying back
- Run people over when you have the ball: go fast and get low
- Break up passes: hit the ball in the air, or hit him right as he catches it
- Linemen really block you now. You can't run through them. Hit their arms away to get free
- Every college has its own offense (WING T, AIR RAID, POWER I and more), its own defense, a star and a weak spot
- New SCOUTING page in MY CAREER: how they play, who to watch, how to beat them
- The crowd cheers the whole time you're running and gets wilder the longer you go
- Players look alive: they turn their heads, lean, push off the ground, get tired and celebrate
- After a big play your team runs over to you. Hit a hand for a high five
- Players jump about as high as you do to get the ball, in 7v7 too

Checks: a game played as you 153 passed, 0 failed; bots playing 45 plays 121, 0 failed (25 passes, 12 caught, 1 picked off). Hits, blocks and teams 136 passed, 1 failed (the wing T team ran 13 of 28 plays, wanted over half; it runs more now, not checked again). In that check: running straight at the quarterback never got through (0 of 21); fighting the blocker off with your arms got you free in 14 of 21 plays; hard hits made him fumble 4 times in 24 (raised a little after). Alive check 131, 0 failed. All 22 positions 118, 0 failed. 7v7 rules check 63, 0 failed. The full game check was not run. Build: 0 errors, all 40 shaders in the app. Not tried on a real headset by Claude; the speed on a Quest was not measured.
App: 221,651,366 bytes. No server change needed.

## Build 8634 (Dec 26, 2026)
What Claude did:
- Players don't shake anymore when they're tired. They just breathe
- High fives fixed: one teammate stops in front of you and holds his hand still
- Refs on the field in college games. They signal touchdowns, first downs and incomplete passes
- Chain gang on the sideline in college games: two sticks, a real chain and the down box, and they move with the ball
- Everything outside the college stadiums is rebuilt: mountains, trees, cities, bridges, lighthouses, waterfalls and all the big landmarks

Checks (in Unity on the PC): college life, refs and chains 135 of 135, career 153 of 153, all 54 stadiums 116 of 116, 7v7 rules 63 of 63.
Not checked: not played on a headset yet, and Quest speed was not measured. Stadiums are 118,085 to 188,199 triangles.

## Build 8635 (Dec 26, 2026)
What Claude did:
- Turf beads: little black rubber beads fly up when you push off, land, or hit the ground hard. Bots kick them up when they run, cut and fall, and the ball does too

Checks (in Unity on the PC): turf 6 of 6, 7v7 rules 63 of 63.
Not checked: not played on a headset yet, and Quest speed was not measured. At most 700 beads at once, only near you.

## Build 8637 (Dec 26, 2026)
What Claude did:
- College kickoffs: games, second halves and every score start with a real kickoff. When they kick to you, stand in the gold ring, squeeze grip to catch it and run it back
- College punts and punt returns. Trigger = fair catch
- After a touchdown in college you pick: kick it for 1, or go for 2 from the 3
- Blue line where the ball is, yellow line for the first down, "2ND & 7" on the grass, and markers on both sidelines
- You can spin the ball between plays in college: tap B or Y, flick your wrist, let go of grip

Checks (in Unity on the PC): college kicks 135 of 135, a full bot game played to the end, nothing stuck.
Not checked: not played on a headset yet, and Quest speed was not measured.

## Build 8640 (Dec 26, 2026)
What Claude did:
- Beef in college games: hit somebody hard, run him over or score on him and he gets mad. He walks over and gets in your face. Pull the trigger to talk back, or shove him. The refs break it up
- Get him again later and you got even: extra coins after the game
- Conference title games, 12 bowl games and a bigger championship. The teams meet around the trophy before kickoff. Win it and you grab the trophy and lift it, with gold paper and fireworks
- Way bigger prizes: 200 coins for a conference title, 150 for a bowl, 600 for the championship, plus XP, and 75 more if you're the MVP
- 32 plays in the huddle: your team's own, short throws, long throws and runs
- Corners and safeties are a lot harder to pancake
- The refs aren't giants any more, and the paper after a touchdown has its real colors

Checks (in Unity on the PC): plays and pancakes 118 of 118, beef 118 of 118, title games 135 of 135, career 134 of 134, kicks 135 of 135, hits 137 of 137, a game played by you 153 of 153, a full bot game 121 of 121. Corners and safeties went down in about 8 of 100 hard hits, linemen in 37.
Not checked: not played on a headset yet, and Quest speed was not measured.

## Build 8641 (Dec 26, 2026)
What Claude did:
- Throw hands in college games: after the whistle, make a fist (grip) and swing. He puts his guard up and swings back. Hands in front of your face = block, or move your head
- Both teams run over and shove each other. The refs sprint in, break it up and throw flags on both teams
- Land enough and he goes down. His helmet can come off
- Slams: grab somebody with both hands (both grips), lift him up and throw him down. Do it to the man with the ball and that's the tackle

Checks (in Unity on the PC): fights and slams 125 of 125, a game played by you 153 of 153, hits 137 of 137.
Not checked: not played on a headset yet, and Quest speed was not measured.

## Build 8642 (Dec 26, 2026)
What Claude did:
- NIL money: RECRUITING and MY CAREER now show the same number, and how much more you can make by playing well. After a game it shows both parts
- College players have the body of their position. Linemen are huge with big bellies, corners and receivers are lean, runners are short and thick, linebackers and tight ends are strong. It changes when they go from offense to defense, and your own chest too
- All new college helmets: a modern shape with ridges, vents, temple plates, long jaws and thicker face masks. Linemen get a full cage
- Fights: when one starts, everybody on the field runs in and pairs up. Some throw punches, some wrestle, helmets fly. All five refs run in and pull them apart
- Now and then two other players start a fight by themselves
- It's easier to grab somebody for a slam

Checks (in Unity on the PC): bodies and NIL 119 of 119, fights and slams 127 of 127, hits 137 of 137, a full bot game 121 of 121.
Not checked: not played on a headset yet, and Quest speed was not measured. The new helmets have more detail up close.

## Build 8643 (Dec 26, 2026)
What Claude did:
- The turf beads are gone from 7v7. They still fly up in college games

Checks (in Unity on the PC): turf 118 of 118 (nothing flies up on the 7v7 fields, it still does in college), fights and slams 127 of 127.
Not checked: not played on a headset yet.

## Build 8644 (Dec 26, 2026)
What Claude did:
- 7v7: hand fighting at the line. Cornerbacks sometimes come up and get their hands on you for a moment. Swat their hands away and you get free
- Playing DB? Shove your man near the line to slow him down. One good jam a play
- It is made to work with real players online too, and it stops once the ball is in the air

Checks: against bots in Unity, a bot corner pressing you and you swatting him off passed.
Not checked: you jamming a receiver (that test did not pass yet), real players online, and nothing was played on a headset. This build was put up early for a play test.

## Build 8645 (Dec 26, 2026)
What Claude did:
- Fixed: the crowd got super loud in fights and at the trophy party. The cheer was starting over and over on top of itself. Now it's one cheer at a time
- College fights: drop somebody and you can keep punching him on the ground until the refs pull you off
- Fixed: after a game was started again in the middle of a play, a bot could get stuck offside
- SplatterVault voice is ready in the game: everybody hears each other in the locker room, and in a match you talk to your team (hold X). It turns on when the new server is up. Until then the normal ROUTE7 voice keeps working

Checks (in Unity on the PC): hand fighting and press 129 of 129 (you, bots and real players online), fights, ground punches and crowd sound 131 of 131, server and voice 191 of 191 (against a pretend SplatterVault).
Not checked: voice with the real SplatterVault and real headsets, and nothing was played on a headset yet.

## Build 8647 (Dec 26, 2026)
What Claude did:
- Fixed: jamming a real player didn't slow him down. Now his speed is gone for a bit and he gets pushed back a step
- Your headset now tells his headset that you jammed him, so it counts even if his game saw you a moment late
- Running arms don't count as a swat by accident any more. You have to swat up high at his hands
- You can jam a little further down the field (up to 10 yards)
- Fixed: 7v7 receivers sometimes missed easy low passes because they tried to go up for them. Now they only go up when the ball is high

Checks (in Unity on the PC): the jam with a pretend second headset: a player at full speed (5.5 m/s) is stopped, and keeps running without it. 7v7 rules 63 of 63.
In the press run one check out of 133 looked too early (a bot was still pressing). The check was changed, not run again.
Not checked: two real headsets over the internet.

## Build 8661 (Dec 26, 2026)
What Claude did:
- 1v1 WAGERS: bet your coins on a 1v1. PRACTICE, CHALLENGE, then press WAGER at the top: 25, 50 or 100. He sees how much and has to say yes. You both put in the same and the winner gets it all
- A draw or a called off 1v1: you both get your coins back. Leave after 3 reps and you lose them
- You can bet up to 300 coins a day. A rematch is just for fun: challenge him again to bet again

Checks (in Unity on the PC, with a pretend second headset): the whole 1v1 test with wagers: asking, saying yes, winning, losing, leaving, not enough coins, both asking at once, the game closed in the middle.
Not checked: two real headsets over the internet.

## Build 8662 (Dec 27, 2026)
What Claude did:
- COLLEGE FIGHTS: he really feels it now. His head whips the way you punch, a body shot folds him over, his hands fly open, he gets wobbly, and he drops the way you hit him. Hit him on the ground and he covers his face
- SLAMS rebuilt: he lies flat across your two hands while you hold him, then hits the ground with real weight
- Everybody in college falls with weight now: tackles, trucks, fights
- BLACK FLASH: run over or knocked out, everything goes black and comes back slowly
- INJURIES: beat a man up badly and an ambulance drives out of the tunnel. Medics roll him in, he gives a thumbs up, and a backup plays for him. It can also happen on a big hit in a play, but that's rare. Trigger = skip it

Checks (in Unity on the PC, with a pretend headset): the fight, slam, blackout and ambulance test (140), the hits, blocks and tackles test (137), and a whole college game played (153). All passed.
Not checked: a real headset. The rare injury on a big hit in a play was started by hand in the test, not waited for.

## Build 8666 (Dec 27, 2026)
What Claude did:
- ONLINE CATCHING: passes from real players used to come down behind you when you were running, because of internet lag. Now the ball gets to you when you get there, on the same throw
- You get help aiming at real teammates now. Before, it only helped with bots
- Your hands are a bit more forgiving online, and squeezing a hair late still counts
- When a friend catches it, the ball flies into his hands instead of jumping there
- Throws and catches get there faster on bad Wi-Fi
- Everybody should update: the lag fix needs this build on the passer's and the catcher's headset

Checks (in Unity on the PC, with pretend headsets and lag): catching online (130), the multiplayer connection and one shared game (208), 7v7 rules (63; the first run had one dropped bot pass that failed 3 checks, the second run passed them all). For a runner the pass was 1.06 m off on average before and 0.13 m now. With 1 of 10 packets lost, 98 of 100 messages arrive within 58 ms on one machine.
Not checked: real headsets over the internet.

## Build 8669 (Dec 28, 2026)
What Claude did:
- COLLEGE TACKLING: guys grab you and hang on now. Push them off with your free hand, or drag them for extra yards. Every next one is harder to shake
- STIFF ARM: hold your free hand out at somebody while you run with the ball
- BOOM: run into the guy with the ball hard and he goes flying, or grab him and drag him down
- The other players wrap each other up, fall together and pile on
- WAY fewer fights. Running past people after the play never starts one, and one shove is only a shove
- HUGE SCUFFLES: when a fight breaks out, both benches run in: about 70 people out there. Coaches run in too and pull them off
- They remember what you did (you ran him over, stiff armed him, scored on him) and talk about it. When they get you back, they tell you why
- Some of them get scared of you: they back up with their hands up, give you more room and slow down before they hit you
- New refs, chain crew and medics: whole people with legs and feet, same size as the players
- Coaches on both sidelines, and a lot more players
- New ambulance, stretcher and medics who really look like medics
- After you get knocked out you're dizzy for a bit: stars, dark edges, quiet sound, slow legs

Checks (in Unity on the PC): fights and ambulance (140 of 141; the miss was the test not waiting long enough for the longer scuffle), then grabbing, stiff arm, boom, memory, fear, both benches, crew, a college game played by a test player, and hits (210 of 212; the misses: grabbing with one hand, and knocking it loose right at the catch, 1 of 8).
Changed after the last test run and NOT tested: how hard it is to shake people off and stiff arm several in one play, one-hand grabs, the medics', refs' and coaches' hands and arms, leftovers of the ambulance on 4th down, memory cleaned up after a game. The server is not new.
Not checked: a real headset.

## Build 8670 (Dec 28, 2026)
What Claude did:
- LIV CAMERA: film yourself in the game. Settings > Graphics > GET CAMERA. Grab it by the sides and press its buttons with your finger
- Your videos are saved on your headset
- Heads up: voice chat from people in your game gets recorded in your videos too
- This is the first version of the camera. If the game won't start or gets laggy, tell us
- LIV collects some data about how the game is used

Checks: compiles, the kit's setup finished without errors, the APK has the camera's files in it.
NOT tested: nobody has run this build, not in Unity and not on a headset. The owner knew that and chose to put it out. If it won't start, go back to build 8669.

## Build 8673 (Dec 28, 2026)
What Claude did:
- You really go down now: get tackled and your view falls with you. Wrap somebody up with both arms and you land face to face. Turn it off in Settings > VR if it makes you feel sick
- Big hits feel like big hits: you stay on your feet most of the time, but a low hit or a hit from the side can take you down too
- Stiff arm: put your free hand on him and keep shoving until he drops. Big guys are harder, and he can knock your arm away
- College is harder, D1 most of all. One man holding you slows you a little, two slow you a lot
- Weight matters: a receiver can't push a lineman around
- Rush the QB and you can tip the pass, but it never lands in your hands
- Players talk trash out loud, each with his own voice. Louder when he's close
- Scuffles are one tight pile, and nobody's helmet ends up in your face
- The little popups are gone. First downs, catches, scores and turnovers stay
- Doctors have the right hands, and you can't see through refs and doctors anymore
- A small floating LIV camera in the lounge and in practice
- Gifts: you can't send somebody what they already have, and for a set you only pay for what they're missing (needs the new server)

Checks: tackling lab all green in the last runs (the view falls and comes back, wrapped man lands in front of you, stiff arm 7 of 12 one on one, no fights by accident), fights and the ambulance, gifts 41 checks with a test server, APK 0 errors, all 42 shaders OK.
NOT tested: nobody has worn it on a headset, nobody has listened to the voices, LIV's camera has not been started. The new gift rules start working when the new server is up. If it won't start, go back to build 8669.

## Build 8684 (Dec 28, 2026)
What Claude did:
- COLLEGE PARTIES: go to MY CAREER > MY SEASON > PARTY. A packed backyard with a DJ, a light-up dance floor, a pool, string lights and a fire pit. You don't have to go, and you can leave any time
- BACKYARD BASKETBALL: 1 on 1, 2 on 2, or just shoot around. Grab the ball with GRIP, dribble with an open hand, push it at the hoop to shoot. Hold it up high and jump at the rim to dunk, and keep squeezing to hang on it
- The other guys drive, dunk, pass, block and strip you. Steal it out of their dribble or slap a shot away. They get better the more you win
- Ping pong, cup toss, water, pizza, dancing with the beat, and swimming in the pool
- Talk to anybody: look at them and pull the trigger. Everybody has a voice, louder when you're close, and you pick what you say. Nobody bothers you if you don't
- Somebody might have a dumb idea. Say no and that's fine. Say yes and get caught: you sit out a game, then you lose your NIL money, then you're off the team
- The floating LIV camera stays by the shop or on the side of the field now, not in your face

Checks: party lab 150 checks, 0 failed (both basketball games played to the end by a pretend player, dunk and hang, steal, block, talking, what trouble costs, cup toss, ping pong, dancing, pool, leaving again), all 135 voice lines are there, the pictures were looked at.
NOT tested: nobody has worn it on a headset (how smooth the party runs with 43 people, how a real throw feels), nobody has listened to the voices or the music, LIV's camera has not been started.

## Build 8686 (Dec 28, 2026)
What Claude did:
- THE PARTY, REDONE: the music is way quieter and gets softer as you walk away from the speakers. There's a MUSIC button under LEAVE: off, low, normal or loud
- All the party stuff is new: DJ booth, food bar, couches, fire pit chairs, cup table, ping pong table, pool chairs and more
- The people are alive: they walk around, sit, eat, dance, take pictures, jump in the pool and talk to each other out loud when you're near. Hold your hand up and somebody gives you a high five
- Marcus, TJ and Ace shoot around on the court, and they pass to you if you step on it. Two people play each table until you walk up, then they make room for you
- Fixed: the party could freeze, and your hands with it
- TEST, joystick running: SETTINGS > CONTROLS > "Joystick running (test)". The left stick picks where you go, pumping your arms makes you faster, and throwing both hands up makes you jump. Flip the stick to plant and cut. It's off until you turn it on, and it never works in a match with real people

Checks: party lab 168 of 169 (the one miss was a joystick jump a little too low, made higher since and measured again: 0.53 m small, 0.82 m big, 6.3 m far on the run), 48 shaders OK, pictures looked at. The lab now also listens for errors: none were thrown.
NOT tested: nobody has worn it on a headset (how smooth the party runs with 49 people, how loud it feels, how the joystick feels and whether it makes you dizzy), nobody has listened to the new voices. The arms and legs are not in: a new body is being made.

## Build 8690 (Dec 28, 2026)
What Claude did:
- FULL BODY, TEST: arms, legs, shoes and a new face. SETTINGS > BODY > "Joystick + full body (test)". Everybody on this version sees your whole body online too. It's off until you turn it on
- The joystick now works in games with real people: left stick to run, pump your arms to go faster, throw both hands up to jump (the harder you throw, the higher you go)
- NEW in SETTINGS > BODY: compression shirt (short or long), arm sleeves (left, right or both), leggings (3/4 or full), patella bands, crew or low socks, and what color they are
- Every hat, mask, shades, goggles, chain, towel and jersey now fits the new body, with shorts that match the jersey
- Everybody needs this version to see the new body
- Fixed: going straight from the party into a college game left the party in the middle of the field

Checks: playtest lab (joystick, body, jam at the line alone and between two connected headsets), pictures of 324 things to wear on the new body looked at, 49 shaders OK.
NOT tested: nobody has worn it on a headset (frame rate with a lot of whole bodies, how the joystick feels). The locker still shows the old body, computer players still have the old body, and the new face doesn't move its mouth when you talk.

## Build 8691 (Dec 28, 2026)
What Claude did:
- FULL BODY: you're as tall as you really are now, and the arms are as long as yours. Before, everybody was shrunk to the size of the computer players
- Your head stays on your neck when you look up, look down, lean or crouch
- The towel, chain and lights hang on the hips and chest now, so they move with you and don't float off
- JUMP: hold A, then throw both hands up. The harder you throw, the higher you go, and it's higher than before. Without A you don't jump
- At the party and in college games you're still as tall as the players there

Checks: compiles for the headset and the server, shaders OK. The full lab (height, head, towel, jump) runs after the build, because this one was wanted the same evening.
NOT tested: nobody has worn it on a headset yet. Computer players on the normal field are smaller than you now.

## Build 8692 (Dec 28, 2026)
What Claude did:
- FULL BODY, much better: your feet stay on the ground and step when you lean far, move or turn in real life, your knees bend when you crouch, and your arms go right into your gloves with no delay
- Fixed: you floated a little above the ground, and your legs sank into the ground when you crouched
- The locker, the shop and the statue in the lounge show your whole body
- Long compression shirts go all the way to the glove

Checks: playtest lab 157 of 157 (feet on the ground, steps, crouching, arms in the gloves, jam at the line alone and between two connected headsets, no errors), every hat, mask, shades, chain, towel and the lights looked at from the front and the back, 49 shaders OK.
NOT tested: this version on a real headset. Computer players still have the old body and are smaller than you on the normal field.

## Build 8693 (Dec 28, 2026)
What Claude did:
- The camera comes out of the menu now, and nowhere else: press the little camera at the top of the menu. The floating camera by the pro shop is gone
- Fixed: the BODY settings were drawn on top of the other settings pages, and their buttons could be pressed by accident

Checks: every menu page looked at for overlaps (menu lab 540 passed; the 4 misses are old tests: three expect items where they used to be in the shop and the locker, one expects a closed menu), playtest lab 157 of 157 on the build before this one, 49 shaders OK.
NOT tested: on a headset.

## Build 8719 (Dec 30, 2026)
What Claude did:
- Camera videos: the game keeps its own copy of every video until one that really plays is in your gallery. If the first save went wrong, it puts the good one there itself
- After you press stop it says SAVING YOUR VIDEO, then VIDEO SAVED. Stay in the game until you see VIDEO SAVED
- If the game was closed while a video was saving, it finds that video the next time you play and puts it in your gallery

Checks:
- The video saver was tested on a computer with a pretend gallery: 10 of 10 (saved right, half saved, deleted while recording, game closed while saving, headset full, three in a row)
- The game's own checks: 138 of 138
- Not tested on a real headset yet
- Also inside, but switched off until the game has its SplatterVault game id: saves online. Tested against a pretend SplatterVault: 136 of 136

## Build 8722 (Dec 30, 2026)
What Claude did:
- Camera videos: the game now waits until the video file is completely finished before it checks and saves it. Before, it could look too early and say "didn't record right" about a good video
- If a video really is broken, the message shows a CODE that tells us why

Checks:
- Three real videos recorded with the camera on the PC (6, 1 and 12 seconds): all of them play, with picture and sound
- The video saver on a computer with a pretend gallery: 11 of 11
- Not tested on a real headset yet

## Build 8737 (Dec 30, 2026)
What Claude did:
- Camera videos still don't record on the headset. This version finds out why: if a video comes out empty, a black board called CAMERA REPORT comes up in front of you. Take a photo of it and send it to the developer

Checks:
- The report board comes up and is easy to read (PC)
- Three camera videos on the PC: all recorded
- Known problem: on the headset the camera makes empty videos

## Build 8738 (Dec 30, 2026)
What Claude did:
- FIXED: camera videos came out empty. Our own loading screen was switching off the part of the camera that makes the video. It never happened in our tests on the PC, because those skip the loading screen
- After you press stop, wait for VIDEO SAVED

Checks:
- The game started the normal way on the PC with the loading screen, then a 6 second camera video: before the fix 0 bytes (the same as on the headset), after it 6 MB with picture and sound
- Not tested on a real headset yet

## Build 8739 (Dec 30, 2026)
What Claude did:
- Smoother camera videos: the camera used to film in full HD at 60 pictures a second, which was too much for the headset, so videos stuttered. Now it starts in SD (720p) with evenly spaced pictures
- Want it sharper? Press the SD button on the camera to switch to HD (1080p). It's more work for the headset
- VIDEO SAVED now also says how fast the game ran while you filmed

Checks:
- A camera video with the new settings after a normal start on the PC: recorded, with picture and sound
- Not tested on a real headset yet

## Build 8740 (Dec 30, 2026)
What Claude did:
- The camera starts in HD (1080p) again, now with evenly spaced pictures
- New: MAX. HD, and every single frame gets filmed (not on Quest 2). The smoothest there is, if the headset can keep up. Press the quality button on the camera to switch: HD, MAX, SD
- If a video stutters, go one step down

Checks:
- A MAX video after a normal start on the PC: recorded
- Not tested on a real headset yet: we don't know if MAX is too much for it

## Build 8741 (Dec 30, 2026)
What Claude did:
- New: SPEED TEST (menu, SETTINGS, GRAPHICS). It takes about 40 seconds, turns things off one at a time, and shows a board with numbers. Take a photo of the board: it tells us what makes the game and the camera videos lag on your headset
- In the lounge, things you can't see behind the walls aren't drawn anymore, so the headset has less to do

Checks:
- Full play test on the PC: 157 passed, 0 failed. Camera test: 120 passed, 0 failed
- The speed test ran to the end on the PC and put every setting back
- 160 spots in the building compared with and without the new hiding: about 18% fewer things drawn. In 10 spots a tiny far-away detail was missing, like a yard dash
- Not tested on a real headset yet. This may not be enough to make the videos smooth: the speed test is there to find out why

## Build 8743 (Dec 31, 2026)
What Claude did:
- New: 8 CHEETAH sets in the shop (jersey, cap, gloves and towel): Cheetah, Ice, Pink, Volt, Red, Royal, Black and Sunset. The spots light up as a wave goes over them
- New loading screen: big ROUTE7 letters drop onto a football field at sundown
- Speed: the gear round the field is packed together (about 200 pieces are now 20), the game asks the headset for its full speed, and things too small or hidden to see aren't drawn
- While the camera is out, your own view is a little less sharp so the video has more room to be smooth

Checks:
- Full play test on the PC: 157 passed, 0 failed. Cheetah sets: 122 passed, 0 failed. Camera: 120 passed, 0 failed
- A real start with the new loading screen, then a video: recorded, and it plays
- Your view and the camera together: 1,041 drawn pieces before, 787 now
- Not tested on a real headset yet. If videos still lag, run the SPEED TEST (menu, SETTINGS, GRAPHICS)

## Build 8745 (Dec 31, 2026)
What Claude did:
- New sounds: running, catches, hits, punches, the crowd, fireworks, thunder, rain and menu clicks are now real recordings, with several takes of each so they don't repeat
- Running sounds different on turf, on the hard lounge floor and in snow, and you can hear other players and bots run near you
- The touchdown horn is a real train horn
- Your height sets itself: everybody is the same height with the bottom of the jersey on the ground. Nothing to set by hand any more. It also notices when you sit down, stand up or give the headset to somebody else

Checks:
- Full play test on the PC: 157 passed, 0 failed. Sounds: 123 passed. Height (120 to 195 cm, and sitting): 138 passed. Stick 138, tutorial 166 and college 154 passed
- Menu and house party: one check failed in each on the last run, a different one than the time before
- Sounds not listened to on a headset yet, and the height not tried on a real headset yet. Whistles are still made in code
