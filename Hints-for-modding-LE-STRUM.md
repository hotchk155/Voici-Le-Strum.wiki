LE STRUM is a pretty small device, at less than 10cm across, so the components and control surfaces are pretty much packed in there and might be rather fiddly for performance use. However LE STRUM is also designed to be hackable, so there are various ways in which you can add your own control surfaces or enhance the existing ones.

Here are some tips

There are plated holes in the PCB above and below each strum pad. The original PCB design did not have the pads made from PCB track, so it was neccessary to solder a length of bare wire between each pair of holes to make "strings" to strum against.

You can still add your own strings if you like, they give a more tactile strum but can "catch" the stylus, so its really down to individual preference. If you do add strings, make sure that you use a reasonably heavy gauge wire (to stop it stretching or snapping) and draw it down very tight when you fit it (so it cannot bend and touch the pad next to it). I used 24swg tinned copper wire but something even a bit heavier might be good. You could even solder the wires to the pads along their length to keep them in place (I haven't tried this and dont know how it would feel). When strumming the wire, small flakes of metal dust can accumulate between the pads over time, so keep them clear to stop shorting.

With a bit of ingenuity you could raise the strings above the PCB on some kind of "bridge" (notched to hold the strings in place). This might give LE STRUM more of the feel of a stringed instrument, like a little zither. Perhaps it would be better to use proper steel guitar strings as they will be less likely to snap than copper wire. Again I have not tried this myself, but be sure to let me know if you do it and I will feature your build here!

And why stop there.... you could replace the control surface completely; pads, buttons and stylus, and just fit the PCB inside some other body to make a more ergononomic performance instrument! To do this you need to know a bit about how the electronics work.

Basically it is pretty easy to replace the pads and stylus. LE STRUM's electronics "scan" across the 16 pads, outputting a short 5 volt pulse, while reading the voltage back at the stylus input. When the stylus reads the pulse back we know it is touching the pad that we are currently "pulsing". 

Replacing the pads is simple. Just wire your 16 replacement strings/pads to the existing ones, using the plated solder holes at the top or bottom end of each pad. You should probably keep your wiring as short as you can, to reduce electrical noise and capacitance issues, but a few inches of extra wiring per pad is not going to be a problem IMHO. Same with the stylus. There is an extra solder hole on the PCB for an alternative stylus, next to the original one.

If you wanted to, you could use switches, or any type of switching arrangement in place of a stylus/pad, although this might lose you the "strum". 

