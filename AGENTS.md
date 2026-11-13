# Neon Perceptron (Brainworms)

A Nerves-based Elixir project that combines neural network operation (via Axon)
with hardware control of PWM-driven LED strips. Running on a reTerminal DM /
Raspberry Pi CM4 (64-bit).

## Testing

`mix test` runs on the `:host` target by default.

## Firmware deployment

The project builds firmware for two different boards, each with its own
`MIX_TARGET`:

- `reterminal_dm` --- reTerminal DM (CM4 with DSI/touch), runs trainer + UI
- `rpi4` --- stock Raspberry Pi 4B, runs LED driver chains (multi-board setup)

Prefer the mise tasks in `mise.toml`:

- `mise run firmware:ui` --- build reTerminal DM firmware
- `mise run firmware:leds-bench` --- build stock rpi4 bench firmware
  (TestPattern)
- `mise run upload:ui HOST=nerves-ui.local` --- OTA push to UI board
- `mise run upload:leds-bench HOST=nerves-leds.local` --- OTA push to LED board
- `DEVICE=/dev/sdX mise run burn:leds-bench` --- first-time flash LED board's SD
  card

Raw equivalent:
`mise exec -- env MIX_TARGET=reterminal_dm MIX_ENV=prod mix firmware` or
`MIX_TARGET=rpi4` for the LED board.

OTA uses the RPi4 tryboot A/B scheme with automatic rollback --- no physical
access needed.

For a full flash of the reTerminal DM (e.g. after switching Nerves systems or
partition layouts), use `rpiboot` to expose the eMMC and then
`mix firmware.burn --device /dev/sdX`. The stock Pi 4B boots from SD card, so
`burn:leds-bench` handles it directly.

## Hardware reference

`docs/build_v2_hardware.md` is the authoritative description of the V2 physical
installation: chain layout, `:main`/`:input_left` SPI bus and XLAT GPIO
assignments, per-role TLC5947 channel map, noodle routing, and per-chip polarity
table. `lib/neon_perceptron/builds/v2.ex`'s `chain_configs/0` is the
machine-readable mirror of that doc --- changes to one should be kept in sync
with the other.

## Webcam rig

With the installation beside weddle, Claude can run LED experiments unattended
(TASK-24): `rig/` drives `NeonPerceptron.Lab` on the LED Pi over SSH and
measures the LEDs with a webcam on weddle. Run it with
`mise run rig -- <command>`; `rig/README.md` covers setup, the experiments and
how to read the results.

## Custom Nerves system (reterminal_dm)

The project uses a custom Nerves system at
`github.com/ANUcybernetics/reterminal_dm` (forked from `formrausch/frio_rpi4`).
This provides full hardware support for the reTerminal DM's DSI display
(ILI9881D panel driver), Goodix touchscreen, GPIO expander, CAN bus, audio, and
RTC.

### Building the system

The system is built with Buildroot via `nerves_system_br`. Building requires
Podman (or Docker):

```
cd /path/to/reterminal_dm
NERVES_BR_DOCKER=podman mise exec -- mix compile
```

First build takes ~20 min with 48 cores (`BR2_JLEVEL=0`). Prebuilt artifacts are
published as GitHub releases --- only rebuild if you change the system itself
(defconfig, fwup.conf, fwup-ops.conf, kernel config, custom packages).

**Important:** `fwup-ops.conf` must stay in sync with `fwup.conf`. If you change
the partition layout or A/B scheme in `fwup.conf`, you must update
`fwup-ops.conf` to match. If they diverge, `Nerves.Runtime.validate_firmware()`
will fail to detect the active slot, causing OTA updates to never validate and
always fall back to the previous slot. This requires a full system rebuild since
`fwup-ops.conf` is compiled into `ops.fw` and baked into the system image.

## Touch input

Touch input on the reTerminal DM is handled server-side, not through the
browser's native touch events. Cog/WPE does not forward Wayland touch events to
the browser (see TASK-15), so the pipeline is:

1. Goodix touchscreen → `/dev/input/event0` (kernel evdev)
2. `InputEvent` library (Elixir, poll-based) → `NeonPerceptron.Touch` GenServer
3. PubSub broadcast on the `"touch"` topic with
   `{:touch, :down | :move | :up, {x, y}}`
4. LiveView subscribes and uses `push_event` or assigns to update the browser

This means all touch-driven UI must go through LiveView server events, not
client-side JS event listeners. Use
`Phoenix.PubSub.subscribe(NeonPerceptron.PubSub, "touch")` in `mount/3` and
handle `{:touch, type, {x, y}}` messages in `handle_info/2`.

## Digital twin

Although this project is primarily designed to run on real hardware, there's a
web-based Three.js-powered "Digital Twin" version which you can access at
localhost:4000 after running `mix phx.server`. The main functionality is in
`assets/js/hooks/digital_twin.js`.
