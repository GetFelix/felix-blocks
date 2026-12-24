<p align="center"><img src="docs/brand/felix-blocks-mark.png" alt="Felix Blocks" width="200"></p>

# Felix Blocks

<p align="center">
  <a href="https://github.com/GetFelix/felix-blocks/actions/workflows/ci.yml">
    <img src="https://github.com/GetFelix/felix-blocks/actions/workflows/ci.yml/badge.svg?branch=main&event=push" alt="CI" />
  </a>
  <a href="https://github.com/GetFelix/felix-blocks/releases">
    <img src="https://img.shields.io/github/v/release/GetFelix/felix-blocks?sort=semver&label=release" alt="Latest release" />
  </a>
  <a href="https://github.com/GetFelix/felix-blocks/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT" />
  </a>
  <a href="https://www.rust-lang.org/">
    <img src="https://img.shields.io/badge/rust%20min-1.97-blue" alt="Minimum supported Rust 1.97" />
  </a>
  <a href="https://github.com/GetFelix/felix-blocks/blob/main/rust-toolchain.toml">
    <img src="https://img.shields.io/badge/rust%20built%20with-1.97-blue" alt="Built and tested with Rust 1.97" />
  </a>
</p>

A voxel building game for the browser, alone or with friends, whose only
backend is [Felix](https://github.com/GetFelix/felix).

Felix Blocks is a first-person world of blocks that you dig and build in. You
can play alone, open your world to friends and build together, or let people
visit without being able to change anything. There is no game server: the
browsers write the world, and Felix stores it, orders the writes and tells
everyone what changed.

> **Status:** early. You can walk around a generated world in first person, dig
> and place blocks, and keep the world in Felix or in your browser. Players do
> not see each other yet. The plan is in [docs/design.md](docs/design.md) and
> the work is tracked in
> [milestones](https://github.com/GetFelix/felix-blocks/milestones).

| Day                                                                                             | Night                                                                                      |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| ![Felix Blocks style frame, first person by day](docs/screenshots/style-frame-first-person.jpg) | ![Felix Blocks style frame, first person at night](docs/screenshots/style-frame-night.jpg) |

## Install a release

Every [release](https://github.com/GetFelix/felix-blocks/releases) ships the
built game, so you can play without Node or Rust. You need `python3` and either
the [GitHub CLI](https://cli.github.com/) (`gh`) or `curl`. Each file has a
`.sha256` beside it; the commands below check it before anything is unpacked.

### Play in your browser, with no Felix

```bash
gh release download v0.2.0 -R GetFelix/felix-blocks -p 'felix-blocks-web-v0.2.0.tar.gz*'
shasum -a 256 -c felix-blocks-web-v0.2.0.tar.gz.sha256
tar xzf felix-blocks-web-v0.2.0.tar.gz
cd felix-blocks-web-v0.2.0
python3 -m http.server 8000 --bind 127.0.0.1
```

Without `gh`, download any release file, and its `.sha256`, with
`curl -LO https://github.com/GetFelix/felix-blocks/releases/download/v0.2.0/<file name>`.

Then open these in a browser:

- <http://localhost:8000/play.html?offline=mine> is the game. It makes a world called `mine` in
  your browser the first time and keeps it there, so it is still there after a reload. Click the
  page to look around, walk with WASD, jump with space, fly with F, dig with the left button and
  place with the right ([all the controls](#run-it-from-source)). Use `&seed=11` on the first visit for a
  different world.
- <http://localhost:8000/chunks.html> draws a generated world while a camera walks through it.
- <http://localhost:8000/> lists every block texture and character.

A static server is enough because offline play never talks to Felix. Stop the server with
Ctrl-C when you are done.

### Save a world in Felix

This keeps the world on a Felix broker on your machine. It needs Docker or Podman with Compose v2
(or podman-compose 1.4 or later), ports 5000/udp, 8080, 8443, 8787 and 9400 free, and the web
server above still running. In another terminal, set `PLATFORM` to `linux-x86_64` or `macos-arm64`, whichever matches your machine:

```bash
PLATFORM=macos-arm64
gh release download v0.2.0 -R GetFelix/felix-blocks \
  -p 'felix-blocks-compose-v0.2.0.tar.gz*' -p "blocks-tool-v0.2.0-${PLATFORM}.tar.gz*"
for f in *.sha256; do shasum -a 256 -c "$f"; done
tar xzf felix-blocks-compose-v0.2.0.tar.gz
tar xzf "blocks-tool-v0.2.0-${PLATFORM}.tar.gz"
cd felix-blocks-compose-v0.2.0
./up.sh
```

`./up.sh` starts Felix, its control plane, a stand-in sign-in provider and felix-gateway from the
published images, and waits until they are ready. A release's download runs the versions that
release was built for, which its `compose.yml` names; v0.2.0 runs Felix 0.8.1. Then make a world, sign in as its
owner and open the game on it:

```bash
export BLOCKS_ISSUER=http://127.0.0.1:9400 \
  BLOCKS_FELIX_TOKEN_FILE=state/admin.token \
  BLOCKS_FELIX_DATA_TOKEN_FILE=state/admin-data.token \
  BLOCKS_FELIX_CA_FILE=state/broker-cert.pem
"../blocks-tool-v0.2.0-${PLATFORM}/blocks-tool" create play --owner ana --seed 7
TOKEN=$(curl -s 'http://127.0.0.1:9400/token?sub=ana&aud=felix-blocks' \
  | python3 -c 'import json, sys; print(json.load(sys.stdin)["id_token"])')
echo "http://localhost:8000/play.html?gateway=ws://127.0.0.1:8787/ws&world=play&token=$TOKEN"
```

Open the URL it prints. Blocks you dig and place are saved to the world `play` in Felix and are
there when you open the page again with a fresh token. To let a second player in, run `create play
--owner ben` and sign in as `ben`. `./down.sh` stops the stack and deletes its data.

`blocks-tool` is not signed. A browser download of it on macOS needs
`xattr -d com.apple.quarantine blocks-tool`; downloading with `gh` or `curl` does not.

## Run it from source

You can walk around a generated world and change it. The play page
(`/play.html`) drops you into a world made from a seed (`?seed=7` by default) and starts you on dry ground near its middle.
The view distance follows the frame rate; `?tier=4` holds it at 4 chunks, which the checks against the dev stack use.
Click it to look around with the mouse, walk with WASD or the arrows, jump with
space, sprint with shift, and fly with F or a double tap of space (space rises,
shift sinks, and landing ends the flight). You walk on the generated terrain,
swim in water, and cannot pass through blocks. Left click digs the block you
look at (up to 6 blocks away), right click places the block picked with 1 to 9
or the mouse wheel next to it.

To keep a world in your browser without Felix, add `?offline=NAME`
(`/play.html?offline=mine&seed=11`). The page then talks to an in-memory stand-in
for the gateway and keeps what you build in IndexedDB, so the world is still
there after a reload and the game needs no network once the page is loaded (it has no service worker, so something has to serve the page). It is made from `?seed=` the
first time; after that it keeps the seed it was made with. Clearing the site's
data deletes it, and a browser under storage pressure may too. Use one tab per
offline world: two tabs do not see each other's edits, and the later write to a
chunk wins.

By default nothing is saved. To build in a world kept in Felix, start the
[Felix stack](#the-felix-stack), make a world with `blocks-tool` (see there),
and open the page with the gateway, the world and an ID token for a player of
that world:

```bash
TOKEN=$(curl -s 'http://127.0.0.1:9400/token?sub=ana&aud=felix-blocks' | node -pe 'JSON.parse(require("fs").readFileSync(0)).id_token')
echo "http://localhost:5173/play.html?gateway=ws://127.0.0.1:8787/ws&world=play&token=$TOKEN"
```

The page reads the world's info, which has the seed, the terrain generator and
where to start, so there is no `?seed=` for a saved world. It then takes in the
chunks players already changed before it draws the first frame, and shows
the world as they were left. A world without info (such as `demo`, which
`blocks-tool` has not touched) is refused with a message saying so.

Edits show at once and are written to the world's chunk cache every 100 ms,
one write per changed chunk. The page also watches the cache, so it shows what
other players build while you play. There is no sign-in page yet, so the token
comes from the development provider.

The rest of what runs is the asset page, which loads
every block texture and character the game uses, the way the game loads them,
the atlas page, which packs the textures into one atlas and shows each at a
distance, and the chunks page, which draws a generated world meshed in Web Workers
while the camera walks through it (add `?adapt=1` to let the frame time pick the
view distance, `?tier=8` to hold it at 8 chunks, and `?debug=1` for the panel with
the frame rate; see [docs/art.md](docs/art.md#view-distance-and-the-debug-panel)).

You need Node 22, Rust 1.97 with the `wasm32-unknown-unknown` target (`rustup`
installs both from `rust-toolchain.toml`), and `wasm-bindgen-cli` 0.2.129
(`cargo install wasm-bindgen-cli --version 0.2.129`).

```bash
cd web
npm ci
npm run core    # build core/ to WebAssembly into src/core
npm run dev     # the asset page at http://localhost:5173, then /play.html, /atlas.html and /chunks.html
```

The checks CI runs are `npm run format:check`, `npm run typecheck`, `npm test`
and `npm run build` in `web/`, `cargo fmt --check`, `cargo clippy` and
`cargo test` at the root, and the Felix stack below. `npm run assets -- <url>` opens a served page in
headless Chromium and fails if a texture or model does not load, and
`npm run atlas -- <url>` fails if an atlas tile shows a neighbour's colour at a
distance. `npm run chunks -- <url of chunks.html>` meshes and draws the generated
world, and fails if the page does any of the meshing itself, if a merged quad
does not look like the separate blocks it replaces, or if the view distance does
not step down under 40 ms frames. It does not show the controller following the
frame time in both directions; the unit tests cover that. `npm run play -- <url
of play.html>` presses the keys: the player must land, walk, fly up and come
back down. The physics itself (walls, steps, ceilings, water, chunks that have
not arrived, and a long walk over real terrain that never ends inside a block)
is in `web/src/player.test.ts`. With the Felix stack up, `npm run edits -- <url of
play.html> <world>` opens two players in two pages and checks that a placed block
is saved, that the other player sees it on joining and sees the next edit live,
and that both are there after a reload. `npm run load -- <url of play.html>
<world>` has one player edit 500 chunks and a second one join: every edit must
be there, and reading the world's info and receiving the 500 chunks, plus the
page taking them in, must fit in two seconds. It prints the time of the first
frame but does not judge it, because headless Chromium draws in software.
`npm run offline -- <url of play.html>` needs no Felix: it builds in an offline world, reloads
and checks that the block and the terrain are still there and that the page opened no connection.

### The Felix stack

`dev/up.sh` starts Felix on your machine: a broker, the control plane, a
stand-in sign-in provider and [felix-gateway](https://github.com/GetFelix/felix-gateway)
0.11.1. It needs Docker
or Podman with Compose v2 (or podman-compose 1.4 or later), Node 22 for the
check, and these ports free on localhost: 5000/udp, 8080, 8443, 8787 and 9400.
It also creates one world, `demo`, that the players `ana` and `ben` may join.
The world starts empty: its info cache holds nothing until `blocks-tool` writes
it, and the play page needs the info, so build in a world made with
`blocks-tool`. The stack also leaves an administrator's tokens in `dev/state/`
for `blocks-tool`.

```bash
dev/up.sh                  # start the stack and wait until the gateway serves
node dev/check-join.mjs    # sign in, join the demo world, write a chunk key conditionally
dev/down.sh                # stop it and delete its data
```

To make a world of your own, build the tool and point it at the stack. Sign in
as `ana` or `ben`, or any other name you give `--owner`; the stand-in provider
lets anyone pick one.

```bash
cargo build -p blocks-tool
export BLOCKS_ISSUER=http://127.0.0.1:9400 \
  BLOCKS_FELIX_TOKEN_FILE=dev/state/admin.token \
  BLOCKS_FELIX_DATA_TOKEN_FILE=dev/state/admin-data.token \
  BLOCKS_FELIX_CA_FILE=dev/state/broker-cert.pem
target/debug/blocks-tool create play --owner ana --seed 7
target/debug/blocks-tool create play --owner ben
BLOCKS_WORLD=play node dev/check-join.mjs   # joins as ana and ben
```

`create` registers the world's caches and streams with the control plane,
writes the world's info (its seed, generator version, size and spawn point) to
the info cache, and lets the owner in. It does these in that order, so nobody
can join a world that has no info yet. Run it again with another `--owner` to
let a second player in. Running it again for the same owner changes nothing.
Leave `--seed` out for a random one; giving a seed that differs from the
world's stored one is refused, because the seed cannot change once chunks are
stored. A name is 1 to 32 lowercase letters, digits and hyphens. `blocks-tool
create --help` lists the other options, and each also reads an environment
variable (`BLOCKS_FELIX_CONTROL_PLANE`, `BLOCKS_FELIX_BROKER`,
`BLOCKS_FELIX_SERVER_NAME`, `BLOCKS_TENANT`, `BLOCKS_NAMESPACE`). The tokens
are for the tenant's administrator; the data token is the one the broker
checks for cache reads and writes, so the administrator needs `cache.read` and
`cache.write` on the world's caches (`dev/seed.mjs` grants them for the dev
stack, where the tokens last 24 hours).

The browser connects to `ws://127.0.0.1:8787/ws`, and signs in at
`http://127.0.0.1:9400`, which lets anyone pick a name. The stand-in provider
is for development only. The control plane keeps its state in memory, so
`dev/up.sh` always starts from nothing. `dev/scope.toml` is the list of
resources a session in a world can reach, and `dev/seed.mjs` creates them; real
worlds are made with `blocks-tool`.

The [style frame](prototype/style-frame.html) is a single page: serve the
repository root with `python3 -m http.server` and open
`/prototype/style-frame.html`.

## What it shows about Felix

[felix-arena](https://github.com/GetFelix/felix-arena) uses a log as a live feed
and a replay, and [felix-metro](https://github.com/GetFelix/felix-metro) seeks
back through a long history. Felix Blocks is about keyed state that many people
change at once:

- **Concurrent edits resolve cleanly.** Two players digging in the same chunk
  at the same moment both keep their blocks. Each write is conditional on the
  version the client last saw, so the second one is refused and rebased, never
  applied over the first.
- **You see the world as soon as you join.** A retained cache watch delivers
  every edited chunk around you, then each change as it lands.
- **Storage is what was built.** Untouched terrain is generated from the seed
  and never stored, and compaction keeps the world at its current blocks no
  matter how many edits it has seen.
- **Solo and shared worlds are the same thing.** Opening your world to a friend
  is a grant, not an export.
- **Felix enforces permissions.** A visitor's browser cannot change a world,
  whatever it sends.

## What you will be able to do

- Walk around a world generated from a seed, dig blocks out and place new ones
- Play alone in a private world that is saved in Felix and opens on any device
- Open that world to friends and build together, seeing each other and each other's blocks as they land
- Dig in the same spot as someone else at the same moment without either of you losing a block
- Let people visit a world without being able to change it
- Try it offline, with no server at all

## Felix features it uses

| Need                                        | Felix feature                                              |
| ------------------------------------------- | ---------------------------------------------------------- |
| The world, one value per chunk              | A log-backed cache                                         |
| Two players editing one chunk               | Conditional writes (`cache_put_if` at the version read)    |
| Seeing the world on join, then every change | A retained cache watch                                     |
| Catching up after a dropped connection      | Resuming a watch from an offset                            |
| The world stays the size of what is built   | Cache compaction                                           |
| Where everyone is                           | An in-memory stream                                        |
| Who is online                               | A cache with a TTL                                         |
| Builders and visitors                       | RBAC on the world's cache                                  |
| Browsers                                    | [felix-gateway](https://github.com/GetFelix/felix-gateway) |

Some of these are not yet reachable through the gateway, such as watching one
region of a cache and resuming a watch. Conditional writes are, since
felix-gateway 0.8.0. The design lists the gaps under "Felix gaps", and each one
has an issue labelled
[`felix-gap`](https://github.com/GetFelix/felix-blocks/labels/felix-gap).

## How it works

A world is split into chunks of 16 × 16 × 16 blocks. Every client generates
the terrain from the world's seed, so a chunk nobody has touched is not stored
anywhere. A chunk somebody changed is one key in the world's Felix cache,
holding its difference from the generated terrain.

To place a block, the client writes the chunk's new value only if the chunk is
still at the version it last saw. If someone else got there first, the write
is refused, the client takes their version, puts its own change on top and
tries again. Every client watches the chunks around it, so changes show up for
everyone as they land. Player positions go on an in-memory stream ten times a
second. [docs/design.md](docs/design.md) has the details.

## Status

| Milestone                  | What it proves                                                                   | State                                                                                                                                                                                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The look, locked           | It looks good, day and night, before Felix is involved                           | In progress: style frame, asset pipeline, atlas, chunk mesher, meshing in workers, view distance tiers done; timed on a Mac Studio (M4 Max, an upper bound) at 60 fps with 8 chunks, adaptive distance settles at 11; the laptop iGPU target is unverified |
| A world you can edit, solo | Your world is saved in Felix and opens anywhere                                  | Done: digging and placing saved to a world through the gateway, a world loaded from its info on join, offline worlds kept in the browser                                                                                                                   |
| Multiplayer                | Two players in one chunk never overwrite each other                              | Planned. The gateway relays conditional writes since 0.8.0                                                                                                                                                                                                 |
| A world that lasts         | Compaction keeps the world at its current blocks; rejoin picks up where you left | Planned                                                                                                                                                                                                                                                    |
| Worlds with owners         | Builders and visitors, enforced by Felix                                         | Planned                                                                                                                                                                                                                                                    |
| Region watches             | Joining costs what you can see, not the whole world                              | Planned                                                                                                                                                                                                                                                    |
| Scale and failover         | 50 players, broker restarts and failover                                         | Planned                                                                                                                                                                                                                                                    |
| Self-hosting               | Anyone can run it                                                                | Partly: release files and a compose bundle for the dev stack ship; Helm and a production setup are planned                                                                                                                                                 |

## Repository layout

| Path          | What is in it                                                                                                                                                                                                 |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `core/`       | Rust crate with the rules the browser and `blocks-tool` share. Today: the block table, the chunk mesher, world generation, the chunk encoding and keys, and the world info. Built to WebAssembly for the page |
| `tool/`       | `blocks-tool`, the command line that creates a world in Felix                                                                                                                                                 |
| `dev/`        | The Felix stack for development: compose file, sign-in stand-in, seed, and the check that joins through the gateway                                                                                           |
| `web/`        | The browser client: TypeScript and Three.js, built with Vite                                                                                                                                                  |
| `web/assets/` | The art, with `CREDITS.md` listing each pack's source and licence                                                                                                                                             |
| `prototype/`  | The style frame, the look the client is built to match                                                                                                                                                        |
| `docs/`       | Design and art direction                                                                                                                                                                                      |

## Documentation

- [docs/design.md](docs/design.md): the design, data model and build order
- [docs/art.md](docs/art.md): art direction, day and night, the asset packs and the style frame
- [Felix docs](https://docs.getfelix.dev/)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
