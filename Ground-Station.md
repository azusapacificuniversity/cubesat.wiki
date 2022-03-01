# Ground Station

Our ground station is currently on the roof of Segerstrom and is being built.

## Architecture

The architecture of our ground station is as follows:

```mermaid
flowchart LR;
Receive Antenna on Roof-->4-Way Mux;
4-Way Mux-->Raspberry Pi 1;
4-Way Mux-->Raspberry Pi 2;
4-Way Mux-->Raspberry Pi 3;
4-Way Mux-->Raspberry Pi 4;


```