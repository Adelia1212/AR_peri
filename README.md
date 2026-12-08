# 🦋 AR Peri — Butterfly Fairy AR

Voice-controlled AR butterfly fairy. She appears in your real room through your phone camera — talk to her, she dances, waves, talks & comes to you.

Built with **Meshy** for the **Z-Axis Awards (XR track)**.

## Try it

Open on your phone (WebXR AR capable):

**https://adelia1212.github.io/AR_peri/**

1. Tap **START** and allow microphone access.
2. Say **"hai peri"** — she appears, waves and says *"Hallo!"*
3. Talk to her — no buttons after START, just your voice.

## Voice commands

| Say | She does |
|---|---|
| Hai / hallo / hai peri | Appears, waves, says "Hallo!" |
| Joget / dance / please dance | Says "Musiiiiik!" then dances + music |
| Joget boom / hip hop / superlove / shake / joyful / all night / funny | Plays that dance directly |
| Stop / diam | Stops dancing + music |
| Come here / kemari / mendekat | Flies to 0.5 m in front of you, says "Yes, I'm here!" |
| I love you / aku cinta kamu | Says "Love you toooo!" |
| Tepuk tangan / clap | Claps |
| Tidur / sleep | Says "Goodbye!" then sleeps |
| Bangun | Wakes up |
| Pergi / sembunyi | Hides, says "Dadah!" |
| Masuk AR / keluar AR | Enter / exit AR |
| Musik mati / musik nyala | Mute / unmute music |

She always turns to face you (nengok). In AR, tap the floor to move her.

## How it works

- **Fairy model:** generated + rigged in Meshy (Korean fairy, butterfly wings, 18 animations, 0.5 m tall), `fairy-rigged.glb`.
- **AR:** Three.js + WebXR (`immersive-ar`, hit-test placement).
- **Voice:** Web Speech Recognition (id-ID) + Speech Synthesis (cute girl voice).
- **Music:** original WebAudio Hip Hop loop (no copyrighted songs).

## Files

- `index.html` — the whole experience (single file)
- `three.module.js`, `GLTFLoader.js`, `BufferGeometryUtils.js` — Three.js r160 (local, no CDN)
- `fairy-rigged.glb` — the fairy (23.5 MB, 18 animations)

## License

Fairy model made with Meshy (Pro, commercial license). Code is MIT.
