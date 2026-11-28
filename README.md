Free AI Video Text Remover for Vercel - Automatic version

What changed
Now it removes all text automatically, not blurry by default. Tap Auto Detect All Text, it scans the video with OCR, finds every text area, then fills each spot with real background pixels from the same video using inpainting and patch fill. Blur is kept only as a fallback.

Files
index.html - the full app, auto detect, inpaint, preview, export
vercel.json - static config
README.md - this file

Deploy in 2 minutes
1. Go to vercel.com, sign in with GitHub, click Add New, Project
2. Upload this folder or import it from GitHub
3. Framework Preset: Other, Build Command: leave empty, Output Directory: leave empty
4. Click Deploy. You get a free link like video-text-remover.vercel.app

How to use it
1. Open your Vercel link
2. Choose a video
3. Tap Auto Detect All Text and wait for the green boxes
4. Tap a wrong box to delete it, drag to add a missing one
5. Keep the method on Auto Inpaint
6. Tap Remove All Text and Download. Export is WebM.
7. Need MP4? Open the WebM in CapCut and export as MP4.

Limits to know
Auto detect needs internet once for the OCR library.
Export is WebM, not MP4.
Best on plain and slowly moving backgrounds. Very busy moving backgrounds may leave some texture.
Your video never uploads anywhere.
