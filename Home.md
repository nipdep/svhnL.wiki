Introduction to the svhnL library;
As a starter, the story behind the creating a library only for SVHN dataset like this. as a Team we had done some research project on multi-digit recognition (MDR), which mainly interested in SVHN dataset and RacingBib dataset.
However, As we experience the use of SVHN dataset is not straight-forward as usual object detection dataset like. Mainly because of it's published annotation format, does not drop under the formal annotation format such as COCO, PascalVOC and etc. The matter make worst the .mat file; that contains annotation does not supported by most of .mat file reading libraries, and most of the example code in the github and internet around SVHN dataset annotation conversion makes errors. Furthermore, As initial said in case of use in popular object detection model like YoLoV4 is not straight-forward and time consuming, as well as MDR model like DRAM model does not directly supports. So, This Library target to resolve almost all issue stated above.

Functionalities Provides
1. Download Dataset
SVHN dataset published in mainly under two categories as three dataset;
categories : Full Image / Cropped Digits
3 Datasets : training dataset [73257 digits] / test dataset [26032 digits] / extra dataset [531131]
The library provides python interface to download those three dataset under category of 'Full Image' and extract the downloaded '.tar.gz' file into given directory. The reason behind only providing the 'Full Image' category is that; we provide another functility in the library to generate 'Cropped Digits' out of 'Full Image' dataset.
>>> code example

2. Convert Annotations file only
This functionality target to solve the issue with current code on svhn dataset accessing and converting annotation into another formats such as json & csv.
The library provided two main function in the latest release those are intended to convert to mat-to-json and mat-to-csv respectively.
>>> code exmple

3. Build numpy dataset with directly applicable annotation set
Easy use of the SVHN dataset in any MDR task [defined number of digit recognition or without restriction object detection] with digit cropping, RGB to Gray-scale conversion and number of digit limiting and etc.

>>> code exmple