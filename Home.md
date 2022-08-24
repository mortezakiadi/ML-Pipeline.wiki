Welcome to the ML-Pipeline wiki!

# PRE-PROCESSING AND FEATURE ENGINEERING


<img width="725" alt="Visualization " src="https://user-images.githubusercontent.com/78783675/169677992-04b78021-5789-41b5-a66e-aecf5933ac91.png">

![image](https://user-images.githubusercontent.com/78783675/169678174-3a70344f-1366-4712-b459-e7b31b3c311c.png)

![image](https://user-images.githubusercontent.com/78783675/169678210-f81a8ac9-f408-4f0e-b9a8-c1def0ec862f.png)






<img width="491" alt="Outliers" src="https://user-images.githubusercontent.com/78783675/169678001-86dffa80-e94b-4f3e-aa6c-627ff30ee810.png">


<img width="517" alt="Missing Value" src="https://user-images.githubusercontent.com/78783675/169678007-0f547c0a-ae79-445c-9b93-c509bafcf9e7.png">


<img width="934" alt="Feature Engineering" src="https://user-images.githubusercontent.com/78783675/169678012-e03adac1-a812-4bc0-8d37-2898fcdf1b22.png">


# MODEL TRAINING


<img width="488" alt="Model Selection " src="https://user-images.githubusercontent.com/78783675/169678040-b0c1b055-a9d0-4fa7-96de-fa6ddbb3613a.png">


<img width="535" alt="Algorithm Selection " src="https://user-images.githubusercontent.com/78783675/169678045-737d6217-9640-45f6-8f32-46610f836248.png">

<img width="434" alt="Optimization" src="https://user-images.githubusercontent.com/78783675/169678055-11907e5f-2777-4cae-899e-17dc451bd696.png">



<img width="1330" alt="Variance during training phase" src="https://user-images.githubusercontent.com/78783675/169678079-4bc870a8-0da2-4d66-b671-15b498ef6882.png">

<img width="707" alt="Loss Function " src="https://user-images.githubusercontent.com/78783675/169678084-ac068a2d-7e35-45c8-a471-50b05ba4fa15.png">


# MODEL EVALUATION WITH TEST DATA SET 

<img width="779" alt="Model Evaluation with test data set " src="https://user-images.githubusercontent.com/78783675/169678299-b639969c-56db-40c9-ae9d-8a96f1a8518d.png">



# SELECTING BEST MODEL BY SEARCHING 

<img width="411" alt="Selecting Best model by searching " src="https://user-images.githubusercontent.com/78783675/169678335-3bf2f044-c5be-4ad5-bb08-a49ab09f6642.png">


# SAGEMAKER API

<img width="440" alt="SageMaker API" src="https://user-images.githubusercontent.com/78783675/169678353-2125cd54-e667-4e0b-87d8-b34f69986ce5.png">

# DEPLOYMENT AND MONITORING 

<img width="931" alt="Deployment and Monitoring " src="https://user-images.githubusercontent.com/78783675/169678373-2fbc9d09-9809-48be-8c44-df1c682eb9c9.png">


## # File Systems for training:

![image](https://user-images.githubusercontent.com/78783675/169748308-42afc6c5-0029-4571-882d-9352eef8cd74.png)

![image](https://user-images.githubusercontent.com/78783675/169748339-7bc1807c-6a72-4ebf-9b4d-caf330754a54.png)

![image](https://user-images.githubusercontent.com/78783675/169748386-10a92dab-6605-4d0c-bdcd-212e99e7205d.png)


## Median:

![image](https://user-images.githubusercontent.com/78783675/169748521-f3f3f6cc-5c46-44af-b9d1-f5ef5e744d91.png)

## Box Plot
![image](https://user-images.githubusercontent.com/78783675/169748581-d15c7a20-ab93-4ac2-b8c9-6e7c0c658cde.png)

## Linear Regression Model Training:

![image](https://user-images.githubusercontent.com/78783675/169748770-0dc3082a-b6b7-4ac9-8520-7d91da0d2197.png)


![image](https://user-images.githubusercontent.com/78783675/169748795-0af830e8-7b10-43f0-9db6-3145b05f5db8.png)


![image](https://user-images.githubusercontent.com/78783675/169748840-461c2ce2-4092-4112-ba85-e5566a3814d2.png)

![image](https://user-images.githubusercontent.com/78783675/169748859-a14bff6f-057d-44f9-939e-a2086d3606fa.png)

## From Build to Train:

![image](https://user-images.githubusercontent.com/78783675/169749080-1a4b342a-d157-4381-b877-f109eab5ad7d.png)

## Metrics:
Metrics are functions to evaluate the model performance. They do not need to be differentiable. 

![image](https://user-images.githubusercontent.com/78783675/170124735-52a69a78-4f21-4d9c-8f69-661986394433.png)

![image](https://user-images.githubusercontent.com/78783675/170125180-8a07ae92-9d29-48dd-9586-2feb1d68ecf3.png)

## Loss function, cost function, objective function:
The lost function is used to find the best next "weight", w, during training.
These functions are differentiable, so that gradient descent can be used to optimize them.


![image](https://user-images.githubusercontent.com/78783675/170125735-a2fd33c0-bb64-4dd3-bd58-ed6195cf8f26.png)

An example for lost function:

![image](https://user-images.githubusercontent.com/78783675/170126064-2ce079c2-30c1-411d-8337-96f61263615f.png)

## Sigmoid function for binary classification:

![image](https://user-images.githubusercontent.com/78783675/170126320-7a60524d-5985-4680-9b8f-cf883f00f818.png)

![image](https://user-images.githubusercontent.com/78783675/170126506-ab6035d1-a359-4484-a292-df0726a8d682.png)

## In Regression:
Predict--> calculate the loss --> calculate the gradient (to get new w and b) 

![image](https://user-images.githubusercontent.com/78783675/170127342-61460e45-be40-4b76-a741-afa3c3d7d109.png)

## In Classification:

Predict --> Sigmoid --> calculate the loss by log loss --> calculate the gradient (to get new w and b) 

## Confusion Matrix:

![image](https://user-images.githubusercontent.com/78783675/169749204-90108048-89c2-4dc5-adce-ae01eb9a7cbc.png)


## ROC:

![image](https://user-images.githubusercontent.com/78783675/169749298-8443571b-0214-4d68-ba31-c759d36932fb.png)


![image](https://user-images.githubusercontent.com/78783675/169749351-cd19c8c1-726a-4fad-9113-2d412d8cb534.png)

## Inference Pipeline:

![image](https://user-images.githubusercontent.com/78783675/169749462-80d5af55-d5fd-46f1-9b3c-f1dc48a17854.png)


![image](https://user-images.githubusercontent.com/78783675/169749519-0b590bd0-20d0-441b-818c-f2cd2b3a9b45.png)


## Neo:

![image](https://user-images.githubusercontent.com/78783675/169749578-db560732-4d5e-45fb-a419-0c7a9778490b.png)


## MLU:
[MLU](https://mlu-explain.github.io/)