# This is our time line in this project

## Reports
### June 10, 2019-June 30, 2019

writing the final report and creating videos for the final presentation.

--------------------------------------------------------------

## Coding
### May 10, 2019-June 10, 2019

checking the game and fixing the bugs that we found.

--------------------------------------------------------------

## Coding
### May 7, 2019

![Coding](https://i.imgur.com/9Mr6lmz.png)

created the truesure and when the player reach we run and animation an open the box still we need to finish the game.

--------------------------------------------------------------

## Coding
### May 2-5, 2019
![Coding](https://i.imgur.com/DlRqMSp.png)

we created two more small monsters and destribute 20 form each one of them in the map.

--------------------------------------------------------------

## Coding
### April 20-28, 2019

![Coding](https://i.imgur.com/jetZk22.png)

create the protector wall (the second player can build a wall in 20 meters so that he can defend his partner).
but still we need to create a power up that suits this defender and create three types of defender.

--------------------------------------------------------------

## Coding
### April 15-20, 2019

![Coding](https://i.imgur.com/YiFsG1p.png)

creation the powerups and distribute them in the map.

--------------------------------------------------------------

## Meeting
### March 12, 2019

![Meeting](https://i.imgur.com/5sYtlE0.png)

To do:
- [x] create a power ups for the player and let the second player to decide wich attack can do.
- [x] lets change the protector to be building a wall to defend and give this to the second player.
- [x] create two or three small types of monsters in the map.
- [x] create the truesure and the game logic.


next meeting on  May 13, 2019

--------------------------------------------------------------

## Coding
### March 25-10 April, 2019

![Coding](https://docs.microsoft.com/en-us/windows/desktop/uxguide/images/mess-error-image4.png)

The inverse kenimatics is not working ,we are desperate of it and we need another plan. 

--------------------------------------------------------------

## Coding
### March 25-5 April, 2019

work on the player attacks >>> create water and electrical attacks.

--------------------------------------------------------------

## Coding
### March 16-25, 2019

![Coding](https://i.imgur.com/mPnxDOV.png)

create the spider(electric monster) and the water Monster. 

--------------------------------------------------------------

## Coding
### March 15, 2019

fixed the fire monster bug.

--------------------------------------------------------------

## Meeting
### March 12, 2019

![Meeting](https://i.imgur.com/5sYtlE0.png)

To do:
- [x] we found a bug in the fire monster ,the bug is each player runs the monster script separately , so we need to make the server who runs it.
- [ ] the protector inverse kenimatics still not working on multiplayer --> the next solution is to make all its function in the lateUpdate so the uptade would not affect it and use something called blentry.
- [x] start giving the second player something to do.
- [x] create the other elements that the player would use to attack(the other attacks)


next meeting on  April 10, 2019

--------------------------------------------------------------

## Vacation
### February 22-10 March, 2019

![Docs](https://cdn.insuremytrip.com/resources/img/3605/thumbnail/600x600-cropx50%25y50%25/finding-your-perfect-cruise-vacation.jpg)

We had Exams at this time wish luck to us 👍 💯 .

----------------------------------------------------------

## Documents
### February 15-22, 2019

![Docs](https://cdn0.tnwcdn.com/wp-content/blogs.dir/1/files/2011/08/Documents.jpg)

We wrote the alpha report.

----------------------------------------------------------

## Meeting
### January 24, 2019

![Meeting](https://i.imgur.com/5sYtlE0.png)

To do:
- [x] to change the sound of the fire attack.
- [ ] the protector inverse kenimatics still not working on multiplayer so we need to search one more time to solve and solve the problem (check if the network animator affects on it or not).
- [x] begin with the alpha-report our moderator gave us some tips about that.

next meeting on  March 12, 2019

--------------------------------------------------------------

## Coding
### February 2, 2019

fixed the character runing animation.

--------------------------------------------------------------

## Coding
### January 28, 2019

changing the map at all the clients.

--------------------------------------------------------------

## Meeting
### January 24, 2019

![Meeting](https://i.imgur.com/5sYtlE0.png)

To do:
- [x] to update the land to all the clients ,the server need to wait until all of the players enters then changing the land.
- [x] solve the bugs.
- [x] begin with the alpha-report.


next meeting on  January 24, 2019

--------------------------------------------------------------

## Coding
### January 14-20, 2019

straight the land beneath the houses but this is working just on the server ,the rest of the client are not seeing this.(we do all of this in a command and Rpc function)

--------------------------------------------------------------

## Coding
### January 12-17, 2019

swaping the players characters by creating a new gameobject for each player and changing their authentication to them ,after that we destroys the old gameobjects.

--------------------------------------------------------------

## Meeting
### January 2, 2019

![Meeting](https://i.imgur.com/5sYtlE0.png)

To do:
- [x] we couldn't swap the players characters because when we destroing the player we kick him out of the game :-)
- [x] the houses are created correctly with all the players but we need to stright the land at the bottom of the house.
- [x] change the stairs of the house.


next meeting on  January 24, 2019

--------------------------------------------------------------

## Coding
### December 23-30, 2018

![Coding](https://docs.microsoft.com/en-us/windows/desktop/uxguide/images/mess-error-image4.png)

begin working on swaping the players characters when the first player dies but we did not succeed!!! 


--------------------------------------------------------------

## Coding
### December 23-28, 2018

![Coding](https://i.imgur.com/qmmFYcG.png)

1) creating the house,and generate 10 houses randomly in the map and updating it from the server to all the clients. 
2) solve the fire attack bug,adding the fire attack animation.


--------------------------------------------------------------

## Coding
### December 23-24, 2018

![Coding](https://i.imgur.com/jaB67GS.png)

make the players choosing their teams from the lobby

--------------------------------------------------------------

## Meeting
### December 19, 2018

![Meeting](https://i.imgur.com/5sYtlE0.png)

To do:
- [x] make the players Choosing their teams from the lobby scene.
- [x] create the houses and change their position randomly every match.
- [x] switch between the players when the first player dies.
- [x] add animation when the player attacks
- [x] each player sees the fire moves parallel by his cam and this is a bug that we need to solve.
- [x] the monster is following the player in a stright way when he see him but it cant get out of the house when the player run so we need to use a navemesh.

next meeting on  January 2, 2019

--------------------------------------------------------------

## Coding
### December 17, 2018

![Coding](https://i.imgur.com/2b9CfoK.png)

To reduce the lag problem we checked the profiler(which displayed in the image above) of the unity and we found that rendering is the most thing that effect the FBS , so we used the GPU to draw the Objects that we have in the game.
This was not the perfect solution buف it improved the FBS .

--------------------------------------------------------------

## Coding
### December 17, 2018

![Coding](https://i.imgur.com/0ZL0jNZ.png)

begin working on the fire monster,by making him follow the player and add a fire attack to him.

--------------------------------------------------------------

## Coding
### December 6-12, 2018

![Coding](https://i.imgur.com/OfrvIRz.png)

make teams in the game (every two players is a team) and created the second player type camera and make his position above the first player so he can look at him from up,and so we created a minimap in the second player screen at the top right.

--------------------------------------------------------------

## Coding
### December 6-12, 2018

![Bug](https://docs.microsoft.com/en-us/windows/desktop/uxguide/images/mess-error-image4.png)

Fixing the player animation and movement bugs.

--------------------------------------------------------------
## Meeting
### November 27, 2018

![Meeting](https://i.imgur.com/5sYtlE0.png)

To do:
- [x] the lag problem that we have is not a network problem its a proflem of rendering so to fix it we need to search the rendering part and reduce the resolution of the game
- [ ] to fix the inverse kenimatics problem we need to send the position of the protector between all the clients
- [x] begin creating the second player
- [x] learn the navmesh in unity to create the monsters and add at least one monster to the game


next meeting on  December 19, 2018

--------------------------------------------------------------

## Coding
### November 12, 2018

![Bug](https://docs.microsoft.com/en-us/windows/desktop/uxguide/images/mess-error-image4.png)

we did not succeed to sync the arm of the character that we used inverse kinematics to move it.  


--------------------------------------------------------------
## Coding
### November 8, 2018 to November 16,2018

![Bug](https://docs.microsoft.com/en-us/windows/desktop/uxguide/images/mess-error-image4.png)

after an week of searching to fix the lag in the multiplayer we found that the problem is not from the unet multiplayer itself ,it was from our map, our map had a lot of trees and grass and all of them are effects the multiplayer, because of that we removed all the trees and the grass in the map.


--------------------------------------------------

## Meeting
### November 6, 2018

![Meeting](https://i.imgur.com/5sYtlE0.png)

To do:
- [x] fix the guns section in the first report
- [x] write an introduction and some explaination in the github readme 
- [x] filtering the packages in the github(there is some of meta file that we need to remove) 
- [ ] write an useful remarks in the code
- [ ] we have a lag problem in the game multiplayer so we need to search how to fix that
- [ ] continue with creation some attacks and fix all the problems we have in the game and the code


next meeting on  November 20, 2018(Delayed to November 27, 2018)

--------------------------------------------------

### November 1, 2018

![code](https://i.imgur.com/6xUjZkX.png)

we used the realistic effects pack 4 asset to create the fire ball attack

-----------------------------------------------------
### October 29, 2018

![code](https://i.imgur.com/Ka2QeAK.jpg)

we transformed the character to humanoid and used the inverse kinematics to move the hand of it when protects 

------------------------------------------------
### October 23, 2018

![github](https://www.bgosoftware.com/blog/wp-content/uploads/2016/03/insidepost_coding.jpg)

create a network animation 

-------------------------------------------------------------
## Documents
### October 22, 2018

![Docs](https://cdn0.tnwcdn.com/wp-content/blogs.dir/1/files/2011/08/Documents.jpg)

We wrote the first report (Offer report).

----------------------------------------------------------
## Meeting
### October 17, 2018

![Meeting](https://i.imgur.com/5sYtlE0.png)

To do:
- [x] create a network animation
- [x] making inverse kinematics for the animation
- [x] search for a protector to the player 
- [x] create a multiplayer lobby
- [x] adding some magic attacks to the player
- [x] make the first report which we didn't do from the last meeting :-)
- [ ] fix the grass in the map

next meeting on  November 6, 2018

--------------------------------------------------
## Coding
### October 15, 2018

![github](https://i.imgur.com/2JVeBcR.png)

We wrote this diary and selected our player from Mixamo and added the map to the multiplayer.

--------------------------------------------------------
## Github
### September 27, 2018

![github](https://techcrunch.com/wp-content/uploads/2010/07/github-logo.png?w=400)

We  opened a repository in github and created our [project Manegment system](https://github.com/montaserja/Treasure_Of_Monsters/projects/1) .

----------------------------------------------------------
## Meeting
### September 24, 2018

![Meeting](https://i.imgur.com/5sYtlE0.png)

We discussed what we did and set anothor plan for the next part:
- [x] open a repository in github
- [x] select a player character
- [x] making a diary
- [x] create a project Management System
- [ ] start to fill the first report
- [x] adding the multiplayer to the map because we did them seperated

----------------------------------------------------------
## creating the multiplayer
### September 11, 2018 - September 14, 2018 
We created our multiplayer (two players) using UNET by making one of the players a server and second a client and sync them together . 

  --------------------------------------------------------------
## creating the game map
### September 11, 2018 
![Island](https://i.imgur.com/uo38d2O.png)

We used the gaia asset to create our game island .

--------------------------------------------------------------------
## Meeting
### September 10, 2018

![Meeting](https://i.imgur.com/5sYtlE0.png)

Discussed the idea with our moderator and set a plan for what to do next:
- [x] create the map
- [x] create the multiplayer and the server

--------------------------------------------------------------------
## Project Idea
### August 21, 2018 - September 5, 2018
This part of the project is creating the idea, research the idea of the game, research similar games to our game, making the MDO document and the market survey document. 
