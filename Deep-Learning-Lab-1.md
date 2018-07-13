Name: Revanth Chakilam  |  ClassID: 02  | StudentID: 16241583
***
Name: Swati Singh  |  ClassID: 33  
***
Team id # 16    
***
Deep Learning Lab #3
***
Youtube link: 
***
# Introduction

This Wiki/Report contains the Deep Learning lab assignment (Lab 3) which has logistic regression and word embedding problem

# Objectives

# Task 1: Implement Logistic Regression

## Approach/Method: 

I have imported the necessary packages and data from tensorflow mnist dataset. Then read the data set so that we can apply parameters to it. I have tried with different learning rates and combinations by changing the iteration size. I have done 3 experiments with different combinations rate=0.015 and training iterations of sizes 10 and 30. Then I increased the training rate to 0.1 with training iterations size of 10 to analyze the scalars and see that when the accuracy is high the scalar graph is spread out widely and secondly when used with more iterations the accuracy is less and scalar graph is compressed. So increasing the learning rate is directly proportional to the speed the data trains and executes.

### case 1: learning rate 0.015 | training iterations 10

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/logistic/1a.JPG)    

### Accuracy: 

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/logistic/1b.JPG)  

### Tensor board Scalar graph:

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/logistic/1c.JPG)  

### Tensor board graph

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/logistic/1d.JPG)  

### case 2: learning rate 0.015 | training iterations 30

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/logistic/2a.JPG)    

### Accuracy: 

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/logistic/2b.JPG)  

### Tensor Board Scalar graph:

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/logistic/2c.JPG)  

### Tensor board graph

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/logistic/2d.JPG)  

### case 3: learning rate 0.1 | training iterations 10

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/logistic/3a.JPG) 

### Tensor Board scalar graph
![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/logistic/3b.JPG) 

## Code

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/logistic/1code.JPG) 


# Task 2: Word Embeddings

## Approach/Method: 


![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/wordembeddings/1a.JPG)

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/wordembeddings/1b.jpeg)

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/wordembeddings/1c.jpeg)

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/wordembeddings/1d.jpeg)

![](https://github.com/revanthchakilam/DeepLearning/blob/master/DL_Lab1/documentation/wordembeddings/tensor.JPG)













# Parameters: N/A

# Evaluation/Discussion: 
The program logic is been tested with various kinds of inputs and successfully executed in all cases.

# Conclusion:
The above tasks are been implemented from knowledge gained via class lectures and In-class programming.

# References:

- https://stackoverflow.com/ (for logic and errors)
- https://www.geeksforgeeks.org/ (programming basics and libraries)
- https://www.youtube.com/