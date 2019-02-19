# PROBLEM DEFINITION :
Design a good looking,strong and rough textured bot controlled on the gestures shown by the user.The bot can be used by the mildly skilled industrial workers.It should be compatible to both AC and DC supply.It should be able to pick and place objects.The bot should be affordable that is it should not cost more than Rs.5000 so that even small scale industries could afford it and it should be an interactive bot with the users.The robot should not weigh more than 5kg and it's dimensions should be 30cmX20cmX30cm.The bot should be operable within a radius of 1m around the bot and should be mobile.The movements of the bot depends on the gestures given by the user.It should be user friendly.The robot should be able to indicate once it has pick and placed 10 objects.The robot should detect the obstacles in its path.The robot should notify the user as soon as the job is done. It should also indicate the number of objects placed .The robot should able to pick and place objects of all the available sizes.The robot should be handy and be easily portable for use.

## List of  main Functions                                                     
1.The bot should be able to move as per the gestures given by the user.                                         
2.The bot should detect obstacles in it's path.                                                   
3.The bot should be able to pick and place objects of any size.                                        
4.The bot should indicate the number of objects placed.                            
5.The bot should should indicate the completion of work.                                   
## List of inputs and outputs:                              
NO|INPUT|OUTPUT|                                                       
-|-|-                  
1.|object|object|                        
2.|AC or DC source|Mechanical energy| 
3.|Data(Bluetooth signal)|Mechanical energy|

## BLACK BOX:
                                                                     
![black box](https://user-images.githubusercontent.com/46950879/53032189-5eb16900-3494-11e9-8b86-8b91b29aff5d.PNG)


## User interaction - System behavior table

1)MOVING

User|Machine|
-|-
Instruct the bot to move as per the requirements.| 1)Read gestures given by the robot. 2)Move as per the given command.
  
2)PICK AND PLACE

User|Machine|
-|-
Instruct the bot to pick the object.| 1)Accept the command given by the user. 2)Pick and object.
Instruct the bot to place the object at targeted place.|1)Accept the command given by the user. 2)Place and object.
                                                                        
3)INTERACTING 

User|Machine|
-|-
Instruct the bot to interact.
1)when there is any obstacle.| 1)Detect and notify the obstacles. 
2)when work is done.|2)Notify when work is done. 

 
                                                        
## FUNCTIONAL TREE:  
                                                                                                               
![functional tree](https://user-images.githubusercontent.com/46950879/53035298-219ca500-349b-11e9-9a3b-1b7539d70b8a.png)
                                                                                
## GLASS BOX:                                                         
                                      
![glass box](https://user-images.githubusercontent.com/46950879/53033271-b6e96a80-3496-11e9-883c-e722ec6683ed.PNG)


                                                           
## Morphological Chart:
Function|Mean-1|Mean-2|Mean-3|Mean-4
-|-|-|-|-
Movement|Wheels|Belt drives|Chain drives|Hexapods
pick and place|Through Gesture|Using Fasteners|Claw mechanism| 
Interaction|different colored LED|Beeping Sound|Vibration|Different Ringtones
Detecting Obstacles|SONAR|IR sensor|Manually|Laser scanner
Accepting the signal|Wi-Fi|Bluetooth|RF Module|Zigbee
                                     
