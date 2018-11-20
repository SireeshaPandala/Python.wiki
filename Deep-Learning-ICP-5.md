**Sireesha Pandala**
**Class ID : 22**

# INTRODUCTION:
* In neural networks, Convolutional Neural Network (ConvNets or CNNs) is one of the main categories to do images 
  recognition, images classifications. 
* Objects detections, recognition faces etc., are some of the areas where CNNs are widely used.
* CNN image classifications takes an input image, process it and classify it under certain categories.
* Computers sees an input image as array of pixels and it depends on the image resolution. Based on the image resolution, it will see h x w x d( h = Height, w = Width, d = Dimension ).

# OBJECTIVE:
  Image Classification with CNN.

# WORKFLOW:
  The CIFAR-10 data consists of 60,000 (32×32) color images in 10 classes, with 6000 images per class. There are 50,000 training images and 10,000 test images in the official data. The label classes in the dataset are
*  Airplane
*  Automobile
*  Bird
*  Cat
*  Deer
*  Dog
*  Frog
*  Horse
*  Ship
*  Truck
# SCREENSHOTS:
   We build a 6 convolutional neural network followed by flatten layer.

![](https://github.com/SireeshaPandala/Python/blob/master/Deep%20Learning%205/Documentation/ICP%205a.png)

I have done with 2 Epoch values
When epoch = 2, the accuracy is 49.94%

![](https://github.com/SireeshaPandala/Python/blob/master/Deep%20Learning%205/Documentation/ICP%205g.png)

When epoch =15, the accuracy is 76.75%

![](https://github.com/SireeshaPandala/Python/blob/master/Deep%20Learning%205/Documentation/ICP%205b.png)

We used model to predict first four images of the test data and to know whether predicted images are true we printed labels follow by.

![](https://github.com/SireeshaPandala/Python/blob/master/Deep%20Learning%205/Documentation/ICP%205c.png)

The graphs from the tensor board are shown below

![](https://github.com/SireeshaPandala/Python/blob/master/Deep%20Learning%205/Documentation/ICP%205d.png)

![](https://github.com/SireeshaPandala/Python/blob/master/Deep%20Learning%205/Documentation/ICP%205e.png)

**Source Code Link:**
[Source Code](https://github.com/SireeshaPandala/Python/tree/master/Deep%20Learning%205/Source)








### Youtube Link:
https://youtu.be/sSwUs8tM1Ns