# HomeCast

Stream anything on your PC (a browser tab, a video player, a DVD) to your phone, straight from a GitHub Pages site. You pair the devices with a code on each side.

## Put it on GitHub

1. Make a new repository on GitHub, for example `homecast`.
2. Upload all the files: `index.html`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`.
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, then branch `main`, folder `/ (root)`, and click **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/homecast/`.

## Use it

**On the PC (Chrome or Edge):**
1. Open the site and choose **This is my PC**.
2. Note the 6-character pairing code, or show the QR code to your phone.
3. Click **Choose tab / window / screen**:
   - Web video: pick the **tab** and tick **Share tab audio**.
   - DVD: play it in VLC (or another player), pick **Entire screen** and tick **Share system audio**.

**On the phone:**
1. Open the site (or scan the QR code) and choose **Watch**.
2. Enter the PC's code and tap **Connect**.
3. The phone shows its own 6-digit code. Type that code on the PC and click **Approve**.
4. The video starts. Tap the screen for mute, fullscreen and disconnect.

**Put it on the home screen:**
- iPhone (Safari): Share button → **Add to Home Screen**
- Android (Chrome): ⋮ menu → **Add to Home screen** / **Install app**

The home-screen icon opens straight into Watch mode, with the last code already filled in.

## How the pairing works

- The PC code lets the phone find the PC. The PC keeps the same code between sessions, so the phone remembers it. Click "Make a new code" to change it.
- The phone then makes a fresh random code every time. The PC only sends video after you type that code on the PC. After 3 wrong tries the phone is disconnected.
- A free public PeerJS server introduces the two devices to each other. The video then goes **directly from your PC to your phone** and is encrypted (WebRTC). It doesn't pass through GitHub or any other server.

## Good to know

- Sharing only works from a desktop browser. Chrome or Edge works best. Firefox and Safari can share video but usually no sound.
- "Share system audio" is available when sharing the entire screen on Windows. On a Mac, use a browser tab with "Share tab audio".
- Some protected players (commercial DVD/Blu-ray apps, Netflix-style apps) show a black screen when captured. VLC works.
- It works best when both devices are on the same Wi-Fi. Over mobile data it usually works, but some networks block direct connections. Fixing that would need a TURN server added to `ICE` in `index.html`.
- Keep the PC tab open while you stream.
