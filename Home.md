# **ImageClassification with CNN**


youtube link: https://youtu.be/jo10c3VzwhM

**DATA SET**: The CIFAR-10 data consists of 60,000 (32×32) color images in 10 classes, with 6000 images per class. There are 50,000 training images and 10,000 test images in the official data. The label classes in the dataset are:
airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck.

**Deep Neural Network**: Here we build a 6 convolutional neural network followed by flatten layer.

![1](https://github.com/Dileep1111/DeepLearningICP5/blob/master/ScreenShots/py6layers.png?raw=true)

The advantage of multiple layers is , the model can learn features at various levels of abstraction.
for example, first layer will be trained to recognize very basic things like edges and shapes, following layers will be trained more deeply.

we also used '_ImageDataGenerator_' class that is utilized to create bunches of tensor picture information with ongoing information enlargement. The information will be circled over (in clumps) inconclusively. The picture information is created by changing the genuine preparing pictures by turn, edit, shifts, shear, zoom, flip, reflection, standardization and so on. The underneath code scraps demonstrates to instate the picture information generator class.

We got accuracy of 76.75%, which is better than model when we used 2 CNN layers.

![2](https://github.com/Dileep1111/DeepLearningICP5/blob/master/ScreenShots/ICP5py8.png?raw=true)

We used model to predict first four images of the test data and to know whether predicted images are true we printed labels follow by.

![5](https://github.com/Dileep1111/DeepLearningICP5/blob/master/ScreenShots/ICP5py9.png?raw=true)
['Cat','Ship', 'Ship', 'Airplane']

Graph visualisation in tensor board:

![3](https://github.com/Dileep1111/DeepLearningICP5/blob/master/ScreenShots/ICP5py10.png?raw=true)

![4](https://github.com/Dileep1111/DeepLearningICP5/blob/master/ScreenShots/ICP5py11.png?raw=true)

