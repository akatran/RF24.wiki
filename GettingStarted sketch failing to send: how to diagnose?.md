**Proz0r** I'm running the GettingStarted sketch between two 328-based Arduinos.

It will work fine most of the time, but every so often a message will appear on the sender node's serial console that it failed to send, and then that it failed to receive a response due to a timeout, while the other node will receive the package (that was never sent according to the sender node) and claim to have returned it. This usually repeats for anywhere between 3 and 10 of the subsequent packages before operation returns to normal. Swapping the modules and replacing the Arduinos' roles doesn't seem to have any effect.

I did have a similar problem among many more when the capacitor I was using to filter the 3.3V power supply seemed to be too small (1 µF), so I replaced it with a larger one (100 µF, which seems plenty). Now it generally works fine except for this issue.

Question is, how do I even begin to track this down and figure out what's causing the problem?


**TMRh20**
Hi there, thanks for taking the time to post your question here, hopefully we can figure this out and make the information available in a useable format. Feel free to add to this info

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

These radios seem to either work very well or not at all. A lot of people seem to experience these types of issues, so I wanted to gather as much information as possible here, as far as things to try, what works, and what doesnt.


**Proz0r** Thanks for the help. My current setup is far from ideal with cheap breadboards, thin wires and presumably high-ESR eBay-bought electrolytic capacitors, one 100 µF cap for each module's power supply. The power supply of the Arduinos is 5V from a USB port, and the modules are powered by the Arduinos' onboard linear regulators. However, reading the table, I've noticed something pretty obvious and easy to mend: I was not using a lower-value capacitor on either side.

After putting a 0.1 µF ceramic cap in, the failure rate dropped from 266 failures out of 5000 total transmission attempts (5.32% failure rate) to just 58 failures out of 5000 transmission attempts (1.16% failure rate). I plan on designing a PCB for the project I'm currently working on which will incorporate nRF24L01+ modules along with this library, a setup which will be far better than the current one I'm using here, and adding more caps of various values could probably bring the failure rate even lower, even with this setup. Even so, 1.16% is probably good enough for my needs. I will run more tests with this setup and various cap values and a final one when I fabricate my final design, and update this page with more data as I gather it.

All in all, poorly-designed power supply noise filtering seems to be the definitive cause of the problems I have been experiencing. As a beginner, I had no idea some power supplies are so noisy/some chips are so sensitive, whichever might be the case here :) Thanks again for all the assistance provided!

_Addendum:_ Along with the 100 µF and 0.1 µF caps, I've added a 47 µF, a 10 µF and a 1 µF capacitor. This brought the number of failed packages further down to 23 out of 5000, which corresponds to a 0.46% failure rate.

Hello TMRh20: This is Ralph (vetRalph) from the Arduino Forum. You directed me to this site in response to my question. First, I wanted to thank you and Proz0r for the information on this page.  I added 100uf Capacitors to all the power supply pins and at the pins of the two Arduino Pro Minis. I also soldered 10uf Capacitors directly to the pins of the transceivers. It now works fantastic.  Again, thank you for all your work.  This is exacty what I have been looking for for the past few months.