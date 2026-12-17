# Christmas picnic invite 花园圣诞野餐

A bilingual (English / 中文) invitation and potluck sign-up for a Christmas Day picnic in Carlton Gardens.

**Live page:** https://yytomp.github.io/xmas/

![Uploading image.png…]()

Guests open the link, see the menu, and claim what they'll bring. Everyone sees who's coming and what's taken. No login needed.

## What it does

- **Who's coming 谁来:** a live headcount and name tags, built from the claims. "Mei & Tom" counts as two people.
- **Menu 菜单:** set dishes to claim (Vietnamese ham, char siu, smashed cucumber, salads, dessert) plus drinks and extras. The host's dish (冷锅串串) is marked and can't be claimed.
- **Salad dropdown:** each salad slot lets guests choose a salad. A salad someone has already chosen shows as taken, except "Another salad you love".
- **Bring your own dish 自带拿手菜:** guests can add any dish they like, with no limit.
- **Undo:** guests can remove their own claim from the same phone or browser they used to make it.

## How it works

| Part | What it is |
| --- | --- |
| `index.html` | The whole page: HTML, CSS and JavaScript. Hosted free on GitHub Pages. |
| `Code.gs` | A Google Apps Script web app that reads and writes claims. |
| Google Sheet | The database. Each claim is one row in the **Claims** tab. |

The page asks the script for the claims list when it loads, every 30 seconds after that, and whenever someone comes back to the tab. A claim is sent to the script, which uses a lock, so if two people grab the same thing at once only the first gets it.

## Setup

### 1. Google Sheet and script

1. Create a Google Sheet, then open **Extensions > Apps Script**.
2. Replace the code with `Code.gs` and save.
3. **Deploy > New deployment > Web app**, with:
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Authorise it. If you see "Google hasn't verified this app", click **Advanced**, then **Go to (project)**. It's your own script, so this is expected.
5. Copy the web app URL. It ends in `/exec`.

If you made the script at script.google.com instead of from inside a sheet, run the `setup` function once. It creates a "Christmas picnic claims" sheet in your Drive and logs its link. You can also paste a sheet's ID into `SHEET_ID` at the top of `Code.gs`.

### 2. Connect the page

In `index.html`, set the link near the top of the script:

```js
const SCRIPT_URL='https://script.google.com/macros/s/.../exec';
```

### 3. GitHub Pages

Upload `index.html` to the repo, then go to **Settings > Pages**, choose branch **main** and folder **/ (root)**, and click **Save**. The site updates about a minute after each commit.

## Making changes

- **Change a dish, quantity or wording:** edit the `DISHES` list in `index.html`.
- **Add or remove a claimable slot:** change it in **both** files. Update `DISHES` in `index.html` and `SLOTS` in `Code.gs`, because the script refuses slot ids it doesn't know.
- **Change the salad choices:** edit `SALADS` in `index.html` and `PICKS` in `Code.gs`.
- **After editing `Code.gs`:** use **Deploy > Manage deployments > Edit > Version: New version > Deploy**. This keeps the same URL. A brand-new deployment gives you a new URL, which you'd then have to paste into `index.html`.
- **Fix a claim by hand:** edit or delete its row in the Claims sheet. Slot ids are things like `ham`, `salad-1` or `own`.

## Privacy

The page is public: anyone with the link can see guest names and claim. Claims are stored in the host's Google Sheet. Each claim also stores a random undo key, which only the script sees.
