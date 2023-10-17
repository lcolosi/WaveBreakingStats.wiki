Here, I will document the changes made to the wave-breaking statistic scripts. Additionally, questions/comments concerning data processing, potential mistakes, and possible improvements I can make to the code will be included. 

----
### Main.m 
1. Moved [documentation](https://github.com/lcolosi/WaveBreakingStats/tree/main/src) to the Github repository.
2. Consolidated plug-and-play parameters to the beginning of the script. 
3. Added progress statements to each section of code (displayed in the command window).
3. Cleaned and documented code up until the brightness threshold section. I am actively cleaning and documenting the brightness threshold section. 

### TrackSteady.m 
1. Removed the previous approach for averaging heading (adding 360 to values close to the wrapping point). Now, the mean angle is computed from the average cosine and sine values of the heading angle. The standard deviation of the heading is computed using the Yamartino method. The mean and standard deviation of roll and pitch are computed using simply the mean and standard deviation function built-in Matlab (the roll and pitch don't approach the wrapping point).

2. Changed code for detecting abrupt changes in angles. Recall that abrupt changes were originally detected using two approaches in the code: 

    1. The jth roll/pitch/heading observation deviates from its mean by more than t times its standard deviation plus 1 (for roll and pitch) or 2 (for heading).

    2. The jth roll/pitch/heading observation 7 seconds (or whatever is specified by tcheck) away (note: when the jth observation is within 7 seconds, use the time index at the beginning/end of the track) deviates from its mean by more than t times its standard deviation plus 1 (for roll and pitch) or(for heading).

    There seemed to be two mistakes here: 
    1. There is no reason I can tell for adding 1 or 2 to `t*std`. The addition was removed. 
    2. For the roll and pitch abrupt changes, the standard deviation of the heading was used for the 7-second criteria. The standard deviations of the roll and pitch respectively are now being used. 

3. Added code that checks for steps in the time series. This is to catch cases where the GPS connection fails while in flight and the time stamps of the EO file get off. This doesn't happen very often, but it's a good thing to check for nonetheless. Note: Nick checks the time stamps on the EO file during the boresight while also making sure they line up with the image files from the camera. 

**Questions**
1. What does the time value represent in the EO files? Is it seconds of the week? **Answer: The EO file reports GPS time. Recall GPS time consists of two quantities: a count of weeks and seconds of the week since 0 hours (midnight) Sunday 6 January 1980. Here, the EO file only reports the seconds of the week. GPS time progresses uniformly such that it does not account for leap seconds. Therefore, at the introduction of each leap second to UTC, it diverges from UTC. As of now, UTC time is 18 seconds ahead of GPS time. For more information, check out this [website](https://aviation.stackexchange.com/questions/90839/what-are-satellite-time-gps-time-and-utc-time).** 

2. Should we use `||` or `&&` logical statement for the abrupt attitude change criteria? Using the `||` operator is more strict and leads to shorter stable flight tracks. However, more abrupt changes are detected. Using the `&&` operator is less strict, however, this lets very abrupt changes in attitude pass undetected. 

3. Should we be using the mean and standard deviation from the initial stable range (determined from maxPer and shift)?    
 
**Comment** 
1. Instead of using the standard deviation of the roll, pitch, and heading to figure out when the plane is turning off the flight line, the gradient of the roll pitch and heading (computed over 5-10 second intervals) may be used.

### plotOutTracks.m 
1. Added a movie of the flight tracks. 
2. Displayed stability criteria on top of roll, pitch, and trajectory time series and added a spatial map of each flight track (full and stable section). 3. Plotted UTC time intervals associated with each track and their associated stable flight period.

### DefineTracksIm.m 
1. Cleaned and documented function.
2. Removed boolean variables and put in place error statements to check any inconsistencies between the EO and image files. I added a conditional statement and error statement that compares the EO file and image start and end time indices of the full flight track. If they are inconsistent, then an error is thrown. This conditional statement allows us to change the variables `beginDif` and `endDif` used in the image file for loop: 

*Old code*
```     
beginDif=tracks_Im(i).Indices(1)+trackTag(i).range(1)-tracks(i).Indices(1);
endDif=tracks_Im(i).Indices(2)+trackTag(i).range(2)-tracks(i).Indices(2);
```

*New code*
```
beginSP = trackTag(i).range(1);
endSP = trackTag(i).range(2);
```

This *old code* accounted for any differences in the full track start and end indices between the EO file and image. However, this is not necessary if we know `tracks_Im(i).Indices(1)` is equal to `tracks(i).Indices(1)` and same of the end indices.  

**Comment**
1. I want to make sure that the image file corresponds to the right EO file value. The track and image number for the image files are obtained from the image's file name `MASS_VIDEO_trackNumber_imageNumber`. For the EO file, the track and image number are saved in the EO file as the filename of the image. I believe this filename comes from when Nick interpolates the EO variables onto the time series of image files. So if the interpolation is done properly, these should be consistent and we should indeed be matching the image file to the proper EO file value.  

### getImMeanStd.m 
1. Added waitbars for monitoring the progress in tracks for loop.  
2. No major changes; cleaned and documented function.

### determineMeanStd.m 
1. Added waitbars for monitoring the progress in the parallel computing for loop.
2. Fixed conditional statement to search for outliers (line 125) when computing mean and standard deviation brightness images. The original code let all images pass. Now, only images that are not flagged as having outliers can continue.
3. Changed from computing population standard deviation to sample standard deviation for the std brightness image. **Resolution: After talking to Teodor, we decided to compute the population standard deviation. Our justification is that track constitutes an entire population, not just a sample of a larger population.**  

### mean2D.m
1.No significant changes; cleaned and documented. 

**Comment**
1. I do not completely understand why we compute the following: 
```
tempIm=ones(size(meanIm));
tempIm=conv2(tempIm,k,'same');
```
where `k` is the kernel matrix. This leaves us with an array containing predominately ones except right along the boundary where there is a gradual decrease. Thus, when the 2D convolution of the image and `k` is divided by `tempIm`, the edges of the 2D averaged image is underweighted. Is this done to avoid edge effects from the convolution? **Answer: Yes, exactly.**

### saveImage.m 
1. Cleaned and documented. 
2. Added a waitbar for looping through tracks and parallel computing for loop. 
3. Changed code to only process images during the stable flight period. Originally, the code processed every image recorded on the flight line. This will save computing time because images from the unstable flight period are not used to compute lambda of c. 

**Comment**
1. I don't fully understand how the vignette removal and equalization work. There seem to be two steps in this process: 
   1. A flat-filed correction, which does a good job of equalizing the image and removing the effects of the vignetting. 
   2. Normalizing the flat-field corrected image (or more specifically, its deviations from the mean) by the square root of the 2D Gaussian filter 
      squared deviations of the image from the mean. To write this more clearly, let $I$ be the flat-field corrected image of the sea surface and 
      $\langle I \rangle$ be the mean image brightness (i.e., the average pixel brightness across $I$). A 2D Gaussian filter $G[\cdot]$ is applied to the 
       square deviations of $I$ from the mean: 

$$
\hat{I}^2 = G[(I - \langle I \rangle)^2]
$$

Thus, the normalization of the flat field image, denoted as $\mathcal{I}$, is given by the following: 

$$
\mathcal{I} = \langle I \rangle + \frac{1}{\sqrt{\frac{\hat{I}^2}{\langle \hat{I}^2 \rangle}}} \big(I - \langle I \rangle\big) = \langle I \rangle + 
\sqrt{\frac{\langle \hat{I}^2 \rangle}{\hat{I}^2}} \big(I - \langle I \rangle\big)
$$ 

I think this normalization helps to further equalize the image after the flat-field correction. Through normalization, pixels with large deviations 
from the mean are suppressed while pixels with small deviations see very little change. However, this smoothing effect happens more at larger scales 
because the squared deviations are passed through a Gaussian filter, which acts to low pass filter its argument. So, in the end, it's the larger 
scale fluctuations in brightness that are impacted by the normalization. 

**Resolution: After talking to Teodor, I think my understanding here is correct. Teodor is actually now implementing another approach to remove vignetting which works better when the lighting is more consistent throughout the flight track. In his new approach, no flat field correction is performed. Let $I$ be the raw grayscale image. The new approach consists of two steps: 
   1.  Remove mean pixel brightness per pixel ($\overline{I}$) and replace it with the median value of the mean brightness image: 

$$
\hat{I} = (I - \overline{I}) + \textrm{median}(\overline{I})
$$

   2. Normalize the deviation from the mean by the standard deviation of pixel brightness and replacing it with median standard deviation pixel brightness value: 

$$
\mathcal{I} = \langle \hat{I} \rangle + \bigg((\hat{I} - \langle \hat{I} \rangle)\cdot \frac{1}{\sigma_I}\bigg)\cdot \textrm{median}(\sigma_I)
$$

  To be clear with notation, $\langle \cdot \rangle$ is a spatial average, $\overline{\cdot}$ is a temporal average, and $\overline{I}$ and $\sigma_I$ are the mean and standard deviation of pixel brightness along a track respectively. This approach does a better job when the lighting over the flight track is more variable. Instead of completely removing this first approach, we can keep both and apply one either one depending the variability of the lighting along the track. The variability of the lighting can be quantified by looking at the standard deviation of the mean brightness of the mean pixel brightness image. We just need to come up with a criteria or threshold.**

**Update: I implemented both algorithms in the code and set the threshold for significant brightness variability to `sigBrightness = 3`. I still need to test this.**

**Question**
1. What is a good reference that provides scientific backing to this vignette removal/image equalization approach used in the saveImage.m function? If no good references exist, did we just empirically arrive at this approach? If so, how do we rigorously and quantitatively validate this technique?

### saveImageMask.m 
1. Cleaned and documented. 
2. Added a waitbar for looping through tracks and parallel computing for loop. 
3. Changed code to only process images during the stable flight period. Originally, the code processed every image recorded on the flight line. This will save computing time because images from the unstable flight period are not used to compute lambda of c. 

**Comment** 
1. I'm not sure what the point of this function is. The function saveImage removed the vignetting from the raw non-georeferenced images and then saved the images for georeferencing processing. This function, however, just seems to take the mean brightness image and normalize each pixel by the maximum mean brightness value which seems like an attempt to equalize the image. However, the images were already equalized in the saveImage function, so why would we have to do this again? **Resolution: This function identifies high sun glint regions in each image for each track. More specifically, this function normalizes each image for a given track by the maximum brightness in the image and saves them in a new tif file. The output of this function will be georeferenced using Trimble. Then, using the glint brightness threshold from det_glint.m script, the high sun glint region will be identified for each georeferenced image. The mask associated with this region will be applied to the georeferenced image with vignetting removed.**

**Objection**: The resolution is not totally accurate. As stated in the comment, this function takes the **mean brightness image** and normalizes each pixel by the maximum mean brightness value. Then it assigns this normalized image as the mask for each image along the stable flight track. So each image has the same high sun-glint mask. This would only work if the lighting along the track is consistent through the flight track. We are using the mean brightness image which would help account for some variability, but I don't know if this is the best approach. Why do we not normalize each image by its own maximum brightness value? 

2. I removed some commented-out code, which follows the same steps that are used in the plotProcessedImages.m to illustrate the effectiveness of the high glint cropping. This commented-out code includes the following: 

```
% Load jth image
a=imread([dirRaw D_Im(imNum(j)).name]);

% Convert RGB image to grayscale and pixel values to double
a=double(im2gray(a));

% Compute the median of the mean and standard deviation images 
meanTemp=median(meanIm(i).im(:),'omitnan');
stdTemp=median(stdIm(i).im(:),'omitnan');
                
% Remove mean pixel brightness and add spatial median of 
% mean pixel brightness to equalize image 
a2=a-meanIm(i).im+meanTemp;

% Remove vignetting
a2=mean(a2(:),'omitnan')+(a2-mean(a2(:),'omitnan'))./stdIm(i).im*stdTemp;
```
As suggested in the code above, this seems like an alternative way to remove vignetting from the image. But again, this is repetitive because saveImage already does this. Where does masking come into play in this code?  **Resolution: This is the alternative approach for removing vignetting from an image. See notes from saveImage.m for more details.**

**Question**
1. What is a good reference that provides scientific backing to this high sun-glint identification approach used in the saveImageMask.m function? If no good references exist, did we just empirically arrive at this approach? If so, how do we rigorously and quantitatively validate this technique?  
 
### det_Glint.m 
1. Removed the following block of code: 

```
% Sort mean pixel brightness in ascending numerical order
imTemp=sort(meanIm(i).im(:));

imTemp=imTemp(1:floor(end/1));
```

This seems to be old code that excluded high brightness values when computing the median and standard deviation of the mean pixel brightness image. **Resolution: After talking with Teodor, this has been verified.**

2. The sun glint mask is a scalar value in the original code: 

```
Glint_mask = imStd*(stdMag+1)+imMedian;
``` 

where `imMedian` and `imStd` are the median and standard deviation of the mean pixel brightness image and `stdMag` is the number of standard deviations away from the median. The glint brightness threshold is defined very similarly: `Glint(i).list=imStd*stdMag+imMedian;` so this seems to be a mistake in the code. The sun glint mask is calculated in the plotProcessedImages.m function, so I implemented that code into the det_glint.m function. One thing I noticed though is that the det_glint.m loops through tracks and computes the glint brightness threshold and glint mask based on the mean pixel brightness image for each track. I think the glint mask needs to be computed for each individual image instead of using the same mask for the entire track. So maybe the glint mask should not be computed here? **Resolution: Yes, I am going to remove `Glint_mask` from the function.**

### plotProcessedImages.m 
1. No significant changes; cleaned and documented. 
2. As mentioned in the det_glint.m section, the examples of images with the high-glint regions removed are computed using an alternative approach for removing the vignetting. Why don't we just load in the images processed from saveImage.m function?  **Answer: This is the constant lighting approach for removing vignetting. We could, but I think it's pretty straightforward the way it is and it would not increase the speed of the program by much. The problem her though is that we should use the approach that was implemented in the saveImage program. I need to incorporate this.** 

### buildBat.m 
1. Cleaned and documented. 
2. Removed all code that was used for cameras other than the flare video camera and which involved multiple flight tracks. The `buildbat.m` functions is developed to only build .prj, .XML, and batch files for processing video camera images. Nick Statom has code that automates this process for other cameras. Furthermore, we run trimble track by track, so there is no need to keep lines of code designed to process multiple track lines at once. 
3. Integrated code from Nick updated buildbat script. The main adjustment includes setting the resolution of the output images. 

### buildBatMask.m 
1. Deleted function. It was exactly the same as buildBat.m besides two lines of code that specified the directory of the output files. 

### global_Thresh.m 

### local_Thresh.m  

### Resources
1. [Markdown Cheatsheet](https://github.com/tchapi/markdown-cheatsheet/blob/master/README.md)