# Dusk Lake Lanterns

![Preview](preview.png)

A full-screen landscape web app for backdrop projection. It shows a lake at dusk in western Singapore, with two scenes:
the west coast port (quay cranes, Jurong Island chimneys, a refinery island, anchored ships, mangrove shore) and
Jurong Lake Gardens (Chinese Garden pagoda, the arched bridge, Japanese Garden, Rasau Walk boardwalk, Jurong East towers). Paper boats
carrying hand-painted LED tealight lampshades drift across the water. It installs as an app and works offline.

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `dusk-lake-lanterns`.
2. Upload everything in this folder to the `main` branch, including the hidden `.github` folder and `.nojekyll`.
   - Command line: `git init && git add . && git commit -m "Dusk Lake Lanterns" && git branch -M main && git remote add origin https://github.com/<you>/dusk-lake-lanterns.git && git push -u origin main`
   - Web upload: drag the files in. The upload page skips hidden folders, so afterwards choose
     **Add file > Create new file**, name it `.github/workflows/pages.yml` and paste in the workflow.
3. In the repository, open **Settings > Pages** and set **Source** to **GitHub Actions**.
4. Open the **Actions** tab and wait for "Deploy to GitHub Pages" to finish. It also runs again on every push to `main`.
   If you changed the source after the first push, run it again with **Run workflow**.
5. The app is now live at `https://<you>.github.io/dusk-lake-lanterns/`.
   Open it in Chrome or Edge and choose **Install app**, so it can run fullscreen and offline.

No workflow? Pick **Deploy from a branch** (`main`, `/ (root)`) in step 3 instead. That works as well, because all paths are relative.

## Updating
After you change any file, update `VERSION` in `sw.js` (for example to `dusk-lake-v2`).
If you don't, devices that already installed the app keep showing the old cached copy.
Each device picks up the update on its second visit after the deploy.

## Styles
- **Painted dusk:** the full-colour dusk scene.
- **Blackboard chalk:** everything is drawn as chalk lines on a blackboard except the lampshades, which keep their colour and glow.

## Controls
Controls stay hidden until you tap, click or press a key.
- **F** fullscreen · **Space** pause · **B** launch a boat · **D** lampshade designs · **T** switch scene · **C** blackboard chalk style · **X** Christmas on or off · **Esc** hide
- Sliders for the number of boats, drift speed, boat size, brightness, the gap between launches, and detail
- **Keep screen awake** uses the Screen Wake Lock API, which needs HTTPS. GitHub Pages provides it.

## Lampshade designs
Paint a design or upload an image in the studio (press **D**). Designs are saved in that browser's IndexedDB
and come up three times as often as the built-in ones. They belong to the device and browser where they were
saved, so paint them on the computer that runs the projector.

## Files
- `index.html`: the whole app (canvas 2D, no dependencies)
- `manifest.webmanifest`, `sw.js`, `icon*`: the installable, offline app parts
- `.github/workflows/pages.yml`: deploys the site on every push to `main`
