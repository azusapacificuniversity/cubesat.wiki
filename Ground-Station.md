Our ground station is currently on the roof of Segerstrom and is being built.

# Architecture

The architecture of our ground station is as follows:

Here is a simple flow chart:

![Antenna B](https://github.com/azusapacificuniversity/cubesat/blob/master/Ground%20Station%2C%20Antenna%20A.jpg)

![Antenna A](https://github.com/azusapacificuniversity/cubesat/blob/master/Ground%20Station%2C%20Antenna%20B.jpg)

## Software
## Mac Pro
The Mac Pro runs [MacDoppler](https://www.dogparksoftware.com/MacDoppler.html) satellite tracking software to control the transmit antenna's rotators.
### MacDoppler

On MacDoppler, ensure the `Rotator` preferences are set to the following:
| Setting | Set To |
| ------- | ------ |
| Rotator Controller | GS-232B |
| Serial Port | /dev/cu.usbserial-**** |
| Baud Rate | 9600 |
| Dead Spot | None |
| Park Rotators Between Passes | Unchecked
| Read Back | 1.0 |
| Filter Degrees | 1.0 |
| Warning | 1 |
| Az Offset | 0 |
| El Offset | 0 |
| Pass Advance | 0 | 

## Raspberry Pi
The Raspberry Pi's run a collection of software including FoxTelem, SatNogs, and Ansible.
