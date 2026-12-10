# Watch Together (web)

Watch a YouTube video together with friends, in perfect sync. Create a room,
share the 6-character code (or the room link), paste a YouTube link, and
everyone in the room sees the same video at the same moment — play, pause and
seek stay in sync, and there is a live chat in the room. No account needed.

This is a single static file (`index.html`, vanilla JavaScript). The Android
app speaks the exact same sync protocol, so web and Android users can watch
in the same room together.

**Live:** https://techbotinc.github.io/Watch2gether/

## How sync works

- Backend is **Firebase Realtime Database** (Spark free plan). Each room is
  one node, `rooms/{CODE}`, with three children:
  - `state` — `{ videoId, isPlaying, position, sentAt, by }`. Anyone loading,
    playing, pausing or seeking writes the new state immediately; the host
    (earliest-joined member) also writes a heartbeat every 5 seconds while
    playing. Receivers extrapolate the position from `sentAt` and correct
    drift beyond 1.5 seconds. A late joiner reads `state` once, then listens
    for changes, so they land at the right moment.
  - `presence/{clientId}` — `{ name, joinedAt }`, removed automatically on
    disconnect (`onDisconnect().remove()`). Powers the "N watching" count and
    the joined/left lines in chat.
  - `messages/{pushId}` — `{ clientId, name, text, ts }`, last 50 shown.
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
