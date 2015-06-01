#Detection and correction of drift

##Introduction

Drift is a problem to deal with when recording images with a **T**ransmission **E**lectron **M**icroscope (TEM). There are two types of drift to distinguish:

1. In image drift

    During a longer acquisition time, the specimen might move and an unsharp image is recorded. This type of drift can not be detected and corrected by EFTEMj.
1. Drift between images

    When recording an image series for **E**nergy **F**iltered **I**maging (EFI), or **S**pectrum **I**maging (SI), there is drift between the images. Breaks between the images result from serial readout of the CCD camera and [dark-frame subtraction][dark].

##Implementation

The drift correction of EFTEMj is split into two parts. The first plug-in ([DriftDetectionPlugin.java][detection]) tries to detect the drift between all images of a stack. The result is presented in a table. The second plug-in ([StackShifterPlugin.java][shift]) can be invoked by [DriftDetectionPlugin.java][detection] to correct the current stack.

The correction is split from the detection to apply the detection on a processed stack (e.g. edge detection). Then you can run the correction on the original stack using the drift values obtained from the processed stack.

###Used method

The drift detection is based on the [normalized cross-correlation][ncc] coefficient. The user selects a region of one image that serves as a template for the method. This template is shifted across all other images (see figure 1) and for each offset (shift), the [normalized cross-correlation][ncc] coefficient is calculated. The maximum defines the shift compared to the template image.

![cross-correlation.png](https://github.com/EFTEMj/EFTEMj/blob/master/Documentation/cross-correlation.png?raw=true)<br/>
**Figure 1.** The concept of drift detection by cross-correlation is shown. There are two images a) & b) showing the same object, but they are shifted c). The template (dashed line) is scanned across the other image starting at d) and ending in position f). For each offset the [normalized cross-correlation][ncc] coefficient is calculated. The coefficient has a maximum when the situation shown in e) occurs.

### Appendix

#### Process diagram for DriftDetectionPlugin.java

![EFTEMj drift detection.png](https://github.com/EFTEMj/EFTEMj/blob/master/images/EFTEMj%20drift%20detection.png?raw=true)

#### Process diagram for StackShifterPlugin.java

![EFTEMj drift correction.png](https://github.com/EFTEMj/EFTEMj/blob/master/images/EFTEMj%20drift%20correction.png?raw=true)

[dark]: http://en.wikipedia.org/wiki/Dark-frame_subtraction
[detection]: https://github.com/EFTEMj/EFTEMj/blob/master/EFTEMj/src/main/java/drift/DriftDetectionPlugin.java
[shift]: https://github.com/EFTEMj/EFTEMj/blob/master/EFTEMj/src/main/java/drift/StackShifterPlugin.java
[ncc]: http://en.wikipedia.org/wiki/Cross-correlation#Normalized_cross-correlation