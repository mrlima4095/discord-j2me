# HTTP proxy for Discord J2ME
Discord API proxy which reduces data transfers by up to 90% by not sending data that the Discord J2ME client doesn't use.

## Installation
1. Install Node.js.
2. Open a terminal in this directory and run `npm i`.
3. If you want to use a different port, set the `PORT` env var (default 8080).
4. Run `node .` to start the server.

## MIDPlay fork notes
This copy is derived from `third_party/discord-j2me/proxy` (the embedded fork at
`mrlima4095/discord-j2me`), including the `/api/v9/users/@me/mentions` route.

It forwards requests to Discord with a browser-like `User-Agent: Mozilla/5.0`
and **no** `X-Super-Properties`, matching the profile used by `~/disc.py`. The
upstream proxy's old Android impersonation (`262.5`, build `3463`) was getting
tokens revoked from datacenter IPs. Set `USE_MODERN_ANDROID_PROPS=1` only if a
client specifically needs Android properties.