<div align="center">

# 📸 kat's photobooth ✎

**a hand-drawn photobooth that's always open. no coins needed.**

made with ♡ for Kat (aka Kitty Kat Meow) by Eva, for her birthday on Dec 20

<a href="https://eva-yueng.github.io/kats-photobooth/"><img src="https://img.shields.io/badge/step_inside_the_booth-%E2%86%92-f9cdd8?style=for-the-badge&labelColor=262626" alt="step inside the booth"></a>

![phone](https://img.shields.io/badge/works_on-iPhone_%26_Android-fbfaf5?style=flat-square&labelColor=262626)
![desktop](https://img.shields.io/badge/and-desktop-fbfaf5?style=flat-square&labelColor=262626)
![offline](https://img.shields.io/badge/works-offline-fbfaf5?style=flat-square&labelColor=262626)
![private](https://img.shields.io/badge/photos-never_uploaded-fbfaf5?style=flat-square&labelColor=262626)

<img src="docs/hero.png" alt="Kat's photobooth on three phones: the booth outside, the camera inside, and a finished pink photostrip" width="100%">

</div>

---

## ✦ the vibe

You're always hunting for a photobooth, and there's never one around when you want one. So here's one that lives on your phone. Step inside, strike four poses, and a real-looking strip drops down the chute. And when you're craving the real thing, it finds you a booth nearby, anywhere in the world.

<div align="center">
<img src="docs/walkthrough.gif" alt="walkthrough: step inside, press start, strip prints, saved to my strips, find a booth" width="300">
</div>

## ✦ what's inside

| | |
|---|---|
| 🎭 **step inside** | tap the red curtain and it opens. the booth's camera is waiting for you |
| 🔴 **press start** | green light means ready. 3‑2‑1, flash, *click*, four poses |
| 🎞️ **the drop** | "PHOTOS READY IN 3 sec." and your strip slides down the chrome chute |
| 🎀 **make it cute** | pink, white, black, cream, sky, mint, lilac or butter strips, plus mix-and-match stickers (⭐ stars, 🐱 cat, 🐹 hamster) |
| 📼 **the video** | every session is recorded with sound, sized for stories |
| 💾 **save it** | straight to your camera roll, or share, print, or post |
| 🗂️ **my strips** | every strip stays on your phone, sorted by year and month, forever |
| 🗺️ **find a booth** | real booths near you on a map, labelled vintage film or digital, with directions and photos |
| 🐱 **the cat** | tap for a meow, hold for a purr. tap 7 times for a secret |

## ✦ peek inside

<div align="center">
<img src="docs/start.png" width="19%" alt="the booth from outside">
<img src="docs/booth.png" width="19%" alt="inside the booth">
<img src="docs/delivery.png" width="19%" alt="strip dropping down the chute">
<img src="docs/strip.png" width="19%" alt="your photostrip">
<img src="docs/my-strips.png" width="19%" alt="my strips, by year">
</div>

## ✦ find a real booth, anywhere

Type any **city, state/province, country** (like *Mississauga, Ontario, Canada* or *Beijing, China*), tap **booths near me**, or drag the map and tap **search this area**.

- 🗺️ live booths from **OpenStreetMap**, including classic booths, Photomaton, Fotoautomat, purikura and Korean-style self-photo studios (Life4Cuts, Photoism, Haru Film…)
- ✅ hand-checked picks from booth guides and city blogs, labelled **vintage film** (real chemical booth) or **digital**
- 🔎 one-tap live search on **Google Maps, TikTok and Instagram** for brand-new spots, plus **小红书** in China and **Naver Map** in Korea
- 🚫 event-rental companies and closed booths are filtered out

<div align="center"><img src="docs/desktop-finder.png" width="70%" alt="booth finder on desktop with a map and list"></div>

## ✦ put it on your phone like an app

**iPhone:** open the link in Safari → Share → **Add to Home Screen**. It shows up as *Kat's Photobooth* and opens full screen.
**Android / desktop Chrome:** tap **get the app** on the start screen.

---

<details>
<summary><b>🛠️ for Eva: settings & how it's built</b></summary>

**Personalise.** Open `index.html` and find `CONFIG` near the top of the script: the welcome note (`birthdayNote` / `note`), `signoff`, `caption`, and `memoryVideo` (drop a video next to `index.html` and put its file name here).

**Even better booth finder (optional).** In places OpenStreetMap barely covers, like Beijing or Montréal, the finder can also ask Google Places. Create an API key in Google Cloud (enable *Places API (New)*), restrict it to `eva-yueng.github.io/*`, and paste it into `placesKey`. The free monthly allowance easily covers one person.

**How it's built.** One static page (no frameworks, no server): canvas for the film looks and the strip, MediaRecorder for the video, IndexedDB for *my strips*, Leaflet + OpenStreetMap for the map, and a service worker so it works offline. Hosted on GitHub Pages.

**Privacy.** Photos and videos never leave the device. Location is only used for the search you tap.

</details>

<div align="center">

<sub>hamster drawn by a friend and used with permission · map data © OpenStreetMap contributors</sub>

**happy birthday, Kitty Kat Meow ♡**

</div>
