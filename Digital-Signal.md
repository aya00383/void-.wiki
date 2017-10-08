
***
> In this page, common terminologies for digital signal will be captured. One of the motivations for this page was that baud rate is sometimes mis-taken to be the same thing as the bit rate which is not True. Because old modems (as well as some simple digital systems now) didn't have to distinguish them [2], many people still get confused themselves with these terminologies. (if one bit per symbol, then baud rate would be the same as the bit rate.)

* A bit always represents one of the two states. (`binary digit 0` or `binary digit 1`)
* Digital signals should have (ideally) infinite bandwidth which appears to be obvious if one consider the Fourier analysis to represent digital signals. 

***
![](http://www.electronicdesign.com/sites/electronicdesign.com/files/73824_f1.gif)

# Payload
In protocol frame, the data is called `payload`

# Overhead
Non-data bits are called `overhead`

# Bit Rate 
<img src="http://www.sciweavers.org/tex2img.php?eq=R%3D1%2FT_B&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="R=1/T_B" width="76" height="18" />


where

<img src="http://www.sciweavers.org/tex2img.php?eq=T_B&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="T_B" width="24" height="18" /> is the length of each bit.

# Baud Rate
As aforementioned earlier, in old modems, only `one symbol`was taken to express `binary digit 0` and another symbol for `binary digit 1`. In modern digital communication, `a symbol` may have more than `two states` which implies that it may represent `more than one bit`.

One may have encountered the term "9600 baud rate" when playing around with Raspberry pi unit. It simply means that the serial port can transfer maximum of 9600 bits per second. [3]

***
# References 
[1] https://www.rpi.edu/dept/ecse/mps/Bit_%26_Baud_Rate.pdf

[2] https://en.wikipedia.org/wiki/Baud

[3] https://www.setra.com/blog/what-is-baud-rate-and-what-cable-length-is-required-1