I'm running the GettingStarted sketch between two 328-based Arduinos.

It will work fine most of the time, but every so often a message will appear on the sender node's serial console that it failed to send, and then that it failed to receive a response due to a timeout, while the other node will receive the package (that was never sent according to the sender node) and claim to have returned it. This usually repeats for anywhere between 3 and 10 of the subsequent packages before operation returns to normal. Swapping the modules and replacing the Arduinos' roles doesn't seem to have any effect.

I did have a similar problem among many more when the capacitor I was using to filter the 3.3V power supply seemed to be too small (1 uF), so I replaced it with a larger one (100 uF, which seems plenty). Now it generally works fine except for this issue.

Question is, how do I even begin to track this down and figure out what's causing the problem?


**TMRh20**
Hi there, thanks for taking the time to post your question here, hopefully we can figure this out and make the information available in a useable format. Feel free to add to this info

### Troubleshooting

|Symptom: Missing ACKs/Data: radio indicates failure| Things to check
|---------------------------------------------------|---------------------------------------------------------
|Info: If strange things are happening with the     | 1.These radios can be very sensitive to long            
|radio modules, there is a good chance it is related|or loose connections. When using a breadboard, always
|to power supply issues, wiring, or some sort of    |double up connecting wires when possible. Use high
|connection issue.                                  | quality wires only.
|                                                   | 2. Test with 3v batteries. Batteries are one of the best
|                                                   | power supplies for these radios when working out issues.
|                                                   | 3. Experiment with different values of capacitors
|                                                   | between GND and VCC. Always use high quality caps. Many |                                                   | people recommend both a filtering and decoupling cap
|                                                   | 4. Power cycle your radios and Arduinos. Radio settings 
|                                                   | are not wiped between code changes on Arduino
|                                                   | 5. Review all settings to ensure the settings are the |                                                   | same on both devices.
|                                                   | 6. In RF24.cpp, drop the SPI clock speed, change:
|                                                   |  ```SPI.setClockDivider(SPI_CLOCK_DIV2);``` to
|                                                   |  ```SPI.setClockDivider(SPI_CLOCK_DIV4);```
--------------------------------------------------------------------------------------------------------------

These radios seem to either work very well or not at all. A lot of people seem to experience these types of issues, so I wanted to gather as much information as possible here, as far as things to try, what works, and what doesnt.


