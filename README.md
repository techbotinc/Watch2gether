# Watch Together (web)

Watch a YouTube video together with friends, in perfect sync. Create a room,
share the 6-character code (or the room link), paste a YouTube link, and
everyone in the room sees the same video at the same moment — play, pause and
seek stay in sync, and there is a live chat in the room. No account needed.

This is a single static file (`index.html`, vanilla JavaScript). The Android
app speaks the exact same sync protocol, so web and Android users can watch
in the same room together.

## Features

- **Video queue** — add videos with "Add to queue"; the list shows thumbnails
  and who added each video. Tap an item to play it now, or remove it. When
  the current video ends, the host automatically plays the next queued video.
- **Reactions** — heart, thumbs up, star and flame buttons send a reaction
  that floats up over the video for everyone in the room.
- **Host lock** — the host can turn on "Only host can control" so only the
  host can load, play, pause, seek and change speed. Everyone can still chat,
  react and add to the queue.
- **QR invite** — the share button opens an invite sheet with a QR code, the
  room code and copy buttons for the room link and code.
- **Recent rooms** — the home screen lists up to 5 recently joined rooms for
  one-tap rejoining (stored locally in `wt_recent_rooms`).
- **Speed sync** — playback speed (0.5x–2x) is shared with the room, so
  everyone watches at the same speed and position.
- **Typing indicator** — the chat shows who is currently typing.
- **Audio-only by default (low data)** — every fresh load and room entry
  starts in audio-only mode: the player area shows blurred artwork with a
  headphones icon, "Audio only (low data)" and a play/pause indicator, while
  the hidden YouTube player keeps playing in sync. Tap the artwork or the
  "Watch video" button to see the video; "Audio only" switches back. The
  choice is personal (allowed even under host lock), is not saved across
  fresh loads, and is shown to the room as a headphone/videocam badge on
  each presence avatar (`presence/{clientId}/mode`). Audio mode also asks
  YouTube for its lowest playback quality — that is a hint YouTube may
  ignore, so data savings are not guaranteed.
- **Chat above the keyboard** — on mobile the room height follows the
  visual viewport, so when the on-screen keyboard opens the chat list
  shrinks and the message input stays pinned visible above the keyboard,
  scrolled to the latest message.

**Live:** https://techbotinc.github.io/Watch2gether/

## How sync works

- Backend is **Firebase Realtime Database** (Spark free plan). Each room is
  one node, `rooms/{CODE}`, with three children:
  - `state` — `{ videoId, isPlaying, position, sentAt, by, action, playbackRate }`. Anyone loading,
    playing, pausing or seeking writes the new state immediately; the host
    (earliest-joined member) also writes a heartbeat every 5 seconds while
    playing. Receivers extrapolate the position from `sentAt` and correct
    drift beyond 1.5 seconds. A late joiner reads `state` once, then listens
    for changes, so they land at the right moment.
  - `presence/{clientId}` — `{ name, joinedAt, typing, mode }` (`mode` is `"audio"` or `"video"`), removed automatically on
    disconnect (`onDisconnect().remove()`). Powers the "N watching" count and
    the joined/left lines in chat.
  - `messages/{pushId}` — `{ clientId, name, text, ts }`, last 50 shown.
  - `queue/{pushId}` — `{ videoId, addedBy, addedByName, ts }`, played in
    order; `reactions/{pushId}` — `{ clientId, name, type, ts }`;
    `settings` — `{ hostLock, hostId }` for the host lock.
- Echo suppression: while applying a remote change, the local player does not
  write it back, so sync never loops. Your own state writes are recognised
  by the `by` client id and ignored on the way back in.
- Connection state comes from Firebase's `.info/connected`; the sync pill
  shows Connecting / Reconnecting / Waiting for video / In sync honestly.
- Your name, last room and last video position are kept in `localStorage`
  (`wt_name`, `wt_last_room`, `wt_client_id`), so rejoining the same room
  restores the video locally before live room state takes over.
- Room links use a deep link: `index.html?room=K7P2QX` pre-fills the code.

## Security note

- The Firebase web config in `index.html` is **public by design** — it
  identifies the project, it is not a secret. Access is controlled by the
  Realtime Database rules.
- The rules only allow reading/writing inside a single room node
  (`rooms/{CODE}/...`) and validate the shape and length of every write
  (video id format, message length, field types). The rooms list itself
  cannot be listed or enumerated, so a room is only reachable by someone who
  knows its exact code.
- The **room code is the shared secret**: anyone who knows the 6-character
  code can join that room, read its chat and control playback. Share codes
  and room links only with people you want in the room, and use a fresh code
  per session. Codes use an unambiguous alphabet (no `0/O`, `1/I/L`) and are
  generated with a cryptographic random source.
- Chat is stored in the room node (last 50 messages are shown); do not share
  sensitive information in room chat.

## Configuration

At the top of the script in `index.html` there is a single config block.
It is already filled in with the live project's public web config
(project `watch-together-1a395`, Realtime Database in asia-southeast1).
To point the app at a different Firebase project, replace the values with
that project's web app values from the Firebase console
(Project settings → Your apps → Web app):

```js
const FIREBASE_CONFIG = {
  apiKey: "",
  authDomain: "",
  databaseURL: "",   // Realtime Database URL, e.g. https://<project>-default-rtdb.firebaseio.com
  projectId: "",
  storageBucket: "",
  messagingSenderId: "",
  appId: ""
};
```

Until `apiKey` and `databaseURL` are filled in, the app honestly shows
"Sync server is not configured yet." instead of pretending to connect. The
Realtime Database must exist in the project (Build → Realtime Database) with
the room rules applied; the free Spark plan is enough for this app.

## Run locally

Any static file server works, for example:

```sh
python3 -m http.server 8000
# then open the served index.html in a browser
```

(A local server is recommended over opening the file directly, because the
app uses ES modules.)

## Deploy

The repository already contains a GitHub Pages workflow
(`.github/workflows/static.yml`) that publishes the whole repository on every
push to `main`. Push, and the site is live at
https://techbotinc.github.io/Watch2gether/ — no build step.
