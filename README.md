# Comet Count website

A maths practice game for kids in grades 1 to 4. These files are a complete website:
no server code, no database and no build step.

| File | What it is |
|---|---|
| `index.html` | The whole game |
| `manifest.webmanifest` | Lets phones and tablets install it like an app |
| `sw.js` | Keeps it working offline after the first visit |
| `icon-192.png`, `icon-512.png` | App and browser-tab icons |

## Put it online (free, about a minute)

### Option 1: Netlify Drop (easiest, no account needed to start)
1. Unzip `comet-count-site.zip` on a computer.
2. Open https://app.netlify.com/drop in a browser.
3. Drag the unzipped `comet-count-site` folder onto the page.
4. You get a link like `https://something-random.netlify.app`. Create a free account
   when asked if you want the site to stay up and to choose a nicer name.

### Option 2: GitHub Pages
1. Create a new public repository on GitHub.
2. Upload the five files to it (Add file, then Upload files).
3. In the repository, open Settings, then Pages, and choose "Deploy from a branch",
   branch `main`, folder `/ (root)`.
4. After a minute the game is at `https://YOUR-NAME.github.io/REPOSITORY-NAME/`.

Cloudflare Pages and Vercel also work: upload the folder as a static site.

## Install it on a tablet or phone
- iPhone or iPad (Safari): open the link, tap Share, then "Add to Home Screen".
- Android (Chrome): open the link, tap the menu, then "Install app" or "Add to Home screen".

It then opens full screen like an app and keeps working without internet.

## Good to know
- Progress (players, stars, certificates, gifts) is saved in each device's browser.
  Each tablet or computer keeps its own players, and clearing browser data removes them.
- Nothing is sent anywhere: no accounts, no tracking, no ads.
- To update the game later, replace `index.html` and upload again. Players' saved
  progress is kept.
