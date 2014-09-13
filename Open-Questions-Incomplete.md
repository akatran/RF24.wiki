Add questions or answers for technical issues or questions about functionality...

How do I...?


**1. GettingStarted sketch failing to send - how to diagnose?**

I'm running the GettingStarted sketch between two 328-based Arduinos.

It will work fine most of the time, but every so often a message will appear on the sender node's serial console that it failed to send, and then that it failed to receive a response due to a timeout, while the other node will receive the package (that was never sent according to the sender node) and claim to have returned it. This usually repeats for anywhere between 3 and 10 of the subsequent packages before operation returns to normal. Swapping the modules and replacing the Arduinos' roles doesn't seem to have any effect.

I did have a similar problem among many more when the capacitor I was using to filter the 3.3V power supply seemed to be too small (1 uF), so I replaced it with a larger one (100 uF, which seems plenty). Now it generally works fine except for this issue.

Question is, how do I even begin to track this down and figure out what's causing the problem?