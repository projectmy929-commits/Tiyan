ORBIT HOP: ECLIPSE — TIYAN EDITION V5
====================================

V5 3D GAME BUILD
- Three.js WebGL 3D scene (CDN required on first load)
- Third-person Human Runner and Alien pursuer
- 3D planets, orbit rings, stars, asteroids, space background
- Five difficulty protocols and 421 campaign level allocation:
  EASY 50 / MEDIUM 80 / HARD 90 / VERY HARD 100 / EXTREME 101
- Jump controls: screen tap, JUMP button, Space or Arrow Up
- Mobile touch controls and responsive HUD
- Local player profile, local progress, local high score and stars
- Secret ECLIPSE unlock after all 421 campaign levels
- PWA manifest and service worker retained

IMPORTANT BACKEND STATUS
Google Login, Mobile OTP, Firestore Cloud Save and Global Leaderboard are NOT live yet.
They require a real Firebase project configuration, Firebase Authentication providers,
Firestore database, and secure Firestore/Backend rules. The interface identifies this
requirement instead of pretending that a fake login or OTP is real.

GITHUB PAGES DEPLOYMENT
1. Keep the original ORBIT_HOP_ECLIPSE_V3-1_TIYAN.zip unchanged in the repository.
2. Upload the V5 files to the repository root (not inside an extra folder).
3. Replace index.html with this V5 index.html.
4. Keep manifest.webmanifest, sw.js, icon-192.png, icon-512.png and README.txt.
5. Commit changes, enable GitHub Pages from the main branch / root, then open the Pages URL.
6. Test on mobile Chrome and desktop Chrome. Three.js loads from jsDelivr CDN, so internet is required.

LOCAL SAVE
Progress is stored in browser localStorage on the current device. Clearing browser data
may erase local progress. Cloud sync is not active until Firebase is configured.
