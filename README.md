# Do Patang

Play it: https://rraj45022.github.io/do-patang/

Fourteen games for two people, on one screen or two phones. A plain static site: no build step, no server, no database, no accounts.

| File | What it holds |
|---|---|
| `data.js` | Questions, prizes, drawing prompts, date ideas, word lists. Edit freely |
| `core.js` | Screens, saving, answer codes, live link, the original games |
| `games-action.js` | Kaata!, Two hands one kite, The mango heist |
| `games-more.js` | Pack the bag, Our strange child, Half a song each |
| `manual.js` | The how-to-play guide for every game |
| `upgrade.js` | Pictures for the lift, the river and the time machine |
| `art.js` | Scene illustrations, characters, the creature builder |
| `fx.js` | Sound, particles, the animated sky |
| `mqtt.min.js` | MQTT.js (MIT licence), for the live link between two phones |

After changing a file, raise the `?v=` number in `index.html` so browsers fetch the new copy.

## Recording footage

- Press "Full screen" at the top of any game.
- Kaata! and Two hands, one kite have "Watch it play itself", which runs without touching anything.
- The mango heist has "Replay the heist".
- All sound is generated in `fx.js` and `games-more.js`. There are no music files or samples.

## How the live link works

Answers go through two free public MQTT brokers (EMQX and HiveMQ), encrypted in the browser with a key made from the room word, so keep the generated word rather than a short, guessable one. Public brokers are shared test services with no uptime promise. If neither connects, the game shows short codes to swap by message. To use your own broker, add this before the other scripts:

    <script>window.DP_BROKERS = ['wss://your-broker.example:8084/mqtt']</script>

## Licence

MIT, see `LICENSE`. Fork it, change it, add your own game. `mqtt.min.js` is MQTT.js, under its own MIT licence in `mqtt.LICENSE.md`.
