# VLC Indoor Locator: installable web app (PWA)

Estimates a receiver's (x, y) position in a 3 m × 3 m room from the photocurrents (nA) received from four LEDs (A, B, C, D).
The trained Random Forest (100 trees, from the Simulink 169-point grid) runs inside the app, on the user's own device. No server is needed, and it works offline after the first visit.

## Files

| File | What it is |
|---|---|
| `index.html` | The app (floor plan, inputs, batch locate, history, model accuracy) |
| `forest.json` | The trained Random Forest model |
| `manifest.webmanifest` | App name, icon and colours, which make it installable |
| `sw.js` | Offline support (caches the app on the phone or computer) |
| `icons/` | App icons |

Keep all files in the same folder structure. The app needs every one of them.

---

## Publish it free on GitHub Pages (about 10 minutes)

1. **Create a GitHub account** at https://github.com (skip if you have one).
2. **Create a repository:** click **+** (top right) → **New repository**.
   - Name: `vlc-locator`
   - Set it to **Public** (free GitHub Pages needs a public repository).
   - Click **Create repository**.
3. **Upload the files:** on the new repository page, click **uploading an existing file**.
   - Unzip `vlc-locator-pwa.zip` on your computer first.
   - Open the unzipped folder, select **everything inside it** (`index.html`, `forest.json`, `manifest.webmanifest`, `sw.js`, `README.md` and the `icons` folder), then drag it all into the upload area.
   - Check that `index.html` sits at the top level of the repository, not inside another folder.
   - Click **Commit changes**.
4. **Turn on GitHub Pages:** **Settings** → **Pages** (left menu).
   - Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
   - Branch: **main**, folder: **/ (root)** → **Save**.
5. Wait 1–2 minutes and refresh the Pages settings. Your link appears there:
   **`https://<your-username>.github.io/vlc-locator/`**

That link is your app. Share it with anyone.

---

## Install it as an app

**Android (Chrome):** open the link → ⋮ menu → **Install app** (or **Add to Home screen**).

**iPhone / iPad (Safari):** open the link → **Share** button → **Add to Home Screen** → **Add**.

**Windows / Mac / Linux (Chrome or Edge):** open the link → click the **install icon** at the right of the address bar (or ⋮ menu → **Install VLC Indoor Locator**).

Once installed, it opens in its own window with its own icon, and it still works without internet.

---

## Updating the app later (for example, after retraining on real hardware data)

1. Replace `forest.json` (and/or `index.html`) in the repository: open the file on GitHub → pencil/upload → commit.
2. Open `sw.js` and change the version line, e.g. `vlc-locator-v1` → `vlc-locator-v2`, then commit.
   This tells installed phones to download the new files. Users get the update the next time they open the app (sometimes the second time).

### Exporting a retrained model to `forest.json`

Run this in Colab after training on your new data (it uses the same column names as the original CSV):

```python
import json
from sklearn.ensemble import RandomForestRegressor
model = RandomForestRegressor(n_estimators=100, random_state=0).fit(X, Y)   # X = A..D (nA), Y = x_m, y_m
trees = []
for e in model.estimators_:
    t = e.tree_
    trees.append([t.children_left.tolist(), t.children_right.tolist(), t.feature.tolist(),
                  [round(v, 4) for v in t.threshold.tolist()],
                  [[round(v[0][0], 4), round(v[1][0], 4)] for v in t.value.tolist()]])
json.dump(trees, open("forest.json", "w"), separators=(",", ":"))
from google.colab import files; files.download("forest.json")
```

The heatmap, random test readings and LED positions in `index.html` come from the Simulink grid. If your real room or LED layout differs, those need updating too.

---

## Notes

- Accuracy on unseen grid points: mean error about 10.7 cm (5-fold CV about 8.6 cm).
- The model is valid only for this room and LED layout. Real photodiodes differ from simulation, so collect a measured fingerprint grid with your hardware and retrain before relying on it.
- "Saved positions" are stored only in each user's own browser.
- To test on your own computer before publishing: open a terminal in this folder, run `python -m http.server 8000`, then visit http://localhost:8000. Double-clicking `index.html` will not load the model, because browsers block that.
