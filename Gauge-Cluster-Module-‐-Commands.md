# Relevant codes for using the Jeep WJ's gauge cluster functions.
These codes will likely work with other Chrysler PCI bus vehicles, and the J2178 commands should work with any J1850 bus vehicle.
The PCI bus uses the 1-byte header frame format, which is functional addressing only (J2178). That is, all header bytes refer only to the type of information the frame is sending/requesting, not the physical addresses of the modules.

<br>

## Contents

### J2178 SAE defined commands (Specified by J1850)
- Transmitted by Module
  - 0x72 -- Vehicle Odometer
  
- Recieved by Module
  - 0x10 -- Engine RPM, Speed, and MAP
  - ?0x3A -- Transmission Gear & Lock Up Status (Possibly used for O/D light?)
  - 0x5D -- Distance Pulses, Injector On Time, and Fuel Used
  - 0x60 -- Dimming and Lamp Code
  - ?0x74 -- Trip Odometer 1 (possibly sets trip odometer? probably not)
  - 0xA4 -- Fuel Tank Level
  - 0xB0 -- Malfunction Indicator Lamp (MIL)
  - 0xC0 -- Engine Gauge Data
  - ?0xF0 -- VIN (?)

                                              
### Chrysler Mfg. specific commands found via testing
- Transmitted by Module
  - 0x1F -- Unknown
  - 0x2D -- Unknown, transmitted in response to some commands

- Recieved by Module
  - 0xB1 -- SKIM (Lamp) Status
  - 0x63 -- BRAKE and ABS Lamp Status
  - 0x5A -- Trunk Open Lamp Status (general status updates? key, lights?)
  - ?0x1A -- Cruise Control (possibly controls lamp status?)
  - ?0x37 -- ?Shifter Position? (Possibly controls O/D light)


<br>

---
<br>

## J2178 SAE Defined Commands
### Transmitted by Module

Message 0xB1

### Recieved by Module

Message 0xB1

<br>

## Chrysler Mfg. specific commands
### Transmitted by Module

Message 0xB1

### Recieved by Module

Message 0xB1