# idb cookbook

Quick reference for the common `idb` commands you'll need beyond a basic vertical scroll. All commands assume `idb_companion` is running and `idb connect` has succeeded — see `toolchain-setup.md` if not.

All coordinates are in **logical points** (not pixels). Get the screen size from `idb describe`:

```
TargetDescription(...screen_dimensions=ScreenDimensions(width=1206, height=2622, density=3.0,
                                                         width_points=402, height_points=874)...)
```

## Common gestures

```bash
# Vertical scroll — a "swipe up" scrolls the content DOWN (revealing more below)
idb ui swipe 200 650 200 200 --duration 0.3 --udid <UDID>

# Slow inertial swipe (for reading content as it goes by)
idb ui swipe 200 650 200 100 --duration 0.8 --udid <UDID>

# Horizontal swipe (page back, carousel, etc.)
idb ui swipe 350 437 50 437 --duration 0.3 --udid <UDID>

# Tap at a point
idb ui tap 200 437 --udid <UDID>

# Long press: tap then sleep — idb's tap doesn't have a built-in duration flag in older versions
idb ui tap <x> <y> --udid <UDID> &
sleep 1.5
# (For more reliable long-press, use idb ui swipe with same start/end and a duration.)

# Type text into the focused input
idb ui text "search query" --udid <UDID>

# Hardware buttons
idb ui button HOME --udid <UDID>
idb ui button LOCK --udid <UDID>
idb ui button SIRI --udid <UDID>
idb ui button SIDE_BUTTON --udid <UDID>
idb ui button APPLE_PAY --udid <UDID>

# Send a single key (numbers, letters, or special keys by code)
idb ui key 40 --udid <UDID>     # 40 = return on iOS keycodes
```

## Querying the screen

```bash
# Full accessibility tree as JSON — useful when you need to find a button by label
idb ui describe-all --udid <UDID> | python -m json.tool | less

# Accessibility info at a point — good for "what's at (200, 437)?"
idb ui describe-point 200 437 --udid <UDID>
```

`describe-all` is the autonomous-testing power tool: instead of guessing pixel coordinates, walk the accessibility tree to find the element you want and tap its center.

## Multi-step interactions

For sequences (e.g., scroll into view, tap an item, wait for navigation, screenshot), put each step in a small bash block with explicit `sleep`s for animations:

```bash
UDID=<UDID>

# Scroll until the target is visible (usually 1-3 swipes is enough)
idb ui swipe 200 650 200 200 --duration 0.3 --udid "$UDID"
sleep 1

# Tap something (find coords via screenshot+Read or describe-all)
idb ui tap 145 488 --udid "$UDID"
sleep 1

# Confirm by screenshot
xcrun simctl io booted screenshot /tmp/sim-after-tap.png
```

## Driving scrolls during a perf measurement

Pattern from the headline workflow — keep the swipe duration short and put a 1s `sleep` between gestures so inertia from one swipe finishes before the next starts:

```bash
for i in 1 2 3; do
  idb ui swipe 200 650 200 200 --duration 0.3 --udid <UDID> > /dev/null 2>&1
  sleep 1
done
sleep 2  # let post-scroll deceleration finish
```

If the user reports the scroll "hits the bottom" and stops measuring real work, alternate directions:

```bash
for dir in down up down up down; do
  if [ "$dir" = "down" ]; then
    idb ui swipe 200 650 200 200 --duration 0.3 --udid <UDID> > /dev/null 2>&1
  else
    idb ui swipe 200 200 200 650 --duration 0.3 --udid <UDID> > /dev/null 2>&1
  fi
  sleep 1
done
```

Or just relaunch the app between measurement runs (cheaper and more reliable):

```bash
xcrun simctl terminate booted <bundle.id>
sleep 1
xcrun simctl launch booted <bundle.id>
sleep 6
```

## Things that don't work

- **`idb ui` doesn't have a `pinch` or `rotate` command** in current versions. For multi-touch gestures, fall back to Simulator menu options or accept that you can't automate them.
- **No timed long-press flag on `idb ui tap`** — use `idb ui swipe x y x y --duration 1.5` (same start/end) instead.
- **`idb ui text` requires keyboard focus** — tap the text field first.
