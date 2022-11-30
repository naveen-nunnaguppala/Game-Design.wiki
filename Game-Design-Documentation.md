# INVASION
### _TAG LINE: Run. Hide. Survive._
### GAME CONCEPT
A stealth based 3D game in which player needs to hide from aliens and destroy the portals.

The aliens are invading the planet earth and they need your help to stop them. Your mission is to find and destroy all the portals before they reach your base. You can use various weapons such as grenade launcher, machine gun to distract them.
### 3RD PERSON
The player will be able to switch between 3rd person and the aiming view at any time during gameplay. This will allow for a more dynamic experience where you can see what’s happening around you, but also take advantage of your enemies’ blind spots.
### TARGET AUDIENCE
This game is targeted to a very large audience. It is targeted towards ages 13 and up. This is because it has a lot of educational value in it, and it also has some fun aspects to it.

The main purpose of this game is to make people learn about the different parts of a stealth game, such as being able to walk around undetected and be able to use your environment for cover while you are fighting. Another thing that this game teaches is how to create different types of traps such as hiding under boxes or using other things around you as cover while you are hiding from enemies.

This game also teaches you about what it means to be “quiet” or “loud” so that you know when to use those commands when you want to get along with someone or when there is an enemy nearby who might hear your footsteps or see some movement out of the corner of their eye.

This game also teaches you how to run away from enemies or sneak up on them so that they can't see you coming until it's too late for them!
### GENRE
The game is going to be an action-Drama. It is taking characteristics from Alien games, and other single player games.

The game will feature a stealth based gameplay, where the player has to hide behind the walls and shoot his enemies when they are not looking.

The player will also have an inventory system where he can carry around weapons, ammunition, and health items that can heal him from his wounds. He also has a backpack that he can use for carrying around items like ammunition and food.
### STORY
The story begins with a couple who play a survival game (Aliens). They dream of a world that perfectly resembles the game they are playing at the time. A large comet also collides with Earth's atmosphere at the same moment, resulting in severe damage to homes across the globe. As a result, inhabitants are urged to relocate as they leave their city. The couple encounters some sounds and motions close to the comet, which arouses their attention. They investigate an area nearby and discover some aliens who are building a portal to another world.
## GAME PLAY
### OBJECTIVES
In the game, you will have to survive and hunt in order to gather resources and rebuild your home base.

The game is set in a post apocalyptic world where all communication between stations has been lost. You must use your imagination and skills to survive this dangerous environment.

In the game, you will have to destroy the portals and communication between the stations. You will have to survive and hunt in order to gather resources and rebuild your home base.

There are many different types of enemies that you will face during the game that can prove very dangerous for you if they attack you directly or if they start attacking your base.
### GAME PROGRESSION
Every alien has special abilities and will become more powerful as the player progresses to later levels. They must survive from these aliens and complete objectives in order to succeed. This game is suitable for all players regardless of their skill level.
### CHALLENGE STRUCTURE
Aliens will be having the high tech compared to the humans. The bodysuit and the weapons will be keep on upgrading in the upcoming levels so that the player has to be more stealthy and tactical. 

Aliens with different AI Sensing abilities (In this prototype, aliens have the AI Hearing & AI Sight abilities to attack the player). In further development aliens will have AI Damage Sensing and AI Touch abilities.

### GAME FLOW
![4a571db6-eb39-4ff4-b755-190214156a75](https://user-images.githubusercontent.com/62905743/204792994-359ed208-df06-4ecd-bedb-1abdec8e63f1.jpeg)
<br>Level 1 - Day<br>
Level 2 - Normal<br>
Level 3 - Night<br>
## GAME WORLD
![image](https://user-images.githubusercontent.com/62905743/204806534-3f4e9793-d61d-4eac-8aa1-d9d99300d5b1.png)
![image](https://user-images.githubusercontent.com/62905743/204806741-81558a53-19fb-4846-86db-c69ebfaaac16.png)
![image](https://user-images.githubusercontent.com/62905743/204807110-b10e6d3f-3b60-477e-a7bb-6684d22d1811.png)
![image](https://user-images.githubusercontent.com/62905743/204807221-03b5f8a2-0d80-4f5f-9bc1-1553c6e9dd41.png)
![image](https://user-images.githubusercontent.com/62905743/204807430-3e0d030d-7fc8-4001-86e4-e19bf4345955.png)


## CHARACTER
### ALIEN (VER 1.0)
•	Turns
•	Body Armor
•	Normal HP 
•	Attack & Defence
•	Accurate Aiming
•	Can’t Jump
•	Weak Helmet Shield
•	Can’t survive in sunlight
### Reference Image
![image](https://user-images.githubusercontent.com/62905743/204808479-b0863898-c384-4607-bf12-7f806a33b9de.png)


### ALIEN (VER 2.0)
•	Turns
•	Body Armor
•	High HP 
•	Attack & Defense
•	Accurate Aiming
•	Can’t Jump
•	Heavy Helmet Shield
•	Can’t survive in sunlight
•	Throws special cluster charges
### Reference Image
![image](https://user-images.githubusercontent.com/62905743/204808576-b4a4f71d-c99b-4e7b-9ad8-438678bf00c7.png)

## MECHANICS
### RULES
•	Two Modes- Day/Night
In Day – Sunlight affects them. So, player should shoot the helmet to get them expose to the sunlight which will kill them.
 In Night – Aliens have the sharp eyesight from dawn to sunrise. So, players must play stealth.
•	Aiming to the body will decrease the HP but it takes lots of ammo due to the body armour
•	Aiming to the head will break the helmet shield.
•	Man-made guns don’t damage the aliens due to the latest tech bodysuit
•	Player can distract the aliens by using man-made guns or grenades by making sound or shooting some explosives.

### PHYSICS
## Bullet Physics
Bullet object (Sphere static mesh in the prototype) attached to the gun starting point. And implemented ProjectileMovement Component in the Bullet blueprint. 
In the projectile settings, change the value of Initial speed and Max speed accordingly (In prototype it's 3000 for both parameters) and change the gravity value to effect the projectile motion of the bullets (In prototype it's 0)

## AI
### Enemy AI
Implemented Patrolling State, Caution State and Chasing the player state in prototype.<br>
Enemies can hear the player when the player sprint near them and if they walk or ran across the puddles and enter into the caution state and investigate the last sound position, If they able to see the player in that position they gonna chase the player or else the enemy will search for player for few seconds in all the directions and will go back to the patrol state.
### AI Sight
Enemies will start chasing player after they saw the player in their line of sight
### AI Hearing
Enemies will start moving towards the location in caution state (low walk speed) and when they see the player in their line of sight they gonna start chasing player.

### ACTIONS
•	Turns
•	Walk / Jump / Run
•	Attack & Defense
•	Stealing
•	Man-made weapons 
•	Weak Armor
•	Throw Grenades
•	Distracting Aliens

## COMBAT
### Takedown System
Player can takedown the enemy from back while he is in the range by pressing F key
![Screenshot (587)](https://user-images.githubusercontent.com/62905743/204810173-0cf5ad21-08c0-4e9b-bc81-23723dc4cb3b.png)
![Screenshot (588)](https://user-images.githubusercontent.com/62905743/204810213-83716093-e33a-48e9-ad27-044b64ba5fe8.png)
![Screenshot (589)](https://user-images.githubusercontent.com/62905743/204810225-7aed6c9c-67d9-44e8-bb06-6aca19498247.png)

### Shooting System
Player can shoot the enemy and damage to kill them. 
![Screenshot (579)](https://user-images.githubusercontent.com/62905743/204810303-4a2953b9-53c2-4cf2-aa33-fa71b0ea9ad0.png)
![Screenshot (583)](https://user-images.githubusercontent.com/62905743/204810338-78a1532a-ffb9-44f4-aec3-fee81d6ecc9a.png)

### Cover System
Player can take cover to hide from the enemies and can able to takedown from behind or shoot them.
![Screenshot (584)](https://user-images.githubusercontent.com/62905743/204810368-d3722083-2be7-468d-aed8-167604460fb4.png)
![Screenshot (585)](https://user-images.githubusercontent.com/62905743/204810385-b3615d73-e8f6-44b2-a5ca-018400936f90.png)

## LEVELS
### EASY
In the playtesting prototype, there will be 3 types of gameplay modes namely Easy, Standard and Suicide Mode.<br>
Easy Mode- It is totally in day light environment and aliens have less accuracy while aiming and AI sensing radius will be less so that the player can sprint away from the aliens or can takedown the alien from back so easily

### NORMAL
It is timer mode for both the day & night environment and aliens AI sensing abilities change according to the time and at night the AI senses are at max level. 
### SUICIDE
It is totally in night environment and aliens have high accuracy while aiming and AI sensing radius will be more so that the player have to be careful while sprinting or walking across the puddles

## INTERFACE
### CONTROL SYSTEM
Movement - W A S D<br>
Jump - Space<br>
Sprint - Left Shift<br>
Crouch - C<br>
Prone - Hold C<br>
Fire - Left Mouse Button<br>
Reload - R<br>
Aim - Right Mouse Button<br>
Cover - Q<br>
Takedown - F<br>
## APPENDICES