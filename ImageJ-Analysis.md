## Requirements
In order to analyze DICOM files from gamma cameras, you'll need the following:
* ImageJ
* Base whole lung ROI (TODO: add base ROI)
* [Stack2TextImages.txt](https://github.com/monshap/psanalysis/files/10539431/Stack2TextImages.txt) macro
* Transmission image
* Experiment images
* Background images

## Define ROI for subject
### Transmission Scan
1. Open transmission scan with ImageJ
2. Open Brightness/Contrast window (`Ctrl`+`Shift`+`C` or `Image` > `Adjust` >
   `Brightness/Contrast`) and play with sliders until right lung is
   distinguishable from its background
3. Open the ROI Manager (`Analyze` > `Tools` > `ROI Manager`), then select `More` >
   `Open...`
4. Select the baseline whole lung ROI you plan to use. It should appear in the
   ROI Manager and overlaying the transmission scan.
5. Drag the ROI to best line up with the right lung. Use the Scale interface
   under `Edit` > `Selection` to match the outline up with the lung. Remember to
   click `Update` on the ROI Manager whenever you make a change to avoid losing
   your work.
6. When you're satisfied with the ROI, save it for later use.
7. Crop the image to your selection (`Ctrl`+`Shift`+`X` or Image > Crop) and
   save your file as a Text Image (`File` > `Save As` > `Text Image`) named,
   `TransScan.txt`

## Align the ROI to Tc-99m Activity Window
The image stacks are broken down in the following way:
* (1-40): Anterior Tc-99m energy window
* (41-80): Posterior Tc-99m energy window
* (81-120): Anterior In-111 lower energy window
* (121-160): Posterior In-111 lower energy window
* (161-200): Anterior In-111 higher energy window
* (201-240): Posterior In-111 higher energy window

We will align the ROI using the Tc-99m energy windows since the activity in
those ranges are higher. We will use both the Posterior and mirrored Anterior
images to align the ROI.

1. Open the experiment DICOM (file name should be something like
   `FLOWANT_Tc99m001_DS (#).dcm`).
2. Select `Image` > `Lookup Tables` > `16 Colors` then adjust using the
   Brightness/Contrast window (`Ctrl`+`Shift`+`C`) until the activity in the
   lungs is distinguishable from the background noise.
3. Scroll to the 41st image in the stack (t=2 min, Posterior Tc-99m) and select
   the ROI from the ROI Manager.
4. Drag the ROI to best capture all the activity in the right lung in images
   41-80. Click the `Update` button in the ROI Manager to save these changes.
5. Click outside of the image to unselect the ROI. Then select `Image` >
   `Transform` > `Flip Horizontally`.
6. Click on the ROI in the ROI Manager. Then use the keyboard arrows to adjust
   the position to make sure it captures all the right lung activity in images
   1-40. If major changes are made, repeat steps 6 & 7 to make sure the
   posterior images still line up. Once you are satisfied with the ROI position, save the ROI.
7. Select `Edit` > `Selection` > `Create Mask`. Click on the new window that appears,
   select the ROI from the ROI Manager, then crop the image to this selection
   (`Ctrl`+`Shift`+`X`). Save this as a Text Image called `WLMask.txt`.
8. Once this is complete, close all image windows **without** saving.

## Crop Anterior and Posterior Images to Right Lung
1. Install Stack2TextImages Macro:
    * Select `Plugins` > `Macros` > `Install...`
    * Navigate to and select the `Stack2TextImages.txt` file
2. Re-open the experiment DICOM and select the ROI in the ROI Manager.
3. Crop the stack of images to this ROI (`Ctrl`+`Shift`+`X`).
4. Run the Stack2TextImages macro (`Plugins` > `Macros` > `Stack2TextImages`). When
   prompted, create a directory within your folder of scans called, `TcScans`,
   and select it as the destination directory. Leave the default value of `Tc_`
   when prompted for a file prefix.
5. Close the stack of images **without** saving.
6. Re-open the experiment DICOM, then flip the images horizontally (`Image` > 
   `Transform` > `Flip Horizontally`).
7. Select the ROI in the ROI Manager and crop to the ROI.
8. Run the Stack2TextImages macro again. This time, when prompted, create a new
   directory called, `AntScans`, and select it as the destination directory.
   Again, leave the default value for the file prefix.
9. Close the stack of images **without** saving.

## Crop Background Scans
Images of the background activity in each energy window are in the same order
as the experiment DICOM, but there is a single image for each camera view &
energy window.
1. Open the background images (file like `Head1_Tc99m001_DS (#).dcm`).
2. Select the ROI in the ROI Manager and crop the images to it.
3. Run the Stack2TextImages macro. When prompted, create and select a new
   directory called, `BgScans`. Change the file prefix to `Bg_` when prompted.
4. Close the stack **without** saving.
5. Re-open the background images and flip them horizontally (`Image` >
   `Transform` > `Flip Horizontally`).
6. Select the ROI in the ROI Manager and crop the images to it.
7. Run the Stack2TextImages macro. When prompted, create and select a new
   directory called, `AntBgScans`. Again, change the file prefix to `Bg_` when
   prompted.
8. Close the stack **without** saving.

## Conclusions
You should now have a directory with the following items:
* `AntBgScans` directory
* `AntScans` directory
* `BgScans` directory
* `TcScans` directory
* `WLMask.txt` text file
If so, you have all the files necessary to run the analysis code in Python. For examples of how to extract a grid of information, see the files `tests/test_preprocess.py` and `tests/test_multisubject.py`. I will probably add a tutorial on how to use these in the future.