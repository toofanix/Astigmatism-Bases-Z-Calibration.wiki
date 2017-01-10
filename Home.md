Welcome to the Astigmatism-Bases-Z-Calibration wiki!
The method is based on astigmatism which introduces asymmetry in the point spread function(PSF) of the fluorescent image of the object above and below the focal point. 

Here is an example of the change in the PSF of bead as we scan through z:
![Astigmatism](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/Bead_images.png)

As you can observe from the image above, the width of the bead image changes in x and y as a function of the z position. The width of the bead image can be estimated by fitting them to a 2D Gaussian. Thus we can create Wx and Wy for every bead image in our z-stack. The image stack contain 1000 images, with 2 nm of spacing between images(files: movie -  "Calibration_003.dax", info_file -"Calibration_003.inf" .

Here is the full wide-field image of my camera (512 X 512 pixels). This can be obtained by running the script 'DAXimage.m'. This will load the entire movie and display one of the frames in the movie.
![DAXimage](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/Fig1.png)
 

In the next script('pklist.m'), I select beads that would be good candidates for z calibration. This selection is done based on the intensity of the bead, and making sure that the beads are separated from each other by at least 15 pixels, and are away from the edges of the image by 15 pixels.
![Bead_selection](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/Fig2.png)


The blue circles represent beads that can be used for z calibration, and the red circles are beads that are not good candidates. 

In the next script("Fitgauss_pc_parallel.m"), I run through all the frames in the movie, and fit each bead identified in the image shown above to 2D Gaussian. Here are the fits of all the beads (Wx and Wy as a function of z position).

![Wx_vs_Z](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/Fig3.png)
![Wy_vs_Z](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/Fig4.png)

As you can see above, the Wx and the Wy traces are not perfect. This is partly because for <300 and >700 frames, the images is too out of focus to fit well by 2D Gaussian. This means that the calibration curve we generate will be good only over this range ( frame 300-700 which is ~ 800 nm z-range). Secondly, it is because some of the beads in my image are not single beads but aggregation of multiple beads.

So, the next script ("Fit_traces.m") scrolls through each bead trace. For each trace-pair plotted below, select the left minimum, the intersection and the right minimum using the mouse cursor (it will appear as cross-hair). For traces that don’t appear appropriate for fitting, just click enter and they will be excluded from further analysis.
The left hand figure shows the spot being analysed marked in red.

SELECT LEFT MINIMUM:
![Left_minimum](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/left_1.png)

SELECT INTERSECTION:
![INTERSECTION](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/intersection_1.png)

SELECT RIGHT MINIMUM:
![RIGHT_MINIMUM](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/right_1.png)

If the trace is of good quality, then the script will plot the wx, wy and the fit as a function of z for this particular spot.

![Wx_Wy_fit](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/Fig6.png)


Here is an example of a bad traces, which should be avoided by pressing enter.

![Bad_bead_trace](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/Bad_bead_trace.png)


During the execution of the script, the fitting parameters are updated on the command window of MATLAB. These parameters are saved in variables ‘fit_param_x’ and ‘fit_param_y’, which correspond to wx and wy respectively. As shown in the figure below, the variables are highlighted in blue as shown in the screenshot below.
![Matlab_screenshot](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/matlab_screenshot.png)

Now, the script "confirm_fits.m" can be used to remove the traces that appear to deviate significantly from the others.
![Remaining_traces](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/Fig7.png)

Finally run the script "Nonlinear_All_Data.m" to get a global fit for all the remaining traces together.

![Global_fit](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/Fig9.png)

Here is the Matlab screenshot showing the parameters for the global fit.

![Global_fit_parameters](https://github.com/toofanix/Astigmatism-Bases-Z-Calibration/blob/master/matlab_screenshot_2.png)


These parameters can now be using to estimate the z-position of a bead in an unknown image. This can be done by first fitting it to a 2D Gaussian to obtain Wx and Wy, and then using Wx and Wy to estimate the Z position using the parameters obtained above.