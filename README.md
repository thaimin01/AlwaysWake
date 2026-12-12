# AlwaysWake
An alarm clock that comes with 4 mechanical switches, a 2.25 inch TFT screen, and runs on the XIAO-ESP32-C3    

Features:

- Alarm setting
- Custom music, chirp
- Pomodoro clock
- Countdown clock

This is your average clock, but it's not as annoying as your iphone alarm

Why?

because, you can customize the alarm pattern
Setting up alarm in a quick and easy way
And pomodoro, Countdown for your everyday uses

Schematic

<img width="1159" height="568" alt="image" src="https://github.com/user-attachments/assets/6bb93bb7-c469-438e-b3bf-c28130d44d7e" />


PCB

<img width="864" height="594" alt="image" src="https://github.com/user-attachments/assets/722f360d-5046-4694-bb3c-d0c29c12f185" />


<img width="923" height="773" alt="image" src="https://github.com/user-attachments/assets/e8612bc4-fa1a-49be-bbc5-6ab6be365210" />


Case

<img width="986" height="753" alt="case" src="https://github.com/user-attachments/assets/b4a8f751-a214-4950-800d-06b223b73d11" />

<img width="1096" height="760" alt="casewithpcb" src="https://github.com/user-attachments/assets/b206cca0-f403-49cc-adbd-a1ff38e4432b" />


Bill of materials

| Reference | Qty | Value | DNP | Exclude from BOM | Exclude from Board | Exclude from Simulation | Exclude from Position Files | Footprint | Datasheet |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| BZ1 | 1 | Buzzer | | | | | ${EXCLUDE_FROM_POS_FILES} | Buzzer_Beeper:Buzzer_12x9.5RM7.6 | |
| J1 | 1 | Conn_01x08_Pin | | | | | ${EXCLUDE_FROM_POS_FILES} | Connector_PinSocket_2.54mm:PinSocket_1x08_P2.54mm_Vertical | |
| MX1, MX2, MX4, MX5 | 4 | MX_SW_HS | | | | | ${EXCLUDE_FROM_POS_FILES} | marbastlib-xp-mx:SW_MX_Reversible_1u | |
| U1 | 1 | XIAO-ESP32-C3-SMD | | | | | ${EXCLUDE_FROM_POS_FILES} | Seeed_Studio_XIAO_Series:XIAO-ESP32-C3-SMD | |
| | 4 | M3x8mm Screws | | | | | | | |
| | 4 | M3x16mm Screws | | | | | | | |
| | 8 | M3x5x4 Heatset Inserts | | | | | | | |
| | 8 | 20cm Female-Female Jumper Wires | | | | | | | |

Coding interface

Code by a Human, on Arduino IDE, And C++ !!!
