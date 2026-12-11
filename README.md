# Train an AI in 2 Minutes · Entrena una IA en 2 minutos

Dallas ISD STEM Expo booth page. Visitors teach an iPad to recognize objects, try to fool it, fix it, and see a matching STEM career. English and Spanish.

## Stations
- Recycle, Compost, or Trash? (Environmental Engineer)
- Fresh or Spoiled? (Agricultural Scientist / Food Safety Inspector)
- Rock, Paper, Scissors, with a "play against the AI" game (Robotics & Prosthetics Engineer)
- Coin Counter, with a running total (Fintech Engineer)

## Privacy
Everything runs in Safari on the iPad. Camera frames are turned into numbers on the device and never uploaded. Start Over (or 3 idle minutes) erases them.

## Files
- `index.html` is the whole app
- `lib/tf.min.js` is TensorFlow.js 4.22.0
- `model/` holds the MobileNet image model (the same base model Google's Teachable Machine uses)

All files are local, so the page needs internet only for the first load.

## Put it on GitHub Pages
1. On GitHub, create a new public repository, for example `stem-expo-ai`.
2. Click **Add file › Upload files** and drag in `index.html`, `README.md`, and the `lib` and `model` folders. Commit.
3. Go to **Settings › Pages**. Under "Branch," choose `main` and `/ (root)`, then click Save.
4. After about a minute the page is live at `https://mayrabt.github.io/stem-expo-ai/`.

## On each iPad
1. Open the link in Safari and tap **Allow** when it asks for the camera.
2. Tap **Share › Add to Home Screen** to open the booth full screen.
3. Turn on **Settings › Accessibility › Guided Access** to lock the iPad to the page.
4. Open each station once before doors open, so the AI is loaded and the camera is approved.
