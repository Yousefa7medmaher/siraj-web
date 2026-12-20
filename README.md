# سِراج: حُرّاس النور — Web demo

Siraj: Keepers of the Light is a third-person 3D Unity 6 (URP) puzzle-platformer. This repository hosts the **playable web build** of the single-chapter demo (The Old Market) on GitHub Pages.

Team: **Yousef Ahmed Maher · Ahd Elazab · Malak Hamdy**

## How publishing works
Anything inside `build/` is published by `.github/workflows/deploy.yml` on every push to `main`.
The link stays the same after updates: `https://yousefa7medmaher.github.io/siraj-web/`

## Updating the demo (from the Unity project)
1. Unity Hub → Installs → ⚙ → Add modules → **Web Build Support**.
2. In Unity: **File → Build Profiles → Web → Switch Platform**.
3. **Player Settings → Publishing Settings → Compression Format = Disabled** (GitHub Pages cannot serve Brotli files correctly).
4. Check that the Scene List has: `Siraj_MainMenu`, `Siraj_Opening`, `Siraj_Level01_OldMarket`, `Siraj_Ending`.
5. **Build** into an empty folder, e.g. `C:\SirajWeb`.
6. Replace the contents of `build/` with the contents of that folder (`index.html`, `Build/`, `TemplateData/`) and push:
   ```
   git clone https://github.com/Yousefa7medmaher/siraj-web
   cd siraj-web
   rmdir /s /q build
   xcopy /e /i C:\SirajWeb build
   git add -A
   git commit -m "Update web build"
   git push
   ```
7. Watch the **Actions** tab. When the run is green, open the link above.

## One-time setup
- GitHub Pages on a free account needs the repository to be **public**: Settings → General → Danger Zone → Change visibility → Public.
- Then Settings → **Pages** → Source: **GitHub Actions**.

## Notes
- The web build has not been performance-tested yet. The levels use many lights and shadows, so lower the graphics quality in the game's Settings if it runs slowly.
- Characters and buildings are placeholder shapes. There is no recorded voice acting yet: dialogue is shown as Arabic subtitles.
