# PROBLEM DEFINITION :
Design a good looking,strong and rough textured bot controlled on the gestures shown by the user.The bot can be used by the mildly skilled industrial workers.It should be compatible to both AC and DC supply.It should be able to fix nuts of 10mm diameter.The bot should be affordable that is it should not cost more than Rs.5000 so that even small scale industries could afford it and it should be an interactive bot with the users.The robot should not weigh more than 5kg and it's dimensions should be 30cmX20cmX30cm.The bot should be operable within a radius of 1m around the bot and should be mobile.The movements of the bot depends on the gestures given by the user.It should be user friendly.The robot should be able to indicate once it has fixed 10 screws as if a cycle of screws are done fixing.The robot should detect the obstacles in its path.The robot should notify the user as soon as the job is done. It should also indicate the number of cycles it has completed.The robot should able to fix nuts and bolts of all the available sizes.The robot should be handy and be easily portable for use.

## List of  main Functions
1. The bot should should indicate the completion of work.
2. The bot should indicate the number of cycles it has completed. 
3. The bot should be able to move as per the gestures given by the user.
4. The bot should be able to pick and fix the nuts of 10mm diameter.
5. The bot should detect obstacles in it's path.  
 
## List of inputs and outputs:
NO|INPUT|OUTPUT|                                                       
-|-|-                  
1.|Nuts|Nuts|                        
2.|AC or DC source|Mechanical energy| 
3.|Data(Bluetooth signal)|Mechanical energy|

## BLACK BOX:
                                                                     
![black box](https://user-images.githubusercontent.com/46950879/52571820-5de95900-2e3c-11e9-9787-cf2e0757e3f1.PNG)

## User interaction - System behavior table

1)MOVING

User|Machine|
-|-
Instruct the bot to move as per the requirements.| 1)Read gestures given by the robot. 2)Move as per the given command.
  
2)FITTING

User|Machine|
-|-
Instruct the bot to fit the nuts.| 1)Accept the command given by the user. 2)Pick and fix the nuts.

3)INTERACTING 

User|Machine|
-|-
Instruct the bot to interact.| 1)Detect and notify the obstacles. 2)Notify when work is done. 3)Notify that 10 cycles  has been completed.

 
                                                        
## FUNCTIONAL TREE:  
                                                                                                               
![f t 2](https://user-images.githubusercontent.com/46954941/52690312-44065e00-2f83-11e9-8028-e69a1e52439d.PNG)

                                                                     
## GLASS BOX:                                     
   
 ![glass box](https://user-images.githubusercontent.com/46950879/52647943-a1f75f00-2f0b-11e9-9e84-d78c20bb40b0.PNG)
                                                           

## Morphological Chart:
Function|Mean-1|Mean-2|Mean-3|Mean-4
-|-|-|-|-
Movement|Wheels|Belt drives|Chain drives|Hexapods
Fixing nuts|Through Gesture|Using Fasteners|Claw mechanism| 
Interaction|different colored LED|Beeping Sound|Vibration|Different Ringtones
Detecting Obstacles|SONAR|IR sensor|Manually|Laser scanner
                                     
                                        
  ![img_20190213_114516](https://user-images.githubusercontent.com/46950879/52690953-56819700-2f85-11e9-8bfb-e6b05cecdfe9.jpg)                                   

 ![img_20190213_114527](https://user-images.githubusercontent.com/46950879/52690982-72853880-2f85-11e9-80f0-d2e95d5ba94a.jpg)
                                                                              
![img_20190213_114535](https://user-images.githubusercontent.com/46950879/52690997-8335ae80-2f85-11e9-811c-785ee705761f.jpg)
![img_20190213_114557](https://user-images.githubusercontent.com/46950879/52691012-9183ca80-2f85-11e9-89fc-90cfac1dd487.jpg)


                                                  
