# Gaming statistics: how the data is collected
All numbers are real (nothing random or fake):
- Games played: counted each time a signed-in user presses Play.
- Playtime: seconds counted while a game is open in the player and the browser tab is visible.
- Most played game / Recently played / Activity chart: derived from the above.
- Achievements: the site badges the user has unlocked, plus achievements reported by games.
- High scores / Games completed: reported by the games themselves. A game must send:
    parent.postMessage({pixelnest:true, type:'score', score:1234}, '*');
    parent.postMessage({pixelnest:true, type:'complete', level:'3'}, '*');   // level optional
    parent.postMessage({pixelnest:true, type:'achievement', id:'first-flip'}, '*');
  Until a game sends these, those sections honestly show an empty state.
Deploy: set PN_FIREBASE in index.html, publish firestore.rules in the Firebase console.

# Level & XP system
- XP is never added directly. It is recomputed from verified data (active play time, game-reported results, unlocked achievements) and every source has a unique id (for example `min:2026-12-05`, `done:chaos:3`, `ach:first`). The amount paid for each id is stored, so repeating an action cannot pay twice and XP can only grow.
- Game-based XP needs 60 s of verified active play in that game (tab visible, counted in steps of at most 15 s). Play-time XP is capped at 60 a day. Only messages coming from the open game frame are accepted.
- Level n needs 50*n*(n-1) total XP (max level 50). Milestone rewards: themes at levels 5, 10, 20, extra badge slots at 8 and 15, golden avatar ring at 25.
- Limit: this is a browser-only site, so a user with developer tools can still edit their own saved data. firestore.rules checks the fields and that XP never decreases, but fully cheat-proof XP needs a server (for example a Cloud Function) that validates play sessions.

# Social system (friends, follows, public profiles, privacy)
- Pages: `#/friends` (Friends, Requests, Find players, Following) and `#/player/<id>` (public profile). Own profile has a "Friends & followers" card and a Privacy tab in Customize profile.
- Data (Firestore): `public/{uid}` basic card, `detail/{uid}` full public profile, `friendships/{uidA_uidB}`, `follows/{follower_followee}`. Private data stays in `profiles/{uid}`.
- Privacy: Public (searchable), Friends only, Private (hidden from search, cannot be followed). Toggles for stats, achievements, friend count and "allow friend requests". "Appear offline" hides online status.
- Online = heartbeat in the last 2.5 minutes. Friend counts on other players' profiles refresh when that player next opens the site.
- Without Firebase the site runs in test mode: the same code uses this browser's storage, so "other players" are other accounts created in the same browser. Real cross-device friends need Firebase and the published `firestore.rules`.

# Firestore rules (one combined file: firestore.rules)
`firestore.rules` replaces the older, shorter version (which only protected `profiles/{uid}`). It covers everything in one place:
- `profiles/{uid}`: owner-only read and write, size limit, only the fields the site writes, known themes only, XP can never decrease, no deletes.
- `public/{uid}` and `detail/{uid}`: public card and full public profile, written only by the owner. `detail` is readable according to the owner's privacy setting (public, friends only, private).
- `friendships/{uidA_uidB}`: only the two players can read; only the receiver can accept; either can reject, cancel or remove.
- `follows/{follower_followee}`: only the follower creates or deletes; private profiles cannot be followed.
- Everything else is denied.
Not tested against a live Firebase project (needs your project; test in the Rules Playground or the Firebase emulator before going live).
