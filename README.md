# valheim-arm

**The official Linux Valheim server, emulated just enough to run on ARM.**

Valheim has no ARM build. It does have an official **x86_64 Linux** dedicated
server, and this image runs it under [Box64](https://github.com/ptitSeb/box64).
Box64 emulates only the game's own code: calls into the system libraries (libc,
pthread, libstdc++, libm) are redirected to their **native ARM64** versions.
There is no Windows compatibility layer and no X server, so the server runs as a
single process tree.

The image carries only what the server needs at runtime, and the server itself
runs unprivileged. See [Security](#security).

The result is a **295 MB** image running Valheim **1.0** on a Raspberry Pi 4, an
Ampere/Graviton VM, an Apple Silicon Docker Desktop, or any other ARM64 host.

> [!IMPORTANT]
> **This image is lightly tested.** It has been exercised on a single server,
> with one world and a handful of players, and not much beyond that. It has not
> been tested on Raspberry Pi hardware, across a range of ARM CPUs, with mods, or
> at any scale. **Crossplay does not work** — see [Crossplay](#crossplay). Treat
> it as working-but-unproven, keep your own backups, and please
> [open an issue](../../issues) with what you find.

---

## Quick start

```bash
git clone https://github.com/BastienPoP/valheim-arm.git
cd valheim-arm
cp .env.example .env        # then edit SERVER_PASSWORD
docker compose up -d
docker compose logs -f
```

The server is ready when the log prints:

```
Opened Steam server
```

`Game server connected` comes earlier, while the world is still loading. With a
saved world, `ZDOMan.LoadChunks done` comes just before the ready line; a new
world has nothing to load, so that line does not appear on a first start.

First start downloads ~2 GB of game files through SteamCMD and takes a few
minutes. Later starts only check for updates.

Then join from the game: **Start game → Select character → Join Game → Join IP**,
and enter `<host-ip>:2456`.

### Without compose

The two directories must belong to UID 1000 — see [Ownership](#ownership).

```bash
docker run -d --name valheim \
  -p 2456-2458:2456-2458/udp \
  -v "$PWD/server:/opt/valheim" \
  -v "$PWD/data:/data" \
  -e SERVER_NAME="My Server" \
  -e SERVER_WORLD="Dedicated" \
  -e SERVER_PASSWORD="secret123" \
  --stop-timeout 40 \
  ghcr.io/bastienpop/valheim-arm:latest
```

## Images

| Registry | Pull |
|---|---|
| GitHub Container Registry | `ghcr.io/bastienpop/valheim-arm:latest` |
| Docker Hub | `bastienpop/valheim-arm:latest` |

The image is `linux/arm64` only — it is an ARM64 emulation image and has no
reason to exist on x86_64, where you should run the server natively.

Version history and upgrade notes are in [CHANGELOG.md](CHANGELOG.md) — read it
before moving between major versions.

| Tag | What it tracks |
|---|---|
| `latest` | The current state of `main`, **rebuilt and republished every Monday** so that new Debian security updates reach it. What you want unless you have a reason not to. |
| `X.Y` | The newest patch of that minor release. Moves when `X.Y.Z+1` comes out. |
| `X.Y.Z` | One exact build, **never rebuilt**. Pin this when you want the image to stop changing under you — and accept that it stops receiving security updates too. |

Pinning `X.Y.Z` and never looking again is the combination to avoid: the build
stops changing, and so does its set of known vulnerabilities (see
[Security](#security)).

### Building it yourself

```bash
docker build -t valheim-arm .
```

The published image uses the generic ARM64 build of Box64. On a **Raspberry Pi
4** or any other Cortex-A72 host, the CPU-tuned build is a slightly better fit:

```bash
docker build --build-arg BOX64_PLATFORM=RPI4ARM64 -t valheim-arm .
```

Box64 is compiled from source, at a pinned release (`BOX64_VERSION` and
`BOX64_COMMIT` in the Dockerfile), which makes up most of the build time. The
version in Debian 13 (0.3.4) can no longer run the current SteamCMD.

## Volumes

| Path | Contents | Back it up? |
|---|---|---|
| `/opt/valheim` | Game files downloaded by SteamCMD, ~2 GB | No — SteamCMD redownloads them |
| `/data` | World, `adminlist.txt`, `permittedlist.txt`, logs, `config/box64.rc` | **Yes** |

A world lives in `/data/worlds_local/<world>/`. It is not a single file: it is a
set of **numbered generations** (`_main.N.db2`, `_main.N.fwl2`, `_main.N.chunks`,
`_main.N.ok`) plus `.chunk` files, managed by the game's own backup settings.

> [!WARNING]
> When moving a world in, copy **all** of it. A transfer that only brings the
> `cacheMinimap*` files looks like a backup but is not: the server will silently
> create a **new world**. Check `ls data/worlds_local/<world>/` afterwards.

Both directories are bind-mounted in the compose file, so they appear as
`./server` and `./data` next to it — bind mounts rather than named volumes, so
you can read and back up your world without entering the container.

### Ownership

The server runs as **UID 1000**, not as root, so both directories have to belong
to UID 1000 on the host. On a single-user machine that is already your own
account and there is nothing to do; `docker compose up -d` creates them with the
right owner.

Two cases need a step:

**Your account is not 1000.** Build with your own IDs, and the image's user
changes to match:

```bash
docker build --build-arg UID="$(id -u)" --build-arg GID="$(id -g)" -t valheim-arm .
```

**The directories already exist and belong to someone else** — most likely
because you are coming from an image that ran as root:

```bash
sudo chown -R 1000:1000 ./server ./data
```

The server checks both directories before it does anything else and stops with
that command spelled out if it cannot write, rather than failing later with
something unhelpful.

> [!NOTE]
> **Under rootless Podman, do not chown anything.** Rootless Podman already maps
> container UID 0 to your unprivileged account, so your directories are not owned
> by UID 1000 as the container sees them. Map your own account in instead and
> leave the files alone — `--userns=keep-id`, or `UserNS=keep-id` in a Quadlet
> unit. Chowning to 1000 there would hand your own files to a subordinate UID you
> cannot read.

## Configuration

Everything is an environment variable. **An empty variable means the argument is
not passed at all** — that is what keeps the server from overwriting settings
already stored in your world.

### Server

| Variable | Default | Meaning |
|---|---|---|
| `SERVER_NAME` | `Valheim` | Name shown in the browser. Must not contain the password. |
| `SERVER_WORLD` | `Dedicated` | World name. Created if it does not exist. |
| `SERVER_PASSWORD` | *(empty)* | At least 5 characters. Empty = no password. |
| `SERVER_PORT` | `2456` | Game port. The server also uses `+1` and `+2`. |
| `SERVER_PUBLIC` | `0` | `0` unlisted (join by IP), `1` listed in the community browser. |
| `SERVER_SAVE_INTERVAL` | `1800` | Seconds between world saves. |
| `SERVER_BACKUPS` | `4` | Generations of in-game backups to keep. |
| `SERVER_BACKUP_SHORT` | `7200` | Seconds before the first backup. |
| `SERVER_BACKUP_LONG` | `43200` | Seconds between later backups. |
| `SERVER_INSTANCE_ID` | *(empty)* | Distinguishes several servers sharing one Steam account. |
| `SERVER_SIMULATION_DISTANCE` | *(empty)* | Simulated radius in game units. Raising it costs CPU. |
| `SERVER_CONSOLE` | `false` | Adds `-console`. |
| `SERVER_EXTRA_ARGS` | *(empty)* | Anything not modelled here, appended verbatim. |

### World settings

| Variable | Example | Meaning |
|---|---|---|
| `SERVER_PRESET` | `hard` | A whole difficulty profile, applied in one go |
| `SERVER_MODIFIERS` | `combat=hard,raids=none` | Individual settings, comma-separated `key=value` |
| `SERVER_SET_KEYS` | `nomap` | Global keys, comma-separated |
| `SERVER_RESET_MODIFIERS` | `false` | `true` resets every modifier to its default |

> [!CAUTION]
> `SERVER_PRESET` and `SERVER_MODIFIERS` **overwrite** the settings stored in the
> world — including the ones you set in game with `setworldmodifier`. They are
> empty by default, and that is deliberate. Set them only if you want the
> container, not the world, to be the source of truth.
>
> `SERVER_SET_KEYS` likewise writes global keys into the world, and a progression
> key such as `defeated_eikthyr` cannot be removed one by one: `resetkeys` is the
> only reset, and it clears **all** of them.

The accepted values are the game's own, and Iron Gate can change them in any
patch, so this README does not try to mirror them. Two references:

- the **Valheim Dedicated Server Manual**, a PDF shipped inside the server files
  themselves — it lands at `server/Valheim Dedicated Server Manual.pdf` once
  SteamCMD has run, and always matches the version you are actually running;
- the [Valheim wiki](https://valheim.fandom.com/wiki/Console_Commands) for the
  community-maintained list.

`SERVER_MODIFIERS` takes the compact `key=value` form and expands it into the
game's two-token `-modifier <key> <value>` syntax, so `combat=hard,raids=none`
becomes `-modifier combat hard -modifier raids none`. An entry that is not
`key=value` is skipped with a warning in the log rather than silently dropped.

### Other parameters

| Variable | Notes |
|---|---|
| `SERVER_SIMULATION_DISTANCE` | Radius, in game units, that the server actively simulates. The default suits most servers; raising it costs CPU on every tick and is the first thing to lower on a small ARM host. |
| `SERVER_INSTANCE_ID` | Distinguishes several servers that share one Steam identity. Only needed when you run more than one server on the same host. |
| `SERVER_CONSOLE` | Adds `-console`. The server has no interactive terminal here, so this mostly affects what it logs. |
| `SERVER_EXTRA_ARGS` | Escape hatch, split on whitespace and appended verbatim to the command line. Anything the image does not model — including flags added by a future patch — goes here. |

### Updates

| Variable | Default | Meaning |
|---|---|---|
| `UPDATE_ON_START` | `true` | SteamCMD checks for a new server version on every start. |
| `STEAM_VALIDATE` | `true` | Re-verify the 2 GB of game files on every start. |
| `STEAM_RESET_ON_FAILURE` | `true` | Recover an install that has fallen too far behind to update itself. See below. |

With `UPDATE_ON_START=true` the server is always on the latest version, but it
only updates **when the container restarts** — after a Valheim patch, restart it
or clients will refuse to connect with a version mismatch.

`STEAM_VALIDATE=true` is what repairs a damaged install; it also adds a minute or
two to every start. Turning it off once the install is known good is safe.

### An install that is too far behind to update itself

Once a patch has shipped, an install a few builds old stops being able to update,
and says so in a way that reads like a passing glitch while being permanent:

```
Update state (0x3) reconfiguring, progress: 0.00 (0 / 0)
Error! App '896660' state is 0x6 after update job.
```

Steam will not hand an anonymous login the request code for a manifest that is no
longer the branch's current one. Updating means diffing against the manifest you
have installed — which, after a patch, is exactly the manifest Steam refuses. So
every start fails identically, and the server keeps running an old build with
nothing but a warning in the log. A server left alone can sit several patches
behind until clients can no longer join it.

`STEAM_RESET_ON_FAILURE=true` (the default) recovers from this: on that specific
error, the local install state is cleared so that SteamCMD evaluates the current
manifest from scratch rather than diffing from the refused one, and the update is
retried once with `validate`. Since validate reuses the files already on disk,
this is a verification pass over the install rather than a fresh download of it —
it costs a few minutes, not the full 2 GB.

Set it to `false` to be left on the old build with a warning instead.

### Emulator

No `BOX64_*` variable is set in the image, so Box64's own defaults apply — and
those are the fastest ones. On first start the container writes a fully
commented [`config/box64.rc`](box64.rc.example) into `/data`; edit it and restart
to change a setting. Precedence is:

```
environment variable  >  /data/config/box64.rc  >  Box64 defaults
```

The log prints, at every start, which value came from where.

If the server crashes or the world becomes inconsistent, climb this ladder one
rung at a time — each rung costs performance. This matters most on ARMv8.0-A CPUs
without the LSE atomic instructions, such as the Cortex-A72:

1. `BOX64_DYNAREC_STRONGMEM=1`, then `2`, then `3`
2. `BOX64_DYNAREC_BIGBLOCK=1`, then `0`
3. `BOX64_DYNAREC_CALLRET=0`
4. `BOX64_DYNAREC_SAFEFLAGS=2`

## Networking

Valheim uses **UDP 2456-2458 only**. TCP forwarding is never needed.

To play from outside your network, forward those three UDP ports to the host and
test from a connection outside your own network (mobile data, for instance).

An unlisted server (`SERVER_PUBLIC=0`) does not answer Steam `A2S_INFO` queries,
so third-party server-status tools will not see it. Only a real connection from
the game proves anything.

## Crossplay

> [!CAUTION]
> **Crossplay is not supported by this image.** It is disabled by default, it
> does not work, and there is no plan to make it work here.

Crossplay is not an extra option on top of the Steam server: it switches the
backend from **Steam** to **PlayFab**. Players would then join with a *join code*
instead of an IP address, so it changes how everyone connects.

Under Box64 it does not come up. Two things stand in the way:

1. **`libparty.so` never loads.** PlayFab Party is an x86_64 plugin that links
   against libogg, and Box64 0.3.4 had no native wrapper for it. Shipping the
   ARM64 `libogg0`, and an x86_64 `libogg.so.0` on `BOX64_LD_LIBRARY_PATH`, have
   both been tried — the `ogg_*` symbols still fail to relocate either way.
2. **PlayFab registration is reported broken.** From **box64 0.4.0** onwards the
   registration never completes; see
   [ptitSeb/box64#4403](https://github.com/ptitSeb/box64/issues/4403).

`SERVER_CROSSPLAY=true` exists and adds `-crossplay`, with a warning in the log.
The server will start, but expect the join code never to be issued. It is there
for people who want to experiment, not as a supported feature.

If you get crossplay working under Box64, an issue or a PR would be very welcome.

## Logs

The server writes to the container log and to
`/data/logs/valheim_DD-MM-YYYY.log`. Set `TZ` if you want those timestamps and
filenames in your own timezone rather than UTC.

```bash
docker compose logs -f
```

Several messages are **normal and harmless**:

| Message | Why |
|---|---|
| `ogg_*` symbol errors, `Failed to open plugin: libparty.so`, `DllNotFoundException: libParty.so` | PlayFab Party, the crossplay voice and relay plugin, failing to load. Expected, and harmless: crossplay is [not supported](#crossplay). |
| `AsyncResourceUpload failed`, `Failed to play intro cinematic`, `The referenced script on this Behaviour is missing` | The server starts a Unity engine with no GPU. |
| `setlocale('en_US.UTF-8') failed` | SteamCMD message; the image only ships the `C.UTF-8` locale. |

## Administration

Admins, permitted players and banned players are plain text files in `/data`,
one 64-bit SteamID per line: `adminlist.txt`, `permittedlist.txt`, `bannedlist.txt`.
They are created empty on first start, and the server rereads them without a
restart.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Log: `valheim_server.x86_64 is missing` | The download never happened. Check `UPDATE_ON_START=true` and internet access. |
| The world is empty after a transfer | The `_main.*` files are missing — see the warning under [Volumes](#volumes). |
| Server crashes, or the world turns inconsistent | Climb the Box64 compatibility ladder under [Emulator](#emulator). |
| Clients report a version mismatch after a patch | The server only updates on restart: `docker compose restart`. |
| Players cannot join from outside | Test on the LAN first with `<host-ip>:2456`, then check the UDP port forwarding. |
| The download stalls or the start never finishes | Disk full: `df -h`. |
| `port 2456 already allocated` | Another Valheim server is still running. |

## Security

**Runs unprivileged.** The server runs as UID 1000, so a flaw in Valheim, Box64
or SteamCMD does not start out as root in the container. See
[Ownership](#ownership) for what that asks of the two bind mounts.

**Built patched.** The build runs `apt-get upgrade`, so the image does not
inherit whatever the base was missing on the day it was tagged.

**Built small.** Every package present is a package that can need patching, so
the image carries only what the server uses at runtime. `curl` fetches SteamCMD
at build time and is purged inside that same layer, along with the dependency
chain it brings in — nothing at runtime uses it, SteamCMD having its own
networking. SteamCMD's graphical front end and its update cache go too: the
front end is of no use to a headless server, and the cache is something SteamCMD
refills by itself.

**Rebuilt weekly.** Debian keeps publishing security updates after a build, so an
image that is never rebuilt falls behind without a line of this repository
changing. A scheduled job rebuilds and republishes every Monday, without the
layer cache. Each build is scanned with Trivy and fails on a *fixable* HIGH or
CRITICAL finding; findings with no available fix are reported rather than
blocking, since no rebuild can clear them.

**Not pinned by digest.** Pinning the base image would make the build
reproducible but freeze the base at one state, which is the opposite of what
matters here. The weekly rebuild is the trade made instead.

## Credits

- [ptitSeb/box64](https://github.com/ptitSeb/box64) — the emulator that makes
  this possible.
- Iron Gate Studio — Valheim and its dedicated server. This project ships no
  game files; SteamCMD downloads them at runtime.

## License

[MIT](LICENSE). This applies to the packaging in this repository only, not to
Valheim itself.
