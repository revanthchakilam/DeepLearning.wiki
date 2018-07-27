Name: Revanth Chakilam  |  ClassID: 02  | StudentID: 16241583
***
Name: Swati Singh  |  ClassID: 33  
***
Team id # 16    
***
Deep Learning Lab #4
***
Youtube link: [Watch the video here](https://youtu.be/MkHp03hxZa4)
***
# Introduction

This Wiki/Report contains the Deep Learning lab assignment (Lab 4) which has Neural network algorithms.

# Objectives

The objective of this lab assignment is to apply CNN on text classfication and image classfication followed by RNN with text classification and comparing CNN vs RNN for text classfication

# Task 1: Text Classification with CNN

## Approach/Method: 

I have used the wikipedia dataset which is not used in the class. I have calculated the accuracy and loss using all the three different optimisers and tried to analyse which optimiser suits well for the model dataset. 

I have found best results with Wikipedia dataset (plain text dataset) with Adam optimiser gives the most accuracy and minute loss. And using RMS optimiser and reducing the number of epochs we get the best results for accuracy as well. So in conclusion using RMS optimiser with number of epochs gives the best result. And same hyper parameters with adam optimiser also gives better results.

### code
![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_cnn/code.JPG)

### Results

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_cnn/results.JPG)

### Tensor Board Graphs

### Adam Optimiser

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_cnn/adam1.JPG)

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_cnn/adam2.JPG)

### RMS Optimiser

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_cnn/rms1.JPG)

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_cnn/rms2.JPG)

### Gradient Descent Optimiser
![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_cnn/grad1.JPG)


# Task 2: Text Classification with RNN LSTM

## Approach/Method: 

I have used the same wikipedia dataset which is not used in the class. I have calculated the accuracy and loss using all the RMS optimiser with different learning rates and iteration steps and tried to analyse which combination is suited for the classification using RNN LTSM

I think that basic lstm worked well with the 0.01 learning rate and more number of iterations. By increasing the learning rate I wast unable to catch the accuracy and with multi rnn using 2 stack unlike the basic also gave good accuracy with the 0.01 learning rate

### code
![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_rnn_lstm/code1.JPG)

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_rnn_lstm/code2.JPG)

### Results 

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_rnn_lstm/results.JPG)

### Tensor Board Graphs

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_rnn_lstm/tf_0.01.JPG)

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_rnn_lstm/tf_1.JPG)

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_rnn_lstm/tf_2.JPG)

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/text_rnn_lstm/tf_graph.JPG)

# Task 3: Text Classification of CNN vs RNN LSTM

### CNN
I have found best results with Wikipedia dataset (plain text dataset) with Adam optimiser gives the most accuracy and minute loss. And using RMS optimiser and reducing the number of epochs we get the best results for accuracy as well. So in conclusion using RMS optimiser with number of epochs gives the best result. And same hyper parameters with adam optimiser also gives better results.

### RNN LSTM
I think that basic lstm worked well with the 0.01 learning rate and more number of iterations. By increasing the learning rate I wast unable to catch the accuracy and with multi rnn using 2 stack unlike the basic also gave good accuracy with the 0.01 learning rate

### Conclusion
Based on the dataset used,I will chose the CNN with Adam/RMS optimiser

# Task 4: Image Classification with CNN

## Approach/Method: 

I ahve used Cifar10 dataset. Load the data and find the accuracy using all the four optimisers Adam, RMS, Adagrad, Gradient.

Well Adam optimiser gave the better accuracy compared to other optimiser with the Cifar10 dataset. RMS prop optimiser is also almost second in the race. With 500 steps Adam wins the race with almost 0.90 accuracy. Gradient and dagrad works very poor with Cifar10 dataset. When increased the steps tp 1000 the same trend followed by adam optimiser leading with RMS as second. Adagrad and gradient opt have poor outputs

### Results

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/image_cnn/results.JPG)

### Code 

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/image_cnn/Code.JPG)

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/image_cnn/code1.JPG)

### Tensor Board graphs

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/image_cnn/tf_scalar.JPG)

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab2/documentation/image_cnn/tf_graph.JPG)
