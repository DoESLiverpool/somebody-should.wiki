Patterns for use with the AYAB software need to be provided as png files in 2 colours (this is in standard mode - when we work out how to do 4 colour knitting we'll add instructions for that). As Ariadne has 200 needles (if they're all in place), the file must be a maximum of 200 pixels wide, but can be any height(?).

The following steps describe how to use GIMP to convert an SVG file into black and white, but most of it should apply to other file types too:

* Open GIMP then choose File > Open from the toolbar. Find the image you want and open it:
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_1_open.png" width=400>

* Set the width in pixels to the number of needles you want to use on the knitting machine (maximum 200):
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_2_opening.png" width=400>

* Click Open. You should see your image:
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_3_opened.png" width=400>

* Knitting stitches aren't the same shape as regular pixels - they're rectangles which are shorter than they are wide. You need to compensate for this by stretching the image vertically. From the menu bar choose Image > Scale Image:
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_4_scale_image_selection.png" width=400>

* Click the chain symbol to the right of the width and height boxes so you can change them independently. Increase the height in pixels as required. Apparently the exact proportion depends on the tension and type of yarn used, but generally you need to multiply the height by around 1.3 - 1.5 (making a test square advised if exact proportion is important)). 
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_5_scale_image_unlocked.png" width=400>

* Click Scale to apply the new values:
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_6_scale_image_height_interpolation.png" width=400>

* You should now see an elongated version of your image:
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_7_elongated_image.png" width=400>

* The checkerboard effect in this image is because it doesn't have a background. Select Image -> Flatten Image. You should see the checkerboard effect replaced by white:
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_8_image_flatten_image.png" width=400>

* Although the image should now look ok, it probably has anti-aliasing, where the program tries to make the image look better by including shades of grey where a pixel is on a border between black and white. From the menu bar, select Image > Mode > Indexed, check "Use black and white (1-bit) palette and click Convert. The resulting image will probably look quite blocky - that's because 200 pixels doesn't give you very high resolution:
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_9_image_saved_use_black_and_white.png" width=400>

* You can change individual pixels manually. Use the colour picker tool to select the colour you want to use:
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_13_colour picker tool.png" width=400>

* You can use various tools including the pencil tool, to apply the colour to individual pixels / areas:
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_14_pencil_tool.png" width=400>

* To save your file, choose File > Export As from the menu bar. Type in the file name and then click on Select File Type (by Extension) and choose PNG Image, then click Export:
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_11_Export As.png" width=400>

* Uncheck most of the export options as below, and then click Export:
> <img src="https://github.com/DoESLiverpool/somewhere-safe/blob/master/Wiki/ayab_pattern_files/bw_image_12_Export_Options.png" width=400>

You should now have a file that can be used with the AYAB software.





