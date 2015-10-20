### Troubleshooting

|Symptom: Missing ACKs/Data: radio indicates failure| Things to check
|---------------------------------------------------|---------------------------------------------------------
|Info: If strange things are happening with the radio modules, there is a good chance it is related to power supply issues, wiring, or some sort of connection issue.      | 1.These radios can be very sensitive to long or loose connections. When using a breadboard, always double up connecting wires when possible. Use high quality wires only. 
|                                                   | 2. Test with 3v batteries. Batteries are one of the best power supplies for these radios when working out issues.
|                                                   | 3. Experiment with different values of capacitors between GND and VCC. Always use high quality caps. Many people recommend both a filtering and decoupling cap
|                                                   | 4. Power cycle your radios and Arduinos. Radio settings are not wiped between code changes on Arduino
|                                                   | 5. Review all settings to ensure the settings are the  same on both devices.
|                                                   | 6. In RF24.cpp, drop the SPI clock speed, change:  ```SPI.setClockDivider(SPI_CLOCK_DIV2);``` to ```SPI.setClockDivider(SPI_CLOCK_DIV4);```
--------------------------------------------------------------------------------------------------------------

These radios seem to either work very well or not at all. A lot of people seem to experience these types of issues, so I wanted to gather as much information as possible here, as far as things to try, what works, and what doesn't.