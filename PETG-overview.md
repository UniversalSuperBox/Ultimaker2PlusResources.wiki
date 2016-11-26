Random thoughts on PETG...

According to [rigid.ink](https://rigid.ink/blogs/news/175700615-petg-filament-heres-what-you-need-to-know) and the #reprap IRC channel...

* PETG is more durable than PLA and is more flexible than PLA or ABS. Indeed, from my experience, it is extremely difficult to snap PETG when bending with the layers.
* It sticks to itself... a lot.
* No odor!
* Harder to print than PLA, but easier than ABS. Still, not a filament for the weak.

## What to do with it

This is according to rigid.ink (linked above) and [airwolf3d](http://airwolf3d.com/2015/12/05/3d-printing-with-petg-tips-and-tricks/). With more experimentation, I'll be able to say which of these are 100% correct and which need some tweaking.

* PETG sees a lot of buildup on the nozzle which is deposited at random parts of the print. The hotend will skim this deposit and throw off the print. (How to fix this will be discussed below)
* Experiment with temperatures for your machine. Between 235 and 260C may work well. Keep the heated bed at 70C (80C for Printbite)
* Use 100% fan if you want good prints. Less fan will give you a stronger print but there will be a lot of stringing.
* Never go above 30mm/s retraction speed. 
* Don't print more than around 55mm/s, and absolutely not more than 60. PETG simply can't be pushed through the hotend fast enough.

### Preventing Blobs

My experience with this filament echoes many others': it makes a lot of blobs and strings. There are a couple of ways to fix this, you should do both:

* Level the heated bed REALLY WELL

This process is the same as changing the Z offset in your slicer. If you are happy with your bed leveling, you can do this instead. In Slic3r, this option is located in Printer Settings -> General -> Size and Coordinates. Increment it by 0.02 until you get results that you're happy with. Cura does not have this option. So, if you're using Cura, read on.

The bed must be leveled perfectly for PETG, and might need to be set a bit higher than the 1mm that the machine recommends during the leveling process. Try getting the bed to 1mm during the first step of the leveling, then move it away from the hotend by a click or two. Take note of how many clicks you move away, as you'll probably need to revisit this later. Consider using a feeler gauge to help you level the bed, found on [[Essential Tools]]. More on bed leveling can be found in [[Bed Leveling]]

The point of this process is to keep the nozzle from skimming the part during printing. PETG does not like to be smashed (unlike PLA) and will instead build up on the nozzle.

* Turn down the extrusion

Calibrating the amount of extrusion is important for every filament, but it is compulsive for PETG. See [[Extrusion calibrarion]] for more.