# CNC Router

An Arduino-controlled automated drilling machine.

## What it does

This machine automates drilling: the drill is driven by an Arduino controller instead of being operated by hand.

The bit is interchangeable, and the machine cuts acrylic, wood and PCB depending on the bit fitted.

## How it works

The machine is built around an Arduino board that controls the drilling operation. The mechanical parts and the electronics were both built for this project, and the assembled machine was then tested as a complete system.

Motion comes from three stepper motors, one each for the X, Y and Z axes, plus a DC motor that drives the drill.

![The spindle running with the bit in the collet](images/cnc-spindle.gif)

*The spindle running with the bit in the collet.*

### Design

The build follows the CNC 3018 DIY design, built from the `CNC_3018_DIY_Setup_by_picture` and `CNC3-3018Pro_assembly` documentation.

That design is built on an aluminium extrusion frame, with NEMA 17 stepper motors, lead screws and a DC spindle motor.

The working area is 300 x 180 mm - the bed the workpiece is mounted on.

### Electronics and control

- An Arduino Uno with a CNC Shield stacked on top, carrying the stepper driver modules for the X, Y and Z motors.
- GRBL runs on the Uno and turns it into a motion controller: it reads G-code and drives the stepper motors. The firmware was flashed onto the board with the Arduino IDE.
- The G-code is produced on a computer and streamed to the board over USB with Universal Gcode Sender.

Not recorded: the stepper driver model, and the shield version.

## Hardware and software

- Controller: Arduino Uno with a CNC Shield carrying the stepper driver modules
- Motion: three stepper motors, one each for the X, Y and Z axes, plus a DC motor that drives the drill
- Motor drivers: stepper drivers (model not recorded)
- Frame: aluminium extrusion profile, as in the CNC 3018 design
- Working area: 300 x 180 mm (the bed the workpiece is mounted on)
- Spindle: DC motor driving the drill

Software:

- Firmware: GRBL, flashed with the Arduino IDE
- Sender: Universal Gcode Sender

## My contribution

This was a five-person student team project. The work was shared across design, electrical, purchasing, assembly, testing and programming.

My part of it:

- **Electronics:** the Arduino Uno, the CNC shield and the stepper drivers, and getting GRBL onto the board.
- **Electrical and power:** the wiring and the power supply.
- **Programming:** the control side - GRBL, and sending the G-code with Universal Gcode Sender.
- **Design:** contributed to the mechanical design.

## Repo contents

- `README.md` - this overview.
- `images/cnc-router-build.jpg` - the machine.
- `images/printed-carriage.jpg` - close-up of the printed carriage.
- `images/cnc-spindle.gif` - the spindle running.
- `cnc-router-exhibition.jpg` - the competition stand.
- `images/team-at-the-competition.jpg` - the team at the competition.

## Photos

![The Eagle Team CNC router build](images/cnc-router-build.jpg)

*The Eagle Team CNC router build.*

![The workshop-machines exhibition stand where the project was presented](cnc-router-exhibition.jpg)

*The workshop-machines exhibition stand where the project was presented, with the CNC Router poster.*

![The team at the university competition, with the machine and the project display](images/team-at-the-competition.jpg)

*The team at the university competition, with the machine and the project display.*

## Not in this repo

This repository documents the build rather than reproducing it. The firmware, the CAD files and the wiring diagrams from the 2023 build were not kept, so they are not here.

## Results

The machine worked very well.

The project was a team build - Eagle Team, Faculty of Engineering, Sphinx University - entered in a university competition, where it won first place in the preparatory year (level zero).

The team built it from A to Z - assembly, operation and testing - in two weeks.

## Lessons from the build

- The drill: a drill bit that would hold up could not be found.
- The printed parts: the 3D-printed parts were too weak.

![Close-up of the 3D-printed carriage, with the lead screw and the linear rod](images/printed-carriage.jpg)

*The 3D-printed carriage: the lead screw, the linear rod and a shaft coupler, with the print layers visible.*

Both are straightforward to fix: a stronger drill bit and a stronger printing material.
