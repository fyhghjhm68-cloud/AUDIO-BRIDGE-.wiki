# Troubleshooting & FAQ

### 1. "Browser blocked getDisplayMedia on insecure HTTP origin"
Modern browsers require `HTTPS` or `localhost` to capture desktop system audio.
* **Best Fix:** Open AudioBridge using your live **`https://`** GitHub Pages link.
* **Local IP Fix:** If running locally over `http://192.168.x.x:8080`:
  1. Open `chrome://flags/#unsafely-treat-insecure-origin-as-secure` (or `edge://flags/...`) in your desktop browser.
  2. Paste your local `http://` URL (without a trailing `/`), set it to **Enabled**, and click **Relaunch**.

### 2. Connected, but no sound comes out of the speaker
* Make sure you checked **"Also share system audio"** in the desktop screen-share popup.
* Check that your phone's media volume is turned up and paired to your Bluetooth speaker.
* Tap anywhere on the mobile webpage once if your mobile browser paused autoplay audio.

### 3. Screen turns off on my phone and pauses the audio
* Keep the AudioBridge browser tab active on screen. AudioBridge uses the **Screen Wake Lock API** to keep your display awake automatically while bridging audio.
