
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
![](https://github.com/vanessalicia8/Project3/blob/main/images/happy.jpeg)
![](https://github.com/vanessalicia8/Project3/blob/main/images/neutral.jpeg)
![](https://github.com/vanessalicia8/Project3/blob/main/images/sad.jpeg)
![](https://github.com/vanessalicia8/Project3/blob/main/images/angry.jpeg)
![](https://github.com/vanessalicia8/Project3/blob/main/images/multiple.jpeg)

## 4. Comments  
Based on testing we performed 9 out of 10 images are accurate and were rightly detected. Our model sometimes fails when there are more than three persons in the same frame, this is the only drawback.

## 5. Youtube URL  
paste url here  
