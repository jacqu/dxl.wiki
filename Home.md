# `dxl` manual

## Features

This program is based on the [Robotis Dynamixel SDK](https://github.com/ROBOTIS-GIT/DynamixelSDK). If bugs are found in the SDK, they will be ported into this project. It is a simple Linux command line application written in C that can also be used as an API (by removing the `main()` function). All files of the Dynamixel SDK have been merged into two files for convenience: `dxl.c `and `dxl.h`. Some bugs found in the SDK have been corrected (these have been signaled to the main developer).

It supports the following Dynamixel devices:
* XM430 W210,
* XM430 W350,
* MX12W,
* MX28,
* MX64.

## Compilation

`dxl` has only 2 files : `dxl.c `and `dxl.h`. So it should be straightforward to build on every Linux distribution (tested on Debian Jessie AMD64 and ARM32). You just have to type the following instruction in the terminal within the `dxl` directory:

    gcc -Wall -o dxl dxl.c

## Usage

**`dxl help`** displays a help message.

**`dxl ping portname baudrate devid proto`** send a ping instruction to the device `devid` at `baudrate` bps using protocol version `proto`.

    Example:
    ./dxl ping /dev/ttyUSB0 3000000 1 1
    dxl_ping: round-trip duration = 2748 us.
    dxl_ping: round-trip duration = 2615 us.
    dxl_ping: round-trip duration = 2680 us.
    dxl_ping: round-trip duration = 2699 us.
    dxl_ping: round-trip duration = 2881 us.
    dxl_ping: round-trip duration = 2639 us.
    dxl_ping: round-trip duration = 2695 us.
    dxl_ping: round-trip duration = 2826 us.
    dxl_ping: round-trip duration = 2699 us.
    dxl_ping: round-trip duration = 2837 us.
    dxl_ping: round-trip duration = 2700 us

**`dxl scan portname`** scans all baudrates, IDs and protocols for an answering Dynamixel device.

    Example:
    ./dxl scan /dev/ttyUSB0
     61% > Model 1030 found as ID1 using protocol 2 at 1000000 bps.
    100% > Done.

**`dxl status portname baudrate devid proto`** display full status of the Dynamixel.

    Example:
    ./dxl status /dev/ttyUSB0 3000000 1 1
    ▶▶▶ MX28 as ID1 using protocol 1 at 3000000 bps ◀◀◀
    [000] EEPROM,RO Model number......................................         29 [NA]
    [002] EEPROM,RO Information on the version of firmware............         37 [NA]
    [003] EEPROM,RW ID of Dynamixel...................................          1 [NA]
    [004] EEPROM,RW Baud Rate of Dynamixel............................        252 [NA]
    [005] EEPROM,RW Return Delay Time.................................   0.000000 [us]
    [006] EEPROM,RW Clockwise Angle Limit.............................          0 [counts]
    [008] EEPROM,RW Counterclockwise Angle Limit......................          0 [counts]
    [011] EEPROM,RW Internal Temperature Limit........................         80 [°C]
    [012] EEPROM,RW Lowest Voltage Limit..............................   6.000000 [V]
    [013] EEPROM,RW Highest Voltage Limit.............................  16.000000 [V]
    [014] EEPROM,RW Maximum Torque.................................... 102.300000 [%%]
    [016] EEPROM,RW Status Return Level...............................          2 [NA]
    [017] EEPROM,RW LED for Alarm.....................................         36 [NA]
    [018] EEPROM,RW Shutdown for Alarm................................         36 [NA]
    [020] EEPROM,RW Multi-turn offset.................................          0 [counts]
    [022] EEPROM,RW Resolution divider................................          4 [NA]
    [024]    RAM,RW Torque On/Off.....................................          0 [NA]
    [025]    RAM,RW LED On/Off........................................          0 [NA]
    [026]    RAM,RW Derivative Gain...................................          0 [NA]
    [027]    RAM,RW Integral Gain.....................................          0 [NA]
    [028]    RAM,RW Proportional Gain.................................          0 [NA]
    [030]    RAM,RW Goal Position.....................................   0.000000 [deg]
    [032]    RAM,RW Goal Speed........................................   0.000000 [RPM]
    [034]    RAM,RW Torque Limit...................................... 102.300000 [%%]
    [036]    RAM,RO Current Position..................................  33.046875 [deg]
    [038]    RAM,RO Current Speed.....................................   0.000000 [RPM]
    [040]    RAM,RO Current Torque....................................   0.000000 [%%]
    [042]    RAM,RO Current Supplied Voltage..........................  12.000000 [V]
    [043]    RAM,RO Current Temperature...............................         40 [°C]
    [044]    RAM,RO Instruction is registered.........................          0 [NA]
    [046]    RAM,RO Device in motion..................................          0 [NA]
    [047]    RAM,RW Locking EEPROM....................................          0 [NA]
    [048]    RAM,RW Lowest byte of Punch..............................   0.000000 [%%]
    [073]    RAM,RW Goal Acceleration.................................   0.000000 [deg/s/s]

**`dxl read portname baudrate startid nbid proto addr length sign`** read `nbid` devices starting from ID `startid` picking `length` bytes at address `addr`.

    Example:
    ./dxl read /dev/ttyUSB0 3000000 1 1 1 22 1 0
    dxl_read: reading 1 byte(s) at address 22 ...
    ID1: 4

**`dxl write portname baudrate startid nbid proto addr length datai`** write `length` bytes at address `addr` on `nbid` devices starting from ID `startid`.

    ./dxl write /dev/ttyUSB0 3000000 1 1 1 22 1 4
    dxl_write: writing 1 byte(s) at address 22 ... done.