# Task description:

Hui Style architecture image classification

Hui Sylte image:

[[images/0df431adcbef7609db618f802a7b1ec87dd99ef5.jpg]][[images/0fe0c8bba2b51aa972f101c9ed218ba1.jpeg]]


We take Hui Style architecture image classification as a binary classification task. We label all the Hui images as "positive samples". In order to create a "negative" dataset, we randomly sample [ImageNet](https://www.image-net.org/) to create an equal-size dataset.

In order to work in a general manner, we construct our "negative" dataset by include images with a large variants.

[[images/n03028079_27577.JPEG]][[images/ILSVRC2012_val_00001144.JPEG]][[images/ILSVRC2012_val_00020003.JPEG]][[images/ILSVRC2012_val_00045866.JPEG]]

# Data Augmentation
Considering the size of our custom data is relatively small, we augment the original dataset by rotating, shifting, zooming and shfiting. 

The original input image:

[[images/103.jpg]]

The rotated and rescaled image:

[[images/_21_5162138.png]]


We apply the state-of-the-art model [Res50](https://towardsdatascience.com/understand-and-implement-resnet-50-with-tensorflow-2-0-1190b9b52691) for our custom dataset. We use a Res50 implementation on Tensorflow framework.

The origin Res50 network is used as the base model, a fully connected layer is added with 1024 neurons is added after the base model. For binary output, the output layer uses sigmoid as the activation function.

For the training, we split our dataset as training and validation with a ratio of 80%/20%. The model is trained by 100 epochs with a learning rate 0.0001.


Experiment Results:

Evaluation of Machine Learning methods:

We test a series of conventional machine learning methods for binary classification on our data as the baseline:

The following methods are evaluated in our data:

LogisticRegression (LR)

DecisionTree (CART)

RandomForest (RF)

K-nearest Neighbors (KNN)

LinearDiscriminant (LDA)

GaussianNB (NB)

SVM (SVM)

Because of the high dimensionality of image data, we apply PCA to reduce the dimension to 100.

training results:

[[images/conventional_models_comparison.png]]

test results:

[[images/evaluation_on_test_data.png]]

Accuracy on the test dataset
|   Model   |    LR   |   LDA  |   KNN  |  CART  |   RF   |   NB   |   SVM  |
|-----------|---------|--------|--------|--------|--------|--------|--------|
| Accuracy  |0.7615894|0.764901|0.794702|0.963576|0.966887|0.642384|0.880795|


Evaluation of Deep Learning methods:

## Res50
Evaluation on validation dataset
|       |   error  | accuracy |
|-------|----------|----------|
| Res50 | 0.018098 | 0.996633 |
