# xctrace on the simulator: what works, what doesn't

Apple's `xctrace` (the CLI front-end for Instruments) is the official way to capture perf traces, but a lot of templates either don't run on the simulator or hang silently when attaching to a simulator process. Here's the matrix from real Xcode 16/26-era testing.

## Templates that DO NOT WORK on simulator

### Animation Hitches
The most useful template for "is my scroll smooth" — and it doesn't work.

```
xctrace record --template "Animation Hitches" --device <UDID> --attach <PID> --time-limit 10s --output /tmp/x.trace
```

Produces `RunIssues.storedata` containing the error: **"Hitches is not supported on this platform."** Hitch detection requires real device kernel hooks. There is no workaround on simulator.

### Time Profiler with `--device <UDID> --attach <PID>`
```
xctrace record --template "Time Profiler" --device <UDID> --attach <PID> --time-limit 12s --output /tmp/x.trace
```

Reports "Attaching to: AppName (PID)" and then **hangs indefinitely** past the time limit. The trace directory gets created with metadata but no instrument data. Killing the process produces an empty trace. This is reproducible with simulator processes and current Xcode versions.

### Time Profiler without `--device` flag, attaching by PID
```
xctrace record --template "Time Profiler" --attach <PID> --time-limit 10s --output /tmp/x.trace
```

Fails immediately with "Cannot find process for provided pid: NNNN". The host PID of a simulator process is visible to `ps` but not to xctrace's session-level process scan unless you also pass `--device`.

### `--all-processes` against the simulator
Same hang as the attach-by-PID variant.

## Templates that DO work

### On a real iPhone
- **Animation Hitches** — works fully. Gives per-frame hitch durations and stacks. The right tool for "is my 60fps actually 60fps."
- **Time Profiler** — works fully. CPU sampling on the JS/UI threads.
- **Game Performance** — works fully.

```bash
# Real device example (replace UDID with `xcrun xctrace list devices` output)
xcrun xctrace record --template "Animation Hitches" \
  --device "<DEVICE_UDID>" --attach <AppName> \
  --time-limit 10s --output /tmp/scroll.trace
```

After capture, open the `.trace` bundle in Instruments.app for a UI, or use `xcrun xctrace export --input /tmp/scroll.trace --xpath ...` for headless extraction (the XPath schema is fiddly; the GUI is faster for one-offs).

### On the simulator
Empirically, the templates that *do* attach successfully tend to be ones that don't need device-level kernel data. **System Trace** sometimes works for simulator processes started via `xctrace --launch` (not `--attach`), but launching that way bypasses simctl and the simulator's app bundle paths, so getting a useful trace is fiddly. Not worth the hassle when the RAF approach gives a cleaner signal.

## What to do instead, on the simulator

The headline workflow in `SKILL.md` (RAF + console.log + simctl log stream) gives you a JS-thread responsiveness signal that's more diagnostic than CPU-time stacks for the most common RN perf complaints (list rendering, layout thrash, async-load growth). It's also fully autonomous from the CLI.

Use xctrace only when:
- The user has a real device plugged in or wirelessly paired (`xcrun xctrace list devices` shows it), AND
- You need device-accurate hitch counts or CPU stack samples — typically for the final "ship it" check, after CLI-driven A/B already shows improvement.

## How to know you're on a simulator vs device

```bash
xcrun simctl list devices booted     # simulator(s) only — empty if no sim is running
xcrun xctrace list devices            # all targets — real devices appear separately
```

If the user says "the simulator" — assume simulator and use the RAF path. If they explicitly say "my iPhone is plugged in" or you see a non-simulator UDID, xctrace becomes viable.
