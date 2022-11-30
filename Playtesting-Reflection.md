# Invasion Playtesting Reflection
_### Procedure (same for all sessions):_ 
We told the playtesters that the game was an action game with some artificial intelligence (AI) elements and controls. I let them play through the game by themselves.

_### Setup (same for all sessions):_
The location will take place in a room. A computer, mouse, mousepad, keyboard and table will be used during the setup.
![WhatsApp Image 2022-11-30 at 3 17 18 PM](https://user-images.githubusercontent.com/62905743/204836754-f178a66e-5f2d-402e-a0b2-62b9648d03a4.jpeg)


## Session 1:
This session will involve 1 player
_### User:_
Heriot-Watt University student aged 24 years, who had so much interest in playing action adventure games.
_### Pictures:_
![WhatsApp Image 2022-11-30 at 3 19 37 PM](https://user-images.githubusercontent.com/62905743/204837421-53f6212e-9577-44bf-ae84-e8f21130c928.jpeg)
![WhatsApp Image 2022-11-30 at 3 19 39 PM](https://user-images.githubusercontent.com/62905743/204837441-419283e7-3709-46f0-bc23-165a82bca0aa.jpeg)

_### Observation Notes:_
The animation of walking seems lagging as the movement of animation is fast compared to the character movement.
_### Reflection:_
I learned that the game has a lot of bugs that need to be fixed. As the animations are imported from the pre-rigged character from unreal engine marketplace. The animations are compatible for the engine version 4.27 and as I worked on the latest build version of unreal engine (5.1) there are some root bone differences in the mannequin rigging. So some of the animations looks somewhat different from the original one.

## Session 2:
This session will involve 1 player
_### User:_
Heriot-Watt University student aged 26 years, who enjoys the mobile gaming and racing games
_### Pictures:_

![WhatsApp Image 2022-11-30 at 3 19 39 PM (1)](https://user-images.githubusercontent.com/62905743/204837556-040ba607-9d0d-4ee1-ab62-88bce68fced4.jpeg)
![WhatsApp Image 2022-11-30 at 3 19 39 PM (2)](https://user-images.githubusercontent.com/62905743/204837586-4c0e6cdc-7b74-45fe-83c1-675d09dabcca.jpeg)

_### Observation Notes:_
When the player enters the map they should shoot the enemies and should takedown the enemies from behind. The player commented the game mode was awesome after playing the game. He mentioned that it will be more nice if there are more weapons to try and some scoreboard after killing the enemies.
_### Reflection:_
When i create the game i want the game to be played by all my friends and like it. I understand the goals for that. However in this prototype there are some minor bugs to be resolved. As this prototype is for showing some of the main mechanics of my upcoming game. So my main motive is not for tracking the score after killing the enemies. I want to implement number of various ways to tackle the enemies. So for that reason i haven't created any HUD for scoreboard.

## Session 3:
This session will involve 1 player
_### User:_
Heriot-Watt University student aged 28 years, who is my classmate and have some experience in online gaming
_### Observation Notes:_
Tried to takedown the enemy from behind and suddenly enemy turned towards him but the animation was played for takedown and the player got stuck.
_### Reflection:_
When i created the takedown mechanism, I used LineTraceByChannel method for tracing the enemy and after i used some methods to detect the enemy is whether towards him or away from him. So in this session the player went near to the enemy at the same when he is in transition to rotate towards him. So the player got an option for takedown but it shouldn't. So there was a crash between the both animations and player got stuck. Later i decreased the animation length for rotation to the enemy and problem got solved.

## Session 4:
This session will involve 1 player
_### Setup:_
The location will take place in a room. A laptop, mouse and table will be used during the setup.
_### User:_
Heriot-Watt University student aged 21 years, who is my classmate and have some experience in gaming
_### Pictures:_
![WhatsApp Image 2022-11-30 at 3 08 22 PM](https://user-images.githubusercontent.com/62905743/204837711-ddad8ee5-f1f9-43b0-ba24-17952b6fa40c.jpeg)

![WhatsApp Image 2022-11-30 at 3 08 23 PM](https://user-images.githubusercontent.com/62905743/204837695-c9d44c0a-2d53-4e91-afe7-3bd19e416b24.jpeg)

_### Observation Notes:_
The bullet firing is not accurate enough. There is no crosshair for aiming on the enemy.
_### Reflection:_
I mainly concentrated on the AI mechanism of enemy to find and kill the player and later i focused on the cover system and takedown system. There are some minor bugs in weapon system as I used ProjectileMovement for the bullet. The bullets are not so accurate enough. Later I will create a custom function for bullet and will do some minor changes in the bullet physics so that the bullet will be more accurate. And will add the crosshair whenever the player holds a weapon.


Consent Forms:
[Naveen_Playtesting-Template_Consent_Form_ Shahid.docx](https://github.com/naveen-nunnaguppala/Game-Design/files/10124564/Naveen_Playtesting-Template_Consent_Form_.Shahid.docx)
[Naveen_Playtesting-Template_Consent_Form_ ahan.docx](https://github.com/naveen-nunnaguppala/Game-Design/files/10124567/Naveen_Playtesting-Template_Consent_Form_.ahan.docx)
[Naveen_Playtesting-Template_Consent_Form_ AKSHAY.docx](https://github.com/naveen-nunnaguppala/Game-Design/files/10124568/Naveen_Playtesting-Template_Consent_Form_.AKSHAY.docx)
[Naveen_Playtesting-Template_Consent_Form_ SANDHYA.docx](https://github.com/naveen-nunnaguppala/Game-Design/files/10124570/Naveen_Playtesting-Template_Consent_Form_.SANDHYA.docx)
