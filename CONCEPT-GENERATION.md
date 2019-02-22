# PROBLEM DEFINITION :
Design a good looking,strong and rough textured bot controlled on the gestures shown by the user.The bot can be used by the mildly skilled  industrial workers.It should be compatible to both AC and DC supply.It should be able to pick and place bottles of 1 liter and pour water.The bot should be affordable that is it should not cost more than Rs.5000 so that even small scale industries could afford it and it should be an interactive bot with the users.The robot should not weigh more than 5kg and it's dimensions should be 30cmX20cmX30cm. The bot should be operable within a radius of 1m around the bot and should be mobile.The movements of the bot depends on the gestures given by the user.It should be user friendly.The robot should detect the obstacles in its path.The robot should notify the user as soon as the job is done. The robot should be handy and be easily portable for use.                                                                           

## List of  main Functions                                                     
1.The bot should be able to move as per the gestures given by the user.                                         
2.The bot should detect obstacles in it's path.                                                   
3.The bot should be able to pick and place bottle of one liter and pour water.                                        
4.The bot should indicate the number of bottle placed.                            
5.The bot should should indicate the completion of work.                                   
## List of inputs and outputs:                              
NO|INPUT|OUTPUT|                                                       
-|-|-                  
1.|Bottle|Bottle|                        
2.|AC or DC source|Mechanical energy| 
3.|Data(Bluetooth signal)|Mechanical energy|

## BLACK BOX:
                                                                     
![black box](https://user-images.githubusercontent.com/46950879/53082005-ff019f00-3521-11e9-9d3f-58acb8779076.PNG)


## User interaction - System behavior table

1)MOVING

User|Machine|
-|-
Instruct the bot to move as per the requirements.| 1)Read gestures given by the robot. 2)Move as per the given command.
  
2)PICK AND PLACE

User|Machine|
-|-
Instruct the bot to pick the bottle.| 1)Accept the command given by the user. 2)Pick and bottle.
Instruct the bot to place the bottle at targeted place.|1)Accept the command given by the user. 2)Place and bottle.
Instruct to pour the water.|1)Accept the command to pour water.2)Pour water.
                                                                        
3)NOTIFICATION 

User|Machine|
-|-
Instruct the bot to interact.
1)when there is any obstacle.| 1)Detect and notify the obstacles. 
2)when work is done.|2)Notify when work is done. 

 
                                                        
## FUNCTIONAL TREE:  
                                                                                                               
![functional tree](https://user-images.githubusercontent.com/46950879/53082212-63246300-3522-11e9-9b10-375a6f17ce24.png)


                                                                                
## GLASS BOX:                                                         
![glass box](https://user-images.githubusercontent.com/46950879/53082506-fc537980-3522-11e9-9d01-3b3fd3a911e5.PNG)
                           


                                                           
## Morphological Chart:
Function|Mean-1|Mean-2|Mean-3|Mean-4
-|-|-|-|-
Movement|Wheels|Belt drives|Chain drives|Hexapods
Interaction|different colored LED|Beeping Sound|Vibration|Different Ringtones
Detecting Obstacles|SONAR|IR sensor|Manually|Laser scanner
Accepting the signal|Wi-Fi|Bluetooth|RF Module|Zigbee

1.Design idea 1:
                                     
![img_20190221_231327](https://user-images.githubusercontent.com/46950879/53215939-e22baf80-3678-11e9-8ce0-a04c20e84f8b.jpg)
                                                                      
2.Design idea 2.
![img_20190221_231358](https://user-images.githubusercontent.com/46950879/53215972-012a4180-3679-11e9-81fd-f51d9ae288b5.jpg)

3.Design idea 3:
![img_20190221_231342](https://user-images.githubusercontent.com/46950879/53215986-1010f400-3679-11e9-9737-5ab5eb40548a.jpg)
