> [!NOTE]
> Please, make sure you have read the developers page before starting to contribute. 

# 1. About 
## 1.1 About the game
* Title: Sumobot
* Genre: 2D arcade
* View: Top-down
* Platform: Desktop
* Age: 13+ 
* Engine: Unity, C#

## 1.2 Game Summary 
In Sumobot, a player controls a sumo robot, compete another opponent by pushing the other opponent's robot out from the arena. The arena is circle-shaped, and there is limited timer of 60 seconds for each round. The game will be played as best-of-1, best-of-3, and best-of-5 rounds. There are 3 player modes: PvP, PvAI, and AIvAI. There is only one mode of gameplay: real-time. There are three control modes: UI buttons, live command, and AI script. All winning converts to XP or coins, and can be used in the in-game market. 

Currently we have only implemented offline, local multiplayer mode. Player may choose to control the Sumo robot using one of these: UI buttons, live command, or AI script. When choosing UI buttons, players can also use keyboard keys. While using live command (especially when both players are using the same live command as inputs), players may switch manually after a player done performing one command because we have not implemented the turn mechanism yet. 

## 1.3 Unique Points 
* Easy to play 
* Various round, player, and control modes  
* In-game market 
* Robot Customisation feature 
* Learning course and template provided 
* Open source, community-based, competitive 
* Future features: Level editor and evolvable inventory feature

# 2. Game flow  
The main flow of the game: `Splash` -> `Main Menu` -> `Game Mode` -> `Control Mode` -> `Gameplay`.  
*Currently we have only real time mode.  
![Scene flow](https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/sumobot.png) 

## 2.1 Splash  
Show the logo of the game team. Use simple built-in fade-in and out.  

## 2.2 Main Menu  
For now, show 3 buttons: `Exit`, `Settings`, and `Play`. `Settings` button lets the player changes the volume, Exit button lets the player exits the game app, while `Play` will take the player to the `Game Mode` scene.  

## 2.3 Game Modes  
In the future, there will be two game modes: Campaign and Multiplayer. But, so far we have implemented the offline multiplayer. There is a back button to  direct the player to the previous menu.  

## 2.4 Player Modes (Multiplayer)  
There will be two types of player mode, one is single player (campaign) and another is multiplayer (player vs player (PvP), player vs AI (PvAI), and AI vs AI (AIvAI)). But so far, we have only implemented offline multiplayer. In AIvAI, player are facilitated with an AI submission system. So they can create their own AI and watch the game instead of play it manually. There is a back button to  direct the player to the previous menu. The online multiplayer mode is unlocked after all tutorials are completed. The player mode names could be change. For instance: `Junior` (PvP), `Commander` (PvAI), `AI Engineer` (AIvAI).   

## 2.5 Control Modes  
There are 3 control options: 1. UI Button: where player simply just press the buttons (either in-screen, joystick, or keyboard buttons) to do the actions like most games, 2. Live Code: player do the actions by writing live command to move the robot, and 3. AI script: instead of playing it, player create AI by submit their AI script in our AI submission system. The second and third mode reflects our noble purpose to motivate player to learn to write a code. There is a back button to  direct the player to the previous menu.  

## 2.6 Gameplay  
### 2.6.1 Pre-Battle  
This scene shows the robot's stats and player's stats with an overlay background. This scene also show the in-game modes, such as player mode, turn mode, and control mode.   

### 2.6.2 Battle 
This is the main scene of the game. There are several main UI: robots, scores, timer, robots' skill, and live command field (for further development). There is also one option buttons on the corner, and one of the sub-buttons direct player to the main menu. In that case, confirmation window popped-up, then player considered abandon the game. There should also be a UI near the timer or score board to show the rounds.  

### 2.6.3 Post-Battle  
This scene shows the after battle stats. Put the winner highlighted and the defeated robot slightly on the side. There is a back button to  direct the player to the previous menu/ main menu. 

## 2.7 Robot Customization 
Before the gameplay, players may configure their robots appearances. Player may change the visual of the wheels, main body, and accessory. There will be a preview to help the player visualize their customization.   
[Customization image]

# 3. Game Mechanics 
## 3.1 Robot Stats 
A robot has a base robot stats and history stats.  

### 3.1.1 Base Robot Stats
* Move speed: 4
* Rotation speed: 200
* Dash speed: 10
* Dash Duration: 0.5 
* Dash cooldown: 1s
* Stop delay: 0.5
* Slowdown rate: 2 

### 3.1.2 History Stats
* Number of Battles
* Number of Wins
* Number of Loses
* Number of Win Rounds 
* Number of Lose Rounds 
* Number of Win Rounds 
* Win-collide ratio 

## 3.2 Actions 
Sumobot is extremely simple to play, but yet offers strategic move patterns to master. There are only 4 actions the player can do: 
* **Accelerate**: Robot accelerates forward for short distance and slow speed. 
* **Turn (left or right)**: Robot rotates to left or right side. It can also move forward depending on the current acceleration. 
* **Dash**: Robot accelerates forward for longer distance and faster speed. 
* **Special skill**: Depends on the skill, robot can do special ability to enhance the winning rate. For now, there is only 2 special skill, Boost and Stone. See the Skill rules below. 
[Control image]

## 3.3 Rules  
### 3.3.1 Battle Rules  
* **Rounds**: Each battle is played for 3 rounds and each round must have a winner by deciding who is closest to the middle of area (for current development). 
* **Timer**: Each round is played for 60 seconds. With the 10 seconds for the initial preparation before the 60 seconds-timer starts. The color of the timer font will change according to the condition of the timer closer to 0 seconds. For example, green color on 60-30s, orange on 29-15s, and red on 14-0s. The text may also shaken a little. Except single player (campaign) mode, there is no pause in timer in this game. 
* **Win-lose Condition**: There is only one way to win: push the enemy robot or let it move out of the arena. In case both robots survived, no winner.   

### 3.3.2 Action Rules
* **Robot Physic default**: In Unity's RigidBody2D some parameters need to be set up. 
  * `Body type: Dynamic`
  * `Simulated: check (✓)`
  * `Mass: 1`
  * `Linear Damping: 0` 
  * `Angular Damping: 0`
  * `Gravity scale: 0`
  * `Collision detection: Continuous` 
* **Accelerate**: move forward the robot by move speed as long as the player press the button to accelerate. Formula -> `linear velocity` of robot's rigidbody `= up direction * move speed`. If dashing, replace the move speed by `dash speed`. 
* **Turn**: rotate the robot to the new direction based on how long the player press the turn button (left or right). Formula -> `rotation = -+ rotation speed x delta time`, then do `transform rotation on (0,0,rotation)`. To make the robot can still move forward while also turning when it still has a velocity (when the buttons are unpressed), modify the rigidbody's `linear velocity` to `linear velocity x up transform`. <- But this may create bug, therefore we also need to manage the movement by considering the last collision time. 
* **Dash**: When the player push the dash button and if only the dash is available (not in cooling down), dash is performed. The dash will be available again after the cooldown time is finish. 
* **Skill**: Depends on the skill type. Player needs to be careful because it can be a double-sided sword. 
  * **Boost**: Similar to Dash but faster `speed=15`, longer `duration=1`, and longer `cooldown=10`. 
  * **Stone**: When activate, the opposing robot will move further upon collision (1.5 further distance). 

### 3.3.3 Other Physics Rules
* **Collision**: When a robot A hit opposing robot B, the robot B will bounce relative to the reflective direction and the magnitude of the last velocity of robot A. However, we may also apply a random value to make the collision a little more unpredicted.
* **Slowing Down**: If there is no input action (except just turning) and there stopping delay timer is reached, robot start to slowing down until it stops. 

## 3.4 Game States 
### 3.4.1 Main States
Controlling the flow of the game with by managing the main states.  
* **GameAppState**: {`SPLASH`, `MAINMENU`, `GAMEMODE`, `CAMPAIGN`, `MULTIPLAYERMODE`, `CAMPAIGNMAP`,  `TURNMODE`, `CONTROLMODE` }
* **GameplayState**: { `PREBATTLE`, `BATTLE`, `POSTBATTLE` }

### 3.4.2 Mode States
Remember we also have mode states to manage. 
* **PlayerModeState**: { `PVP`, `PVAI`, `AIVAI` }
* **ControlModeState**: { `BUTTON`,  `LIVECOMMAND`,  `AISCRIPT` }. We try to avoid the multiple usage of control modes for current development. 

### 3.4.3 In-Battle States
Don't forget these as well. 
* **TurnOrderState**: { `ROBOT1`, `ROBOT2` }
* **SkillState**: { `AVAILABLE`, `COOLDOWN` }
* **RoundWinnerState**: { `ROBOT1`,  `ROBOT2` }
<img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/13%20gamestate.png" title="Game States" alt="Game States"/>  
  
# 4. Aesthetics  
## 4.1 Visual styles 
The visual style is not decided yet, but, probably between these two: pixel art or simple flat, both with vibrant colors. Refer to this [Visual Style.pdf](https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Visual%20Style.pdf).
## 4.2 SFX 
Most probably, all sound effect will be made using [Bfxr](https://www.bfxr.net/). So far, here are the list of the sound effects needed. 
### 4.2.1 General UIs
* Button pressed, hovered
* Exit button pressed, or negative button pressed 
* Pop-up in, Pop-up out 
* Scene transition 
### 4.2.2 Gameplay: 
* Timer start, timer end, timer closing to end 
* Robot accelerate, turn, dash, special skill
* Collision, out of arena, almost collide
* Winning, losing cheer

# 5. Tools 
* Engine: [Unity](https://unity.com/download), [VS Studio](https://visualstudio.microsoft.com/)  
* CI: [GitBash](https://git-scm.com/downloads), [GitHub](https://github.com/)
* Visual: Custom painter, [Aseprite](https://www.aseprite.org/), [Inkscape](https://www.inkscape.org/)
* Sound: [Bfxr](https://www.bfxr.net/) 