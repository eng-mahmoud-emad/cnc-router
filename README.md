# CNC Router

An Arduino-controlled automated drilling machine.

## What it does

This machine automates drilling: the drill is driven by an Arduino controller instead of being operated by hand.

## How it works

The machine is built around an Arduino board that controls the drilling operation. Both the mechanical parts and the electronic parts were designed and built for this project, and the assembled machine was then tested as a complete system.

Motion comes from three stepper motors, one each for the X, Y and Z axes, plus a DC motor that drives the drill.

TODO: describe the control chain - how the Arduino drives the machine, and how a tool path is sent to it.

## Hardware and software

The hardware was designed and built as part of this project: the mechanical structure and the electronics, with an Arduino board as the controller.

- Controller: Arduino Uno
- Motion: three stepper motors, one each for the X, Y and Z axes, plus a DC motor that drives the drill
- Motor drivers: stepper drivers (model not recorded)
- TODO: frame size and working area
- TODO: drill / spindle used

Software:

- TODO: firmware running on the Arduino
- TODO: software used to generate the tool path and send it to the machine

## Repo contents

- `README.md` - this overview.

TODO: add the firmware, CAD files, wiring diagrams and photos, then list them here.

## How to run it

TODO: assembly and wiring steps, and how to start a drilling job.

## Results

The machine was tested as a complete system as part of the project.

TODO: what was tested and what the outcome was (for example accuracy, speed, sample jobs).

## What I would improve

TODO: what I would change or add next.
