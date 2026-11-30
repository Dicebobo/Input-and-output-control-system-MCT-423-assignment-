# Input-and-output-control-system-MCT-423-assignment-
Summary of the Practical: Interfacing an LED with a Push Button Using Arduino and ESP32
The practical involved designing and simulating a simple electronic circuit in the Wokwi online simulator. The aim was to control an LED using a push button with a microcontroller.
1. Circuit Construction
First, an Arduino Uno board was selected and connected to an LED and a push button in the Wokwi simulator.
The LED was connected to a digital output pin.
The push button was connected to a digital input pin.
The appropriate ground connections were made.
The INPUT_PULLUP configuration was used to detect the push button's state.
2. Programming
The Arduino was programmed using C++ (Arduino programming language). The program was designed to continuously read the state of the push button.
The digitalRead() function was used to detect whether the button was pressed or released, while digitalWrite() controlled the LED.
3. Circuit Operation
The circuit operates as follows:
When the push button is pressed, the input becomes LOW, and the LED turns ON.
When the push button is released, the input becomes HIGH, and the LED turns OFF.
4. ESP32 Implementation
The practical was also implemented using an ESP32 development board. The LED, resistor and push button were connected to the ESP32's GPIO pins. The same basic control principle was applied to demonstrate how an ESP32 can perform digital input and output operations.
5. Simulation and Testing
The circuits were simulated using Wokwi. The push button was pressed and released during simulation to observe the LED's response. The simulations demonstrated the expected operation of the circuits.

Conclusion
The practical provided an understanding of digital input and output operations in microcontrollers. It demonstrated how a push button can be used as an input device to control an LED as an output device. It also introduced the use of Arduino Uno and ESP32 boards, GPIO pins, internal pull-up resistors, and basic embedded C++ programming.