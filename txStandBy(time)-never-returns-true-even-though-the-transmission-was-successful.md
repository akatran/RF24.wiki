Hi, I've been working on a project utilising these nifty radios with tmrh20's awesome RF24 library.

The tx Arduino is sending a packet on an interrupt trigger and retries for 4 seconds, and the rx Arduino goes to sleep and is woken up by the watchdog timer every 2 seconds to see if there's something to receive, upon which it should send back a custom ack payload and check the contents of the received packet. If the contents are what they're supposed to be, it should blink an LED. The tx Arduino should blink a green LED upon receiving an ack with the right contents, and a red LED upon failure.

Upon doing various tests, I've found that even though the rx Arduino blinks the LED, meaning it receives the package and its contents are what they're supposed to be, the tx Arduino always reports failure because the txStandBy command always returns false.

Later on, the rx Arduino should play a sound through a speaker, there's also battery voltage testing code etc., so the code is a bit long and messy for which I apologise, but the pars of interest is the function txding() in the tx code (lines 85-112). Lines 96-98 are used to check whether the if condition was met, the green LED never blinks, even though the rx Arduino receives the proper packet.

[rx code](http://pastebin.com/Ls763f4w)

[tx code](http://pastebin.com/YnfV2hAF)
