### Name: Sarath Manikonda
### Class Id: 16300644
## Deep Learning ICP 2

### 1.	Using the history object in the source code, plot the loss and accuracy for both training data and validation data. 

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/code1-1.JPG)

### 2.	Plot one of the images in the test data, and then do inference to check what is the prediction of the model on that single image in the test data

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/code2-1.JPG)

* Output:
* Image readed based on image index
![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/output2.JPG)

* Accuracy Graph
![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/output1_accuracy.JPG)

* Loss Graph
![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/output1_loss.JPG)

* Accuracy and Loss Values
https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/output1.JPG

### 3.	We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens

* In the below image add more hidden layers with different activation methods.

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/code3-1.JPG)

* Output:

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/output3_1.JPG)

* Accuracy after adding more hidden layers
![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/output3_accuracy.JPG)

* Loss after adding more hidden layers
![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/output3_loss.JPG)

* Accuracy & Loss Values
![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/output3.JPG)

### 4.Run the same code without scaling the images, how the accuracy changes

![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/code4-1.JPG)

* Output:

* Accuracy without scaling
![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/output4_accuracy.JPG)

* Loss without Scaling
![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/output4_loss.JPG)

* Accuracy & Loss Values
![](https://github.com/sm3mb/Python-and-Deep-Learning-Programming/blob/master/DL%20ICP%202/output/output4.JPG)

### Observation:

* Accuracy increases when we apply scaling and more hidden layers and sometimes the accuracy may depends on the type of Activation method used in the hidden layers network. 

* When more hidden layers are applied in the third task the accuracy values increases.

* When we removed the scaling in the fourth task the accuracy value slightly decreases.