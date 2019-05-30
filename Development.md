# Development

## January
### Project Ideas
In January we got the task at our studies at The University of Agder (It and information systems studies) to make an open source project. Since none in our group were familiar to open source, we first had to learn and understand the open source concept. 
We learned this through lectures in the open source course (IS-213) at UiA and by searching through different open source projects. The projects that first got us excited about open source were the fun hobby projects like a photo booth printer, mirrors with displays in it and other fun raspberry pi projects. After a while we decided we wanted to make something fun with a raspberry pi. The reason we wanted to use this is because we experienced getting more and more drawn into the open source world the more we looked at small fun project and thought it was a great starting point to get more people interested in open source developing.
At the end of January we decided to make a Photo Booth that already existed and expand its possibilities or make our own version of it.
The first plan was to add lights that would flash when it took pictures and make custom buttons and possibly make it save all the pictures. We later on changed this idea to a photo booth that saved the pictures and automatically uploaded it to a dropbox folder so everyone can access it. We made a white paper with some of the open source ideas we had. The photo booth project was our main idea and we got this approved.

## February
In February we started looking for inspiration to our project and found an existing open source project that looked pretty similar to the project we wanted to create. We looked at many kinds of versions of photo booths, but we ended up with taking inspiration from GitHub user sabat54i's [photo booth](https://github.com/sabat54i/photoboothdiy). He had a project similar in what we had in mind, with a fully functioning Photo booth with a button and a printer.
We therefore decided to change our original idea to the one we have developed today. Instead of using a printer and printing out the picture after you run the program we made a more simple program that doesn't use extra equipment as a printer or button but only uses the raspberry pi, its camera and a keyboard.
Our Project idea changed from printing to a program that takes pictures and saves them before uploading them automatically to a chosen dropbox folder. The reason we chose dropbox was because of our inexperience to open source and we didn't find an similar cloud service tool that was open source that let us do the same as dropbox would. (this was added as a feature to do in contribute). we also used dropbox because it is an known and popular cloud service that the "everyday person" uses and are more likely willing to use.
Its also worth mentioning that dropbox encourages others to work in open source and has several open source initiatives/tools/services. (you can read more about them here: https://help.dropbox.com/security/open-source-software )
Towards the end of february we started to play around with raspberry and tried to figure out how it worked.

## March
In March we continued on experimenting with the Raspberry pi. Since none of us had any previous experience with raspberry pi or any open source projects this was new to us.
First off we figured we could try out the camera module on Raspberry pi. This was where we first started to struggle a little bit.
We had issues accessing the camera module in raspberry and we couldn’t figure out why at first. After some research we found out that we had to download and update some software on the raspberry for the camera module to be able to function properly. We also found out that we had to download a lot of different software to the Raspberry for it to be able to function and work properly. We understood that the raspberry pi was a small low powered computer that could easily crash with too much operations running on it.
When we got the camera module to work, we then started to work more directly on the photo booth project.

## April
This is the month were we got the most coding and implementing done in our project.
We continued on implementing the features we wanted to add into our photo booth and we worked on removing the features we didn't want.
We used the programming language Python for our project since we took inspiration from sabat54i's photo booth and his program was written in Python. None of us had coded any Python before so this was also new to us and took some time to get into.
Our plan was to gather and work on the project every other day to work on the project so we would manage to finish it in time. Around the beginning of april we set the raspberry pi up with VNC viewer. With VNC viewer the Raspberry was up and running 24/7 and the group members could access the Raspberry and work on the project at all time.
We also spent a lot of time creating all the graphics that is meant to help and guide the user step by step when using the program and to let the user know what is going on when the program is running.
Towards the end of april our photo booth project began to look somewhat like we had imagined and we just needed the finishing touches.

## May
In may the photo booth project started coming towards an end. What we did in may was to implement the QR code and do some finishing testing to see that our program worked properly.
We also had an own branch in GitHub called “testMasterXXX” where we did the testing. We cloned this branch to the raspberry pi and all changes were saved to this branch so that we wouldn't do any damage to the master branch.
Since we chose to do this project in Python, all the testing was also done in python and were ran in the shell on the raspberry pi to see if the code was working.

Most of the may month was used to write and document everything that has been done during this project. We did some documentation along the way in this project, but most of the documentation and writing was done at the end.
We also had to set up our Github repository to look good and well documented.
