
## 1. Execution Instructions
### 1.1: Github Repository with android application code
![](https://github.com/vanessalicia8/Project3/blob/main/images/main1.png)

### 1.2: Clone the repository from development branch or download the files from https://github.com/vanessalicia8/Human-Scenario_Understanding-v2
![](https://github.com/vanessalicia8/Project3/blob/main/images/clone.png)

### 1.3: Screenshot of Android Studio running, Launch the project in Android Studio from the main folder which consists of build.gradle file. 

![](https://github.com/vanessalicia8/Project3/blob/main/images/code.jpeg)
### 1.4: Screenshot of running application  
 
![](https://github.com/vanessalicia8/Project3/blob/main/images/device.jpeg)


## 2. Code Description  
1.app/src/main/AndroidManifest.xml - configure the required permissions

2.app/src/main/Assets - model300.tflite are stored here. There are multiple tfilte models, saved after training for various epochs.

3.app/src/main/res/layout/activity_main.xml - User interface code of the android application is developed here

4.app/src/main/java/org/CameraActivity/FacialExpressionRecognition/MainActivity.kt - this file contains all the codes for live image capture or we can upload images to get the emotion of the person.


## 3. Testing

### 3.1: Screenshot of starting application
![](https://github.com/vanessalicia8/Project3/blob/main/images/starting.jpeg)  

### 3.2: Screenshot of active image showing application/results  
Multiple Person tests - VERSION 2.5:  
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/app_results1.jpg" width = 400>
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/app_results2.jpg" width = 400>  

 Multiple Person tests - VERSION 2:  
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/neutral_happy.JPG" width = 400>
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/two_neutral.JPG" width = 500>  

Single Person tests - VERSION 1:  
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/happy.jpeg" width = 400>
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/neutral.jpeg" width = 400>
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/sad.jpeg" width = 400>
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/angry.jpeg" width = 400>
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/celeb_test.JPG" width = 800>

### Video showing app running - Version 2.5:  
[Results Video  ](https://youtu.be/wArcdmBsmec )

## 4. Comments  
Our app focused on the emotion detection of multiple people in one scene and then displaying the majority emotion detected as the overall scenario result, rather than describing the scenario overall as was originally proposed. Based on the testing we performed, 7 out of 10 images accurately detected emotions. Our model sometimes detects false positives with faces, and it has trouble detecting faces when they are not facing the camera straight-on, due to the image dataset it was trained with.

### Training Graph:  
![](https://github.com/vanessalicia8/Project3/blob/main/images/graph.jpg)
![](https://github.com/vanessalicia8/Project3/blob/main/images/graph2.jpg)

## 5. Youtube URL  
[Youtube Video found here  ](https://youtu.be/lT-8t58cT7Y)
