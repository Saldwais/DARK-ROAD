# Verification results — December 30, 2026

Recorded: 2026-12-30 15:57 CST (America/Chicago, local clock).
Base commit: `53dd53f225ba17b0b51c6dddd14b8657edca1495`. Tests cover the working changes on branch `grok/develop-and-evidence`, before the evidence commit.

## Change

Recorded a new browser verification of the local improved game build, with a screenshot. The showcase remains a showcase; no game source was added and the hosted game was not changed.

## Results

Checked syntax with `node --check <file>` for each of 10 changed JavaScript files in the local improved build: all 10 passed.

| File | SHA-256 (first 16 characters) | Syntax |
|---|---|---|
| `atmosphere.js` | `87547acde87cb58f` | pass |
| `engine.js` | `59d5748c368ef2d2` | pass |
| `field-scenes.js` | `aae836b8088f26db` | pass |
| `game.js` | `66fc4792e521b4a2` | pass |
| `landscape.js` | `b51a7075c12da3b9` | pass |
| `music.js` | `73e024ab3384bebb` | pass |
| `polish.js` | `edb50e8425e4f6d9` | pass |
| `saudi-ui.js` | `e62c8ed846bb6f82` | pass |
| `trace.js` | `f832a9b7ec36db2e` | pass |
| `wildlife.js` | `3a332581ddc8abb5` | pass |

## Browser session

Served the local improved build from a temporary localhost server and opened it in headless Google Chrome with software WebGL at 1280×720. The browser run was a scripted exploratory session.

1. The local game page returned HTTP 200.
2. Skipped the opening trailer; the Arabic main menu was displayed.
3. Started the story. Chapter 1 displayed the Arabic objective and a wildlife warning.
4. Held W for two seconds. Distance to Bremerton Ferry changed from 141 m to 136 m, and displayed speed changed from 0 to 4 MPH.
5. Pressed F. The interface changed to on-foot mode and showed the prompt to re-enter the vehicle.
6. No uncaught JavaScript page errors were recorded.

![Local Chapter 1 screenshot after leaving the vehicle](dark-road-2026-12-30.png)

Local assets returned HTTP 404 for `/screening/6.mp4`, `/case-films/0.mp4`, and `/cdn-cgi/challenge-platform/scripts/jsd/main.js`. The first two paths refer to videos absent from the local downloaded copy; the last is a hosting-platform path. This local copy did not verify those videos.

The build tested is the unpublished local improved version based on the game downloaded on December 29, 2026. These results are not a test of the currently hosted website.

## Environment and limitations

- Linux; Python 3.13.5. Node.js v24.24.0.
- Only the opening of Chapter 1 was played. Online play, other modes, mobile devices, and audio quality were not tested. This does not rate the game or establish completion of the expanded city and map.
- No paid API calls were made.
