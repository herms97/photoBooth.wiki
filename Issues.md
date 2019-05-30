# Issues
Naturally when working on something unfamiliar you meet new problems that you haven't encounter before. We were not the exception to this. 

We met several small problems and some more time-consuming problems when working on this.

Were not going to go into all the small ones but rather go into the biggest problems/issues we had.



## Raspberry pi

Since we never used raspberry pi before we struggled learning installing all plugins needed and Operating system.

When installing all the needed plug-ins and OS, we needed to learn how to run programs in python.

This is where we stumbled upon new issues.



## GitHub 

When trying to run the original code we were going to further develop we met several issues. By some reasons we never found out a fix for we couldn't push the code up to GitHub from the raspberry pi. This felt problematic at first but later on we got used to coding on PC and then pulling it down from GitHub. The downside of this was that we in the start tried to only developing on the raspberry pi in the start and didn't get version control before later on when we started developing on our laptops and pulling down from GitHub on the raspberry. (that's why the version control looks like we started 2 months before we delivered the final product).

Another problem is also relevant for version control.

A developer mistake we made in GitHub was not branching out the developer branch (testMasterXXX) from the master branch, making it harder to merge to master branch at the end of project and forcing us to copy files from the developer branch (testMasterXXX) and push the files up from master. This makes version control look bad from an outside perspective. 

This is the reason we kept the testMasterXXX branch (developer branch), so non developers can se our version control.
Picture below shows some of the version control. At the bottom you can see that the branches doesnt branch out of the master.
![Alt text](https://i.gyazo.com/259c9ce530849e1fdaa5c852294f8bc8.png)