### HEY!

This is still being tested. Please let me know if you have any suggestions.

Before attempting this procedure, set your Z offset, as described in [[PETG Overview]] under "Preventing Blobs". 


It's important to calibrate the amount of filament that comes out of the end of the nozzle. You need to ensure that the lines that you're drawing are about the same size as your nozzle. A 0.4mm nozzle should draw lines that are around 0.4mm thick (Probably a little thicker), but you can often see lines that are 0.6mm or more! This is called *over-extrusion*

Over-extrusion is bad, for several reasons

* Filaments like PETG do not like to smash into themselves, and will instead create huge blobs on the nozzle that are later deposited on the print
* Small details will be printed too wide and won't come out correctly
* Items will print at the wrong size
* And more... Like failed prints

So, obviously we don't want to over-extrude our parts. We need to calibrate our extrusion.

## Before you start

Before beginning, please note that every spool of filament will differ slightly in diameter. That's why it's important to document your different spools and the settings that you use to print them.

Also note that after dialing in your flow percentage (I use that instead of Esteps/mm for ease of use) you should only need to change the filament diameter in your slicer to get the desired effect.

## Calibrating Extrusion

First, you'll want to download and extract this Github repository, if you haven't already. On the homepage (https://github.com/UniversalSuperBox/Ultimaker2PlusResources), there is a button that says, "Clone or Download." Click on that, then click "Download ZIP" in the menu that appears. Then use your method of choice to extract the ZIP into a folder.

Next, get your handy dandy set of digital calipers (link on [[Essential Tools]] if you don't have a pair) and measure the diameter of your filament. You'll notice that it won't be exactly 3mm, and will be closer to 2.85mm. Measure in multiple places, then enter the average diameter that you find into your slicer. In Cura 15.04, the filament diameter is located on the Basic tab.

Load the file `Calibration/Extrusion/20mm_hollow_cube.stl` into your slicer, then set it to printed vase mode. In Cura, this is done by opening Expert Settings (Control + E) and checking "Spiralize the outer contour." Set the layer height to whatever you like, as long as it is 80% or less than your nozzle size (Cura will warn you if you try to go higher than this).

Set the flow percentage (or extrusion multiplier in some slicers) to 100%. Slice the file, then print it.

Once the file has printed (It shouldn't take more than 15 minutes, less if your printer is warm) take it out and measure the wall thickness. Ideally, it should be within about .05mm of your nozzle size. 

If not, do some quick math to figure out how large your result is compared to the ideal size (nozzle size / your result) and input that percentage into your slicer's flow percentage. Print the file again, then test again. repeat this until your printed parts are within the 0.5mm tolerance.

If you get a result that is within tolerance, congratulations! You have calibrated your printer's extrusion. Write down the percentage value that you got so that you'll have it later.

Now, whenever you change out your filament, measure it in a few places and enter the average diameter into your slicer. you should get acceptable line thickness every time.