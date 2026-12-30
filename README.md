# PulseDeck

PulseDeck is a dark, mobile-first Spotify controller built as a single-file web app (`index.html`) with PKCE login, NL/EN switching, track and album search, device switching, and 3 customizable **Quick Grabs** (long-press with confirmation to remove).

### Recommended devices
A **laptop or PC** is recommended for the initial Spotify Developer setup and Client ID configuration, though daily playback and **Quick Grabs** also work on a **phone** (add to Home Screen for a full-screen feel).

## How to set up Spotify and run it on another device

1.**Require Premium:** Make sure the user has an active **Spotify Premium** account, as playback control (`play`/`pause`/seek/device transfer) requires it.
3. **Create a Spotify Developer app (owner):** Go to `developer.spotify.com/dashboard`, create an app, open its settings, add `https://hielkedv.github.io/PulseDeck/` under **Redirect URIs**, save, and copy the **Client ID**.
2. **Allow other users (Developer Mode):** If someone else wants to use it while the app is in Development Mode, add their **name and Spotify account email** under **Users and Access** in the Spotify Developer Dashboard and save.
4. **Wake Spotify first:** Open the official Spotify app on a phone, speaker, or PC and start playing briefly so an active device appears.
5. **Open and log in with PKCE:** Go to `https://hielkedv.github.io/PulseDeck/` in Safari or Chrome, paste the **Client ID**, and approve the Spotify login prompt.
6. **Set up Quick Grabs:** Tap an empty Grab slot to pick an **Album** or **Single track**, or use **★** in Search or Playlists to pin one. Long-press a filled Grab slot to remove it after confirmation. All tokens, settings, search history, and grabs stay local in that browser's `localStorage`.
All Spotify data, tokens, Client IDs, settings, search history, and Quick Grabs stay local in your own browser (`localStorage`)—nothing is sent to or stored on a PulseDeck backend server or open to the public.
