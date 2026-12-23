# Do Patang

Play it: https://rraj45022.github.io/do-patang/

Eight games for two people. A plain static site: no build step, no server, no database, no accounts.

- `index.html`: the whole game
- `mqtt.min.js`: MQTT.js (MIT licence), used for the live link between two phones

## Put it online for free

Pick one. All of them give you an https address, which the live link needs.

**Netlify Drop (quickest):** open https://app.netlify.com/drop and drag this folder onto the page.

**GitHub Pages:** create a public repository, upload these files to its top level, then go to Settings > Pages, choose "Deploy from a branch", branch `main`, folder `/ (root)`.

**Cloudflare Pages:** create a Pages project, choose direct upload, and drop this folder.

## Playing on two phones

Choose "Two phones", tap "Copy invite link" and send it. It carries the room word and sets the other phone to the other kite.

## How the live link works

Answers go through two free public MQTT brokers (EMQX and HiveMQ). They are encrypted in the browser with a key made from the room word, so keep the generated word rather than a short, guessable one. Public brokers are shared test services with no uptime promise. If neither connects, the game shows short codes to swap by message instead. To use your own broker, add this before the main script:

    <script>window.DP_BROKERS = ['wss://your-broker.example:8084/mqtt']</script>

## Changing the content

Search `index.html` for `content: edit freely`. Statements, prizes, questions, drawing prompts and date ideas are plain lists. Keep both phones on the same version.
