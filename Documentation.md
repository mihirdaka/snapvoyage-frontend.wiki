# Snap Voyage

## Web Link https://snapvoyage-443602.uc.r.appspot.com/
## Group number-4

----
### Sreeraj Anoopraj Sreekala 

### Harsh Sharma  

### Mihir Daka  
----
### Introduction and App Purpose

The SnapVoyage web app is designed to help users effortlessly document and relive their travel experiences by organizing and summarizing their photos. By leveraging the Google Vision API, the app analyses images from a user’s Pinterest Pins to detect landmarks, locations, activities, and objects. It automatically arranges the photos into a chronological timeline, generating personalized  stories with detailed captions  of where the photos were taken. Users can  visualize their journal  as an interactive webpage, making it an ideal tool for pinterest user's who want to showcase their memories and pins without the hassle of manual organization.
----
## Description :
### Major Files (Frontend) : 
* App.js : This is the starting point of the code.
* Login.js : This file holds the static content of the login page.This page further re directs to PinterestLoginButton.js
* PinterestLoginButton.js: This file calls the backend code for authorizing the user with pinterest login.
* Dashboard.js : Once authorized the user is prompted to this page which holds the users dashboard where the generated timeline will be shown.
* Timeline.js : This file includes the logic for fetching pins and other grouped data from backend and show them on the forntend.
* Collage.js : This file includes the logic for making photo collages and styling the timeline cards.
*.env : This file holds app credentials.

### Major Files (Backend) :
* app.js : This file starts the backend code.
* firebaseConfig.js : This file holds the firebase credentials for the project.
* photoController.js : This file fetches data from pinterest and then passes this data first to visionController.js and then to openAiController.js.
* VisionController.js : This file passes the pin to Google Vision API and gets the required outputs 
* openaiController.js : This file uses openAI to generate required prompts for the project.
* pinterestRoutes.js: This file routes the app to use the pinterestController.js file which in the end sends the data back to forntend.
* .env : This file holds app credentials.

#### Github Commits and Isssues

![WhatsApp Image 2024-12-03 at 9 28 12 AM](https://github.com/user-attachments/assets/c7371652-bdf8-4d15-93fc-4f028ba52e47)
![WhatsApp Image 2024-12-03 at 9 28 36 AM](https://github.com/user-attachments/assets/feb92744-7808-4006-8c94-6de0918ef3c4)
![WhatsApp Image 2024-12-03 at 9 28 48 AM](https://github.com/user-attachments/assets/8bbba8d9-b320-4b77-a3b4-9663ec6962c4)
![WhatsApp Image 2024-12-03 at 9 29 04 AM](https://github.com/user-attachments/assets/ac369645-7599-426c-aa33-43409c278ce7)

----
## Code Description
![Flowchart (1)](https://github.com/user-attachments/assets/fd5ad186-37c3-4530-ac10-5b5c17b8e10b)

### Backend  : https://github.com/mihirdaka/snapvoyage-backend

### Frontend : https://github.com/mihirdaka/snapvoyage-frontend
----
## Demo App Working
 
 The user will login into the app using  the pinterest authorized login option , The webapp will fetch the pins from pinterest and the google vision api will detect the labels from the images and groupthem based on similar labels.The WebApp will then use the open AI api to create a description of each group.Finally these grouped images in the form of a collage will be displayed along with description to the user.Each collage will have an option to view all the images which are similar.The user can copy the the Story and use one/all of the photos , share them on social media along with the copied story as per theri own wish.
----
## GAE issues and Datastore
## Datastore
Firebase 
#### Setup 
In order to use Firebase with node application the first things that needs to be done is install the firebace module using command<br>npm install firebase-admin<br><br>
For the backend the firebase credentials are saved in the .env file and can be used in the following way <br>
![Screenshot 2024-12-02 232552](https://github.com/user-attachments/assets/89ce6eb0-487c-4dd0-ac62-52093831f2e4)


----
#### Queries
1. const pinRef = db.collection('pins').doc(pin.id);<br>
This creates a reference to a Firestore document within the pins collection. The document is identified by the pin.id, which is the unique ID for each pin. This is a "read" reference to the document that can later be used to read, write, or delete the document.

2. await pinRef.set(pin);<br>
This query writes data to the document referenced by pinRef. If the document already exists, it will be overwritten with the new data. The pin object, which contains details like created_at, description, image, id, and title, is saved to the Firestore document.



----
### Datastore screenshots<br>
 ![Screenshot 2024-12-06 123839](https://github.com/user-attachments/assets/c28eda98-daba-43b9-b409-729b5ef9bc62)<br>
![Screenshot 2024-12-04 172026](https://github.com/user-attachments/assets/a679cd7a-7584-4f9f-b6a2-0410748e885b)

----
## GAE screenshots
In this project we have deployed the backend and forntend on two different app engines for less complexity and optimization.

![Screenshot 2024-12-02 234842](https://github.com/user-attachments/assets/932feb1b-9e7f-42e6-9dda-c942665a93f5)
![Screenshot 2024-12-02 234856](https://github.com/user-attachments/assets/2b999db7-6cb6-430c-b177-79582cf3e9b3)

The above screenshots shows the GAE hosted website and analytics for both forntend and backend.
 
## Youtube
https://youtu.be/5673uL6_x2Y
----

## End Results
![Screenshot 2024-12-03 000255](https://github.com/user-attachments/assets/a82b23d0-6faf-4a72-ad3d-78709c1ebf71)
![Screenshot 2024-12-03 000309](https://github.com/user-attachments/assets/02cc3c8f-1c1c-4616-8141-d57716055935)
![Screenshot 2024-12-03 000326](https://github.com/user-attachments/assets/ba03b6e2-1ad5-4088-a18f-1669d99c651a)
![Screenshot 2024-12-03 000345](https://github.com/user-attachments/assets/420bf251-9623-41af-87b1-cbf08a6af9de)



![Screenshot 2024-12-03 004957](https://github.com/user-attachments/assets/8235ed59-ea13-46e2-80dc-5ed0824ba260)

## Analytics Report
[Analytics Report.pdf](https://github.com/user-attachments/files/18017601/Analytics.Report.pdf)


