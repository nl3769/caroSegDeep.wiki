# Overview

The presented GIT is a demonstration of the developed algorithm. It uses a convolutional neural network (_CNN_) named Dilated U-net, which aims to segment the intima-media complex (_IMC_) of the common carotid artery (_CCA_). 
It provides the necessary to:
* generate the dataset ;
* train a model ;
* segment the _IMC_ using a manual homemade interface to detect the far wall.

All parameters are sets in the folder _**parameters**_:
* _**parameters/set_parameters_dataset_template.py**_: parameters to generate the dataset ;
* _**parameters/set_parameters_inference_template.py**_: parameters to segment the image ;
* _**parameters/set_parameters_training_template.py**_ parameter to train the neural network.

# How to generate the dataset
You must download the CUBS database using the following link: **_TODO_**. Then go to **_CREATE_REFERENCES_CUBS/set_parameters_** and fill in the variables according to your path tree and run **_RUN/run_annotation.m_**. This code interpolates experts' control points and saves information according to **_set_parameters_**. An example is visible below:

![Interpolation result example](https://github.com/nl3769/caroSegDeep/blob/master/.IMAGE_WIKI/interpolation_sample.jpg)
 
The next step is to generate the dataset that will be stored in _.h5_ file. To do that, fill in the variables according to your path tree in:
**_SEGMENTATION/parameters/set_parameters_dataset_template.py_** 
Then run **_RUN/run_dataset.sh_**. The size of the generated .h5 is 24.4Go.

# How to train a model?
To run the training, you first have to download the dataset using `shell TODO`. The dataset is named _CUBS.h5_ and is stored in:
**_caroSegDeep/EXAMPLE/DATA/DATASET_**.

# How to segment the _IMC_?

First, if you do not train the model, a pretrained one is available by running the following command: `shell TODO`. The pretrained model is named _wall.h5_ and is stored in: 
**_caroSegDeep/EXAMPLE/DATA/TRAINED_MODEL_**.
Then modify the file _**parameters/set_parameters_training_template.py**_ in order to match with your directory and run `sh run_training.sh`.

The training results is saved in **_caroSegDeep/EXAMPLE/RESULTS/TRAINING_**

To launch the segmentation, run `sh run_segmentation.sh`. The code will segment all images in the folder:
 _**caroSegDeep/EXAMPLE/DATA/IMAGES**_. 
For each image, the user has to manually detect the far wall of the _CCA_. It is a homemade interface, the commands are listed below:
* _left click:_ set a point ;
* _ctrl+left click:_ leave the graphical interface ;
* _scroll click:_ reset.

To detect the far wall, a minimum of four clicks is required:
1. _first click_: left border of the _ROI_ (click midway distance between the _LI_ and _MA_ interface) ;
2. _second click_: right border of the _ROI_ (click midway distance between the _LI_ and _MA_ interface) ;
3. _third click_: point between the left border of the _ROI_ and the left border of the image (click midway distance between the _LI_ and _MA_ interface) ;
4. _fourth click_: point between the right border of the _ROI_ and the right border of the image (click midway distance between the _LI_ and _MA_ interface) ;
5. you can add as many points as you want to shape the curve after those four clicks, cubic spline interpolation is used to adjust the curve. 

The _ROI_ is contained between the two vertical red lines and the algorithm segments the _CCA_ between the two vertical blue lines. This allows you to segment a narrow region, this condition is ensured by yourself. An example is visible in the figure below.

![Manual detection of the far wall of the CCA](https://github.com/nl3769/caroSegDeep/blob/master/.IMAGE_WIKI/FW_detection_explanation_width_enought.jpg)

Then the algorithm stores the segmentation result in **_.txt_** format for both _LI_ and _MA_ interface two different files. It also saves the image with the segmentation results as shown in the figure below. The results are stored in:
 **_caroSegDeep/EXAMPLE/RESULTS/PREDICTION_RESULTS_**

![Result example](https://github.com/nl3769/caroSegDeep/blob/master/.IMAGE_WIKI/clin_0006_R.jpg)
