# Kat's Photobooth ✎

A hand-drawn photobooth for Kat that's always open, on her phone or her computer. The booth is sketched in pencil, and the strips come out like a real booth's, in warm black and white.

## What it does
- **Start screen:** the booth from outside, with a red curtain and Eva's friend's drawing standing next to it. Tap the curtain and it opens, and she's inside. Eva's note shows here the first time (and on her birthday); after that there's a "read Eva's note" link.
- **Group shots:** photos are wide so everyone fits, with 5 seconds per pose (changeable in settings).
- **Layout:** classic strip or a 2 × 2 grid card (great for groups).
- **Birthday touches:** a countdown on the start screen in the 30 days before Dec 20, and confetti when her strip prints on the day.
- **Add to phone:** after the first strip on a phone, a short illustrated guide shows how to put the booth on the home screen.
- **Get the app:** on the start screen. On Android/desktop Chrome it installs the booth; on iPhone it shows the 3 Add to Home Screen steps.
- **Desktop:** same centred booth as on the phone, sized to fit the window; the booth finder shows the map beside the list.
- **Sounds:** can be switched off in settings.
- **Booth:** a pencil-sketch booth with the real camera inside. The green light means ready, and she presses the red button. Then a 3‑2‑1 countdown, flash and shutter sound for 3 or 4 poses.
- **Strip look:** 8 border colours (pink, white, black, cream, sky, mint, lilac, butter), stickers she can mix (gold stars, cat, hamster), rounded photos, gold star stickers on the photo corners, little hand-drawn hearts, stars and sparkles on the border, and a handwritten "kat's photobooth ♡" with the date and the cat at the bottom. She can switch colours after taking it.
- **The strip:** after the last photo, a chrome delivery window appears under a little metal sign ("PHOTOS READY IN 3 sec."), with the blob peeking beside it. The strip develops, then drops down the chute and lands with a clunk. Tap it to take it out.
- **Photos aren't flipped:** they're saved the way she sees them in the preview. There's a setting to flip them.
- **Session video:** a 9:16 video of the countdown and flashes, ending with the strip printing. It's ready for Instagram Stories.
- **Save for stories:** the strip on a mustard tile wall, sized for Instagram Stories or a lock screen.
- **Sharing:** "send this booth to a friend" shares the link; the link shows a drawn preview of the booth in iMessage, WhatsApp and Instagram DMs.
- **Desktop:** press space to step inside and to start a session.
- **Your photostrip page:** the strip in the middle with a handwritten "your photostrip!" and arrow, and four buttons: download, share, print, restart. Save video, save for stories and the colour/film options sit underneath as small links.
- **Save to Photos:** on iPhone, "save" opens the share sheet, where she taps *Save Image* or *Save Video*. On a computer, the file downloads.
- **The cat:** a little doodle cat stands on the booth. Tap it to hear a meow and see hearts. Press and hold for a purr. Its eyes follow her finger, it wags its tail, and it cheers her on during the countdown. Tap it 7 times for a note from Eva. Settings has "put the little cat on my strips".
- **My strips:** every strip she takes is kept on her device, grouped by year and month (older years fold away), with thumbnails that load as she scrolls, so it stays fast even with hundreds.
- **Find a booth:** combines OpenStreetMap with booths from booth guides and blogs (Booth Beacon, Photoautomat, Fotoautomat Wien, Curiocity) for Vancouver and Vienna, labels each as vintage film or digital (with a "vintage film only" filter), shows each booth's address, and has a photos link for every booth. A real map with her as the little cat and booths as numbered pins, plus her neighbourhood name. Tap "booths near me" or type a city. Booths show up on a hand-drawn radar with her as the cat in the middle, plus a list with walking time and a directions button that opens Maps. It remembers her last search.
- **No camera?** Settings has "make a strip from your photos".
- Works offline after the first visit. Nothing is uploaded anywhere.

## 1. Put it online (needs HTTPS for the camera)
Pick one of these. All are free.

**Netlify Drop (easiest, about 2 minutes).** Go to app.netlify.com/drop, make a free account, and drag this whole folder onto the page. You get a link like `kitty-kat-booth.netlify.app`. You can rename it in Site settings.

**GitHub Pages.** Create a **public** repo (Pages from a private repo needs a paid plan) and upload these files. Then go to Settings → Pages → Deploy from branch → `main` / root. The link will be `yourname.github.io/repo-name`.

**Your own site.** Upload the folder as a subfolder, e.g. `evayueng.com/kat`.

Note: opening `index.html` straight from your computer won't turn on the camera. It has to be served from an `https://` link.

## 2. Put it on Kat's iPhone
1. Open the link in **Safari**.
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. It shows up as "Kat Booth" with its own icon and opens full screen like an app. The first time she presses Start, she taps **Allow** for the camera.

On a computer, Chrome or Edge shows an "Install" icon in the address bar. Otherwise a bookmark works.

## 3. Personalise (optional)
Open `index.html` and find `CONFIG` near the top of the script:
- `birthdayNote` / `note` / `signoff`: the welcome note. The birthday version shows during the week of Dec 20 (and on her first visit in December); the everyday one shows otherwise.
- `caption`: default words under the photos (empty = clean strip, like a real booth).
- `memoryVideo`: to show the video you two made in the welcome card, put the file in this folder (e.g. `memory.mp4`) and set `memoryVideo: 'memory.mp4'`. Keep it under ~50 MB.

Updates to the page show up on her phone right away; the saved copy is only used when she's offline.
