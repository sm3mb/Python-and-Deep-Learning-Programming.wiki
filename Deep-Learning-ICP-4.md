### Name: Sarath Manikonda
### Class Id: 16300644
## Deep Learning ICP 4

###1. Follow the instruction below and then report how the performance changed.

* Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Flatten layer.
* Dropout layer at 20%.
* Fully connected layer with 1024 units and a rectifier activation function.
* Dropout layer at 20%.
* Fully connected layer with 512 units and a rectifier activation function.
* Dropout layer at 20%.
* Fully connected output layer with 10 units and a Softmax activation function

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/code_1-1.JPG)

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/code_1-2.JPG)

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/code_1-3.JPG)

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/code_1-4.JPG)

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/code_1-5.JPG)

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/code_1-6.JPG)

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/code_1-7.JPG)

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/code_1-8.JPG)

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/code_1-9.JPG)

* Performance Observation:

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/output1.JPG)

###2. predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/code_2.JPG)

###3. Visualize Loss and Accuracy using the history object

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/code_3.JPG)

* Output:
![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/output3.JPG)

### Program the question 2 using the saved model (.h5 model) (Bonus Question)

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%204/output/bonus.JPG)