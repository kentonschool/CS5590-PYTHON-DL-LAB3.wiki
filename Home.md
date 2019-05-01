# Objectives:  
Implement solutions to the 6 problems found in the document presented to the Python/Deep Learning class at UMKC SP2019 semester.

# To Run:
Download the entire project and download pandas, numpy, scikit-learn, matplotlib, keras, if not already installed.  
As well as the natural_images dataset at https://www.kaggle.com/prasunroy/natural-images.  
Download the train.tsv movie dataset from https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data
  
# Part 1:
## Description:  
Perform linear regression using a neural network on any dataset.  
_(Used the famous Boston Houses dataset)_ 
## Code:
### Load in data
![](https://i.ibb.co/23qf3L4/LoadData.jpg)
### Load or create the model
![](https://i.ibb.co/N2mN03T/Load-Or-Create-NN.jpg)
### Do some random predictions to human-verify the model learned something
![](https://i.ibb.co/Qdj7pDM/Random-Pred.jpg)
### Meta-parameters on first run vs 2nd run:
![](https://i.ibb.co/wW3DYmw/Metaparameters1.jpg)
![](https://i.ibb.co/X5fwzXv/Metaparameters2.jpg)
## Output:  
### Loss on first run vs 2nd run
![](https://i.ibb.co/2YQ2sHs/Loss1.png)
![](https://i.ibb.co/XtSBbY7/Loss2.png)  
  
# Part 2:  
## Description:
Perform linear regression on the heart disease dataset using a neural network
## Code:  
### All code besides imports:
![](https://i.ibb.co/p0Y4yZY/Part2.jpg)
### Meta-parameters on first run vs 2nd run:**  
![](https://i.ibb.co/bghVXw3/meta1.jpg)
![](https://i.ibb.co/94JJ31v/meta2.jpg)
## Output:  
### Accuracy on first run vs 2nd run:
![](https://i.ibb.co/QMqxhT9/Acc1.jpg)
![](https://i.ibb.co/njw0nt0/Acc2.jpg)  
  
### Loss on first run vs 2nd run:

![](https://i.ibb.co/ZfFkQLf/Loss1.jpg)
![](https://i.ibb.co/wNVypnN/Loss2.jpg)  
  
# Part 3:
## Description:
Train a CNN to do image classification / recognition on the natural_images dataset
## Code:
### Load dataset
![](https://i.ibb.co/QMhKRJR/LoadData.jpg)
### Split into train and test sets then normalize
![](https://i.ibb.co/wdQhPdQ/Train-Test-Split-Normalize.jpg)
### Load or create the model
![](https://i.ibb.co/hBHfKpp/Load-Or-Make-Model.jpg)
### If created and trained, save the model
![](https://i.ibb.co/GpBkVbb/SaveEval.jpg)
## Output:
![](https://i.ibb.co/F4SfVYn/Part3-Results.jpg)  
  
# Part 4:
## Description:
Do text classification with a CNN on the movie reviews dataset  
!(https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data)
## Code:
![lstm code](https://github.com/kentonschool/CS5590-PYTHON-DL-LAB3/blob/master/Part4_5_6/lstm_model.png)

## Output:
![lstm output](https://github.com/kentonschool/CS5590-PYTHON-DL-LAB3/blob/master/Part4_5_6/lstm_output.png)

# Part 5:
## Description:
Do text classification with an LSTM on the movie reviews dataset  
!(https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data)
## Code:
![cnn code](https://github.com/kentonschool/CS5590-PYTHON-DL-LAB3/blob/master/Part4_5_6/cnn_model.png)

## Output:
![cnn output](https://github.com/kentonschool/CS5590-PYTHON-DL-LAB3/blob/master/Part4_5_6/cnn_output.png)
  
# Part 6:
## Description:
* Compare the results of Part 4 and Part 5
* Decide which model is better  
* Tune the hyperparameters to get a good accuracy

The cnn model vs the lstm model had surprisingly similar accuracies give or take a percent or two. The lstm model consistently was more accurate. Unfortunately, when tuning the hyper parameters the accuracy was decreasing no matter the layers. Sometimes less is more.
## Code:
![lstm tuned](https://github.com/kentonschool/CS5590-PYTHON-DL-LAB3/blob/master/Part4_5_6/lstm_tuned.png)

## Output:
![tuned output](https://github.com/kentonschool/CS5590-PYTHON-DL-LAB3/blob/master/Part4_5_6/lstm_output_ttuned.png)
  