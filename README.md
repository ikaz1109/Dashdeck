# Dashdeck LP-1

A dash-mounted record deck for your Spotify library, with a demo crate, synced lyrics, a queue and history, vinyl pressings and two-color themes. It works on Mac and iPhone.

The demo crate works anywhere. Connecting Spotify needs this folder served from your own address, because Spotify only sends you back to a page that you registered.

## Try it on your Mac (5 minutes)

1. Open Terminal in this folder and run `python3 -m http.server 8888`.
2. Open `http://127.0.0.1:8888/` in Safari or Chrome.
3. Create an app at https://developer.spotify.com/dashboard, tick **Web API**, and add `http://127.0.0.1:8888/` as a Redirect URI. Spotify accepts plain http only for 127.0.0.1.
4. In the deck, open **Settings → Spotify, install and help**, paste the Client ID, and press **Connect Spotify**.
5. To make it an app: in Safari choose **File → Add to Dock**, or in Chrome choose **Install Dashdeck** from the address bar.

Start playing something in Spotify on any device first: the deck controls whichever device is active.

## Put it on your iPhone

Your iPhone needs an https address, so host the folder somewhere free:

- **GitHub Pages:** push this folder to a repository, then turn on Pages under Settings → Pages. Your address looks like `https://yourname.github.io/dashdeck/`.
- **Netlify Drop:** drag the folder onto https://app.netlify.com/drop.

Then:

1. Add that exact https address, with its trailing slash, as a Redirect URI in your Spotify app.
2. Open it in Safari on the iPhone, tap **Share → Add to Home Screen**.
3. Open Dashdeck from the home screen, go to **Settings → Spotify, install and help**, paste your Client ID and press **Connect Spotify**.
4. If sign-in finishes in a Safari sheet and shows a code, copy it, close the sheet, and paste it under **Sign-in code**. Home-screen apps keep their storage apart from Safari, and the code lets the app finish signing in.

The phone layout puts the screen on top and the dial and back button underneath. Swipe the screen to move between Now Playing, Lyrics and Queue.

## Good to know

- **Spotify account:** the account that owns the Spotify app needs Premium. Personal-tier apps are for your own non-commercial use.
- **Lyrics:** Spotify's Web API doesn't provide lyrics. Add your own per track by pasting them or loading an `.lrc` file from the Lyrics tab. Timed `.lrc` lines highlight as the song plays. Lyrics are stored only on that device.
- **Queue and history:** in Spotify mode these come from your account. History needs the recently-played permission, so if it says to reconnect, press Connect again.
- **Pressings:** for your real albums the deck checks MusicBrainz for colored vinyl releases, then falls back to colors taken from the cover.
- **Volume:** Spotify doesn't let other apps change the volume when an iPhone (and some speakers) is the playing device. Use the device's own buttons; on those devices the dial scrubs through the song instead. Volume works when Spotify plays on a Mac, PC or most Connect speakers.
- **Offline:** after the first visit the deck opens from its cache, and demo mode works with no connection.
