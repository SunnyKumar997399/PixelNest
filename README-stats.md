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
