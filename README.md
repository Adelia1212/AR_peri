# 🦋 AR Peri — Butterfly Fairy AR

Five voice-controlled AR butterfly fairies scattered around your real room. Find them by looking around with your phone camera, then talk to them — they dance, wave, talk & come to you.

Built with **Meshy** for the **Z-Axis Awards (XR track)**.

## Try it

Open on your phone (WebXR AR capable):

**https://adelia1212.github.io/AR_peri/**

1. Tap **START** — the camera opens directly in AR (no need to say "masuk AR"). Allow microphone access.
2. **Find the fairies** — 5 fairies are hidden around you. Turn your phone slowly to search for them. Hints guide you: ❄️ Cold / 🌡️ Warm / 🔥 Almost there, plus a counter (e.g. 2/5).
3. When your camera points at one, she appears with a pop-in, waves and says *"Hi! You found me!"*
4. Talk to them — no buttons after START, just your voice.

## Device requirements (penting!)

**Full AR (fairies in your real room through the camera) needs:**
- **Android phone + Chrome** + ARCore support (Google Play Services for AR). Most modern Android phones qualify; older phones or models not on Google's ARCore list can't do AR.
- **iPhone:** WebXR AR is NOT supported on iOS (Safari/Chrome on iPhone can't do it). The page falls back to a 3D view (fairies in a circle, drag to orbit) — but voice commands don't work either, because iOS Safari has no speech recognition. Fairies will only idle.
- **PC (Chrome):** 3D view + voice commands work, but no camera AR (a PC has no AR).
- **Android without ARCore:** 3D view fallback, voice works.

If AR isn't available on your device, the page automatically shows the 3D view instead of an error — the fairies are still there, just not in your room.

## How the fairies appear

- **5 fairies, 1 meter tall**, scattered in all directions (2–3.5 m away).
- Each appears at a random spot: sometimes standing on the floor, sometimes hovering — never higher than 170 cm.
- When you move the camera far away, unfound fairies move to new random spots near you, so there's always one to find — never stuck at one fixed point.
- If a fairy appears too close (< 1.2 m), she smoothly floats backward to a comfortable 1.8 m.
- Saying **"peri"** reveals all of them at once (wherever they are).

## Voice commands

| Say | They do |
|---|---|
| Hai / hallo / hai peri | All appear, wave, say "Haloooooo!" (long, soft) |
| Joget / dance / please dance | Say "Musiiiiik!" then dance + Hip Hop music |
| Joget boom / hip hop / superlove / shake / joyful / all night / funny | Play that dance directly |
| Stop / diam | Stop dancing + music immediately |
| Come here / kemari / mendekat | Fly to 0.5 m in front of you, say "Yes, I'm here!" |
| I love you / aku cinta kamu | Say "Love you toooo!" |
| Tepuk tangan / clap | Clap |
| Tidur / sleep | Say "Goodbye!" then sleep |
| Bangun | Wake up |
| Pergi / sembunyi | Hide, say "Dadah!" |
| Masuk AR / keluar AR | Enter / exit AR |
| Musik mati / musik nyala | Mute / unmute music |

They always turn to face you (nengok). Commands respond instantly (interim speech recognition). All spoken replies use the same cute young-girl voice.

## How it works

- **Fairy model:** generated + rigged in Meshy (Korean fairy, butterfly wings, 18 animations, 1 m tall), `fairy-rigged.glb`. Cloned 5× with `SkeletonUtils`.
- **AR:** Three.js + WebXR (`immersive-ar`, reference space `local`). Camera opens directly on START.
- **Voice:** Web Speech Recognition (id-ID, interim results for instant response) + Speech Synthesis (cute girl voice, pitch 1.7).
- **Music:** original WebAudio Hip Hop loop for all dances (no copyrighted songs).

## Files

- `index.html` — the whole experience (single file)
- `three.module.js`, `GLTFLoader.js`, `BufferGeometryUtils.js` — Three.js r160 (local, no CDN)
- `SkeletonUtils.js` — Three.js r160 skeleton clone utility
- `fairy-rigged.glb` — the fairy (23.5 MB, 18 animations)

## License

Fairy model made with Meshy (Pro, commercial license). Code is MIT.
