Hello,

Thanks for the library !
It works fine with my Arduino Uno 

But when I try to load the sketch on my Galileo Gen2 board, I have this issue : 

**_> printf.h: In function 'void printf_begin()':_**

**_> printf.h:30:29: error: 'fdevopen' was not declared in this scope_**

Do you have any idea how I can fix this ?


**TMRh20**
Probably just don't include printf.h and dont call printf_begin(). I have no idea if the galileo boards will work otherwise, so please create an issue for tracking and further discussion at https://github.com/TMRh20/RF24/issues if there are further issues.