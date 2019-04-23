Our program is running here: <http://ec2-18-222-50-172.us-east-2.compute.amazonaws.com/SoftwareDev/photoGrader.php>

State of our System: As of right now you can upload as many pictures as you want. The only restriction is how many you can do at one time based on your internet speed. If it takes more than 45 seconds to upload them, then you will time out and none of the pictures will upload until you try again with fewer pictures. Once you have the all uploaded, you can view them in the “View” tab. Then search for the photos based on if their grade is higher than or equal to the slider. After you are done with this set of photos, you are able to delete all of them in the “delete” tab and start with a new folder. 

What is not done: Currently, all the user is doing is uploading photos and looking at them. We are still working on calling the classifier from our code (Sophie went to office hours Friday from 8-10 then Monday from 3-4:30 to get help on that. She was able to get docker on the server and create a .sh file, but when trying to test the image quality assessment on the test photos, Sophie and Goggins both repeatedly ran into errors on their machines. The errors they were getting were "You must give at least one requirement to install" and "Could not find a version that satisfies the requirement upgrade No matching distribution found for upgrade." After trying it a few more times in the next couple days, Sophie will probably go back to office hours to see if this error can be resolved.). The download button has not been implemented yet, the only thing we are missing is the button, since we already have the search done. Once you search for the set of photos that you want, the user will be able to download that one’s that are displayed. We still have to make a login and create user page, but we have that from previous projects so we left it out till the end just to make testing a little easier. 

ERD---
![ERD](https://github.com/computationalmystic/RJI-group24/blob/master/Pictures/Screen%20Shot%202019-04-22%20at%202.48.00%20PM.png) 


Design Document--
<https://github.com/computationalmystic/RJI-group24/blob/master/DesignDocument(2).md>

Usecase Images--
![Upload Usecase](https://github.com/computationalmystic/RJI-group24/blob/master/Pictures/UploadingPicUseCaseDiagram.jpg)
![Download Usecase](https://github.com/computationalmystic/RJI-group24/blob/master/Pictures/DownloadPicUSeCaseDiagram.jpg)
![Search Usecase](https://github.com/computationalmystic/RJI-group24/blob/master/Pictures/SearchGradedPhotos.jpg)

Mockup of full Visual Design-- 
![Tabs](https://github.com/computationalmystic/RJI-group24/blob/master/Pictures/Screen%20Shot%202019-04-22%20at%202.28.22%20PM.png)

![Upload](https://github.com/computationalmystic/RJI-group24/blob/master/Pictures/Screen%20Shot%202019-04-22%20at%202.28.58%20PM.png)

![View](https://github.com/computationalmystic/RJI-group24/blob/master/Pictures/Screen%20Shot%202019-04-22%20at%202.30.28%20PM.png)

![SearchResults](https://github.com/computationalmystic/RJI-group24/blob/master/Pictures/Screen%20Shot%202019-04-22%20at%202.31.03%20PM.png)

![Delete](https://github.com/computationalmystic/RJI-group24/blob/master/Pictures/Screen%20Shot%202019-04-22%20at%202.31.51%20PM.png)

![DeleteSuccess](https://github.com/computationalmystic/RJI-group24/blob/master/Pictures/Screen%20Shot%202019-04-22%20at%202.32.37%20PM.png)

![About](https://github.com/computationalmystic/RJI-group24/blob/master/Pictures/Screen%20Shot%202019-04-22%20at%202.32.57%20PM.png)

Database Schema
<https://github.com/computationalmystic/RJI-group24/blob/master/Code/RJI24.sql>

For the boogus data. You should be able to go to the site and upload your jpg photos to see it work. 

All backlog code change from previous sprint.
About.php
RJI24.sql
Upload.php
createUser.php
createUser_form.php
db.conf
Delete.php
Error.php
Login.php
Login_form.php
photoGrader.php
view.php
Updated code can be found here. 
<https://github.com/computationalmystic/RJI-group24/tree/master/Code>


Identify appropriate unit tests that should be created
Uploading multiple photos at a time (has problems uploading too many photos if internet speed is not good).
Grading the photos using the idealo image-quality-assessment.
Searching for graded photos depending on their score. 




