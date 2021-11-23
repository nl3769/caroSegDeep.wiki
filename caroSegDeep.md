# Overview

The presented git is a demonstration of the developed algorithm. It uses a convolutional neural network named Dilated U-net, which aims to segment the intima-media complex of the common carotid artery (_CCA_). 
This git provides the necessary to:
* train a model
* segment the intima-media complex using a manual homemade interface to detect the far wall

# How to train a model?
TODO

# How to segment the _CCA_?
TODO

## Manual far wall detection
To launch segmentation, run `sh run_segmentation.sh`. The code will segment all images in the folder `caroSegDeep/EXAMPLE/DATA/IMAGES`. For each image, the user has to manually detect the far wall of the _CCA_. It is a homemade interface, the following command are listed above:
* _left click:_ set a point
* _ctrl+left click:_ leave the graphical interface
* _scroll click:_ reset

To detect the far wall, click midway between the _LI_ and _MA_ boundaries on the left border of the Region Of Interest (_ROI_). It corresponds to the first click. Then, click on the right border of the _ROI_. Then two scenarios appears:
1. the ROI is larger than 128 pixels: click outside the left border of the _ROI_ then a red area appears and stops on the right border of the _ROI_. Click on the right on it. 
2. the ROI is smaller than 128 pixels: click outside the left border of the _ROI_ (far enough) then a red area appears and stops at the minimum width _ROI_. Click after this minimum.

![Manual detection of the far wall of the CCA](https://github.com/nl3769/caroSegDeep/blob/master/.IMAGE_WIKI/FW_detection_explanation_width_enought.jpg)

