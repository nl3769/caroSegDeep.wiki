# Overview

The presented git is a demonstration of the developed algorithm. It uses a convolutional neural network named Dilated U-net, which aims to segment the intima-media complex of the common carotid artery (_CCA_). 
This git provides the necessary to:
* train a model
* segment the intima-media complex using a manual homemade interface to detect the far wall

All parameters are sets in the folder _**parameters**_:
* _**parameters/set_parameters_inference_template.py**_: parameters to segment the image
* _**parameters/set_parameters_training_template.py**_ parameter to train the neural network

# How to train a model?
TODO

# How to segment the _CCA_?

To launch the segmentation, run `sh run_segmentation.sh`. The code will segment all images in the folder _**caroSegDeep/EXAMPLE/DATA/IMAGES**_. For each image, the user has to manually detect the far wall of the _CCA_. It is a homemade interface, the following command are listed above:
* _left click:_ set a point
* _ctrl+left click:_ leave the graphical interface
* _scroll click:_ reset

To detect the far wall, click midway between the _LI_ and _MA_ boundaries on the left border of the Region Of Interest (_ROI_). The minimum number of click is four. Their signification are listed above:
1. first click: left border of the _ROI_ (click midway distance between the _LI_ and _MA_ interface)
2. second click: right border of the _ROI_ (click midway distance between the _LI_ and _MA_ interface)
3. third click: point between the left border of the _ROI_ and the left border of the image (click midway distance between the _LI_ and _MA_ interface)
4. fourth click: point between the right border of the _ROI_ and the right border of the image (click midway distance between the _LI_ and _MA_ interface)
5. you can add as many points as you want to shape the curve, cubic spline interpolation is used to adjust the curve. 

The _ROI_ is contained between the two vertical red lines and the algorithm segments the _CCA_ between the two vertical bleu lines. This allows to segment a narrow region. You have to ensure yourself this condition. An example is visible on the figure below.

![Manual detection of the far wall of the CCA](https://github.com/nl3769/caroSegDeep/blob/master/.IMAGE_WIKI/FW_detection_explanation_width_enought.jpg)

Then the algorithm stores the segmentation result in **_.txt_** format for both _LI_ and _MA_ interface two different files. 

