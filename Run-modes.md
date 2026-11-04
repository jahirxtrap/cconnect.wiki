The backend runs local or public, and public has two providers. Every example
below is written as `python run.py`; `cconnect` takes the same commands.

## Local HTTP (no auth)

```bash
python run.py
```

- Backend listens on `:8723`, no auth.
- **From the same machine** — the desktop app, or a browser on the PC — use
  `http://localhost:8723`. Nothing else to install.
- **From another device**, both it and the PC need **Tailscale**, signed into the
  same account: connect to the PC's tailnet IP (`100.x.x.x`) shown in the
  Tailscale app, e.g. `http://100.x.x.x:8723`. No funnel needed. Tailscale is how
  your phone reaches the PC here, not something the backend itself requires.

## Tailnet HTTPS (no token, never leaves your tailnet)

```bash
python run.py --expose tailnet
```

Runs `tailscale serve --bg 8723`, so the machine answers at
`https://<machine>.<tailnet>.ts.net` with a real certificate — reachable only from
devices signed into your tailnet, never from the internet. No token: the tailnet is
the gate, the same as the local mode. It is what you want when the browser refuses a
plain `http://100.x.x.x` because the page itself came over HTTPS. `Ctrl+C` (or
`cconnect stop`) runs `tailscale serve reset` and the address stops answering.

**Requirement:** Tailscale installed and signed in. HTTPS certificates must be on for
the tailnet, which is the same switch Funnel needs.

## Public HTTPS (token-gated, exposes the PC over the internet)

```bash
python run.py --expose tailscale
```

What this does:

1. Runs `tailscale up` and `tailscale funnel --bg 8723` to publish the backend
   at `https://<hostname>.<tailnet>.ts.net` (port 443).
2. If `PUBLIC_ACCESS_TOKEN` is unset, generates one and persists it in
   `backend/.env` (reused on subsequent runs).
3. Prints the public URL, the token, and a **scannable QR** encoding
   `{"url":"...","token":"..."}` for the mobile app.
4. Gates every `/api/*` route — except `/api/health` — behind
   `Authorization: Bearer <token>`. The WebSocket handshake checks the same.
5. On `Ctrl+C` (or process exit) runs `tailscale funnel --https=443 off` to
   close the funnel.

**Requirement (PC only):** Tailscale installed, signed in, and **Funnel
enabled for this node** in the tailnet ACL. Your device needs only an internet
connection — no Tailscale required.

## Public HTTPS behind your own proxy

```bash
python run.py --expose caddy --public-host cc.example.com
```

Same result as the funnel — public URL, token, QR — but the HTTPS comes from a
reverse proxy you already run instead of Tailscale. Natural fit for a VPS, which
has a public IP and doesn't need a tunnel to be reachable, and for serving more
than one backend from the same machine: each hostname routes to its own port and
keeps its own token. With Caddy that's the whole config:

```
cc.example.com { reverse_proxy 127.0.0.1:8723 }
```

The certificate is Let's Encrypt's, so any name that resolves to the machine
works — your own domain, a free `duckdns.org` subdomain, or nothing at all:
**omit `--public-host` and the backend derives `<user>-<public-ip>.sslip.io`**,
a name sslip.io resolves straight back to that address with no registration. Set
`PUBLIC_HOSTNAME` in `backend/.env` to avoid repeating the flag.

Nothing is started or stopped here: the proxy is a service of its own, so this
mode only publishes where it answers and turns the token on. That means the
hostname has to be one your proxy actually serves — CConnect warns before
printing the QR when the name doesn't resolve to this machine or when nothing is
listening on 443. On a machine behind NAT the sslip.io default can't work, so it
refuses to guess and asks for a hostname instead.

## Detached (leave it running over SSH)

```bash
python run.py --detach --expose tailscale
python run.py --stop
```

Meant for a VPS you reach over SSH: `--detach` prints the URL, token and QR as
usual, then hands the terminal back and keeps the server running in its own
process — closing the session (or the terminal) no longer takes it down. Output
goes to `backend/data/logs/detached.log`, the funnel stays up, and `--stop` shuts
both down. It survives the terminal, not a reboot.

## Run the backend from the desktop app

The desktop app can start the backend for you. In Settings → Local server,
**Source** picks what it runs: **Native**, the installed `cconnect` command,
found on its own or at a path you give, or **Repository**, a backend folder with
Python auto-detected from a virtualenv there, the system's, or a path you pick.
Choose the mode — local, tailnet only, a Tailscale Funnel or Caddy — and with
**Start on launch** on it launches the server when the app opens, showing its
status and, in public mode, the URL and token to connect with. Once the server
is up it adds itself to Environments as Local server, with the token and the
security key when the mode needs them, unless an environment already points at
it; a token or key that changed is updated there instead. It only manages a
server it started; if one is already running, it steps aside.

## Connecting

Open Settings → Environments and add the server: on mobile, scan the QR
(top-right of the dialog) to autofill it from `--expose`'s output; on desktop,
paste the address and token by hand, or let the local server add itself. The
connection becomes active immediately and the chat reconnects.

Each environment can carry its own colour, which takes over the whole app while
it's the active one — a glance tells you whether you're driving your laptop or a
VPS. Leave it unset to keep the accent you picked in Settings, or set it to
dynamic so that environment follows the system colour.

Once you settle on one machine and one project, a **lock** pins them. Close the
padlock next to the active environment, or next to its working directory, and
every picker that would switch them goes quiet — the chat, Shared, Monitor and
the Claude screen show the current one as plain text instead of a menu. The
environments list itself stays open, so there's always a way back.

## Web app

The desktop UI also runs in the browser — the same code, nothing to install.
It's a plain static site, so it can be hosted anywhere and opened from any
browser.

Because the page is served over HTTPS, the browser only lets it reach a backend
over **HTTPS/WSS**, so it pairs with either mode that terminates TLS:
`cconnect expose tailnet` for a backend only your tailnet can reach, with no
token to paste, or `cconnect expose tailscale` for the public Funnel, with its
token. (For that reason the environment form on web offers only HTTPS; the
native apps keep plain HTTP for local backends.) Updating is just a reload. It
is hosted at https://app.cconnect.dev/.

It can also be installed, and then it opens in its own window without the
browser bar. **Install app** in Settings → About opens the browser's own
install dialog on Chrome and Edge; on the iPhone there is no such dialog, and no
way to open one, so it shows the two steps instead: the share button in Safari's
own bar, then *Add to Home Screen*. The entry disappears once it is installed.


## Optional tools

Installing the command, or `pip install -e .` in a checkout, covers everything the
backend imports; the Claude Code CLI is the only hard requirement on top. A handful
of features reach for a program that isn't a Python package, so they're worth
installing if you want the full set — none of them is needed to start the server,
and each one degrades on its own.

- **Tailscale** — the `expose tailscale` mode and its QR pairing. Without it
  you're limited to local access, unless you front the backend yourself.
- **Caddy** (or nginx, or any reverse proxy) — the `expose caddy` mode. Unlike
  the rest of this list it isn't a binary you install and forget: it's a service
  you configure and leave running, and CConnect never starts or stops it.
- **git** — the Claude screen clones plugin marketplaces with it. The backend
  never calls it directly; the CLI does, which is why it's easy to miss.
- **unrar** and **rar** — reading and writing `.rar` in the file manager, one
  binary each. On Windows, WinRAR provides both and the backend finds them under
  `Program Files` without touching `PATH`; on Debian and Ubuntu they're the
  `unrar` and `rar` packages (`unrar-free` is a limited reimplementation and
  chokes on recent archives); on macOS, Homebrew's `rar` formula covers both.
  Every other format the file manager offers works out of the box.
- **Ookla speedtest** — the speed test in Monitor → Network, which otherwise
  reports the CLI as unavailable.
- **Node.js** — the ACP agents the catalog ships as npm packages. Python ones
  install with **uv** when it is on the `PATH`, which also fetches the Python
  version they ask for, and with pip otherwise; binaries need neither.

