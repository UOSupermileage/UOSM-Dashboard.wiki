# Todo
1. Communicate with other micro controllers
* CAN Bus, reuse the same stack as other projects
* Find pinouts for CAN Breakout board on STM (it's SPI)

Make new ethernet cable
Use CAN breakout board

Steering STM <---(SPI)---> CAN breakout module <---(CAN)---> CAN breakout module <---(SPI)---> Dashboard STM

In theory, should all be done, just needs to be tested on an actual STM.

**MAIN TASK: FIND PINOUT FOR SPI ON DASHBOARD EVAL BOARD** D8, D9, D10, D11

2. Run multiple threads on processor
* iComms: Poll for CAN messages
* UI Tasks

3. Design UI with pages
* Driving Page
* Debug Page

4. Populate UI with data from CAN Bus

5. Control UI using button from steering over CAN Bus
* Modify steering code to publish button press