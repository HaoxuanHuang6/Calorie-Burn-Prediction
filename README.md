## Project Overview

This project focuses on predicting calories burned during exercise using easily measurable physiological and workout features. We use a large dataset containing demographic variables (sex, age, height, weight) and exercise-related measurements (duration, heart rate, and body temperature) to train machine learning models capable of estimating total calorie expenditure. Data comes from [Kaggle - Playground Prediction Competition - Playground Series - Season 5, Episode 5](https://www.kaggle.com/competitions/playground-series-s5e5/overview).

## Methods

We preprocess the dataset through encoding, normalization, and outlier handling, then evaluate several baseline regression models such as linear regression, ridge regression, lasso regression, and polynomial regression. In addition, we compare these traditional approaches to a prompt–based large language model baseline.

Our primary model is a fully connected neural network trained with the Adam optimizer. It consists of multiple hidden layers with LeakyReLU activations and dropout regularization, allowing the model to capture nonlinear relationships in the data.

## Results

Among all models tested, the neural network achieved the lowest validation error, with an RMSE of approximately 3.62. Classical regression models performed moderately well, while the large language model baseline produced significantly higher errors. Overall, the neural network demonstrated strong predictive ability and generalized effectively across the validation set.

## Team Contributions

- Haoxuan Huang: Contributed to report writing and early model development.
- Wentao Sun: Worked on literature review, model refinement, and evaluation.
- Hongyi Zhang: Contributed to baseline modeling and implementation.

### Note: More details can be found in the report.