# The Wane

**Act I · The Marsh**

Keep the candle alight through three crossings. Cold Breath strikes in every direction. When the bell rings, follow the pale flames to the way out.

## Play

[Play The Wane](https://justinrenninger.github.io/the-wane/). On a phone, hold it in portrait and use **Settings → Move stick** to swap sides. Your choice stays in this browser.

Serve this directory as a static site over HTTPS. The game starts at `index.html`. For a local desktop test with Python 3, run `python -m http.server 7176 --bind 127.0.0.1` and open [the game](http://127.0.0.1:7176/). Use an HTTP server so the browser can load the WebAssembly module and assets.

| Action | Phone in portrait | Keyboard or mouse |
| --- | --- | --- |
| Move | Drag the moon on the right | WASD or arrows |
| Dash | Tap the wing on the left | Space |
| Open a chest | Tap Open crate | E or click Open crate |
| Read a card | Press and hold | Hold Shift over the card |
| Buy | Tap or drag into your hand | Click or drag into your hand |
| Pause | Tap the top right button | Esc or click pause |

A dash stops on contact with an enemy and costs health. Each kill earns one to four pennies. Choose **Pause Run** and wait for **Resume** before closing. Continue in the same browser at the same address. A resumed run uses the save slot, so choose Pause Run again when you leave.

## Hosting

This repository contains the ready-to-host browser edition. No build step or external asset server is needed. Preserve relative paths and serve `.wasm` as `application/wasm`. The game selects the graphics renderer at startup. Open `?lite` for the lighter Canvas version. The app manifest supports a portrait home screen shortcut. Keep the site available when launching from the shortcut.

[Credits and licensing](NOTICE.txt)
