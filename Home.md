# Human Scenario Understanding  
Vanessa Lopez, Shashiraj Walsetwar, Devender Tuppada  

## 1. GOAL  
The goal of this project is to provide assistance with multi-person interaction scenario understanding through facial emotion recognition for people who have low vision or neurological disabilities. This would help them recognize human scenarios and interactions in their environment.

### 1.1. INPUT  
Below are input image examples of multi-person scenarios:  
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/input_images.png" width=70% height=70%>

The input for this will be real time image capture. The constraints will be good lighting so the face can be detected, as well as positioning of the device, and making sure the camera isn’t being blocked.

### 1.2. OUTPUT  
The output of this app will be in the form of a large font text label that users can read clearly, as well as a text to speech audio output for individuals with low vision. The highest percentage scenario type predicted will be displayed along with the numerical percentage. 

## 2. DEVELOPMENT PLATFORM and Target AVD and Device you will test it on  
We will be using Android Studio (most recent version), OpenCV version 4.6.0 in Android Studio, and will test this on a Samsung phone.


## 3. ALGORITHMS  
We will be using OpenCV and a Haar Cascades OpenCV model  
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/diagram.png" width=50% height=50%>

### 3.1. OVERVIEW  
We will have the following system components: Face Detection, Facial Emotion Recognition, Rule-Based Multi-Person Interaction, Output Results to User. We will be using a canned face detection model, as well as a canned expression recognition model. We will be implementing our own rule-based expert system for multi-person interaction to identify the nature of the scenario. Additionally, we will be designing our Android Studio app integrating each of these parts together.


### 3.2. FACE DETECTION  
We will detect faces from our live capture images using a canned model in OpenCV. For this, we plan to use Haar Cascades, which can work with both static images and real-time video streams. See https://pyimagesearch.com/2021/04/05/opencv-face-detection-with-haar-cascades/ for reference. These will produce facial bounding boxes for use in the next section.

### 3.3. FACE EMOTION RECOGNITION  
For each bounding box from the previous component, we will perform facial emotion recognition. We will be using another canned model for human expression recognition. This uses a convolutional neural network and is trained on the FER2013 Kaggle dataset. See https://github.com/PrudhviGNV/Facial-Emotion-Recognition-using-CNN and https://github.com/NJNischal/Facial-Expression-Recognition-with-CNNs for reference. The facial expressions detected include Angry, Disgusted, Fearful, Happy, Sad, Surprised, and Neutral.  
![Emotion Recognition CNN model](https://github.com/vanessalicia8/Project3/blob/main/images/emotion_rec_model.png)

### 3.4.  RULE-BASED, MULTI-PERSON INTERACTION  
Combining the expressions determined for each bounding box, as well as taking into account the proximity of the bounding boxes to each other, we will be implementing a rule-based system for determining the type of scenario present. The categories may include: Aggressive, Conflicted, Joyful, Sad, Surprised, Neutral, and None.

### 3.5.  REPORTING RESULTS   
We will present the user with the highest predicted result of the scenario along with the percentage. This will be in the form of a blown up text label, as well as a text to speech system. The first part will be using standard android GUI elements of a TextView. The second part, which is text to speech, will be done using standard Android TextToSpeech class, see http://developer.android.com/reference/android/speech/tts/TextToSpeech.html for reference.

## 4. GUI INTERFACE
The following are 1) Home Page Interface and 2) Live Image Capture + Results Interface  
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/gui_home.png" width=25% height=25%>
<img src="https://github.com/vanessalicia8/Project3/blob/main/images/gui_app.png" width=25% height=25%>  


