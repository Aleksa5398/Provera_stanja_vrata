# Vehicle Door Monitoring System with FreeRTOS

This project is a FreeRTOS-based embedded system simulation for monitoring the state of vehicle doors, trunk and vehicle speed.

The system receives data through multiple communication channels, processes the current vehicle state and activates visual warnings when an unsafe condition is detected.

The project was developed in C using FreeRTOS and a set of simulated peripherals.

## Main functionality

The system monitors:

- four vehicle doors
- trunk state
- vehicle speed
- trunk alarm state

The door and trunk states are received through one communication channel, while vehicle speed is received through another.

A third communication channel is used for commands and for displaying the current system state.

The system also compares the received door state with the state of the simulated input switches.

## Warning logic

If the vehicle speed is above the defined `high_speed` value and one of the doors is open, the system activates a warning.

In that case:

- LEDs on the output LED bar start blinking
- the 7-segment display shows the position of the open door

The trunk is handled separately.

If the trunk is open, the system also checks whether the trunk alarm is enabled. When the alarm is active, the LED warning is activated and the trunk state is shown on the 7-segment display.

## Communication

Three communication channels are used in the project.

### Channel 0

Used for sending the state of the four doors and trunk.

The message contains five values where:

- `0` means closed
- `1` means open

### Channel 1

Used for sending the current vehicle speed.

The speed is sent in hexadecimal form and can represent values from `0` to `255`.

### Channel 2

Used for:

- displaying the current state of the doors and vehicle speed
- sending the trunk alarm command
- displaying warning messages

The trunk alarm is enabled by sending the command:

```text
gepek
```

followed by a new line.

## Peripherals

The project uses several simulated peripherals:

- 7-segment multiplexed display
- LED bars
- communication interface
- input switches

The peripheral implementations are included in the:

```text
Periferije/
```

directory.

The main peripheral folders are:

```text
Periferije/
├── 7SegMux/
├── AdvTimerBox/
├── AdvUniCom/
└── LEDbars/
```

## Project structure

The main application code is located in:

```text
Starter/
```

Some of the main files are:

```text
main.c
main.h
main_application.c
FreeRTOSConfig.h
HW_access.c
HW_access.h
```

The repository also contains the FreeRTOS source used by the simulator.

## Running the simulation

Before running the main application, the simulated peripherals need to be started.

The project uses:

- one `7SegMux` instance
- three `AdvUniCom` instances for communication channels 0, 1 and 2
- one `LEDbars` instance

After starting the peripherals, the FreeRTOS application can be run and test messages can be sent through the communication channels.

## MISRA check

The source code was checked for MISRA rule compliance using **PC-lint** with the `simple check` option.

During the check, functions from `HW_access.c` and parts of the provided course code were excluded from the analysis.

## Technologies used

- C
- FreeRTOS
- Real-time systems
- Serial communication
- Simulated embedded peripherals
- PC-lint
- MISRA guidelines
- Visual Studio

## What I worked with

Through this project I worked with:

- FreeRTOS tasks
- communication between multiple system components
- processing vehicle state information
- embedded warning logic
- LED and 7-segment display control
- real-time system behavior
- MISRA-oriented code checking

## Note

This project was developed using a FreeRTOS simulator and simulated peripherals, so no physical vehicle hardware is required to run it.
