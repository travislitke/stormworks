# Stormworks Lua Scripts

A collection of Lua scripts developed for Stormworks: Build and Rescue.

This repository contains custom microcontroller scripts for in-game use and are engineered for 
tasks such as engine management, flight mechanics, stability, etc...

## Scripts

### Diesel Engine ECU

Electronic engine controller with idle air control, fuel regulation, and adaptive Air-Fuel ratio.

### Automatic Transmission

Gear shift logic based on engine speed, automatically manages gear selection to maintain fuel efficiency.

### Helicopter Stability Controller

PID loop designed to translate pilot input into stable movement. Regulates desired pitch, roll, yaw, and vertical speed. 

### Global Positioning System Display

Receives positional data from an attached GPS module and bearing sensor. Draws map to screen, graphically indicates current vehicle heading as well course and distance
to target coordinates.

### Surface Radar Display
Receives distance and azimuth data from a radar detector unit. Does lots of trigonometry to translate detected entity positions to pixel coordinates for human-interpretable graphic display. 

## Usage

1. Open desired Lua script.
2. Copy the entire contents of script.
3. Open an in-game microcontroller, and add a Lua script node.
4. Paste the script into the Lua editor.
5. Configure the script node to receive and output required data.
6. Configure microcontroller to receive and output required data.

## Development Status

This is an ongoing project. Scripts are developed for personal use and may be experimental or incomplete. 
PID control parameters may require tuning for different mechanical configurations. 

### TODO
-Add documentation for each function describing environment and development
