# CAN-Based Automotive Dashboard (PIC18F4580)

A CAN bus project in which three PIC18F4580 boards act as ECUs (Electronic Control Units) of a vehicle. Two nodes read vehicle parameters and transmit them over a shared CAN bus, and a third node receives them and shows a live dashboard on a 16x2 character LCD. It models how a real vehicle connects several ECUs with just two wires (CANH and CANL) instead of dedicated point-to-point links.

## Features
- Three-node CAN network using the built-in ECAN module of the PIC18F4580
- Speed (0-100 km/h) and RPM read from an analog input on ADC channel 4 and converted to physical units
- Gear position (Neutral, 1-5, Reverse, Collision) selected with push buttons
- Turn indicator status (Left, Right, Hazard, Off) selected with push buttons
- Indicator LEDs blink from a Timer0 interrupt, so the blink timing does not depend on how often CAN messages arrive
- Message-ID based routing: each parameter has its own CAN ID, so the receiver knows what every frame contains

## System Architecture

| Node | Reads | Sends over CAN |
|------|-------|----------------|
| ECU1 | Speed (ADC channel 4) and indicator switches | `SPEED_MSG_ID` (0x10), `INDICATOR_MSG_ID` (0x50) |
| ECU2 | RPM (ADC channel 4) and gear switches | `RPM_MSG_ID` (0x30), `GEAR_MSG_ID` (0x20) |
| ECU3 (dashboard) | Receives all four messages | Shows them on the CLCD and drives the indicator LEDs |

ECU1 and ECU2 only transmit, and ECU3 only receives. All three boards share the same CAN bus (CANH and CANL).

### CAN message IDs (`msg_id.h`)

| Message | ID | Payload |
|---------|----|---------|
| Speed | 0x10 | 3-digit ASCII string plus terminator |
| Gear | 0x20 | 1 byte, gear index (0 = N, 1-5, 6 = R, 7 = Collision) |
| RPM | 0x30 | 4-digit ASCII string |
| Engine temperature | 0x40 | Defined, not used yet |
| Indicator | 0x50 | 1 byte (0 = off, 1 = left, 2 = right, 3 = hazard) |

## How It Works

### CAN initialization (`can.c`, same on all three nodes)
1. RB2 is set as the CAN TX pin and RB3 as the CAN RX pin.
2. The module is switched to Configuration mode through `CANCON`, and the code waits on `CANSTAT` until the switch is confirmed. Bit timing can only be written in this mode.
3. The bit timing registers are written: `BRGCON1 = 0xE1`, `BRGCON2 = 0x1B`, `BRGCON3 = 0x03`.
4. Receive filters are disabled (`RXFCON0 = 0x00`) and receive buffer 0 is set to accept all messages. Selecting messages is done in software by message ID.
5. The module is switched to Normal mode to start communication.

### Transmit and receive
- `can_transmit()` clears the extended ID registers (only standard 11-bit frames are used), loads the message ID into `TXB0SIDH`/`TXB0SIDL`, sets the data length in `TXB0DLC`, copies the data bytes into the transmit buffer, and sets `TXB0REQ` to request transmission.
- `can_receive()` checks the `RXB0FUL` flag, rebuilds the 11-bit ID from `RXB0SIDH`/`RXB0SIDL`, reads the length and data bytes, then clears `RXB0FUL` and `RXB0IF` so the buffer is free for the next frame.

### Example: speed data path
1. ECU1 reads ADC channel 4, converts the 10-bit value to 0-100 km/h, and formats it as a 3-character string.
2. `can_transmit(SPEED_MSG_ID, ...)` sends it with ID 0x10.
3. ECU3's `process_canbus_data()` receives the frame, matches the ID, and `handle_speed_data()` prints the string on line 2 of the CLCD.

Gear and indicator values are sent as single-byte indexes, and ECU3 maps each one to its display text with a switch-case.

### Controls

| Switch | ECU1 (indicator) | ECU2 (gear) |
|--------|------------------|-------------|
| SW1 | Left indicator | Gear up |
| SW2 | Right indicator | Gear down |
| SW3 | Hazard | Collision |
| SW4 | Indicator off | not used |

After a collision, the next SW1 or SW2 press on ECU2 returns the gear to Neutral.

### Dashboard layout (ECU3, 16x2 CLCD)
```
SPD IND RPM  GR
 045 L   2700  3
```
Line 1 is a fixed header. Line 2 shows speed, indicator, RPM, and gear from left to right.

### Indicator LED timing
The shared variables `led_state` and `status` are set by the message handler. The Timer0 interrupt (`isr.c`) toggles the left LED (RB0), the right LED (RB7), or both for hazard, independent of the main loop.

## Hardware
- 3 x PIC18F4580 boards with CAN transceivers
- CANH and CANL wired between all three nodes, with a common ground
- ECU1 and ECU2: one analog input (potentiometer or sensor) on channel 4 and four push buttons
- ECU3: 16x2 character LCD and two indicator LEDs on RB0 and RB7

## Software
- MPLAB X IDE
- XC8 compiler

## Source Files

```
ECU1/
  main.c                  init and main loop (speed, indicator)
  ecu1_sensor.c/.h        get_speed(), process_indicator()
  adc.c/.h                ADC driver
  digital_keypad.c/.h     switch input
  can.c/.h                CAN init, transmit, receive
  msg_id.h                CAN message IDs

ECU2/
  main.c                  init and main loop (RPM, gear)
  ecu2_sensor.c/.h        get_rpm(), get_gear_pos()
  adc.c/.h, digital_keypad.c/.h, can.c/.h, msg_id.h

ECU3/
  main.c                  init and main loop (receive and display)
  message_handler.c/.h    routes CAN messages by ID to the CLCD
  timer0.c/.h, isr.c/.h   Timer0 interrupt for LED blinking
  clcd.c/.h               character LCD driver
  can.c/.h, msg_id.h
```

Each ECU is built as its own MPLAB X project and programmed on its own board.

## How to Run
1. Create three MPLAB X projects for PIC18F4580 and add the files listed above for each ECU.
2. Build each project with XC8 and program one board per ECU.
3. Connect CANH to CANH, CANL to CANL, and a common ground between the three boards.
4. Power all boards. Turning the potentiometers on ECU1 and ECU2 changes speed and RPM, and the switches change gear and indicator on the dashboard.

## Possible Improvements
- Add the engine temperature message (ID 0x40), since the ID and handler prototype are already defined
- Use receive filters and masks in hardware instead of accepting every frame
- Use the receive interrupt instead of polling in ECU3
- Add a timeout so the dashboard shows when a node stops sending
