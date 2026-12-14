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






## References

U.S. Integrated Ocean Observing System. (2021). Manual for real-time quality control of water level data: A guide to quality control and quality assurance of water level observations (Version 2.1). [https://doi.org/10.25923/vpsx-dc82]

