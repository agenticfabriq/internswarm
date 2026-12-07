# Install a server with your coding agent

Copy everything below the line into Claude Code or Codex, on a computer that
can reach your server over SSH: a work laptop on a VPN, say, where InternSwarm
itself is not installed. Your agent installs the InternSwarm server there,
sets it up, and puts it on the InternSwarm hosted relay, so the desktop app on
another computer, one that cannot reach the server directly, connects through
the relay.

You need:

- SSH access to the server, a Mac on Apple silicon or Linux on x86_64 or
  arm64.
- An account on the hosted relay, a paid service: see
  [Operating InternSwarm](operating.md) under "Hosted Relay".
- A browser to approve one code in. Your phone works.

The server's password never appears in your conversation with the agent. The
agent makes it on the server, and you read it yourself, in your own terminal.

---

You are installing an InternSwarm server on a machine I reach over SSH, and
putting it on the InternSwarm hosted relay, so the InternSwarm desktop app on
another computer of mine can connect to it. InternSwarm runs coding agents in
terminals a server owns. Its operating guide, for anything this message does
not cover:
https://raw.githubusercontent.com/agenticfabriq/internswarm/main/docs/operating.md

Run every command on the server, through SSH. Stop and ask me whenever
something here does not match what you find.

## Secrets: the rules for every step

The server gets a password and you get a sign-in token. Neither may appear in
this conversation, or where another user of the server could see it:

- Never print either one, and never `cat` a file that holds one.
- Never put either in a command's arguments. Another user sees those in `ps`,
  and the shell keeps them in its history. So: no password typed into a
  `curl -d`, and no `-H "Authorization: Bearer ..."` built from a command
  substitution. Build a request body from the file and pipe it to `curl
  --data @-`. Give the token header from a file with `-H @<file>`.
- Make every file that holds one under `umask 077`.
- Send every request to the server with `curl --noproxy '*'`. A proxy setting
  in the environment (`http_proxy`, `ALL_PROXY`) applies to `127.0.0.1` too,
  and would carry the password and the token through the proxy.
- Never run with `set -x`, and read only the fields you need from a response,
  never the whole body.

## 1. Ask me first

Ask these in one message, then wait for my answers:

1. The SSH command that reaches the server, such as `ssh me@build-box`.
2. Do I have a hosted relay account? If not, stop: I need one first.
3. Does the server reach the internet only through an HTTP proxy? If so,
   which one?

## 2. Check the server

- `uname -sm` must be `Darwin arm64`, `Linux x86_64` or `Linux aarch64`.
- Look for an InternSwarm server already there: `systemctl --user status
  iswarm` on Linux, `launchctl list ai.internswarm.server` on a Mac, or
  `~/.local/share/iswarm`. On a Mac, look too for the desktop app's data,
  `~/Library/Application Support/iswarm`: that Mac runs its own server, and
  this message is for a machine without the app. If you find any of these,
  stop and ask me.
- Check the two ports a server takes are free: 7822 for its HTTP listener and
  8443 for its HTTPS one, both on `127.0.0.1`. On Linux, `ss -ltn` must show
  neither (it lists every user's sockets). On a Mac, `nc -z 127.0.0.1 7822`
  and `nc -z 127.0.0.1 8443` must both fail: `lsof` without root sees only
  your own processes, and a port another user holds would look free. Another user's InternSwarm server on the same machine holds them,
  and a second server's relay traffic would then reach that one instead. If
  either is taken, stop and ask me. If I say to use others, put
  `ISWARM_PORT=<port>` and `ISWARM_HTTPS_PORT=<port>`, each one free, in
  `~/.config/iswarm/iswarm.env` before you install.
- Check `python3 -c 'print(1)'` prints `1`: every step below uses it to build
  and read requests. On a Mac without Apple's developer tools, `python3`
  offers to install them instead; then stop and ask me.
- Check it reaches GitHub: `curl -fsSI https://github.com -o /dev/null`. With
  a proxy, run every `curl` with `HTTPS_PROXY` set to it.

## 3. Install

```bash
curl -fsSL https://github.com/agenticfabriq/internswarm/releases/latest/download/install.sh | sh
```

It checks the release's checksums, installs the server as a user service,
and prints where its config is: `~/.config/iswarm/iswarm.env`.

- With a proxy, add `HTTPS_PROXY=<the proxy>` to `iswarm.env`, then restart
  the server: `systemctl --user restart iswarm` on Linux, `launchctl kickstart
  -k "gui/$(id -u)/ai.internswarm.server"` on a Mac. The relay's tunnel takes
  its proxy from there.
- On Linux, the server runs after I log out only if my user lingers. If the
  installer says it could not turn that on, ask me to run
  `sudo loginctl enable-linger $USER` once.
- Then run `~/.local/share/iswarm/app/current/scripts/verify-install.sh`.

The server listens on `127.0.0.1`, on the port `ISWARM_PORT` sets in
`iswarm.env`, 7822 if it sets none. Every request below goes to
`http://127.0.0.1:<that port>`. In these commands it is `$BASE`:

```bash
PORT=$(sed -n 's/^ISWARM_PORT=//p' ~/.config/iswarm/iswarm.env | tail -1)
BASE="http://127.0.0.1:${PORT:-7822}"
```

## 4. Make the password

```bash
umask 077 && mkdir -p ~/.config/iswarm && printf '%s' "$(openssl rand -hex 16)" > ~/.config/iswarm/first-password
```

Hex only, and no newline at the end: I will type it later, and a stored
newline would never match. Do not print it.

## 5. Turn on remote access and set the password

While remote access is off, the server takes requests from its own machine
without a sign-in. Read its settings first:

```bash
curl -fsS --noproxy '*' "$BASE/api/local-server/settings" | python3 -c 'import json,sys; s=json.load(sys.stdin); print(s["username"], s["remote_access_enabled"], [p["field"] for p in s["pinned"]])'
```

- `pinned` lists settings that `iswarm.env` fixes, each by its `field`. If
  one is `remote_access_enabled` or `password`, back up `iswarm.env`, comment out
  its `ISWARM_REMOTE_ACCESS_ENABLED`, `ISWARM_AUTH_PASSWORD` and
  `ISWARM_AUTH_PASSWORD_HASH` lines, restart the server, and read the
  settings again. Never write the password into `iswarm.env`. Left in the
  file, it could only be changed there, over SSH. Set as below, I can change
  it later from the app.
- Note the `username` (usually `admin`).

Then set both, the body built from the file:

```bash
python3 -c 'import json,sys; print(json.dumps({"remote_access_enabled": True, "password": open(sys.argv[1]).read().strip()}))' ~/.config/iswarm/first-password \
  | curl -fsS --noproxy '*' -X PUT -H 'Content-Type: application/json' --data @- "$BASE/api/local-server/settings" -o /dev/null -w '%{http_code}\n'
```

Without `python3`, `jq -n --rawfile p <file> '{remote_access_enabled: true,
password: ($p | rtrimstr("\n"))}'` builds the same body. Expect `200`.

## 6. Sign in once

From here on, the server asks for a sign-in. Sign in once and keep the token
in a file. The server allows five sign-ins a minute, so reuse the file for
every request after this.

```bash
python3 -c 'import json,sys; print(json.dumps({"username": sys.argv[2], "password": open(sys.argv[1]).read().strip()}))' ~/.config/iswarm/first-password admin \
  | curl -fsS --noproxy '*' -H 'Content-Type: application/json' --data @- "$BASE/api/auth/login" \
  | (umask 077; python3 -c 'import json,sys; print("Authorization: Bearer " + json.load(sys.stdin)["token"])' > ~/.config/iswarm/agent-token)
```

Use the `username` from step 5 in place of `admin` if it differs. The answer
holds the `token`, which goes straight into the file and is never shown.

## 7. Start relay sign-up

```bash
(umask 077; curl -fsS --noproxy '*' -H @"$HOME/.config/iswarm/agent-token" -H 'Content-Type: application/json' \
  --data '{"region":"auto"}' "$BASE/api/server/relay/enroll/begin" > ~/.config/iswarm/enroll.json)
python3 -c 'import json; d=json.load(open("'"$HOME"'/.config/iswarm/enroll.json")); print(d["user_code"], d["verification_uri_complete"], d["expires_in"])'
```

Show me the `user_code` and the link (`verification_uri_complete`). I open it
in any browser, sign in to the relay portal, and approve the code. It lasts
`expires_in` seconds.

## 8. Wait for the relay

Poll every five seconds with the `device_code` and `region` from
`enroll.json`, and `follows_issuing` set to `true`, so a poll answers at once
while the certificate is being made instead of waiting for it:

```bash
python3 -c 'import json; d=json.load(open("'"$HOME"'/.config/iswarm/enroll.json")); print(json.dumps({"device_code": d["device_code"], "region": d["region"], "follows_issuing": True}))' \
  | curl -sS --noproxy '*' --max-time 300 -H @"$HOME/.config/iswarm/agent-token" -H 'Content-Type: application/json' --data @- "$BASE/api/server/relay/enroll/poll" \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d.get("status"), ((d.get("settings") or {}).get("relay") or {}).get("hostnames"))'
```

The answer's `status`:

- `pending`: I have not approved yet. Keep polling until the code expires.
- `issuing` or `awaiting_certificate`: approved, and the server's certificate
  is being made, which takes about two minutes. Keep polling. An
  `awaiting_certificate` answer needs one more poll to finish.
- `expired`, or an error that mentions `expired_token`: the code ran out.
  Tell me, then go back to step 7 for a new one.
- `connected`: done. Its `settings` hold the hostname, in `relay`, as the
  first of `hostnames`.

## 9. Finish

First check that the relay reaches this server, with the token:

```bash
curl -fsS --noproxy '*' --max-time 60 -H @"$HOME/.config/iswarm/agent-token" "$BASE/api/server/admin/reachability" \
  | python3 -c 'import json,sys; r=json.load(sys.stdin); p=r.get("probe") or {}; print(r["listener_https"].get("state"), p.get("reachable"), p.get("error"))'
```

The answer's `listener_https` must have the `state` `bound`, and its
`probe`, a request to the hostname from this machine, must be `reachable`.
`connected` alone does not prove it: the server reports it once the relay
accepts it, even when its HTTPS listener failed to start, and a
`bind_failed` listener usually means another server on this machine holds
its HTTPS port. The listener and the tunnel come up a few seconds after
`connected`, so check again every five seconds for up to a minute. If either
still fails then, stop and tell me what it says, and do not give me the
hostname or the password command.

Then delete the token and the sign-up file:
`rm ~/.config/iswarm/agent-token ~/.config/iswarm/enroll.json`.

Then tell me:

1. In the InternSwarm desktop app on my other computer, open Settings,
   Connect to Servers, and add `https://<the hostname>`. Sign in as the
   `username` from step 5.
2. The password is in `~/.config/iswarm/first-password` on the server. I read
   it **in my own terminal, not through you**: a command you run, or one I
   type here with `!`, lands in this conversation. Write the exact command for
   me: the SSH command from step 1, followed by `cat
   ~/.config/iswarm/first-password`.
3. Once I am signed in, I can change the password in the app (Settings,
   Sharing, with that server selected), and I delete the file with the same
   SSH command followed by `rm ~/.config/iswarm/first-password`.
