## About the game
* Title: Sumobot
* Genre: 2D arcade
* View: Top-down
* Platform: Web
* Age: 13+ 

## Game Summary 
In Sumobot, a player control a robot, compete another opponent by pushing the other opponent's robot out from the arena. The arena is circle-shaped, and there is limited timer of 60 seconds for each round. The game will be played as best-of-5 rounds. There are 3 player modes: PvP, PvAI, and AIvAI. There are 2 action turn modes: real-time and simultaneous turn-based (STB). There are three control modes: UI buttons, live code, and AI script. All winning converts to XP or coins, and can be used in the in-game market. The items can be mixed to produce new items (fusion). 

## Unique Points 
* Easy to play 
* Various turns, player, and control modes  
* In-game market and evolvable inventory feature
* Robot Customization feature 
* Level editor feature 
* Learning course and template provided 
* Open source, community-based, competitive 

## Game flow  
 The main flow of the game: `Splash` -> `Main Menu` -> `Game Mode` -> `Turn Mode` -> `Control Mode` -> `Gameplay`.  
 ![Scene flow](https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/sumobot.png) 

* ### Splash  
  Show the logo of the game team. Use simple built-in fade-in and out.  
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/1%20splash.png" width="400" title="Splash" alt="Splash"/> 

* ### Main Menu  
  For now, show 3 buttons: `Exit`, `Settings`, and `Play`. `Settings` button lets the player changes the volume, Exit button lets the player exits the game app, while `Play` will take the player to the `Game Mode` scene.  
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/2%20main%20menu.png" width="400" title="Main Menu " alt="Main Menu "/>

* ### Game Mode  
  There are two game modes: Campaign and Multiplayer. There is a back button to  direct the player to the previous menu.  
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/3%20game%20mode.png" width="400" title="Game Mode" alt="Game Mode"/> 

* ### Campaign  
  For now, there are 1 tutorial campaign + 2 actual campaigns (maps). The 2 actual campaign maps are still locked. First campaign will be unlocked only after player finishes the tutorial, and second campaign after the first campaign is completed. For now, for each campaign map will have 3 campaign battles. There is a back button to  direct the player to the previous menu.  
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/4%20campaign.png" width="400" title="Campaign" alt="Campaign"/> 

  * **Campaign Map**  
    As we mention, each campaign map contains 3 independent battles. Let's say Campaign 1.1 <subtitle>, 1-2 <subtitle>, and 1-3 <subtitle>. Each campaign also introduce the modes of the game: turn mode, control mode, and player mode. The idea is to introduce the player with the game feature smoothly. Only after all campaigns are played, the multiplayer mode will be unlocked. There is a back button to  direct the player to the previous menu.  
    <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/6%20campaign%20map.png" width="400" title="Campaign Map" alt="Campaign Map"/> 

* ### Turn Modes  
  There are 2 types of turn mode: Fast (real-time) and Strategic (simultaneous turn-based). In Fast mode, the live command control mode is blocked. Otherwise, it will be chaotic. Initially, only UI Buttons control mode is unlocked. While the other modes will be unlock according to the required campaigns played. There is a back button to  direct the player to the previous menu.  
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/7%20turn%20mode.png" width="400" title="Turn Modes" alt="Turn Modes"/> 

* ### Player Modes (Multiplayer)  
  There are two types of player mode, one is single player (campaign) and another is multiplayer (player vs player (PvP), player vs AI (PvAI), and AI vs AI (AIvAI)). In AIvAI, player are facilitated with an AI submission system. So they can create their own AI and watch the game instead of play it manually. There is a back button to  direct the player to the previous menu. The online multiplayer mode is unlocked after all tutorials are completed. The player mode names could be change. For instance: `Junior` (PvP), `Commander` (PvAI), `AI Engineer` (AIvAI).   
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/5%20player%20mode.png" width="400" title="Player Modes" alt="Player Modes"/>  

* ### Control Modes  
  There are 3 control options: 1. UI Button: where player simply just press the buttons (either in-screen, joystick, or keyboard buttons) to do the actions like most games, 2. Live Code: player do the actions by writing live command to move the robot, and 3. AI script: instead of playing it, player create AI by submit their AI script in our AI submission system. The second and third mode reflects our noble purpose to motivate player to learn to write a code. There is a back button to  direct the player to the previous menu.  
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/8%20control%20mode.png" width="400" title="Control Modes" alt="Control Modes"/> 

* ### Gameplay  
  * **Pre-Battle**  
  This scene shows the robot's stats and player's stats with an overlay background. This scene also show the in-game modes, such as player mode, turn mode, and control mode.   
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/9%20pre-battle%20screen.png" width="400" title="Pre-Battle" alt="Pre-Battle"/> 

  * **Battle**  
  This is the main scene of the game. There are several main UI: robots, scores, timer, robots' skill, and live command field (for further development). There is also one option buttons on the corner, and one of the sub-buttons direct player to the main menu. In that case, confirmation window popped-up, then player considered abanddon the game. There should also be a UI near the timer or score board to show the rounds.  
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/10%20battle.png" width="400" title="Battle" alt="Battle"/> 

  * **Post-Battle**  
  This scene shows the after battle stats. Put the winner highlighted and the defeated robot slightly on the side. There is a back button to  direct the player to the previous menu/ main menu. 
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/11%20post-battle.png" width="400" title="Post-Battle" alt="Post-Battle"/> 

## Game Mechanics 
* ### Robot Stats 
  A robot has a base robot stats and history stats.  
  * **Base Robot Stats**:
    * Move speed: 4
    * Rotation speed: 200
    * Dash speed: 10
    * Dash Duration: 0.5 
    * Dash cooldown: 1s
    * Stop delay: 0.5
    * Slowdown rate: 2 
  * **History Stats**:
    * Number of Battles
    * Number of Wins
    * Number of Loses
    * Number of Win Rounds 
    * Number of Lose Rounds 
    * Number of Win Rounds 
    * Win-collide ratio 

* ### Actions 
  Sumobot is extremely simple to play, but yet offers strategic move patterns to master. There are only 4 actions the player can do: 
  * **Accelerate**: Robot accelerates forward for short distance and slow speed. 
  * **Turn (left or right)**: Robot rotates to left or right side. It can also move forward depending on the current acceleration. 
  * **Dash**: Robot accelerates forward for longer distance and faster speed. 
  * **Special skill**: Depends on the skill, robot can do special ability to enhance the winning rate. For now, there is only 2 special skill, Boost and Stone. See the Skill rules below. 
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/12%20control%20buttons.png" width="600" title="Actions" alt="Actions"/> 

* ### Rules  
  * **Battle Rules**  
    * **Rounds**: Each battle is played for 3 rounds and each round must have a winner by deciding who is closest to the middle of area (for current development). 
    * **Timer**: Each round is played for 60 seconds. With the 10 seconds for the initial preparation before the 60 seconds-timer starts. The color of the timer font will change according to the condition of the timer closer to 0 seconds. For example, green color on 60-30s, orange on 29-15s, and red on 14-0s. The text may also shaken a little. Except single player (campaign) mode, there is no pause in timer in this game. 
    * **Win-lose Condition**: There are 2 ways to win: 1. Push the enemy robot or let it move out of the arena, or 2. Stay closer to the middle of arena when the timer goes to 0s. Because in the current development, there is no draw.  

  * **Action Rules** 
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

  * **Other Physics Rules** 
    * **Collision**: When a robot A hit opposing robot B, the robot B will bounce relative to the reflective direction and the magnitude of the last velocity of robot A. However, the physic when dashing is not yet decided (TBD). 
    * **Slowing Down**: If there is no input action (except just turning) and there stopping delay timer is reached, robot start to slowing down until it stops. 

  * **Item Fusion Rules**: TBD - technical on the stats and combinations

* ### Game States 
  * **Main States**: Controlling the flow of the game with by managing the main states. 
    * **GameAppState**: {`SPLASH`, `MAINMENU`, `GAMEMODE`, `CAMPAIGN`, `MULTIPLAYERMODE`, `CAMPAIGNMAP`,  `TURNMODE`, `CONTROLMODE` }
    * **GameplayState**: { `PREBATTLE`, `BATTLE`, `POSTBATTLE` }

  * **Mode States**: Remember we also have mode states to manage. 
    * **PlayerModeState**: { `PVP`, `PVAI`, `AIVAI` }
    * **TurnModeState**: { `FAST-RT`, `STRATEGIC-STB` }
    * **ControlModeState**: { `BUTTON`,  `LIVECOMMAND`,  `AISCRIPT` }. We try to avoid the multiple usage of control modes for current development. 

  * **In-Battle States**: Don't forget these as well. 
    * **TurnOrderState**: { `ROBOT1`, `ROBOT2` }
    * **SkillState**: { `AVAILABLE`, `COOLDOWN` }
    * **RoundWinnerState**: { `ROBOT1`,  `ROBOT2` }
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/13%20gamestate.png" title="Game States" alt="Game States"/>  

* ### Game features Detail: 
  * **Market**: TBD
  * **Live Command**: Please, refer to this [TDD page](https://github.com/ardiawanbagusharisa/sumobot/wiki/Technical-Design#live-command-control-module) instead. 
  * **AI Script**: TBD 
  * **Environment**: TBD 
  
* ### Other mechanics : TBD <Log System>

## Campaigns
Each campaign level including the tutorial has these information: 
| Name of level | Details |
| --- | --- |
| **Objective**: | objective/ goal of the level. |
| **Required**: | required level to complete before able to play this level. |
| **Unlock**: |  the level that will be unlocked upon this level completion. |
| **Player mode**: | the multiplayer mode in this level: `PvP`, `PvAI`, or `AIvAI`. |
| **Turn mode**: | the turn order mode used in this level: `Fast` or `Strategic`. |
| **Control mode**: | the control mode used in this level: `UI Button`, `Live Command`, or `AI Script`. |

This is the summary of all campaigns: 
| Campaign | Main Topic |
| --- | --- |
| Tutorial 1.1 | Basic control and rules. |
| Tutorial 1.2 | Turn modes. | 
| Tutorial 1.3 | Control modes. | 
| Tutorial 1.4 | Player modes. | 
| Campaign 1 | Solo player mode. | 
| Campaign 2 | Turn modes. | 
| Campaign 3 | Control modes. | 
| Campaign 4 | Player modes. | 

* ### Tutorial 
| Tutorial 1.1 | Details |
| --- | --- |
| **Objective** | Introduce basic control & rules |
| **Required** | - | 
| **UnLock** | Tutorial 1.2 |
| **Player Mode** | PvAI |
| **Turn Mode** | Fast |
| **Control Mode** | UI Buttons |
| **Descriptions** | Show the player how to move (accelerate, turn, and dash) by highlighting 3 different highlighted points with circles before the timer runs out. Show also the basic rules regarding the time start, time end, and out of arena. `This may need custom tutorial class or structure, with the attribute: task, timer, some confirmation button.` | 

| Tutorial 1.2 | Details |
| --- | --- |
| **Objective** | Introduce turn modes |
| **Required** | Tutorial 1.1 | 
| **UnLock** | Tutorial 1.3 |
| **Player Mode** | PvAI |
| **Turn Mode** | Fast, Strategic |
| **Control Mode** | UI Buttons |
| **Descriptions** | Show the player two different modes of turn. First, show the Fast (real time ) mode when the player control the game in real time with the objetive to push enemies out of arena. Second, show how to play with Strategic mode (simultaneous turn-base), with the same objective, but turn-by-turn (not real time). Simple AI that move slow and sometimes dash the player is needed. Use UI button as control. |

| Tutorial 1.3 | Details |
| --- | --- |
| **Objective** | Introduce control modes |
| **Required** | Tutorial 1.2 | 
| **UnLock** | Tutorial 1.4 |
| **Player Mode** | PvAI |
| **Turn Mode** | Fast, Strategic |
| **Control Mode** | UI Buttons |
| **Descriptions** | First, show the player how to use default UI button just like in tutorial 1. Second, show how to use live command as control mode. For now, live command is only available on Strategic mode (STB). `However we may also implement it in real-time mode but with cooldown so that everyone is at similar time ticking.` Third, introduce the player with how to use AI script. Create a simple visual that let the player senses being a programmer by letting them to edit some parameters and write some functions, and then save it and upload it. Let the player evaluate by observing the result, then adapt. |

| Tutorial 1.4 | Details |
| --- | --- |
| **Objective** | Introduce player modes |
| **Required** | Tutorial 1.3 | 
| **UnLock** | Campaign 1.1 |
| **Player Mode** | PvAI |
| **Turn Mode** | Fast, Strategic |
| **Control Mode** | UI Buttons |
| **Descriptions** | Show 3 different player modes: PvP, PvAI, and AIvAI. For current development, PvP is only for local multiplayer. The online multiplayer is still locked. For PvP tutorial, just let the player move both robots using different control buttons. For the PvAI, create simple and slow robot that try to follow the path to run from the player. `This also means that we need follow-path mechanism.` For the AIvAI, similar to tutorial 3, create a simple visual that let the player senses being a programmer by letting them to edit some parameters and write some functions, and then save it and upload it. |

* ### Campaign 1 - Get start with solo player
  * **Campaign 1.1** -> Win 1 battle (3 rounds) over dummy -> Reward: Currency & XP (TBD).  
  * **Campaign 1.2** -> Win 1 battle (3 rounds) over easy enemy.  
  * **Campaign 1.3** -> Win 1 battle (3 rounds) over medium enemy.  
  * **Campaign 1.4** -> Win 3 rounds by staying in the center of arena until time over, over hard enemy  
  * **Campaign 1.5** -> Win 1 battle (3 rounds) over hard enemy.  
[Todo] This should be detailed later.  

* ### Campaign 2 - Turn modes
  * **Campaign 2.1** -> Win 1 battle (3 rounds) over medium enemy in fast mode. 
  * **Campaign 2.2** -> Win 1 battle (3 rounds) over medium enemy in strategic mode.
  * **Campaign 2.3** -> Win 1 battle (4 rounds) over medium enemy in fast mode. 
  * **Campaign 2.4** -> Win 1 battle (4 rounds) over medium enemy in strategic mode. 
  * **Campaign 2.5** -> Win 1 battle (5 rounds) over medium enemy in strategic mode.  
[Todo] This should be detailed later.  

* ### Campaign Map 3 - Control modes  
  * **Campaign 3.1** -> Win 1 battle (3 rounds) over medium enemy in fast mode using button. 
  * **Campaign 3.2** -> Win 1 battle (3 rounds) over easy enemy in fast mode using live command.
  * **Campaign 3.3** -> Win 1 battle (3 rounds) over medium enemy in strategic mode using live command. 
  * **Campaign 3.4** -> Win 1 battle (3 rounds) over dummy in fast mode using AI script (template provided, require minimal change). 
  * **Campaign 3.5** -> Win 1 battle (3 rounds) over easy enemy in strategic mode using AI script (template provided, require minimal change).
[Todo] This should be detailed later.  

* ### Campaign Map 4 - Player modes  
  * **Campaign 4.1** -> Play 2 battles of local multiplayer, invite some friends.  
  * **Campaign 4.2** -> Play 1 battles of online multiplayer.
  * **Campaign 4.3** -> Play 1 battle of PvAI as player. 
  * **Campaign 4.4** -> Play 1 battle of PvAI as AI. 
  * **Campaign 4.5** -> Play 1 battle of AIvAI.  
[Todo] This should be detailed later.  

## Visual & Sound 
* ### Visual styles 
  The visual style is not decided yet, but, probably between these two: pixel art or simple flat, both with vibrant colors. Refer to this [Visual Style.pdf](https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Visual%20Style.pdf).
* ### SFX 
  Most probably, all sound effect will be made using [Bfxr](https://www.bfxr.net/). So far, here are the list of the sound effects needed. 
  * **General UI**:
    * Button pressed, hovered
    * Exit button pressed, or negative button pressed 
    * Pop-up in, Pop-up out 
    * Scene transition 
  * **Gameplay**: 
    * Timer start, timer end, timer closing to end 
    * Robot accelerate, turn, dash, special skill
    * Collision, out of arena, almost collide
    * Winning, losing cheer

## Tools 
* Engine: [Unity](https://unity.com/download), [VS Studio](https://visualstudio.microsoft.com/)  
* CI: [GitBash](https://git-scm.com/downloads), [GitHub](https://github.com/)
* Visual: [Aseprite](https://www.aseprite.org/), [Inkscape](https://www.inkscape.org/)
* Sound: [Bfxr](https://www.bfxr.net/) 

## Log System

### **1. Overview**
The log system in Sumobot is designed to collect data for debugging and player data to create a model for our AI. 

### **2. Objectives**
- Capture player actions & movements
- Store data in a structured format (CSV/JSON) for creating model.

### **3. Architecture**

**LogManager component**

<img width="392" alt="Image" src="https://github.com/user-attachments/assets/a71229d6-2089-4272-8c75-6b13e0eac499" />

#### Explanation
- Game Engine: Sends log data to the Log Manager by executing static functions
- LogManager.Log: Records session, robots, or players into in-memory array / list
- LogManager.Export: Saves all the collected data into CSV/JSON file.

### **4. Usage scenarios**

<img width="356" alt="Image" src="https://github.com/user-attachments/assets/3dbf4995-ac17-40ce-8fe2-e801857da4aa" />

#### Session:
- Logs the timestamp when the session is started and players entered the arena (to know whether there's high latency of players)
- Logs simple actions taken by players to understand the session interactions.
- Logs final winner

#### Robots:

- Logs movements each of given events (realtime = 1s interval)
- Logs activated skills given by players

#### Players:

- Logs movements each of given events (realtime = 1s interval)
- Logs activated skills given by players