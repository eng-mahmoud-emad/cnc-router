# CNC Router

An Arduino-controlled automated drilling machine.

## What it does

This machine automates drilling: the drill is driven by an Arduino controller instead of being operated by hand.

## How it works

The machine is built around an Arduino board that controls the drilling operation. Both the mechanical parts and the electronic parts were designed and built for this project, and the assembled machine was then tested as a complete system.

Motion comes from three stepper motors, one each for the X, Y and Z axes, plus a DC motor that drives the drill.

### Control architecture (typical for this design - to be confirmed)

This is the standard architecture for a DIY CNC router of this kind, not a record of the exact parts used in this build:

- An Arduino Uno carries a CNC shield, the common Protoneer-style board that holds the three stepper driver modules for the X, Y and Z motors.
- GRBL firmware turns the Uno into a motion controller: it reads G-code and drives the stepper motors.
- The G-code is produced on a computer and streamed to the board over USB by a sender program, such as Universal G-code Sender.

Confirmed for this build: the firmware was flashed onto the board with the Arduino IDE.

TODO: confirm which of the above matches the actual build (the shield, the driver modules, and the sender program used).

## Hardware and software

The hardware was designed and built as part of this project: the mechanical structure and the electronics, with an Arduino board as the controller.

- Controller: Arduino Uno
- Motion: three stepper motors, one each for the X, Y and Z axes, plus a DC motor that drives the drill
- Motor drivers: stepper drivers (model not recorded)
- Frame size and working area: not recorded
- TODO: drill / spindle used

Software:

- Firmware: flashed with the Arduino IDE
- TODO: which firmware was used
- TODO: software used to generate the tool path and send it to the machine

## Repo contents

- \`README.md\` - this overview.

TODO: add the firmware, CAD files, wiring diagrams and photos, then list them here.

## How to run it

TODO: assembly and wiring steps, and how to start a drilling job.

## Results

The machine worked very well.

The project was a team build - Eagle Team, Faculty of Engineering, Sphinx University - entered in a university competition, where it won first place in the preparatory year (level zero).

The team built it from A to Z - assembly, operation and testing - in two weeks.

## Lessons from the build

- The drill: a drill bit that would hold up could not be found.
- The printed parts: the 3D-printed parts were too weak.

Both are straightforward to fix: a stronger drill bit and a stronger printing material.
