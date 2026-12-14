# Trying to determine the depth of each sensor on the mooring line

## Overview

Most of the sensors that are on the moorings do not record pressure. We know their length along the mooring line, but we do not know the true depth of the sensors in the water at any given point. The hang of the mooring line in the water column is dependent on the tide level, the water velocity, and the location of the SWIFT/pneumatic buoy at any given time. The idea is that if I know where the anchor is, where the SWIFT/pneumatic is, the water level at each mooring, and the depth of a sensor on the line I can figure out its position in the water column. Once assigned, I can then start to put the sensor data into a vertical gridded structure that I can then use to make plots and calculated stratification and other water-column processes that are important for bottom DO. 

This whole process sounds easy enough, but I have run into a few snags that have made this difficult to do. First, there are gaps in the SWIFT data from data collection timeouts so the lat/lon position of the SWIFT, which I use as a proxy for how stretched the line was at a given time, can be really spiky and give unrealistic results. Also, sometimes the GPS readings on the SWIFTs are spotty or incorrect, which can be an issue when those measurements are necessary for the fit. Second, I have discovered that the RBR Duo pressure sensors on the mooring line have pressure ranges that are larger than the tidal range. For instance, one of the Duos shows differences in sea pressure of over 10 dbar, whereas the largest tidal range is about 4m (which is approx. 4 dbar). This seems like it would not be physically possible. 

The SWIFT issue is resolvable and I am currently working towards that, but I am not quite sure what do with the pressure sensors yet. My current thought is to use a moving median filter that takers the median value over the past 25 hours, for a full tidal cycle, and if there are any pressure values that fall outside 2 to 3 standard deviations from this median they either get NaNed out or replaced with the median value. This is a process suggested in the IOOS Manual for Real-Time Quality Control of Water Level Data (2021). This is still a work in progress. 

I initially started this processing by trying to fit a catenary function to the data, but the fit for this ended up not working well and I realized that I will never really know if sensors were ever on the seabed (besides the SeaBird, which definitely was). With this function many sensors ended up being placed on the seabed, which seemed unrealistic. So, I moved to an exponential fit. This was a bit better, but there were certain dependencies/characteristics of the mooring line that changed depending on whether the model was overfit or not. This made the results spiky. Also the RMSE based on a comparison to the pressure sensors was poor. 

So, finally, I have resulted to a linear fit that is only based on the **line length** and the **water depth including the tide** in order to get the roughest approximation for the time being. These results are below.

## Linear fit

I made a linear fit for each mooring by calculating the simple trig to determine the line angle from vertical for each mooring at a given time. The only two things it depends on are the line length and the water depth, which includes the tide, at a given time. Since I know the position of each sensor on the line from the top of the line, I am able to calculate the position of each sensor in the water column from both the surface of the water and from the bottom moving up through the water column. 

Below is a movie showing the depths of the solo T sensors as the tidal height changes. Their circles are colored by temperature. *Note that this is only for September to October.* Below that is a pcolor for each mooring showing the time series of water column temperature based on these sensors. 


<br><br>
<figure>
  <video controls width="100%" preload="metadata">
    <source src="/_figures/mooringLinear_soloT_movie_SepOct_lowres.mp4" type="video/mp4">
    Your browser can't play this video.
    <a href="/_figures/mooringLinear_soloT_movie_SepOct_lowres.mp4">Download it here.</a>
  </video>
  <figcaption class="fig-caption">Figure 1. Movie of the solo T temperature sensors for each mooring location based on the linear fit. They circles indicating each sensor are colored by the temperature they were reading at a given time. This movie only shows the positions/readings every 30 minutes for the month of Sep-Oct. </figcaption>
</figure>
<br><br>


The associated pcolors from the solo T data for each mooring from September to October. The plots show 1-minute samples.

<br><br>
<figure>
  <img src="/_figures/LJN_SepOct_soloTs.png" alt="Description of image">
  <figcaption class="fig-caption">Figure 2. LoveJoy north pcolor of temperature in the water column from September to October. The contours show the depths of each sensor over time. Areas between the sensors are linearly interpolated. Shown are 1-minute averages of temperature and depth. </figcaption>
</figure>
<br><br>

Note that for the LoveJoy mooring there was a lot of extra line at the bottom of the mooring between the final solo T and then the Concerto/TODO sensor that was a meter above the bed. That is why we are seeing the large gap between the final solo T and the bottom of the water column.

<br><br>
<figure>
  <img src="/_figures/LJS_SepOct_soloTs.png" alt="Description of image">
  <figcaption class="fig-caption">Figure 3. LoveJoy south pcolor of temperature in the water column from September to October. The contours show the depths of each sensor over time. Areas between the sensors are linearly interpolated. Shown are 1-minute averages of temperature and depth. </figcaption>
</figure>
<br><br>

<br><br>
<figure>
  <img src="/_figures/InnerN_SepOct_soloTs.png" alt="Description of image">
  <figcaption class="fig-caption">Figure 4. Inner north pcolor of temperature in the water column from September to October. The contours show the depths of each sensor over time. Areas between the sensors are linearly interpolated. Shown are 1-minute averages of temperature and depth. </figcaption>
</figure>
<br><br>

<br><br>
<figure>
  <img src="/_figures/InnerS_SepOct_soloTs.png" alt="Description of image">
  <figcaption class="fig-caption">Figure 5. Inner north pcolor of temperature in the water column from September to October. The contours show the depths of each sensor over time. Areas between the sensors are linearly interpolated. Shown are 1-minute averages of temperature and depth. </figcaption>
</figure>
<br><br>

#### Pressure sensors

I also tested this fit with the values from the pressure sensors. Unsurprisingly the Duo data did not do so well. This is being de-spiked as you read this (or is hopefully already done). The YSI measurements are actually pretty close to what is modeled, but this actually makes a bit of sense because the YSIs are higher up on the mooring line (closer to the surface). The fit is really driven by the tidal height in time, and as we can see from the soloT plots, the sensors that are higher up in the water column have a more drastic/clear tidal movement. So, it makes sense that the modeled and measured YSI sensors line up better than the Duos which are farther down the mooring line.

Note I used the converted "depth" value for both the YSIs and the Duos so that it is more of a 1:1 comparison with the depths calculated for the linear fit. 

Here a visual representation of how well the pressure sensors fit at any given time. Note that this is for a sub-section of September to October because GitHub could not handle the size of the full file. 


<br><br>
<figure>
  <video controls width="100%" preload="metadata">
    <source src="/_figures/mooringLinear_pressureSensor_movie_SepOct_trimmed_lowres.mp4" type="video/mp4">
    Your browser can't play this video.
    <a href="/_figures/mooringLinear_pressureSensor_movie_SepOct_trimmed_lowres.mp4">Download it here.</a>
  </video>
  <figcaption class="fig-caption">Figure 6. Movie of the pressure sensors for each mooring location based on the linear fit. This movie only shows the positions/readings every 30 minutes for the month of October beginning on October 4. The upper panel shows the pressure reading of each sensor in time. </figcaption>
</figure>
<br><br>



Here is how the measured depth values line up with the modeled depth values for the pressure sensors. This gives the RMSE for each sensor over this entire month. NOTE that this is for the sensors DEPTH BELOW SURFACE, so the persistent negative bias means that the sensors were measuring deeper depths than what was modeled. So the model places them higher in the water column than they actually are. So, if you are confused as to why this shows a negative bias by the video above shows that the measured depths are lower in the water column than the modeled line this is why. 

<br><br>
<figure>
  <img src="/_figures/ModeledvMeasured_pressSensorsNOdespike_SepOct.png" alt="Description of image">
  <figcaption class="fig-caption">Figure 7. Linear fit assessment of depth readings from pressure sensors for the months September to October. </figcaption>
</figure>
<br><br>



## So how does this compare to the other fits? 

Below are the plots from the exponential fit for the soloT sensors. We can see that the SWIFT outages obviously affect the data, but also there are a lot of spiky measurements, which are obviously not real. This is from the model and Alex and I talked about this a couple weeks ago, but since then I have put my focus on the linear fit. 


<br><br>
<figure>
  <img src="/_figures/soloT_pcolor_afterFit.png" alt="Description of image">
  <figcaption class="fig-caption">Figure 8. Exponential fit of the soloT sensors over time for September to October. </figcaption>
</figure>
<br><br>


Even though this fit does not look the best, we can see that the general patterns of temperature between this fit and the linear fit are similar. Note that the color scales are different, so it is a bit hard to distinguish this, but the shapes of the temperature intrusions are similar. I would say that the linear fit might push those intrusions deeper into the water column, which could be an issue. For the time being, however, I think it gives a good approximation of the temperature patterns. 





## References

U.S. Integrated Ocean Observing System. (2021). Manual for real-time quality control of water level data: A guide to quality control and quality assurance of water level observations (Version 2.1). [https://doi.org/10.25923/vpsx-dc82]



## Math description of how the linear fit works 

#### Inputs

| Symbol | Code | Meaning |
|---|---|---|
| $p(t)$ | `tideP` | Depth measured by the Duo at InnerNorth (sn240150) [m] |
| $D_0$ | `depth_at_datum` | Water depth at the mooring when $\eta = 0$ [m] |
| $L$ | `L` | Line length, anchor attachment to float [m] |
| $h_A$ | `anchor_height` | Height of the line's bottom end above the seabed [m] |
| $s_j$ | `s(j)` | Distance of sensor $j$ from the **top** of the line (float) [m] |
| $\theta_0$ | `theta_deg` | Optional fixed angle from vertical [deg] |

#### 1. Tide and water depth

The tide is the Duo record with its mean removed:

$$\eta(t) = p(t) - \overline{p}$$

Water depth at each mooring is its datum depth plus the tide:

$$H(t) = D_0 + \eta(t)$$

$H$ is interpolated from the Duo timestamps onto each sensor's own timestamps.

#### 2. Line angle

**Moving angle** (`theta_deg = []`): the float holds the top of the line at the surface, so the line spans the water above the anchor:

$$\cos\theta(t) = \min\!\left(\max\!\left(\frac{H(t) - h_A}{L},\ 0\right),\ 1\right)$$

The clamp keeps $\cos\theta$ in $[0, 1]$:
- If $H - h_A \ge L$, then $\cos\theta = 1$: the line stands vertical and the float sits below the surface.
- If $H \le h_A$, then $\cos\theta = 0$: the line lies flat.

**Fixed angle** (`theta_deg` = a number):

$$\cos\theta = \cos\theta_0$$

In both cases:

$$\sin\theta = \sqrt{1 - \cos^2\theta}$$

#### 3. Sensor position

Distance of sensor $j$ along the line from the anchor:

$$a_j = L - s_j$$

Height above bottom:

$$h_j(t) = h_A + a_j \cos\theta(t)$$

Depth below the surface:

$$d_j(t) = H(t) - h_j(t)$$

Horizontal distance from the anchor (used only in the movies):

$$x_j(t) = a_j \sin\theta(t)$$

#### Simplified form (moving angle, unclamped)

Substituting $\cos\theta = (H - h_A)/L$:

$$h_j = h_A + \left(1 - \frac{s_j}{L}\right)(H - h_A)\qquadd_j = \frac{s_j}{L}\,(H - h_A)$$

So each sensor's depth is a fixed fraction, $s_j / L$, of the water column above the anchor. Every sensor rises and falls with the tide in proportion to how far down the line it sits.

#### 4. Checking the model against pressure sensors

For each reference sensor with known $s$, the modeled depth $d^{\text{mod}}$ is computed as above and compared with its measured depth $d^{\text{meas}}$. Only times inside the plot window where both values are finite are used ($N$ samples):

$$
\text{RMSE} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}\left(d^{\text{mod}}_i - d^{\text{meas}}_i\right)^2}
$$

$$
\text{bias} = \frac{1}{N}\sum_{i=1}^{N}\left(d^{\text{mod}}_i - d^{\text{meas}}_i\right)
$$

A positive bias means the model puts the sensor too deep.

#### 5. Measured position (pressure-sensor movie)

Measured height above bottom:

$$
y^{\text{meas}} = H - d^{\text{meas}}
$$

Horizontal position, assuming a straight line of length $a$ from the anchor:

$$
x^{\text{meas}} = \sqrt{\max\!\left(a^2 - (y^{\text{meas}} - h_A)^2,\ 0\right)}
$$

The error shown on each frame is in height, model minus measured:

$$
\Delta = y^{\text{meas}} - y^{\text{mod}} = d^{\text{mod}} - d^{\text{meas}}
$$
