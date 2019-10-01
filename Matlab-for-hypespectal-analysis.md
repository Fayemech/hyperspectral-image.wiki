Welcome to the hyperspectral-image wiki!

The download link for the executable file can be found here. You should download all folder.


https://luky-my.sharepoint.com/:f:/g/personal/ryu223_uky_edu/EuVMXmbCCWNDrBoglT3UEi4BAV4rfKTcd4Tv76YOW6l9sQ?e=2RCH6I


For how to use it, first open it, it will look like this.

<a href="https://sm.ms/image/8SxJ4Yvd7kCncPT" target="_blank"><img src="https://i.loli.net/2019/09/06/8SxJ4Yvd7kCncPT.png" ></a>



Select File and then select Open to open the *.lau file you want to open.

<a href="https://sm.ms/image/FKWR26jkCcEsIDl" target="_blank"><img src="https://i.loli.net/2019/09/06/FKWR26jkCcEsIDl.png" ></a>


After it finish the loading, it will show a window like this.

<a href="https://sm.ms/image/rBa2sbeNWISAoQ5" target="_blank"><img src="https://i.loli.net/2019/09/06/rBa2sbeNWISAoQ5.png" ></a>

Click on any point on the above image, it will hos the wavelength information captured by the hyperspectral camera on that specific pixel.

<a href="https://sm.ms/image/Tp5SbhAzVqjJdBM" target="_blank"><img src="https://i.loli.net/2019/09/06/Tp5SbhAzVqjJdBM.png" ></a>

Now you can press 'w' on the keyboard, it will pop a new window, left-click on the new image and move your mouse, after you think it's enough, release your mouse, it will create a square area on the image, right-click on it and chose Crop image. it will sum all the wavelength in this square and plot the average wavelength and store it, we use this as the light spectrum in the future.

<a href="https://sm.ms/image/G2wifXkI4pRlL1C" target="_blank"><img src="https://i.loli.net/2019/09/06/G2wifXkI4pRlL1C.png" ></a>

<a href="https://sm.ms/image/fX9qDKsyjiPnGdx" target="_blank"><img src="https://i.loli.net/2019/09/06/fX9qDKsyjiPnGdx.png" ></a>

After we have the light spectrum, now you can press 'q' on the keyboard, it will also pop a new window and you can use left-click to draw multi-line to select a Region Of Interest to analysis. After you successful selects an ROI, right-click on it and select Create mask.

<a href="https://sm.ms/image/gXPdtLzMeTsJUmc" target="_blank"><img src="https://i.loli.net/2019/09/06/gXPdtLzMeTsJUmc.png" ></a>
<a href="https://sm.ms/image/vwgYUi9l1JaWOBb" target="_blank"><img src="https://i.loli.net/2019/09/06/vwgYUi9l1JaWOBb.png" ></a>


It will close the new window, back to the original and draw two-line, one is the average wavelength information of all pixels in the ROI, another is the normalized information with standard deviation. Repeat the ROI process, it will plot multi ROI information on the above as shown below. The color order will be red, green, blue, yellow, cyan. If it needs more than five colors, the rest of them will all use red.

<a href="https://sm.ms/image/zgXhrB4bO9CPqpJ" target="_blank"><img src="https://i.loli.net/2019/09/06/zgXhrB4bO9CPqpJ.png" ></a>

If you want to save the ROI information, select file then select save, it will allow you save the most recent ROI information into *.csv Or *.tif file. The first two cols will be the coordinate information and followed by the wavelength information, it will also insert the light wavelength information in the first row with the first two cols as [-1, -1].

<a href="https://sm.ms/image/rwAGFmPlVB4MsgL" target="_blank"><img src="https://i.loli.net/2019/09/11/rwAGFmPlVB4MsgL.png" ></a>

If you want to start with a new set of ROI, just press 'e' on the keyboard, it will clear every information but left the light spectrum information. 
 
<a href="https://sm.ms/image/RM7cZh3YwyHGPVa" target="_blank"><img src="https://i.loli.net/2019/09/06/RM7cZh3YwyHGPVa.png" ></a>


*** reserve for future ues *****

From here, it will talk about how to calibrate the hyperspectral camera.

*****

We have the color filter here, and it could be used to get the specific wavelength information to help us set the accurate 
parameter for the camera to obtain the color information we want.



<a href="https://sm.ms/image/P57AQHuTg8e6Frl" target="_blank"><img src="https://i.loli.net/2019/09/07/P57AQHuTg8e6Frl.jpg" ></a>


First, put the color filter on the light pad to and adjust the camera focus on it. 

<a href="https://sm.ms/image/SqjWta6CProMgxK" target="_blank"><img src="https://i.loli.net/2019/09/07/SqjWta6CProMgxK.jpg" ></a>


It will show on the computer look like this. 


<a href="https://sm.ms/image/ygFJPr4fA7tb9YN" target="_blank"><img src="https://i.loli.net/2019/09/07/ygFJPr4fA7tb9YN.jpg" ></a>

Now, pick any point in the shadow area and plot its wavelength information, it will look like below, because we chose the specific filter by our self, so, we will be able to know the corresponding relationship and can get a linear equation to transform the wavelength information for this camera.

<a href="https://sm.ms/image/q21WR64rfos5YeN" target="_blank"><img src="https://i.loli.net/2019/09/07/q21WR64rfos5YeN.png" ></a> 

**** not finish *****




****result for 7 samples was here****

sample 1
<a href="https://sm.ms/image/2dxYSJznOyqavP4" target="_blank"><img src="https://i.loli.net/2019/09/11/2dxYSJznOyqavP4.png" ></a>
sample 2
<a href="https://sm.ms/image/VYrbgJkj4aAq13d" target="_blank"><img src="https://i.loli.net/2019/09/11/VYrbgJkj4aAq13d.png" ></a>
sample 3
<a href="https://sm.ms/image/GwHn2Z4mDAP5FvR" target="_blank"><img src="https://i.loli.net/2019/09/11/GwHn2Z4mDAP5FvR.png" ></a>
sample 4
<a href="https://sm.ms/image/oIlsOXgivKJS3LW" target="_blank"><img src="https://i.loli.net/2019/09/11/oIlsOXgivKJS3LW.png" ></a>
sample 5
<a href="https://sm.ms/image/eVmkO9nHPMUp35y" target="_blank"><img src="https://i.loli.net/2019/09/11/eVmkO9nHPMUp35y.png" ></a>
sample 6
<a href="https://sm.ms/image/5rRH6hKUoYPyx4l" target="_blank"><img src="https://i.loli.net/2019/09/11/5rRH6hKUoYPyx4l.png" ></a>
sample 7
<a href="https://sm.ms/image/OmXsEjG8Awk9L3z" target="_blank"><img src="https://i.loli.net/2019/09/11/OmXsEjG8Awk9L3z.png" ></a>

