# MotoWrapped Share

Personalised invite messages for sharing [MotoWrapped](https://MotoWrapped.openinapp.link/2026) with your riding crew.

Type a friend's name, their bike and a ride you did together, pick a tone, and get a message ready to copy or send straight on WhatsApp.

## Features

- **One friend:** live WhatsApp-style preview, editable before sending, with "Another version" to cycle wordings.
- **Whole crew:** paste one friend per line (`name, bike, ride together, number`) and get a different message for each, with its own WhatsApp button.
- **Tones:** Hinglish bro, Funny roast, Wholesome, Short, English.
- **What you call them:** bhai, bro, bhidu, yaar, or just their name.
- **Pick from contacts:** in Chrome on Android, tap *Pick from contacts* to fill in a friend's name and number, or *Add friends from contacts* to add several to the crew list at once. This uses the browser's Contact Picker, so it only works when the page is opened directly (GitHub Pages, Cloudflare Pages), not inside another app's preview, and not on iPhone yet.
- **Direct send:** add a 10-digit Indian number (91 is added automatically) and WhatsApp opens their chat with the message filled in. Leave it empty to pick the chat yourself.
- **Private:** everything runs in the browser. Names and numbers are only kept in your own browser's local storage.

## Run it

It's one HTML file with no build step. Open `index.html` in a browser, or host it free:

### GitHub Pages
1. Create a repo, e.g. `motowrapped-share`, and push these files.
2. Repo **Settings → Pages → Source: Deploy from a branch → main / root**.
3. It goes live at `https://<your-username>.github.io/motowrapped-share/`.

### Cloudflare Pages
Connect the repo in Cloudflare Pages with no build command and output directory `/`.

## Change the messages

All templates live in the `T` object inside `index.html`, grouped by tone. Each template is a function that gets:

| Field | Meaning |
|---|---|
| `c.hey` | Greeting, e.g. "Rohan bhai" |
| `c.callWord` | What you call them, e.g. "bhai" |
| `c.nameOr` | Their name, or "there" |
| `c.bike` | Their bike (may be empty) |
| `c.mem` | A ride you did together (may be empty) |
| `c.link` | The MotoWrapped link |
| `c.sign` | Your name for the sign-off |

Write lines like `${c.bike ? `Tere ${c.bike} ...` : ''}` so a line drops out when that field is empty. Blank lines are tidied up automatically. To add a tone, add a key to `T` and a matching entry to `TONES`.

To change the default link or signature, edit `DEF` at the top of the script.

Coded between rides · [@motowrapped](https://instagram.com/motowrapped)
