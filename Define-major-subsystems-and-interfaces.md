##Major subsystem and interfaces:

###Major subsystems:
####Conveyor system: 
The part is loaded on the moving conveyor belt manually and the conveyor system transports the randomly loaded parts to perform various operation
####Delta robot :
Delta robot will detect the part with the help of vision system and will arrange it on the moving conveyor (flying saw effect). 
####Vision system:
 A high precision camera will be placed near delta robot which will act as a guide to delta robot for detecting randomly coming parts and will arrange the parts. Another camera will be placed near ABB to robot for inspection purpose which will check whether arranged part is defective or no and perform the required action.
####Serial robot (ABB 1410):
Once the camera inspects the part ,if the part is defective ABB robot will pick and place it in a bin (discarded part).And non defective parts are then assembled by ABB robot.


###Interface:
* TwinCAT
* Indraworks Ds
* SolidWorks
* JAVA/Python    


