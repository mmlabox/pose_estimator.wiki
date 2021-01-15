# Pose Estimation
## 1.1 How to run the app:
### 1.1.1 Prerequisites:
- Always AI CLI (For installation, follow instructions in paragraph 2.1)
- A camera connected to the Raspberry Pi board
- Intel Neural Compute Stick (NCS) (paragraph 2.2)
  - Can be ignored, but it will affect the inference time of the pose detection, and the frame rate of the streamer.
  - You may need to install OpenVINO (paragraph 2.2)
### 1.1.2 Install the app:
```
git clone https://github.com/mmlabox/pose_estimator
```
#### Log in to your AlwaysAI account:
```
aai user login
```
#### In the pose_estimator directory:
```
aai app configure
```
...to set up target device and install path. Create a new project if you haven't already.
#### Install to target device
```
aai app install
```
BE AWARE! The "Install python dependencies"-part may take FOREVER, like 40+ mins.
### 1.1.3 Create a **.env** file and add your credentials
Create a new file called **.env** in the root directory of the project. Type in your credentials in accordance to the format in the **.env_template** file.



### 1.1.4 Start the app:
In the application directory, type in:
```
aai app start
```
To access the video stream, type in `localhost:5000` in a browser (on your local machine). To access the stream remotely, replace `localhost` with the RPi's IP-address.    

### 1.1.5 Close the app:
Use **Ctrl + C** in the terminal to close all the threads in a safeish way. The Stop-button in the browser GUI can be used to stop pose detection and connection to the DB. But to stop the main thread, you'll need to use **Ctrl + C**.   
## 1.2 Output: 
A dataframe, indexed by datetimeindex, with a dictionary composed of **Person [Num]** strings as keys with **Pose** objects as values.

#### Visualization of output as panda dataframe: 
Time | Person 0 | Person 1 | Person 2 | Person 3 | Person ...
---- | -------- | -------- | -------- | -------- | --------- |
Datetime instance | Pose object | Pose object | Pose object | Pose object | Pose object


#### Properties of the Pose class object:
A dictionary of 18 **key_points**, each with an attached **Coordinate(x,y)** object:
* Nose
* Neck
* Right Shoulder
* Right Elbow
* Right Wrist
* Left Shoulder
* Left Elbow
* Left Wrist
* Right Hip
* Right Knee
* Right Ankle
* Left Hip
* Left Knee
* Left Ankle 
* Right Eye
* Left Eye
* Right Ear
* Left Ear

A confidence **score** (float in range [0.0, 1.0])
