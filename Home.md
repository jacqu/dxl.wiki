# `dxl` manual

## Compilation

`dxl` has only 2 files : `dxl.c `and `dxl.h`. So it should be straightforward to build on every Linux distribution (tested on Debian Jessie AMD64 and ARM32). You just have to type the following instruction in the terminal within the `dxl` directory:

    gcc -Wall -o dxl dxl.c

## Usage

* `dxl help displays` a help message.
* `dxl scan portname` scans all baudrates, IDs and protocol for an answering Dynamixel device.
    Example:
    pi@raspberrypi:~/develop/github/dxl $ ./dxl scan /dev/ttyUSB0
    61% > Model 1030 found as ID1 using protocol 2 at 1000000 bps.
    100% > Done.
