# Neon Perceptron

An installation which uses
[glowing worms](https://www.adafruit.com/product/5503) to represent the training
and activation weights of a multi-layer perceptron neural network.

A _Cybernetic Studio_ project by Ben Swift & Brendan Traw.

Yep, we know that artificial neural networks are not actually brains. One of my
PhD students wrote a
[whole (and excellent!) dissertation about it](https://openresearch-repository.anu.edu.au/handle/1885/274243).
But the name is catchy, and the glowing wires do look like worms, so.

## Setup

It runs on your computer too, with the LED drivers simulated:

```sh
mise install
mise exec -- mix deps.get
mise exec -- mix phx.server
```

## Usage

- [localhost:4000/digital-twin](http://localhost:4000/digital-twin) is a 3D
  model of the installation
- [localhost:4000/ui](http://localhost:4000/ui) is the kiosk's touchscreen page

## Hardware

The current build (V2) is a 4→2→3 network. It uses:

- a Raspberry Pi 4B driving the LEDs over two SPI chains
- 11 TLC5947 24-channel PWM LED driver boards, one per input and output node and
  two per hidden node
- big RGB LEDs on the nodes (and a mono white LED on each input board), with
  [glowing worm](https://www.adafruit.com/product/5503) wires for the edges
- a power distribution board

The reTerminal DM (CM4 with a DSI touchscreen) runs the trainer and the kiosk
UI. Wiring, chip order and channel maps are in
[`docs/build_v2_hardware.md`](docs/build_v2_hardware.md).

## Software

- Nerves (Elixir) for making the board do cool things
- Axon (Elixir) for the ML training & inference

The code is all in this repo, so you can poke around for yourself.

## Development

`mise tasks` lists the commands that build the firmware and send it to each
board, and [`AGENTS.md`](AGENTS.md) explains them.

## Licence

[MIT](LICENSE)
