# Toolchain setup

One-time host-machine setup. Skip this file if `idb list-targets` already works.

## What you need

- **Xcode CLI tools** — provides `xcrun simctl`, `xcrun xctrace`. Comes with Xcode. Verify with `xcrun --version`.
- **idb** + **idb_companion** — Facebook's CLI for driving simulator input (taps, swipes, text). Two pieces: a Python client (`idb`) and a Swift gRPC server (`idb_companion`).
- **A working Python 3.11** — `idb` ships with a hardcoded shebang to a brew-installed Python at a specific path. If your machine uses a different Python manager (mise, asdf, pyenv), you'll need to expose Python 3.11 at the path `idb` expects.

## Installing idb_companion

```bash
brew install facebook/fb/idb-companion
```

This installs `/opt/homebrew/bin/idb_companion` (the gRPC server) and a Python `idb` script at `/opt/homebrew/bin/idb` with a shebang pointing at `/opt/homebrew/opt/python@3.11/bin/python3.11`.

## Installing the idb Python client

The idb Python client is `fb-idb` on PyPI — install it into a Python 3.11 environment:

```bash
/opt/homebrew/opt/python@3.11/bin/python3.11 -m pip install --quiet fb-idb
```

If `/opt/homebrew/opt/python@3.11/bin/python3.11` doesn't exist (because you don't use brew Python), see the next section.

## When the user manages Python via mise (or asdf, pyenv)

If the brew shebang fails with `bad interpreter: /opt/homebrew/opt/python@3.11/bin/python3.11: no such file or directory`, **don't** install brew's Python on top — that creates a parallel toolchain the user has to maintain. Instead, install Python 3.11 via the user's existing manager and symlink it at the path idb's shebang expects.

```bash
# mise example
mise install python@3.11
mkdir -p /opt/homebrew/opt/python@3.11/bin
ln -sfn "$(mise where python@3.11)/bin/python3.11" /opt/homebrew/opt/python@3.11/bin/python3.11

# Then install fb-idb into that Python
/opt/homebrew/opt/python@3.11/bin/python3.11 -m pip install --quiet fb-idb
```

The symlink is the lightest-touch way to keep brew's `idb` shebang working without polluting brew with a duplicate runtime. Same idea applies to asdf/pyenv — point the brew-expected path at whatever Python 3.11 the user already has.

If the user explicitly says "use brew" or has no other Python manager, `brew install python@3.11` is fine.

## Connecting idb to idb_companion

`idb_companion` is a long-running gRPC server. Start it in the background, then point `idb` at it:

```bash
# Find the booted simulator's UDID
xcrun simctl list devices booted

# Start the companion (writes its port to stdout as JSON)
idb_companion --udid <UDID> > /tmp/idb-companion.log 2>&1 &

# Wait for it to print its port
until grep -q "grpc_swift_port" /tmp/idb-companion.log; do sleep 1; done

# Extract the port and connect
PORT=$(grep -o '"grpc_swift_port":[0-9]*' /tmp/idb-companion.log | grep -o '[0-9]*')
idb connect localhost "$PORT"
```

After connection, `idb list-targets` should show the simulator's status as `Booted` with `localhost:<PORT>` instead of "No Companion Connected".

## Verifying the toolchain

```bash
# Should print at least one Booted simulator and the connected companion port
idb list-targets

# Should print screen dimensions in points
idb describe

# Should successfully take a screenshot
xcrun simctl io booted screenshot /tmp/sim-test.png
```

If all three work, the toolchain is ready.

## Why we use idb instead of computer-use / AppleScript

- **`xcrun simctl io`** has no touch input — only screenshots and screen recording.
- **AppleScript / `osascript`** can simulate keystrokes to the Simulator app, but needs Accessibility permission granted to the calling shell, which is a friction point and can't be granted programmatically.
- **Pixel-based control of the Simulator window via computer-use MCP** is fragile — overlapping invisible windows from other apps (e.g. MacWhisper) intercept clicks, and pixel coords break when the user resizes the simulator.

`idb` talks to the simulator's accessibility/input subsystem directly, in screen *points*, with no host UI in the loop. It's the right level of abstraction for autonomous testing.
