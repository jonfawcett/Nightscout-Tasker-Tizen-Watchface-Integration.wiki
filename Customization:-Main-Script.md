Most of my faces use a main watch script that you may want to edit. Select the face in the phone app and tap Customize Watch. Then scroll down until you see the Script section near the bottom. If you do not see it, tap the small watch icon on the bottom left corner of the large face preview.

### Common Variables that are used in this script

- var_lowbg, var_highbg, var_lowyellow, var_highyellow

These are all used to control the color changes for the graph dots. Set them to the BG value you wish the color change to be:

- var_lowcolor, var_red, var_green, var_rangecolor, var_highcolor, var_yellow, var_orange, etc

These are all hex-based color values. If you would like to change them, the simplest method is to pick on of the objects in the watch and scroll down to color. Use the color picker to find the value you need to use.

- var_iobrange, var_cobrange

These are used to control the math for IOB and COB gauges and fills. The number you enter here represents 100%. For instance, if you enter 10 for insulin and have 5 IOB, it will be exactly halfway around the ring or halfway filled.

### Graph Specific Variables

- var_centerX, var_centerY, var_width, var_height

These control the physical location on the watch face for the graph. Unless you are creating a new watch face starting from one of mine as a template, these should not be changed.

- var_lowerBG, var_upperBG

These control what the top and bottom bounds of the BG will be on the graph. 40 and 400 would give you the full coverage of Dexcom readings. Because my daughter is rarely over 250, I prefer to have it display a closer range 40-250 and my newer faces (Loop Graph 1 and Loop Gradient Rings) have correct math to place all higher readings on the top line. See the next customization section for how this works.

- var_dotsize

This controls how big the dot is on your screen

- you will see additional items the very bottom starting with var_left, var_lowerY

These are part of the math working behind the scenes to drive the graph and should not need changed.