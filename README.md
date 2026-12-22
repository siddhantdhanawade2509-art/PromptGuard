# PromptGuard
First Enter adds a new line. A second Enter within 2 seconds sends.

## Install
1. Unzip this folder somewhere permanent.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and pick the `promptguard` folder (the one with `manifest.json`).
4. Reload any open ChatGPT tab.

## Test on real ChatGPT
| Do this | Expect |
|---|---|
| Type, press Enter | New line, notice, nothing sent |
| Press Enter again quickly | Sent |
| Enter, wait 3 s, Enter | Not sent; notice shows again |
| Enter, type or Backspace, Enter | Not sent |
| Shift+Enter twice | Two new lines, nothing sent |
| Hold Enter | Not sent |
| Enter, then click Send | Sent |
| Type `/` to open a menu, press Enter | Picks the item |
| Hindi/Japanese IME: Enter to confirm a word | Word confirmed, nothing sent |

## Automated tests (mock page, not real ChatGPT)
    npm install playwright && npx playwright install chromium
    node tests/e2e.js          # injects the scripts into the mock page
    EXT=1 node tests/e2e.js    # loads the packed folder as a real extension

## Known limits
- Only the main prompt box is guarded, not the box for editing an old message.
- If you pressed the first Enter mid-text, that line break stays in the sent message.
- Ctrl/Cmd/Alt+Enter are left to the site.
- Depends on ChatGPT's `#prompt-textarea`; if the site changes, edit `src/adapters/chatgpt.js`.

## Add a site
Add `src/adapters/<site>.js`, then list it and the site's URL in `manifest.json`.
