Our ground station is currently on the roof of Segerstrom and is being built.

# Architecture

The architecture of our ground station is as follows:

Here is a simple flow chart:

![Antenna B](https://github.com/azusapacificuniversity/cubesat/blob/master/Ground%20Station%2C%20Antenna%20A.jpg)

![Antenna A](https://github.com/azusapacificuniversity/cubesat/blob/master/Ground%20Station%2C%20Antenna%20B.jpg)

# Software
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

Pi 4 is running 64-bit Raspberry Pi OS based on Debian Bullseye, and Pi's 1, 2, and 3 are running 64-bit Raspberry Pi OS based on Debian Buster.  Update the OS's via Ansible on Pi 4, as detailed below.

### Ansible
Pi 4 has the main installation of Ansible, and has a collection of useful scripts inside the `~/ansible` directory, most notably an apt-upgrade script that performs `sudo apt update && sudo apt upgrade && sudo apt autoremove`, as well as checks if a restart is required and performs it if so. There is also a script to update the Pi's EEPROM (since all 4 Pi's are model 4B's).

To run one of these scripts, ssh into Pi 4 and run the following:
```
ssh pi@engcubesatpi4
cd ansible
ansible-playbook apt-upgrade.yml --ask-pass --ask-become-pass -i hosts
```
To update EEPROM instead of apt, replace `apt-upgrade.yml` with `eeprom-update.yml`.
### SatNogs
Pi 2 has SatNogs installed, configured, and running via Ansible.  To view, modify, or backup the configuration, run `sudo satnogs-setup`.  SatNogs is automatically configured to run at startup. You can verify that it is running by logging into the SatNogs Network dashboard and checking if our ground station was "last seen" within the last few minutes.

The configuration should be as follows:
| Key | Value |
| ------ | ------ |
| SATNOGS_API_TOKEN | get_this_from_dashboard |
| SATNOGS_STATION_ID | 2560 |
| SATNOGS_STATION_LAT | 34.1338 |
| SATNOGS_STATION_LON | -117.8951 |
| SATNOGS_STATION_ELEV | 203 |
| SATNOGS_SOAPY_RX_DEVICE | fcdpp |
| SATNOGS_RX_SAMP_RATE | 192000 |
| SATNOGS_ANTENNA | eggbeater |

