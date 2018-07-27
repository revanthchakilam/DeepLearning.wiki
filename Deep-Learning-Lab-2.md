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



