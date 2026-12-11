# Voice Party: video calls with funny voices and faces

A group video call app for friends (up to 8 people, best with 5–6). During the call, everyone can change their **voice** and their **face** live, play **sound effects** and send floating **emoji reactions**. It runs in Chrome on Android and installs on the home screen like a normal app.

## What's inside the call

| Tab | What it does |
|---|---|
| **Voice** | 11 voices: Normal, **One** and **Two** (each copies the pitch and tone of a real voice recording, adjusting to whoever is talking), Chipmunk, Baby, Giant, Monster, Robot, Alien, Wobbly, Radio. Also a "Hear me" switch (only use it with earphones). |
| **Face** | 12 video filters: Normal, Big face, Tiny face, Twins, Jelly, Swirl, Thermal, Comic, Pixel, Alien, Old film, Disco |
| **Sounds** | Soundboard everyone hears: Air horn, Ba dum tss, Boing, Pew pew, Sad trombone, Applause, Dun dun dun, Crickets |
| **React** | Emojis that float up on everyone's screen |

**Full screen:** tap anyone's video to see just them on the whole screen (each person picks their own view). Small buttons float on top: 🎤 mic, 🎭 voices, 😎 face filters, 🔊 sounds, 😂 reactions. They fade after 4 seconds; tap the video to bring them back. Tap ✕ or use the phone's back gesture to return to everyone.

Bottom buttons: **Mic** on/off, **Camera** on/off (camera off = voice-only call), **Flip** (front/back camera), **Leave**.

**Fun lab** (on the home screen): try everything alone and **record a 30-second video clip** with your filter and voice. Then share it to Instagram, WhatsApp or anywhere.

## Putting it online (GitHub Pages, free)

This repository is **private**. Free GitHub accounts can only host websites from **public** repositories, so do this once:

1. On GitHub, open this repository, then **Settings**.
2. Scroll to the bottom ("Danger Zone"), tap **Change visibility**, and choose **Make public**.
3. In **Settings**, tap **Pages**. Under "Branch", choose **main** and **/ (root)**, then tap **Save**.
4. Wait 1–2 minutes. The app will be at: **https://agryu-in.github.io/video-app/**

## Using it with your gang

1. Open the link in **Chrome**. Tap **⋮**, then **Add to Home screen** (or **Install app**).
2. Type your name, tap **Start a video call**, and allow the camera and microphone.
3. Tap **Invite** and send the link on WhatsApp or Instagram. Friends open it, type their name and tap **Join call**.
4. Mess around with the Voice, Face, Sounds and React tabs.

**Tips**

- **Wear earphones.** Without them, the phone speaker feeds your friends' voices back into your mic.
- Keep the app on screen during the call. If you switch to another app, your video pauses.
- On slow mobile data with 6 people, turn some cameras off. Every phone sends video to every other phone.

## Why it can't change your voice inside Instagram calls

Android doesn't let one app change the camera or mic inside another app's call. So the effects work in Voice Party calls, and clips from the Fun lab can be posted anywhere.

## Launching it on the Play Store and selling it

1. Go to **pwabuilder.com**, paste your app's link, and choose **Package for stores, then Android**. It builds the Play Store file for you, with no coding.
2. Create a **Google Play Console** account (one-time fee of US$25) and upload that file.

Before you grow beyond friends, have a developer (or Claude) upgrade these:

- **Call server.** The app uses the free public PeerJS server to connect phones. A real product should run its own (the open-source "PeerJS server" runs on any cheap host).
- **TURN relay.** Some mobile networks block direct phone-to-phone video. A paid relay (Twilio, Metered, Cloudflare) fixes that.
- **Bigger rooms.** Every phone sends video to every other phone, which tops out around 6–8 people. Larger rooms need a media server such as LiveKit.
- **Privacy policy.** The Play Store requires one for apps that use the camera and microphone.
- **Money ideas.** Free basic effects, with paid voice and face packs, or a one-time "Pro" unlock.

## Changing things yourself

- **The name:** search for "Voice Party" in `index.html` and `manifest.json`.
- **Colours:** in `index.html`, change `--red:#ff4f2e` and `--yellow:#ffc93c`.
- **Voices:** the list starts at `const EFFECTS` in `index.html`. In `pitch(1.8)`, 1.8 means 80% higher; numbers below 1 give deeper voices.
- **Face filters:** the list starts at `const FACES`. The visual code lives in `FRAG`.

## Files

`index.html` (the whole app), `peerjs.min.js` (calling library), `manifest.json` + `sw.js` + icons (installable app).
