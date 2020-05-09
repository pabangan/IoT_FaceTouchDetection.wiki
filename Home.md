# Documentation
[Homepage](https://github.com/pabangan/Side_Projects/wiki)

## Project Overview
Currently, there is no vaccine to prevent the corona virus disease 2019 (COVID-19). As such, the best way to prevent illness is to avoid being exposed to the virus. There are several straightforward methods recommended to reduce one's exposure to the virus, such as social distancing and proper hand washing. Exposure can be further reduced by not touching one’s own eyes, nose, and mouth. Although this may sound like a simple task, one study found that individuals can touch their face, on average, over 20 times per hour.

Using a webcam device and the powers of machine learning, this project aims to help individuals touch their face  less often. The project is to be executed within an open tab on an Internet browser (e.g.,  Google Chrome). If the software detects that a face is being touched, it will alert the user within the browser window and within a connected smart home system (e.g., flash the user’s lights, alert on speaker). Additionally, logs of face touch occurrences will be kept in order to analyze face touching patterns and behaviors over time.

## Developer Documentation
* Sensors:  
The user’s webcam is used as a sensor as it captures the user’s face and surroundings and feeds the acquired images into the deep learning model. Access to the webcam and the images captures from it are controlled by the OpenCV Python library. This library allows us to capture images and have access to them in an easy to use object that is later sent to the Teachable Machine model and embedded in the web page for the users viewing of real time camera feed. OpenCV libraries also gave us the ability to write on the image to give the user useful information such as date / time and a very large warning text overlay in the event that the user touches their face.  
* Communications:  
The layers of communications are between the database, the webcam sensor and the application running online. The application architecture is contained in a simple python project. Multiple prebuilt libraries give us the communication capabilities we need. OpenCV is used to connect the webcam to the application. Twilio allows for external SMS notifications. InfluxDB and Grafana allow for data storage and visualization. The Flask web application could be hosted on any server but for the purposes of this project it is contained to localhost. The data flow of our program is described pictorially below. 
* Storage:  
The only information in this application that requires storage is the data tracking how often the user touches their face. We watch for transitions between the two possible states. Touching Face = 1, Not Touching Face = 0. Since it is assumed that you’re not touching your face, the only event worthy of writing to the database is Touching Face = 1. This metric can be kept and is of particular use if we can track the specific times of day when this event happens. Keeping this data over time allows us to look at patterns and averages and determine which times of day are highest risk for any given user to be touching their face. These trends and touch data can be analyzed numerically and displayed visually in the Grafana utility connected to our Influx time series database. 
* Security:  
Our application utilized Google Sign In for a secure login. Google Sign-In is a secure authentication system that reduces the burden of login for users, by enabling them to sign in with their Google Account. Google Sign-In manages OAuth 2.0 flow and token lifecycle. OAuth 2.0 is protocol that allows a user to grant limited access to their resources on one site, to another site, without having to expose credentials. This is done with Access Tokens. Our application uses these Access Tokens as Session Tokens which allows a user to close the browser and reopen it while keeping the same session. 
* Analytics:  
The primary aspect of the analytics of this project is the classification of face touches. This was completed using the Google Teachable machine software. The model takes in a set of training images that belong in 2 classes: hand and no-hand. The “hand” class is the set of images where the hands are anywhere close to the face whereas the “no-hand” class is the set of images where the face is not close to being touched. The predictions from the model goes to the database. 
* Action:  
There are two actions that are performed based on the model’s analytics of the captured image if the user has touched their face. Both actions let the user know that they have touched their face so that they may stop. The first notification is internal to the web application and the alert comes in the form of a large red message notifying the user that they have touched their face as shown below. (Note that the warning is hard coded to permanently be on screen in this image even though the user is not touching their face.) 

## Technical Specifications
![UML](https://github.com/pabangan/IoT_FaceTouchDetection/blob/master/assets/tech_overview.PNG)

## Visual Results
[Demo Video Download](https://github.com/pabangan/IoT_FaceTouchDetection/blob/master/assets/Demo_Video.mkv)
![UML](https://github.com/pabangan/IoT_FaceTouchDetection/blob/master/assets/results.PNG)

## Source Code
[Source Code](https://github.com/pabangan/IoT_FaceTouchDetection)

