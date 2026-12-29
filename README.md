# The Wane

**Act I · The Marsh**

Keep the candle alight through four crossings. Each watch starts at **4:20** before card effects. Cold Breath strikes in every direction. When the bell rings, follow the pale flames to the way out. Stay inside the lit circle for 1.5 seconds. You are safe from attacks while light traces the rim, but the watch keeps running. Stepping out resets the crossing.

## The crossings

The road leads through Salt Reach, Peat Cuttings, Rimewood and Drowned Chapel. Rain, snow and mist shift during a crossing. In the cuttings, watch for the Vesper banking before a dive. In the snowy forest, sidestep the Hart’s charge. In the chapel, move between the Hag’s three shots.

A candle shrine may appear once in a field. If you’re hurt, stay close for 1.5 seconds to regain up to 15 HP. Enemies can still hit you. When the flames go out, the shrine is spent.

A crate can offer a card, pennies, health, protection, double damage, frozen enemies or a temporary coin magnet. At **50 kills** the field pauses for **The Devil’s Bargain**. Take one of three deals or decline. Check the cost before you choose. Cards you sacrifice are gone for the run.

Hold **Continue** for half a second to leave **The Shop**. The next level begins automatically with a full candle.

## Play

[Play The Wane](https://justinrenninger.github.io/the-wane/). On a phone, hold it in portrait and use **Settings → Move Stick** to swap sides. Your choice stays in this browser.

Serve this directory as a static site over HTTPS. The game starts at `index.html`. For a local desktop test with Python 3, run `python -m http.server 7176 --bind 127.0.0.1` and open [the game](http://127.0.0.1:7176/). Use an HTTP server so the browser can load the WebAssembly module and assets.

| Action | Phone in portrait | Keyboard or mouse |
| --- | --- | --- |
| Move | Drag the moon on the right | WASD or arrows |
| Dash | Tap the wing on the left | Space |
| Open a chest | Tap the nearby crate or Open Crate | E or click Open Crate |
| Read a card | Press and hold | Hold Shift over the card |
| Buy | Tap or drag into your hand | Click or drag into your hand |
| Pause | Tap the top right button | Esc or click pause |

Dashing into an enemy stops you and costs health outside a lit exit. Each kill earns one to four pennies. Choose **Pause Run** and wait for **Resume** before closing. Continue in the same browser at the same address. A resumed run uses the save slot, so choose Pause Run again when you leave.

## Leaderboard

Choose **Leaderboard** to see your best kill count. Set or change your name in **Settings → Player Name**. Public results require a connected score service. While it is offline, each browser retains its own record.

## Hosting

This repository contains the ready-to-host browser edition. No build step or external asset server is needed. Preserve relative paths and serve `.wasm` as `application/wasm`. The game selects the graphics renderer at startup. Open `?lite` for the lighter Canvas version. The app manifest supports a portrait home screen shortcut. Keep the site available when launching from the shortcut.

[Credits and licensing](NOTICE.txt) · [JSL Blackletter by Jeffrey S. Lee](fonts/JBLACK.TXT)
