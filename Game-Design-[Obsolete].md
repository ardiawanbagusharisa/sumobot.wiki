> [!WARNING]
> This document will be removed soon. 

## About the game
* Title: Sumobot
* Genre: 2D arcade
* View: Top-down
* Platform: Web
* Age: 13+ 

## Game Summary 
In Sumobot, a player controls a robot, compete another opponent by pushing the other opponent's robot out from the arena. The arena is circle-shaped, and there is limited timer of 60 seconds for each round. The game will be played as best-of-5 rounds. There are 3 player modes: PvP, PvAI, and AIvAI. There is only one mode of gameplay: real-time. There are three control modes: UI buttons, live command, and AI script. All winning converts to XP or coins, and can be used in the in-game market. The items can be mixed to produce new items (fusion). 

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

* ### ~Turn Modes~
  Turn modes will be deleted, since we will only apply real-time mode.   
  ~There are 2 types of turn mode: Fast (real-time) and Strategic (simultaneous turn-based). In Fast mode, the live command control mode is blocked. Otherwise, it will be chaotic. Initially, only UI Buttons control mode is unlocked. While the other modes will be unlock according to the required campaigns played. There is a back button to  direct the player to the previous menu.~  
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

---
# **Detailed Design**
---
# **Campaign Level Overview**
For more details about the campaign levels, read the [Campaign Level Details](https://github.com/CHA-NYANN/game/wiki/Campaign-Level-Details) instead.

**Campaign Structure**  
- There is one Tutorial Campaign that must be completed before any other campaigns are unlocked.  
- There are two Campaign Maps initially locked, they become available after completing the previous campaign.  
- Each Campaign Map contains 3 independent battles (campaign battles).  
- Each campaign battle introduces a new gameplay mode progressively.  
- A Multiplayer Mode will only be unlocked after the player completes all campaigns.  
- A "Back" button is available to return to the previous menu.

---

## **Tutorial Campaign**  
This is a mandatory basic training mode designed to introduce the core gameplay of Sumobot before the player enters the main campaign. It includes:

---

## **Tutorial 1-1: Training Area**

| **Section**           | **Details** |
|-----------------------|-------------|
| **Objective**         | - Teach players how to accelerate to move forward. <br> - Teach players how to turn to direct the robot to the target. <br> - Teach players how to dash (sprint) for quick acceleration. <br> - Explain arena rules: <ul><li>Countdown before the match starts</li><li>Time limit for the challenge</li><li>Out-of-bounds rule (leaving the arena counts as a loss)</li></ul> |
| **Required**          | Available from the beginning of the game |
| **Unlock**            | Tutorial 1.2 — Real Combat Basics |
| **Player Mode**       | PvAI |
| **Turn Mode**         | Fast (Real-Time Mode) |
| **Control Mode**      | UI Button (User Interface Controls) |
| **Descriptions**      | - Short instructions shown on how to control the robot. <br> - UI buttons highlight core controls (move, turn, dash). <br> - Timer starts to set a time limit for the challenge. <br> - 3 checkpoint locations highlighted with glowing circles. <br> - Player must pass through all checkpoints before time runs out. <br> - Visual/sound effects give feedback when passing each checkpoint. |
| **Control Teaching**  | **Move Forward / Accelerate** <br> Press the forward button to reach the first checkpoint. <br> **Buttons:** W and PgUp <br><br> **Turning Left / Right** <br> Adjust direction to reach the next checkpoint. <br> **Buttons:** A & D and PgLeft & PgRight <br><br> **Dash / Sprint** <br> Use dash to reach the last checkpoint in time. <br> Dash has a short cooldown. <br> **Buttons:** S and PgDn <br><br> **Special Skill** <br> Player starts with a special skill: “Boost” or “Stone”. <br> AI can also use them later. <br> Long cooldown, so must be used strategically. <br> **Buttons:** Space and Right Ctrl |
| **Arena Basic Rules** | - Countdown 3...2...1 before player can move. <br> - Failing to reach the final checkpoint in time = retry. <br> - Leaving the arena = failure and restart from last checkpoint. |
| **AI Model Used**     | AI Level 1 or 2 |

---


## **Tutorial 1-2: Real Combat Basics**

| **Section**           | **Details** |
|-----------------------|-------------|
| **Objective**         | - Introduce turning system and how turn angles affect combat. <br> - Introduce core gameplay mode: <br> &nbsp;&nbsp;&nbsp;&nbsp;• Fast Mode (Real-Time) → Player directly controls the robot in real time. <br> - Train players in combat mechanics, especially pushing the enemy out of the arena. <br> - Introduce a simple AI enemy that can move and pose minor challenges. |
| **Required**          | Complete Tutorial 1.1 — Training Arena |
| **Unlock**            | Tutorial 1.3 — Advanced Control Modes |
| **Player Mode**       | PvAI |
| **Turn Mode**         | Fast (Real-Time Mode) |
| **Control Mode**      | UI Button (User Interface Controls) |
| **Descriptions**      | **Starting the Tutorial** <br> Players will see brief instructions on turning mechanics and how they affect combat. <br><br> **Real-Time Combat Mode** <br> - Players must push the AI enemy out of the arena within a time limit. <br> - Full real-time control over the robot. <br> - Enemy AI has simple movement patterns: <ul><li>Moves slowly in random directions while avoiding edges</li><li>Occasionally bumps into the player to add challenge</li></ul> <br> - Players must use speed and accurate turning to push the enemy out. <br> - Bad turning may cause the player to fall out instead. <br> - AI tries to survive as long as possible, so players must find effective angles of attack. |
| **Additional Systems**| - **Knockback Effect** → When robots collide, there is a small pushback. <br> - **Arena Boundary** → If a robot crosses the edge, the match ends. <br> - **AI Position Indicator** → On-screen marker helps the player track AI location. |
| **Additional Technology** | - Real-Time Mode requires responsive controls and live collision detection. <br> - AI movement is predictable but not static. <br> - AI has basic logic to avoid edges and react to the player's presence: <ul><li>If near edge, AI might attempt to ram the player.</li><li>If player is too close, AI may back away.</li><li>Collisions trigger knockback effects.</li></ul> <br> - Knockback is balanced for light combat experience. <br> - Visual markers help players make strategic decisions. |
| **AI Model Used**     | Level 3 – Basic Combat AI |

---

## **Tutorial 1-3: Tactical Thinking**

| **Section**           | **Details** |
|-----------------------|-------------|
| **Objective**         | - Introduce 3 control methods in the game: <ul><li>**UI Button (Manual Control)** – Standard method using buttons to act.</li><li>**Live Command (Real-Time)** – Type commands to control the robot directly in real-time.</li><li>**AI Scripting** – Write scripts to automate robot behavior.</li></ul> - Provide strategic control understanding before entering real gameplay. <br> - Introduce basic AI programming for players who want more challenge. |
| **Required**          | Complete Tutorial 1.2 — Real Combat Basic |
| **Unlock**            | Tutorial 1.4 — Player Mode Introduction |
| **Player Mode**       | PvAI |
| **Turn Mode**         | Fast (Real-Time Mode) only |
| **Control Mode**      | - UI Button (User Interface Controls) <br> - Live Command (Real-Time) <br> - AI Script (Basic Programming) |
| **Descriptions**      | Player acts as an observer in this tutorial. <br> Robots are controlled automatically based on the demonstrated control method. <br> Interactive popups explain each system gradually. <br> The goal is to provide a complete understanding before hands-on experience. |
| **Manual Controls (UI Button)** | - A simulation video shows the robot controlled with UI buttons. <br> - Popups explain each button: <ul><li>Arrow keys for turning</li><li>Forward key for movement</li><li>Dash button with cooldown</li></ul> - Enemy AI moves slowly and passively for demonstration. <br> - Popups explain turning precision and dash timing importance. |
| **Live Command Mode (Real-Time)** | - Robot is controlled using live typed commands. <br> - Popups display command usage and results: <ul><li>`MOVE FORWARD`</li><li>`TURN LEFT`</li><li>`DASH NOW`</li></ul> - Command effects appear visually above the robot. <br> - Cooldown between commands is shown with a progress bar. <br> - Typing errors lead to failed actions, which are explained. |
| **AI Scripting Mode** | - Robot runs a basic pre-written AI script. <br> - Player watches how the robot behaves based on logic such as: <br> <pre><code>if (EnemyInFront())<br>{<br>    Dash();<br>}<br>else<br>{<br>    MoveForward();<br>    if (NearEdge())<br>    {<br>        TurnRight();<br>    }<br>}</code></pre> - Popups explain conditional logic and execution flow. <br> - The enemy AI also behaves based on simple logic. <br> - Consequences of unoptimized scripts are demonstrated. <br> - Script editing and retry opportunities are previewed. |
| **Additional Systems** | - Interactive popups appear for each control method. <br> - "Next" and "Replay" buttons are available. <br> - Each demo lasts a maximum of one minute. <br> - Players are asked whether to continue or replay at the end. |
| **AI Module Level**   | Basic AI (Level 1) is sufficient. <br> Players are not required to write or execute AI in this tutorial. <br> Focus is on understanding logic and structure visually. |

---

## **Tutorial 1-4: Player Mode Introduction**

| Section             | PvP (Player vs Player, Local)                                                                                                                                             | PvAI (Player vs AI)                                                                                                                                                                                                                                                                                        | AIvAI (AI vs AI)                                                                                                                                                                                                                                                                                                 |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objective**        | <li>Introduce 3 main gameplay modes:<br> - PvP: Player vs Player on the same device <br><li>Explain how PvP works and the strategy behind local duels <br><li>Pop-ups will appear to explain mechanics during gameplay <br><li>Player only watches this tutorial (non-interactive)              | <li>Introduce PvAI combat where player fights against an automated AI <br><li>AI has movement patterns and difficulty levels <br><li>Teach how to deal with AI behavior through observation <br><li>Pop-ups explain how AI moves and reacts during the match                                                  | <li>Introduce AI vs AI battles where the player submits their AI code <br><li>Player watches their AI fight an enemy AI <br><li>Show difference between well-coded and poorly-coded bots <br><li>Pop-ups explain AI decision-making based on the player’s script                                                 |
| **Required**         | Complete Tutorial 1.3 — Tactical Thinking                                                                                                                                | Complete Tutorial 1.3 — Tactical Thinking                                                                                                                                                                                                                                                                  | Complete Tutorial 1.3 — Tactical Thinking                                                                                                                                                                                                                                                                          |
| **Unlocks**          | Campaign Map 1 — Get Start With Solo Player                                                                                                                              | Campaign Map 1 — Get Start With Solo Player                                                                                                                                                                                                                                                                 | Campaign Map 1 — Get Start With Solo Player                                                                                                                                                                                                                                                                        |
| **Player Mode**      | PvP (Player vs Player, same device)                                                                                                                                       | PvAI (Player vs Environment / AI enemy)                                                                                                                                                                                                                                                                     | AIvAI (Automated AI vs AI, non-playable)                                                                                                                                                                                                                                                                           |
| **Time Mode**        | Fast (Real-Time only)                                                                                                                                                     | Fast (Real-Time only)                                                                                                                                                                                                                                                                                      | Fast (Real-Time only)                                                                                                                                                                                                                                                                                              |
| **Control Mode**     | UI Button (onscreen or keyboard)                                                                                                                                          | UI Button or Live Commands (cooldown-based actions)                                                                                                                                                                                                                                                        | AI Script (player submits code to control robot)                                                                                                                                                                                                                                                                   |
| **Player Controls**  | PC: Player 1 uses WASD, Player 2 uses Arrow Keys <br> Mobile: UI buttons on each side                                                                                    | Manual control via buttons or cooldown live commands                                                                                                                                                                                                                                                       | No control during match, player only edits script                                                                                                                                                                                                                                                                  |
| **AI Required**      | Not required                                                                                                                                                              | <li>Enemy AI: <br> - Easy: Random movement <br> - Medium: Avoid obstacles & attack <br> - Hard: Strategic behavior like baiting, retreating <br><li>AI Pathfinding Required: waypoint or navmesh systems                                                                                              | <li>Player AI Script: Level 1–2 (sensor check, condition, action) <br><li>Enemy AI Script: Level 1 basic logic <br><li>Debug Tool Required: instruction indicator + code validator                                                                                                         |
| **AI Modules Used**  | None                                                                                                                                                                      | Enemy AI: <br> - Level 1: `moveForward`, `turnLeft`, `turnRight` <br> - Level 2: `if (enemyInFront()) dash();` <br> - Level 3: `if (nearEdge()) turnRight(); else chaseEnemy();`                                                                                                                           | Player AI: <br> - Level 1–2: conditional logic, sensor checks, basic decision trees <br> Enemy AI: fixed at Level 1 for this tutorial                                                                                                                                                                              |
| **Script Example**   | Not applicable                                                                                                                                                            | Example of enemy logic: <br> ```if (playerNear()) { dash(); } else { patrol(); }<br>```                                                                                                                                                                                                         | Example of player AI script: <br> ```if (enemyInFront()) { dash(); } else { moveForward(); if (nearEdge()) turnRight(); }<br>```                                                                                                                                                                       |
| **Pop-up Usage**     | <li>Explains basic controls, push mechanics, avoiding edges, and local duel strategy                                                                                         | <li>Explains how enemy AI detects, evades, and attacks <br><li>Shows enemy paths and behaviors <br><li>Teaches player to predict AI movement                                                                                                                                | <li>Explains how each script line triggers robot actions <br><li>Highlights instructions being executed in real-time <br><li>Shows code effect during combat                                                                                                                         |
| **Debug Tools**      | Not required                                                                                                                                                              | Not required                                                                                                                                                                                                                                                                                              | <li>Error highlighter <br><li>Step-by-step command viewer <br><li>Live instruction tracker during AI execution                                                                                                                                                                                         |

---

## **Campaign I — Get Started With Solo Player**

After completing the tutorials, players will enter Campaign 1, which focuses on solo battles against AI to provide real combat experience. Here, players will learn how to deal with AI opponents whose difficulty increases progressively. The campaign also serves to test the player’s understanding of basic attack and defense strategies before moving on to more challenging stages.

**Total Levels:** 5 (C1-1 to C1-5)  
Each level uses a best-of-3 round system (win 2 out of 3 rounds to clear).

**Rewards:** XP & Zenith (ZNT) Game Coins

### **EXPY SYSTEM (Progress XP)**

EXPY is the experience point (XP) system that tracks player progression in Sumobot.  
- Players earn a minimum of 10 XP for every victory.  
- XP gained will increase the player's level. For example, reaching Level 1 (10/10 XP) will level up the player to Level 2.  
- After leveling up, XP resets to 0, and more XP is required for the next level.  
- Player levels and XP are recorded and ranked on the **Leaderboard**, which will be used for matchmaking in future updates.

---

## **Campaign 1-1 — First Real Battle** 

| Section              | Details                                                                                                                                                                      |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objective**         | <li>Provide first real combat experience against a moving AI bot <br><li>Test player’s understanding of movement, attack, and basic strategy <br><li>Introduce "Best of 3 Rounds" system |
| **Required**          | Complete all tutorials                                                                                                                                                       |
| **Unlocks**           | Campaign 1-2 — The Real Challenge Begins                                                                                                                                     |
| **Player Mode**       | PvAI — Dummy Bot (Slightly Smarter)                                                                                                                                          |
| **Turn Mode**         | Fast (Real-Time Mode)                                                                                                                                                         |
| **Control Mode**      | UI Button (User Interface Controls)                                                                                                                                          |
| **Description**       | <li>AI enemy moves randomly within the arena <br><li>Does not attack aggressively <br><li>Limited movement speed <br><li>Only performs direct attacks (no dash) <br><li>Each round lasts 60 seconds; if no elimination occurs, winner is the one closest to center |
| **AI Characteristics**| <li>Random movement only <br><li>No dash or special attacks <br><li>Cannot smartly read player actions <br><li>Easy to beat due to lack of advanced logic                     |
| **AI Module Level**   | <li>Enemy AI: Level 1 <br>- Basic movement (`moveForward`, `turnLeft`, `turnRight`) <br>- No reactive behavior or target tracking                                             |
| **Rewards**           | <li>+5 Zenith (ZNT) <br><li>+10 XP <br><li>Player Level: From Level 1 (0/10) to Level 2 (0/20)                                                                                 |

---

## **Campaign 1-2 — The Real Challenge Begins** 

| Section                | Details                                                                                                                                                                                                                                                                  |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objective**           | <li>Introduce more aggressive AI with dash attacks <br><li>Train players to dodge and read enemy attack patterns <br><li>Test player’s ability to time counter-attacks                                                                                                 |
| **Required**            | Complete Campaign 1-1 — First Real Battle                                                                                                                                                                                                                               |
| **Unlocks**             | Campaign 1-3 — Adaptive AI                                                                                                                                                                                                                                               |
| **Player Mode**         | PvAI                                                                                                                                                                                                                                                                    |
| **Turn Mode**           | Fast (Real-Time Mode)                                                                                                                                                                                                                                                   |
| **Control Mode**        | UI Button (User Interface Controls)                                                                                                                                                                                                                                     |
| **Description**         | <li>AI now uses simple strategy: waits for player to get close, then performs dash attack <br><li>Standard movement speed <br><li>Dash available with a cooldown <br><li>AI evaluates distance before attacking                                                      |
| **AI Characteristics**  | <li>Uses dash to attack when player is close <br><li>Stays longer in arena by avoiding edges <br><li>Employs basic offensive strategy (e.g. wait-and-strike) <br><li>Dash cooldown prevents spamming                                                               |
| **AI Module Level**     | <li>Enemy AI: Level 2 <br>- Dash logic based on distance evaluation <br>- Basic reactive decision-making <br>- Position-awareness (avoid arena edge)                                                                             |
| **Additional Technologies** | <li>Conditional dash trigger based on proximity to player <br><li>Dash cooldown timer <br><li>Visual cue (glow or trajectory line) before dash <br><li>Audio cue signaling AI's incoming attack <br><li>Fallback behavior if player attacks directly (AI dodges then strikes) |
| **Rewards**             | <li>+7 Zenith (ZNT) <br><li>+15 XP <br><li>Player Level: Starts at Level 2 (0/20) → Ends at Level 2 (15/20)                                                                                                                      |

---

## **Campaign 1-3 — Adaptive AI**

| Section                | Details                                                                                                                                                                                                                                                                                    |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objective**           | <li>Introduce a more dynamic AI that can read player movement patterns <br><li>Test player's ability to face unpredictable behavior <br><li>Force players to develop more flexible strategies and avoid relying on a single tactic                                                       |
| **Required**            | Complete Campaign 1-2 — The Real Challenge Begins                                                                                                                                                                                                                                          |
| **Unlocks**             | Campaign 1-4 — Survival Challenge                                                                                                                                                                                                                                                           |
| **Player Mode**         | PvAI                                                                                                                                                                                                                                                                                        |
| **Turn Mode**           | Fast (Real-Time Mode)                                                                                                                                                                                                                                                                       |
| **Control Mode**        | UI Button (User Interface Controls)                                                                                                                                                                                                                                                         |
| **Description**         | <li>AI reacts faster and reads player movement patterns <br><li>AI avoids both the player and arena edges <br><li>AI exploits player mistakes: <br> - Attacks during player's dash cooldown <br> - Punishes risky moves near arena edge <br> - Adapts position to counter repeated attack angles |
| **AI Characteristics**  | <li>Avoids arena edges intelligently <br><li>Predicts player attacks and adjusts position accordingly <br><li>Reduced dash cooldown for more frequent attacks <br><li>More aggressive than previous AIs                                              |
| **AI Module Level**     | <li>Enemy AI: Level 3 <br>- Pattern recognition & predictive behavior <br>- Arena awareness with directional logic <br>- Responsive counter-attacks                                                                                                   |
| **Additional Technologies** | <li>Auto-avoidance of arena edges using boundary logic <br><li>Shorter dash cooldown compared to the player <br><li>AI dodges more often if player spams dash <br><li>Increased aggression if player is passive <br><li>Directional prediction to dodge repetitive attack angles <br><li>Visual movement indicators showing intent to attack or evade |
| **Rewards**             | <li>+10 Zenith (ZNT) <br><li>+20 XP <br><li>Player Level: Starts at Level 2 (15/20) → Ends at Level 3 (15/30)                                                                                                                                        |

---

## **Campaign 1-4 — Survival Challenge**

| Section                | Details                                                                                                                                                                                                                                                                                                   |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objective**          | <li>Train player to survive under high-pressure conditions <br><li>Introduce "Safe Zone" mechanic as a defensive strategy <br><li>Test player's evasion skills without counterattacking                                                                            |
| **Required**           | Complete Campaign 1-3 — Adaptive AI                                                                                                                                                                                                                                                                       |
| **Unlocks**            | Campaign 1-5 — The Final Test                                                                                                                                                                                                                                                                             |
| **Player Mode**        | PvAI                                                                                                                                                                                                                                                                                                     |
| **Turn Mode**          | Fast (Real-Time Mode)                                                                                                                                                                                                                                                                                    |
| **Control Mode**       | UI Button (User Interface Controls)                                                                                                                                                                                                                                                                      |
| **Description**        | <li>Highly aggressive AI with non-stop attacks <br><li>Player must survive in the center "Safe Zone" for 60 seconds <br><li>AI uses frequent dashes and fast directional changes <br><li>No need to eliminate AI, just survive within the Safe Zone                                                     |
| **AI Characteristics** | <li>Uses dash whenever cooldown finishes <br><li>Faster than previous AIs with unpredictable movement <br><li>Tracks player's position and adjusts attack direction <br><li>Non-repeating attack patterns                                                                                                  |
| **AI Module Level**    | <li>Enemy AI: Level 4 <br>- Real-time tracking of player position <br>- Non-linear attack sequencing <br>- Adaptive evasion pressure and spatial aggression                                                                                                       |
| **Additional Technologies** | <li>Safe Zone located at arena center — must be maintained for 60 seconds <br><li>Player loses if pushed out of the Safe Zone or arena <br><li>Visual indicators show Safe Zone area <br><li>Shorter AI dash cooldown <br><li>AI actively pushes player out of zone <br><li>Light/sound warning before AI dashes <br><li>Safe Zone glows when player is near its edge |
| **Rewards**            | <li>+12 Zenith (ZNT) <br><li>+25 XP <br><li>Player Level: Starts at Level 3 (15/30) → Ends at Level 4 (10/40)                                                                                                                                                |

---

## **Campaign 1-5 — The Final Test**

| Section                | Details                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objective**          | <li>Face the toughest AI in Campaign 1 <br><li>Force players to use all learned skills <br><li>Test patience, strategy, and decision-making under pressure                                                                                                                                                                                                                                                                                                                                                                                  |
| **Required**           | Complete Campaign 1-4 — Survival Challenge                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Unlocks**            | Campaign Map 2 — Turn Modes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Player Mode**        | PvAI                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Turn Mode**          | Fast (Real-Time Mode)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Control Mode**       | UI Button (User Interface Controls)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Description**        | <li>AI uses all techniques introduced in Campaign 1: <br> - Dodges player dashes and counters when there's an opening <br> - Reads player attack patterns and shifts its defense <br> - Maintains central position in arena <br> - Uses dash effectively for both offense and evasion <br><br> <li>Player must win 1 match (3 rounds) against high-tier AI <br><li>Difficulty is equal to Campaign 1-4, but survival-only tactics won’t work here                                                                                      |
| **AI Characteristics** | <li>Defends more effectively and is hard to push out <br><li>Exploits player mistakes and performs counter-attacks <br><li>Analyzes movement and adapts its playstyle <br><li>Can "bait" the player using fake attacks then retreating                                                                                                                                                                                                                                                                                                       |
| **AI Module Level**    | <li>Enemy AI: Level 5 <br>- Pattern recognition and strategy switching <br>- Counter-attack engine <br>- Positioning and trap behavior logic                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Additional Technologies** | <li>AI adapts strategy based on player's actions <br><li>If player dashes too often, AI avoids more and counters <br><li>If player is passive, AI becomes more aggressive <br><li>Special visual indicators to signal this is the final Campaign 1 boss <br><li>AI punishes missteps (e.g., dashing blindly, hovering near edge) <br><li>Switches between attack and defense based on real-time context <br><li>Will dash out of danger if cornered                                                                                                           |
| **Rewards**            | <li>+15 Zenith (ZNT) <br><li>+30 XP <br><li>Player Level: Starts at Level 4 (10/40) → Ends at Level 5 (0/50)                                                                                                                                                                                                                                                                                                                                                                                                                                  |

---

## **Campaign 2 — Turn Modes**

After completing Campaign 1, the player will enter Campaign 2, which introduces and tests two main gameplay modes: Fast Mode (Real-Time) and Strategic Mode (Turn-Based, STB). Campaign 2 is designed to push the player to adapt to two different playstyles when facing enemies. The challenges gradually increase in difficulty, with more rounds per battle.
> **Note**
> Strategic Mode (Turn-Based, STB) is removed

Total Levels: 5 (C2-1 to C2-5)  
Each level features mid-level AI with unique mechanics for each mode.  
Rewards: XP & Zenith (ZNT) Game Coins

---

## **Campaign 2-1 — Fast Reflex Test** 

| Section                | Details                                                                                                                                                                                                                                                                                                                                                      |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objective**          | <li>Train players to fight in Fast (Real-Time) mode with faster and more aggressive AI <br><li>Teach the importance of reflexes, evasion, and momentum <br><li>Force players to read enemy movement quickly                                                                                                                                                |
| **Required**           | Complete all of Campaign 1                                                                                                                                                                                                                                                                                                                                   |
| **Unlocks**            | Campaign 2.2 — Tactical Mindset                                                                                                                                                                                                                                                                                                                              |
| **Player Mode**        | PvAI                                                                                                                                                                                                                                                                                                                                                         |
| **Turn Mode**          | Fast (Real-Time Mode)                                                                                                                                                                                                                                                                                                                                        |
| **Control Mode**       | UI Button (User Interface Controls)                                                                                                                                                                                                                                                                                                                          |
| **Description**        | <li>AI is slightly less aggressive and slower than the AI in Campaign 1.5, but just as intelligent <br><li>Player must win 1 match (3 rounds) against a relentless AI <br><li>AI reacts to player movement and pressures continuously with dashes <br><li>Any delay or mistake will be punished, requiring constant focus |
| **AI Characteristics** | <li>Relentless dashing behavior <br><li>Chases the player and exploits slow reactions <br><li>Lower movement speed than Campaign 1.5 but higher strategic pressure                                                                                                                                                |
| **AI Module Level**    | <li>Enemy AI: Level 4 <br>- Reaction-based pursuit logic <br>- Adaptive pressure based on player's positioning                                                                                                                                                                                                                                               |
| **Additional Technologies** | <li>Dash-chaining based on player movement <br><li>AI attempts to corner the player using predictive movement logic <br><li>No pause between attacks, encouraging live reaction practice                                                                                                                                                             |
| **Rewards**            | <li>+10 Zenith (ZNT) <br><li>+20 XP <br><li>Player Level: Starts at Level 5 (0/50) → Ends at Level 5 (20/50)                                                                                                                                                                                                                                            |

---

## **Campaign 2-2 — Tactical Mindset**

| Section                | Details |
|------------------------|---------|
| **Objective**          | <li>Train players to think tactically while staying reactive <li>Encourage reading enemy patterns while under pressure <li>Combine speed and strategic thinking in a single real-time battle |
| **Required**           | Complete Campaign 2.1 — Fast Reflex Test |
| **Unlocks**            | Campaign 2.3 — Extended Battle |
| **Player Mode**        | PvAI |
| **Turn Mode**          | Fast (Real-Time Mode) |
| **Control Mode**       | UI Button (User Interface Controls) |
| **Description**        | <li>AI behaves like a smart player, observing patterns and exploiting gaps <li>Player must win 1 match (3 rounds) against a tactical-aggressive AI <li>AI adjusts tactics based on player behavior in real-time <li>AI switches between offense, defense, and analysis depending on the player’s strategy <li>Reflex alone is not enough, adaptive tactics are key |
| **AI Characteristics** | <li>Tracks 3–5 of the player’s most recent actions to decide next moves <li>Detects repeated dashing or passive behavior and shifts strategy accordingly <li>If the player initiates too often, AI dodges and counters <li>If the player is too passive, AI becomes more aggressive and corners the player |
| **AI Module Level**    | <li>Enemy AI: Level 5 <li>Real-time pattern recognition <li>Dynamic strategy shifts based on player behavior <li>Memory-adaptive behavioral switching |
| **Additional Technologies** | <li>Reads player input patterns across previous rounds  <li>AI can feint by defending in one round, then striking in the next <li>If player changes attack style, AI adjusts accordingly |
| **Rewards**            | <li>+12 Zenith (ZNT) <li>+22 XP <li>Player Level: Starts at Level 5 (20/50) → Ends at Level 5 (42/50) |

---

## **Campaign 2-3 — Extended Battle**

| Section                | Details |
|------------------------|---------|
| **Objective**          | <li>Train players to endure longer battles <li>Introduce more adaptive AI with access to conditional skill use <li>Teach players how to manage cooldowns in fast-paced combat |
| **Required**           | Complete Campaign 2.2 — Tactical Mindset |
| **Unlocks**            | Campaign 2.4 — Think Before You Act |
| **Player Mode**        | PvAI |
| **Turn Mode**          | Fast (Real-Time Mode) |
| **Control Mode**       | UI Button (User Interface Controls) |
| **Description**        | <li>Players must win 1 match consisting of 4 rounds (instead of 3) <li>AI now uses smarter evasion and punishes player cooldown windows <li>AI can use the **Boost** skill, but only under certain conditions <li>Boost is used when AI detects a clear opportunity to attack or dodge <li>Players must balance aggression with patience, especially in later rounds |
| **AI Characteristics** | <li>Unpredictable attack patterns <li>Smarter dash usage, both offensively and defensively <li>Adjusts movement speed based on distance from player <li>Can use **Boost** strategically, not in every round <li>Boost is used to punish exposed players or escape critical situations <li>AI skill cooldown is longer than the player’s |
| **AI Module Level**    | <li>Enemy AI: Level 7 <li>First module capable of conditional skill use <li>Uses situational analysis to trigger Boost in limited opportunities <li>Maintains dynamic combat pacing and adaptive movement |
| **Additional Technologies** | <li>Dash cooldown is not fixed, it adapts to AI’s current match state <li>If AI is winning, dash cooldown is longer to prevent dominance <li>If AI is losing, dash cooldown shortens to increase pressure <li>Boost has longer cooldown than player’s version <li>Boost is only triggered if: <ul><li>Player is within range for a direct hit</li><li>Player overuses dash and becomes vulnerable</li></ul> |
| **Rewards**            | <li>+15 Zenith (ZNT) <li>+25 XP <li>Player Level: Starts at Level 5 (42/50) → Ends at Level 6 (17/60) |

---


## **Campaign 2-4 — Think Before You Act**

| Section                | Details |
|------------------------|---------|
| **Objective**          | <li>Challenge players to think strategically in high-speed combat <li>Train players to observe AI patterns and adapt their own <li>Introduce smarter AI that uses Boost only when it offers a tactical edge |
| **Required**           | Complete Campaign 2.3 — Extended Battle |
| **Unlocks**            | Campaign 2.5 — Ultimate Strategic Battle |
| **Player Mode**        | PvAI |
| **Turn Mode**          | Fast (Real-Time Mode) |
| **Control Mode**       | UI Button (User Interface Controls) |
| **Description**        | <li>Players must win a 4-round match against an AI that reacts to patterns and behavior <li>AI uses Boost only under strategic conditions — never randomly <li>AI punishes predictable movement and adapts during battle <li>Repetitive tactics will be countered by adaptive response |
| **AI Characteristics** | <li>Waits for the right moment to attack, often baiting the player <li>Chooses between offense and defense based on situation <li>Tracks last 3–4 player moves to identify habits and patterns <li>Uses Boost to either escape danger or close in on overly defensive players <li>Never uses Boost for direct surprise attacks |
| **AI Module Level**    | <li>Enemy AI: Level 7 <li>Enhanced pattern recognition and memory-based reaction <li>Conditional skill usage logic (Boost only) <li>Adaptive decision-making using situation-awareness model |
| **Additional Technologies** | <li>Memory Tracking: AI remembers 3–4 recent player actions to detect repetition <li>Situational Awareness System: <ul><li>Switches to Defensive Mode if player overuses dash or plays aggressively</li><li>Switches to Offensive Mode if player shows cooldown vulnerability or weak positioning</li></ul> <li>Boost activation is strictly condition-based — never spammed or used randomly <li>Stone skill remains locked until Campaign 2.5 |
| **Rewards**            | <li>+17 Zenith (ZNT) <li>+28 XP <li>Player Level: Starts at Level 6 (17/60) → Ends at Level 6 (45/60) |

---

## **Campaign 2-5 — Ultimate Strategic Battle**

| Section                | Details |
|------------------------|---------|
| **Objective**          | <ul><li>Challenge the player with the smartest and most adaptive AI so far in Real-Time Mode</li><li>Test both quick reflexes and long-term strategy under pressure</li><li>Prove the player's mastery of all Fast Mode mechanics in Campaign 2</li></ul> |
| **Required**           | Complete Campaign 2.4 — Think Before You Act |
| **Unlocks**            | Campaign Map 3 — Control Modes |
| **Player Mode**        | PvAI |
| **Turn Mode**          | Fast (Real-Time Mode) |
| **Control Mode**       | UI Button (User Interface Controls) |
| **Description**        | <ul><li>The match consists of 5 intense rounds</li><li>AI now uses **both Boost and Stone** skills adaptively based on arena conditions and player patterns</li><li>Players must recognize audio-visual signals before the AI activates its skills</li><li>The AI remembers previous rounds and adjusts its real-time tactics accordingly</li></ul> |
| **AI Characteristics** | <ul><li>Remembers patterns from the last 3–5 rounds</li><li>Quickly adapts when the player changes tactics</li><li>Uses fake-outs or “bluffs” to lure the player into bad positioning</li><li>Boost is used to chase or evade at critical moments</li><li>Stone is used to push players off when they’re vulnerable</li><li>AI becomes more aggressive if the score reaches 2–2</li><li>Responds intelligently to dashes, cooldowns, and positioning in real-time</li></ul> |
| **AI Module Level**    | <ul><li>Enemy AI: Level 8</li><li>Includes memory tracking, adaptive decision-making, and situational dual-skill logic</li><li>Skills are used conditionally — not randomly</li><li>Capable of baiting and punishing player mistakes through positioning manipulation</li></ul> |
| **Additional Technologies** | <ul><li>**Dual Skill System:** Boost and Stone both active with separate cooldowns</li><li>Each skill is announced with unique **sound and visual effects** (telegraphing)</li><li>AI evaluates **match context**: <ul><li>If winning → plays more conservatively to maintain advantage</li><li>If losing → becomes more aggressive to turn the tide</li></ul></li><li>Can perform fake defenses or fake approaches to bait early skill use or mispositioning</li></ul> |
| **Rewards**            | <ul><li>+20 Zenith (ZNT)</li><li>+30 XP</li><li>Player Level: Starts at Level 6 (45/60) → Ends at Level 7 (15/70)</li></ul> |

---

## **Campaign 3 — Control Modes**

Campaign 3 focuses on how players control their robots, while introducing different control methods: UI Button (Manual), Live Command (Real-Time Text Input), and AI Script. Players must master each control mode under various combat conditions.

Total Levels: 5 (C3-1 to C3-5)  
Each level uses a best-of-3 round system (win 2 out of 3 rounds to proceed).  
Rewards: XP & Zenith (ZNT) Game Coins

---

## **Campaign 3-1 — Master of Control** 

| **Section**                | **Details** |
|----------------------------|-------------|
| **Objective**              | <ul><li>Train the player to master UI Button control in real-time combat</li><li>Get the player used to AI that can read and counter input patterns</li><li>Face AI that has access to Boost and Stone for added difficulty</li></ul> |
| **Required**               | Complete all Campaign 2 stages |
| **Unlocks**                | Campaign 3-2 — Command & Conquer |
| **Player Mode**            | PvAI |
| **Turn Mode**              | Fast (Real-Time Mode) |
| **Control Mode**           | UI Button (User Interface Controls) |
| **Description**            | <ul><li>Player must win 1 battle in 3 rounds using manual UI controls</li><li>AI uses Boost and Stone under certain conditions</li><li>AI is faster and more aggressive than any in Campaign 2</li><li>AI can read button input patterns from the player, such as:<ul><li>If player dashes too often, AI starts predicting and dodging</li><li>If player attacks with rhythmic timing, AI disrupts the pattern</li></ul></li></ul> |
| **AI Characteristics**     | <ul><li>AI has access to Boost and Stone under specific conditions</li><li><strong>Boost:</strong> Used when:<ul><li>Player is too defensive</li><li>AI spots a gap for a quick attack</li><li>Final round and AI wants to pressure more</li></ul></li><li><strong>Stone:</strong> Used when:<ul><li>Player is close to the arena edge</li><li>AI attempts a winning knockback</li><li>Player overuses dash — Stone creates space</li></ul></li></ul> |
| **AI Module Level**        | <ul><li><strong>Enemy AI:</strong> Level 7</li><li>Introduces early pattern recognition and skill usage based on triggers</li><li>Still beatable, but reacts more intelligently than previous AIs</li></ul> |
| **Additional Technologies**| <ul><li><strong>Pattern Tracking:</strong> Basic input-pattern detection (e.g. repetitive dash or attack)</li><li><strong>Conditional Skill Use:</strong> Boost and Stone only used when logical conditions are met</li><li><strong>Improved Speed & Aggression:</strong> Reacts faster to UI inputs and tries to punish mistakes</li></ul> |
| **Rewards**                | <ul><li>+12 Zenith (ZNT)</li><li>+25 XP</li><li><strong>Player Level:</strong> Starts at Level 7 (15/70) → Ends at Level 7 (40/70)</li></ul> |

---

## **Campaign 3-2 — Command & Conquer**

| **Section**                | **Details** |
|----------------------------|-------------|
| **Objective**              | <ul><li>Teach the player how to use <strong>Live Command</strong> in real-time battles</li><li>Introduce the concept of <strong>command cooldown</strong> to prevent command spamming</li><li>Ensure players understand the basics of command syntax before facing tougher AI</li></ul> |
| **Required**               | Complete Campaign 3.1 — Master of Control |
| **Unlocks**                | Campaign 3.3 — Control Evolution |
| **Player Mode**            | PvAI |
| **Turn Mode**              | Fast (Real-Time Mode) |
| **Control Mode**           | Live Command |
| **Description**            | <ul><li>Player must win 1 out of 3 intense rounds using Live Command</li><li>Commands must be typed correctly and at the right time to move or attack</li><li>The AI is still passive, but it will occasionally attack to test the player’s reflexes</li><li><strong>Basic Movement Commands:</strong> <ul><li><code>MOVE FORWARD</code> — Move straight ahead</li><li><code>TURN LEFT</code> / <code>TURN RIGHT</code> — Rotate left/right</li><li><code>STOP</code> — Stop in place</li></ul></li><li><strong>Dash & Speed Commands:</strong><ul><li><code>DASH NOW</code>, <code>DASH LEFT</code>, <code>DASH RIGHT</code></li></ul></li><li><strong>Skill Commands:</strong> <ul><li><code>USE BOOST</code> — Speed burst for 1 second</li><li><code>USE STONE</code> — Empower next collision attack</li></ul></li><li>Players have 5 seconds to input commands before execution</li><li>Typing errors (e.g., <code>MOV FORWARD</code>) cause a 0.5s delay</li><li><strong>Important:</strong> <code>TURN LEFT</code> without <code>MOVE FORWARD</code> will only rotate the robot</li><li><strong>Combo Example:</strong> <code>TURN LEFT</code> + <code>DASH NOW</code> to curve and dash</li></ul> |
| **AI Characteristics**     | <ul><li>No skills, but still smart</li><li>AI learns the player’s command patterns</li><li>If the player overuses <code>MOVE FORWARD</code>, AI sidesteps</li><li>If the player spams <code>DASH</code>, AI stops moving to make them overstep</li><li>AI strikes when the player idles too often</li></ul> |
| **AI Module Level**        | <ul><li><strong>Enemy AI:</strong> Level 6</li><li>Can react to repetitive patterns</li><li>Begins showing smart positioning and counter-timing</li></ul> |
| **Additional Technologies**| <ul><li>5-second time limit to input commands</li><li>Missing the input window = robot stands still</li><li>Last command appears above the robot</li><li><code>USE BOOST</code>: 20s cooldown with “Boost Activated!” indicator</li><li><code>USE STONE</code>: Only once per round</li><li>Command chaining is supported for strategic combos</li></ul> |
| **Rewards**                | <ul><li>+15 Zenith (ZNT)</li><li>+27 XP</li><li><strong>Player Level:</strong> Starts at Level 7 (40/70) → Ends at Level 7 (67/70)</li></ul> |

---

## **Campaign 3-3 (Fast Mode) — Control Evolution**

| **Section**                | **Details** |
|----------------------------|-------------|
| **Objective**              | <ul><li>Test the player's ability to react and adapt quickly using <strong>Live Command</strong> in real-time</li><li>Introduce mind games where the AI bluffs or lures players into traps</li><li>Encourage flexible command strategies under time pressure</li></ul> |
| **Required**               | Complete Campaign 3.2 — Command & Conquer |
| **Unlocks**                | Campaign 3.4 — From Hands to Code |
| **Player Mode**            | PvAI |
| **Turn Mode**              | Fast (Real-Time Mode) |
| **Control Mode**           | Live Command |
| **Description**            | <ul><li>Player must win 1 out of 3 rounds using Live Command in fast-paced combat</li><li>Player has only 3 seconds between commands — no time to hesitate</li><li>AI fakes movements, stops suddenly, or rushes after baiting the player</li><li>AI may change behavior mid-round to confuse predictable players</li></ul> |
| **AI Characteristics**     | <ul><li><strong>Deceptive AI</strong>: Uses bluffing and hesitation to disrupt player's rhythm</li><li><strong>Adaptive Dodging</strong>: Evades if player uses repeated commands like <code>MOVE FORWARD</code> or <code>DASH</code></li><li><strong>Counter Timing</strong>: Waits for player to initiate then punishes with knockback or zone control</li></ul> |
| **AI Module Level**        | <ul><li><strong>Enemy AI:</strong> Level 7</li><li>Adapts mid-round instead of per-turn</li><li>Evaluates player’s last 2-3 commands in real time</li></ul> |
| **Core Commands**          | <ul><li><code>MOVE FORWARD</code> – Move ahead</li><li><code>TURN LEFT / RIGHT</code> – Change direction</li><li><code>DASH NOW</code> – Quick burst forward</li><li><code>USE BOOST</code> – Speed up dash (Cooldown: 20s)</li><li><code>USE STONE</code> – Heavy impact on next hit (1 use per round)</li></ul> |
| **Advanced Strategy Tips** | <ul><li>Mix commands: <code>TURN LEFT</code> + <code>DASH NOW</code></li><li>Time <code>USE STONE</code> just before contact for max effect</li><li>Incorrect command like <code>MOV FORWARD</code> = 0.5s delay</li><li>3s input timer: delay = robot stands still!</li></ul> |
| **Rewards**                | <ul><li>+17 Zenith (ZNT)</li><li>+30 XP</li><li><strong>Player Level:</strong> Starts at Level 7 (67/700) → Ends at Level 8 (27/80)</li></ul> |
| **Additional Technologies**| <ul><li>Last executed command shows above robot for live feedback</li><li>Cooldown indicators shown in-game for skills</li><li>Repeated patterns will be punished, AI dodges or counters based on command spam</li><li>New "Juke Move": If player types <code>DASH NOW</code> too early, AI sidesteps and counters</li></ul> |

---

## **Campaign 3-4 — From Hands to Code**

| **Section**              | **Details**                                                                 |
|--------------------------|------------------------------------------------------------------------------|
| **Objective**            | <ul><li>Teach players to edit and optimize AI script for chasing enemies</li><li>Familiarize players with autonomous AI behavior</li><li>Introduce smarter dummy bots that actively avoid contact</li></ul> |
| **Required**             | Complete Campaign 3.3 — Control Evolution                                    |
| **Unlocks**              | Campaign 3.5 — Beyond Manual Control                                         |
| **Player Mode**          | PvAI                                                                         |
| **Turn Mode**            | Fast (Real-Time Mode)                                                        |
| **Control Mode**         | AI Script (Template Provided)                                                |
| **Descriptions**         | <ul><li>Player receives a base AI script that functions but needs improvement</li><li>Goal: push the enemy dummy out of the arena before time runs out</li><li>Unoptimized scripts may cause random movement or idling</li></ul> |
| **AI Characteristics**   | <ul><li>Moves away if player gets too close</li><li>Turns around near arena edges</li><li>Moves in zig-zag or circular patterns</li><li>Never attacks back</li></ul> |
| **AI Module Level**      | Level 4                                                                      |
| **Required Script Modifications** | <ul><li>Improve detection logic to chase dummy based on its position</li><li>Add conditions to avoid falling from the arena edges</li><li>Predict enemy’s zig-zag movement</li><li>Include fallback behaviors if target is not found</li></ul> |
| **Additional Technologies** | <ul><li>Error messages for script bugs (robot may stop or move unpredictably)</li><li>Last executed command is shown</li><li>Simple debugger shows:<br>“Warning: Robot is spinning in place!”<br>“Error: Enemy not detected.”</li><li>Retry system limited to 3 script attempts per match</li><li>Post-match report shows script effectiveness:<br>“Robot approached enemy 5 times, but missed the push.”<br>“Robot circled the center without tracking enemy.”</li></ul> |
| **Rewards** | <ul><li>+20 Zenith (ZNT)</li><li>+33 XP</li><li>Level 8 (27/80) → Level 8 (60/80)</li></ul> |

---

## **Campaign 3-5 — Beyond Manual Control**

| **Section**              | **Details**                                                                 |
|--------------------------|------------------------------------------------------------------------------|
| **Objective**            | <ul><li>Ensure players understand AI behavior in real-time combat</li><li>Teach players that writing effective AI involves balancing attack, defense, and adaptability under pressure</li><li>Challenge players to create AI that can dynamically react to smarter enemies</li></ul> |
| **Required**             | Complete Campaign 3.4 — From Hands to Code                                   |
| **Unlocks**              | Campaign Map 4 — Player Modes                                                |
| **Player Mode**          | PvAI                                                                         |
| **Turn Mode**            | Fast (Real-Time Mode)                                                        |
| **Control Mode**         | AI Script (Template Provided)                                                |
| **Descriptions**         | <ul><li>Player must defeat an advanced dummy AI within a time limit</li><li>The enemy AI can adapt instantly based on player behavior during the match</li><li>Predictable movement or actions will be punished</li><li>AI may circle, bait, or flee aggressively depending on player’s approach</li><li>Players must build a reactive AI that can both chase and defend effectively</li></ul> |
| **AI Characteristics**   | <ul><li>Evades or runs away if player is too close</li><li>Will bait player near arena edge, then reverse direction</li><li>If player’s AI repeats the same pattern, dummy AI will reverse or counter it</li><li>Does not attack, but highly evasive and unpredictable</li></ul> |
| **AI Module Level**      | Level 5                                                                      |
| **Required Script Modifications** | <ul><li>Add reactive behavior based on distance and movement direction of enemy</li><li>Implement predictive movement to cut off zig-zag or circular patterns</li><li>Introduce boundary awareness to avoid edge traps</li><li>Script must include dynamic speed and dash decisions based on enemy proximity</li></ul> |
| **Additional Technologies** | <ul><li>Error logs help detect faulty logic:</li><li>“Error: Robot failed to track enemy”</li><li>“Warning: Robot keeps circling without progress!”</li><li>Simple replay feature to evaluate behavior after match</li><li>Player gets 3 retries to improve the script</li></ul> |
| **Rewards** | <ul><li>+22 Zenith (ZNT)</li><li>+35 XP</li><li>Level 8 (60/80) → Level 9 (15/90)</li></ul> |

---

## **Campaign 4 — Player Modes**

In Campaign 4, players will be tested across various gameplay modes to ensure they're ready to face a wide range of battle scenarios. This campaign focuses on multiplayer and experimenting with different roles in combat. Players will take on the role of a player, an AI, and even just observe AI fighting on its own. Campaign 4 also introduces online and competitive modes to push players out of their comfort zones.

Total Levels: 5 (C4-1 to C4-5)  
Rewards: XP & Zenith (ZNT) Game Coins

---

## **Campaign 4-1 — Multiplayer Mayhem**

| **Section**              | **Details**                                                                 |
|--------------------------|------------------------------------------------------------------------------|
| **Objective**            | <ul><li>Familiarize players with local multiplayer mode</li><li>Train players to deal with unpredictable human opponents</li><li>Encourage exploration of diverse PvP strategies</li></ul> |
| **Required**             | Complete all missions from Campaign 3                                       |
| **Unlocks**              | Campaign 4.2 — Online Challenger                                             |
| **Player Mode**          | PvP (Local Multiplayer)                                                     |
| **Control Mode**         | UI Button (User Interface Controls)                                         |
| **Descriptions**         | <ul><li>Players must complete 2 local multiplayer matches to finish this mission</li><li>Two players share the same screen, either via keyboard or separate controllers</li><li>Each round lasts 60 seconds or until one robot is eliminated</li><li>No AI is involved, only pure player skill determines the winner</li><li>If no second player is available, a training mode allows solo control of both robots</li></ul> |
| **AI Characteristics**   | N/A — No AI involved                                                        |
| **AI Module Level**      | N/A                                                                          |
| **Required Script Modifications** | N/A — Player-controlled only                                       |
| **Additional Technologies** | <ul><li>Stable and responsive local multiplayer system</li><li>Dual-input detection with no delay</li><li>Player 1 & Player 2 indicators with unique HUD colors and effects</li><li>Training mode for solo players with dual control</li><li>Post-match combat statistics, including:</li><ul><li>Number of dashes used</li><li>Time survived</li><li>Total hits landed</li><li>Attack accuracy</li></ul><li>Live score display during match</li></ul> |
| **Rewards** | <ul><li>+20 Zenith (ZNT)</li><li>+30 XP</li><li>Level 9 (15/90) → Level 9 (45/90)</li></ul> |

---

## **Campaign 4-2 — Online Challenger**

| **Section**              | **Details**                                                                 |
|--------------------------|------------------------------------------------------------------------------|
| **Objective**            | <ul><li>Introduce players to online multiplayer mode</li><li>Teach players to compete in dynamic environments with network latency</li><li>Test player readiness against unpredictable human opponents from around the world</li></ul> |
| **Required**             | Complete Campaign 4.1 — Multiplayer Mayhem                                  |
| **Unlocks**              | Campaign 4.3 — Proving Ground                                               |
| **Player Mode**          | PvP (Online Multiplayer)                                                    |
| **Control Mode**         | UI Button (User Interface Controls)                                         |
| **Descriptions**         | <ul><li>Player must complete 1 full online match</li><li>Matchmaking pairs player with opponents of similar skill level via leaderboard ranking</li><li>Player must win 2 out of 3 rounds to win the match</li><li>Disconnecting enemies result in an automatic win with reduced rewards (1/2 original rewards)</li><li>No AI replacement, this is a competitive online mode</li><li>Warning shown if player’s internet connection is unstable before match starts</li></ul> |
| **AI Characteristics**   | N/A — Online PvP only                                                       |
| **AI Module Level**      | N/A                                                                          |
| **Required Script Modifications** | N/A — Player-controlled only                                       |
| **Additional Technologies** | <ul><li>Fair matchmaking based on leaderboard rank and win rate</li><li>Online leaderboard to track victories</li><li>Battle statistics saved in player profiles</li><li>Ping indicator with color codes:</li><ul><li>🟢 Green (< 50ms) = Smooth</li><li>🟡 Yellow (50–150ms) = Slight lag</li><li>🔴 Red (>150ms) = Poor connection</li></ul><li>Anti-AFK detection:</li><ul><li>10s idle = warning</li><li>20s idle = auto-loss</li></ul><li>Rage quit detection:</li><ul><li>Enemy quit = player wins with 30% reward</li><li>Player quit = loss + no rewards</li></ul></ul> |
| **Rewards** | <ul><li>+25 Zenith (ZNT)</li><li>+35 XP</li><li>Level 9 (45/90) → Level 9 (80/90)</li></ul> |

---

## **Campaign 4-3 — Proving Ground**

| **Section**              | **Details**                                                                 |
|--------------------------|------------------------------------------------------------------------------|
| **Objective**            | <ul><li>Test the player against smarter, faster, and more adaptive AI</li><li>Simulate opponents with skills similar to real players</li><li>Evaluate how well players handle enemies that can read their attack patterns</li></ul> |
| **Required**             | Complete Campaign 4.2 — Online Challenger                                   |
| **Unlocks**              | Campaign 4.4 — AI Takeover                                                  |
| **Player Mode**          | PvAI (Player vs AI - Advanced AI)                                           |
| **Control Mode**         | UI Button (User Interface Controls)                                         |
| **Descriptions**         | <ul><li>Player must win 1 match (3 rounds) against high-level AI</li><li>The AI is designed with complex adaptive strategies</li><li>Players are expected to treat the AI like a real human opponent</li></ul> |
| **AI Characteristics**   | <ul><li>Adaptive AI using <b>Memory Tracking</b> to learn from the last 3 rounds</li><li><b>Boost</b> is used offensively or defensively depending on the situation</li><li><b>Stone</b> is used only when effective as a counter</li><li>AI is aware of its position and prioritizes safety zones</li><li>AI switches between <i>aggressive</i> and <i>defensive</i> play styles dynamically</li></ul> |
| **AI Behavior Examples** | <ul><li>Passive player → AI forces close combat with Boost</li><li>Player on Dash cooldown → AI counters with Boost</li><li>Player pushes AI to edge → AI uses Stone to defend</li><li>AI under pressure at the edge → AI baits Dash and dodges</li><li>AI leading in score → switches to safe, defensive play</li></ul> |
| **AI Module Level**      | Level 9 (Advanced Adaptive)                                                 |
| **Required Script Modifications** | N/A — Player-controlled only                                     |
| **Additional Technologies** | <ul><li><b>Memory Tracking</b> AI learns from recent movement patterns</li><li>AI skill indicator shows 1 second before activation</li><li>Match replay system available so players can study AI behavior</li></ul> |
| **Rewards** | <ul><li>+30 Zenith (ZNT)</li><li>+40 XP</li><li>Level 9 (80/90) → Level 10 (20/100)</li></ul> |

---

## **Campaign 4-4 — AI Takeover**

| **Section**              | **Details**                                                                 |
|--------------------------|------------------------------------------------------------------------------|
| **Objective**            | <ul><li>Ensure players can create an AI smart enough to defeat beginner human players</li><li>Teach players how AI behaves in real combat scenarios</li><li>Evaluate if player-written AI scripts are flexible enough to handle unpredictable enemy strategies</li></ul> |
| **Required**             | Complete Campaign 4.3 — Proving Ground                                       |
| **Unlocks**              | Campaign 4.5 — Battle of the Machines                                        |
| **Player Mode**          | AI vs Human Player (Scripted AI vs Newbie Human Player)                      |
| **Control Mode**         | AI Script (Player only controls the AI logic, not the robot itself)          |
| **Descriptions**         | <ul><li>Players no longer control their robot manually, they now act as the AI programmer</li><li>Their AI script will fight a beginner-level human player in 3 full rounds</li><li>The outcome depends entirely on the AI's behavior and adaptability</li><li>If the AI is weak or too predictable, human players can easily win</li><li>After the match, players can review and debug their AI performance</li></ul> |
| **Human Opponent**       | <ul><li>Beginner players who have just started learning game mechanics</li><li>They use manual controls and react in real time</li><li>They can adapt quickly if the AI uses repetitive or predictable strategies</li></ul> |
| **AI Requirements**      | <ul><li>Must read and adapt to enemy movement patterns</li><li>Single-strategy AIs will be easily countered by humans</li><li>Should dynamically switch between offensive and defensive based on player style</li></ul> |
| **AI Module Evaluation** | Before the match, player's AI's performance will be analyzed and classified into an equivalent **AI Module Level (1–10)**. This determines matchmaking level in future Player-vs-Player-AI (PvAI) duels. |
| **AI Module Target**     | Minimum required behavior quality: **Equivalent to AI Module Level 7**.      |
| **AI Script Tools**      | <ul><li>Updated AI Submission System, instant script execution</li><li>Clear error reporting if the script fails</li><li>Replay Mode to watch and analyze AI vs human matches</li><li>Advanced Debugging, shows script logic issues and behavior breakdown</li><li>Visual indicators for AI mode switching (offensive/defensive)</li><li>Stats like hit rate, reaction time, and skill efficiency included</li></ul> |
| **Rewards**   | <ul><li>+35 Zenith (ZNT)</li><li>+45 XP</li><li>Level 10 (20/100) → Level 10 (65/100)</li></ul> |

---

## **Campaign 4-5 — Battle of the Machines**

| **Section**              | **Details**                                                                 |
|--------------------------|------------------------------------------------------------------------------|
| **Objective**            | <ul><li>Let players observe how AI battles without human interference</li><li>Teach how AI thinks and makes decisions in combat</li><li>Identify weaknesses and strengths of AI in real scenarios</li><li>Encourage development of stronger AIs to challenge other players’ AI</li></ul> |
| **Required**             | Complete Campaign 4.4 — AI Takeover                                         |
| **Unlocks**              | Multiplayer Game Mode                                                        |
| **Player Mode**          | AI vs AI (Player's AI vs Other Player's AI)                                 |
| **Control Mode**         | AI Script (No manual input; behavior fully controlled by the script)         |
| **Descriptions**         | <ul><li>Two player-created AIs battle each other in AIvAI mode</li><li>Players only observe and analyze the fight</li><li>Each match consists of 3 rounds; the first AI to win 2 rounds is declared winner</li><li>Analytics system records strategies and weaknesses</li><li>Players can fine-tune their AI scripts to beat others</li><li>Different scripts can be selected per round</li></ul> |
| **AI Strategies**        | <ul><li>🔴 **Offensive** → Constant pressure using Boost & Dash to push enemies out</li><li>🔵 **Defensive** → Waits for the right moment, avoids hits, traps enemies using Stone</li><li>🟡 **Adaptive** → Changes strategy based on opponent’s behavior in previous rounds</li></ul> |
| **AI Module Evaluation** | AI performance is recorded and may contribute to global AI ranking. Stronger AI earns better matchups and leaderboard placement. |
| **Rewards**   | <ul><li>+40 Zenith (ZNT)</li><li>+50 XP</li><li>Level 10 (65/100) → Level 11 (15/150)</li></ul> |
| **Advanced Technologies**| <ul><li>Detailed analytics system to track AI battle behavior</li><li>Stats after each match: Boost/Stone usage, evasion success rate, main winning strategies</li><li>Replay & script revision allowed</li><li>Global leaderboard showing top-performing AIs</li><li>Top-ranked AIs become new benchmarks for other players</li></ul> |

---

## **Multiplayer Mode**  

### **Ranked Matchmaking System & Penalty System**

- After completing Campaign 4, Multiplayer Mode becomes available.  
- Players can compete in PvP, PvAI, and AIvAI using a ranked-based matchmaking system.  
- The ranking system will match players against enemies of similar performance and leaderboard placement.  
- A defeat penalty system is in place to maintain a competitive environment.  
- Exclusive rewards are only available in this mode.  

**Multiplayer Mode includes three main match types:**

- PvP (Player vs Player) → Players face each other in real-time matches.  
- PvAI (Player vs AI) → Players battle increasingly stronger AI based on their rank.  
- AIvAI (AI vs AI) → Players pit their AI scripts against in-game or other players’ AI in automated battles.

### **How Does the Matchmaking System Work?**

- Players are matched with enemies based on their Leaderboard Rank.  
- The system looks for opponents with the same ranking to ensure fair battles.  
- If no equal-rank opponent is found within a few seconds, it expands the search to one rank above or below.  
- If no opponent is still found after a time limit, the player will face an AI enemy with difficulty matching their rank. 

### **Leaderboard & Ranking System**  
- Every win and loss will affect the player's ranking on the leaderboard.  
- All losses will reduce the rewards gained from a win at that ranking by 70%.  
- If a player wins against a higher-ranked enemy → bonus XP +10%.  
- If a player loses to a lower-ranked enemy → additional XP penalty (-10%).
- Each Player Mode has its own separate leaderboard and ranking system:
  - PvP has its own ranking.
  - PvAI has its own ranking.
  - AIvAI has its own ranking.

### **Loss Penalty System**  
**How It Works**  
- Rewards are reduced by 70% based on the victory reward for that rank.  
- If the player goes AFK or disconnects, they will receive no rewards.  

**Loss Penalty Examples**
| Scenario                  | Normal Reward (Win) | Penalty on Loss (70% Reduction)     | Final Reward     | Notes                                           |
|---------------------------|---------------------|--------------------------------------|------------------|-------------------------------------------------|
| Loss at Level 12           | 100 XP, 50 ZNT      | 70% of XP and ZNT deducted           | 30 XP, 15 ZNT    | Standard loss penalty                           |
| AFK or Disconnect         | 100 XP, 50 ZNT      | No rewards granted                   | 0 XP, 0 ZNT      | No progress or coins due to inactivity          |
| Loss vs lower-ranked enemy| 100 XP              | 70% penalty + 10% additional XP loss | 20 XP            | Extra penalty due to enemy being lower rank     |

### **Exclusive Reward System – Multiplayer Mode**  
**Winner Rewards in Multiplayer Mode**

> Note: The examples below are general representations. Actual rewards will scale with player rank.

#### **Exclusive Bonus (Weekly & Monthly Rewards)**  
- Every week, the Top 10 players on the leaderboard receive bonus XP and ZNT.  
- Every month, the Top 3 players will receive exclusive AI customization items.  
- The leaderboard is continuously updated in real-time.

**Reward Table**
| Mode               | Win Reward (ZNT & XP)       | Win Streak Bonus (Every 3 Wins)     |
|--------------------|------------------------------|--------------------------------------|
| PvP (Player vs Player) | +25 ZNT & +20 XP        | +5 XP & +5 ZNT per 3 win streak    |
| PvAI (Player vs AI)    | +20 ZNT & +17 XP        | +4 XP & +4 ZNT per 3 win streak    |
| AIvAI (AI vs AI)        | +17 ZNT & +15 XP        | +3 XP & +3 ZNT per 3 win streak    |

>Note: Rewards multiples apply

---

## **Flowchart Multiplayer Mode**

### **Multiplayer Access & Matchmaking Flow**

```mermaid
flowchart TD
    A[Player completes Campaign 4] --> B[Multiplayer Mode Unlocked]
    B --> C[Player Enters Multiplayer Menu]
    C --> D{Select Match Type}
    D --> D1[PvP -- Player vs Player]
    D --> D2[PvAI -- Player vs AI]
    D --> D3[AIvAI -- AI vs AI]

    D1 --> E1[Search for player with same rank]
    E1 --> F1{Opponent found in 5s?}
    F1 -- Yes --> G1[Enter Match -- PvP]
    F1 -- No --> H1[Search ±1 rank range]
    H1 --> I1{Opponent found in 5s?}
    I1 -- Yes --> G1
    I1 -- No --> J1[Match vs AI with matching difficulty]
    J1 --> G1

    D2 --> G2[Match vs AI with same player rank]

    D3 --> G3[AI vs AI -- automated battle]

    G1 --> Z[Proceed to Battle]
    G2 --> Z
    G3 --> Z
```

---

### **Post-Match Result & Leaderboard Flow**

```mermaid
flowchart TD
    A[Battle Ends] --> B{Match Result}
    
    B -- Win --> C1[Update Win Count]
    C1 --> D1[Update Leaderboard Rank]
    D1 --> E1{Check Win Streak}
    E1 -- Yes --> F1[Apply Win Streak Bonus]
    E1 -- No --> G1[No Bonus]
    F1 --> H1[Grant XP & ZNT Rewards]
    G1 --> H1
    H1 --> I1{Weekly or Monthly?}
    I1 -- Weekly --> J1[Top 10 → Weekly Bonus XP & ZNT]
    I1 -- Monthly --> K1[Top 3 → Exclusive AI Custom Items]
    I1 -- Neither --> L1[End of Flow]

    B -- Loss --> C2[Apply 70% Reward Penalty]
    C2 --> D2{Lost to Lower-Ranked Enemy?}
    D2 -- Yes --> E2[Apply Additional XP Penalty -10%]
    D2 -- No --> F2[Standard Loss Reward]
    E2 --> G2[Distribute Reduced Rewards]
    F2 --> G2
    G2 --> L1

    B -- AFK or Disconnect --> C3[No Rewards Granted]
    C3 --> L1

```

---

### **Reward System Flow**

```mermaid
flowchart TD
    A[Battle Ends] --> B{Match Result}
    
    %% Branch - Victory
    B -- Win --> C1[Determine Mode -- PvP / PvAI / AIvAI]
    C1 --> D1[Calculate Base Rewards -- ZNT & XP]
    D1 --> E1{Win Streak?}
    E1 -- Yes --> F1[Apply Streak Bonus]
    E1 -- No --> G1[Skip Bonus]
    F1 --> H1[Check Rank Difference]
    G1 --> H1
    H1 --> I1{Defeated Higher-Rank Enemy?}
    I1 -- Yes --> J1[Apply +10% XP Bonus]
    I1 -- No --> K1[No Bonus]
    J1 --> L1[Send Rewards to Mailbox / Inventory]
    K1 --> L1

    %% Branch - Defeat
    B -- Loss --> C2[Calculate Loss Penalty --70%]
    C2 --> D2{Lost to Lower-Rank Enemy?}
    D2 -- Yes --> E2[Apply Extra XP Penalty --10%]
    D2 -- No --> F2[Standard Loss Reward]
    E2 --> G2[Send Reduced Rewards to Mailbox]
    F2 --> G2

    %% Branch - AFK / Disconnect
    B -- AFK or Disconnect --> H2[No Rewards Granted]

    %% Leaderboard Bonus Check
    L1 --> I2{Weekly / Monthly Leaderboard?}
    I2 -- Weekly Top 10 --> J2[Send Bonus XP & ZNT]
    I2 -- Monthly Top 3 --> K2[Send Exclusive AI Items]
    I2 -- No --> L2[End of Reward Flow]
    G2 --> L2
    H2 --> L2
```

---

# Avatar Customization

## Concept of Customization
In the game Sumobot, players are provided with the ability to personalize and adjust the visual appearance of their robots. This feature allows players to reflect their personal gameplay style or express their unique identity through design. The avatar design system follows a Simple Flat visual principle, which supports flexible customization of shapes and colors while ensuring that each robot remains simple and easily recognizable during gameplay. Although customization does not impact player rankings on the leaderboard, it will be visible during match replays as a part of the robot’s identity.

## How to Obtain Customization Options
All players begin with access to a default avatar set. However, not all customization options are available from the start. Players must unlock additional options through various means, such as spending the in-game currency known as Zenith (ZNT) or completing specific requirements.

- **Standard Customizations**: These become available after players complete certain campaigns.
- **Paid Customizations**: These can be purchased using Zenith (ZNT), or obtained by completing achievements, finishing quests, or receiving rewards from specific gameplay modes.
- **Premium Customizations**: These are only obtainable during limited-time events that occur during game updates. Once the event ends, these items are no longer accessible, making them exclusive collectibles.

### Estimated Customization Economy
- Basic color options: Free / 10–50 ZNT  
- Special themed colors: 50–150 ZNT  
- Accessories: 100–300 ZNT (depending on item rarity)  
- Visual effects: 300–500 ZNT

**Examples of Quests or Achievements that Unlock Customizations:**
- Win ten matches without falling → Unlocks an exclusive color.
- Survive for thirty seconds in survival mode → Unlocks a spark effect on the wheels.
- Defeat the highest-level AI opponent in Player versus AI mode → Unlocks a uniquely designed antenna.

## Categories of Customization
The customization system in Sumobot allows players to personalize their robot using a wide range of elements, which include both aesthetic enhancements and gameplay-related changes. The available categories are as follows:

### A. Base (Robot Core Shape)
- This defines the main structure and silhouette of the robot.
- The base can include simple patterns or textures for added visual interest.

### B. Color (Color Schemes and Themed Designs)
- Players can apply different colors to specific sections of their robot.
- Some colors are restricted and can only be acquired through events or achievements.
- Special themes may add distinct visual effects, such as tattoos or carvings in demonic designs.

### C. Accessories (Additional Visual Features)
- **Antennae**: Comes in various shapes and colors.
- **Wheels, Legs, and Movement Effects**: Custom parts that influence the robot's animation.
- **Emblems and Stickers**: These can be attached to parts of the robot’s body.
- **Visual Effects**: Available only as premium customization options.
> **Note:** All visual effects are purely aesthetic. They do not alter the speed, strength, or combat abilities of the robot. Some effects are action-based, such as sparks appearing when accelerating rapidly or smoke clouds forming after being hit.
- Players are limited to equipping one antenna, one visual effect, and one type of wheel or leg at any given time.
- It is not possible to equip two accessories that occupy the same position on the robot (for example, equipping two antennae simultaneously is not allowed).

### D. Weapons and Armor
These components have a direct impact on gameplay.
- **Weapons**: Do not necessarily resemble traditional weapons. They may include unconventional features such as spikes on wheels, blades on the sides of the robot, or additional propulsion units. Weapons affect knockback mechanics and collision outcomes with opponents.
- **Armor**: May take the form of metallic plating, energy fields, or even themed costumes such as suits or cosplay outfits. These designs also function as defensive enhancements.

### E. Special Items (Full Costumes and Event Sets)
- Special costumes are full sets that provide exclusive gameplay buffs when equipped in their entirety.
- These items are only released during special limited-time events.
- Examples include seasonal themes like Halloween, New Year celebrations, or content related to in-game competitions.

## Customization Selection System
Sumobot utilizes a list-based selection system for customization options. The rationale for implementing this system includes:
- To simplify user interface navigation and interactions.
- To maintain proper alignment of customizable elements and avoid placement errors.
- To eliminate the need for collision detection between accessories.

**User Interface Mechanism:**
1. Players can select which part of the robot they want to customize, such as its color, wheels, antenna, or visual effects.
2. Each customization category is represented as a grid of selectable options with clear icons.
3. Selecting an item will immediately update the robot’s appearance in the preview window.
4. Players may mark up to five favorite customization options per category for faster selection.
5. A “Zoom In” function is provided for detailed inspection of visual elements.

### Preview System
The customization preview is rendered in a two-dimensional model, consistent with the established Simple Flat art style. Any modifications are shown instantly on the robot model at the center of the screen. Players can switch between categories to observe each individual change.

- A "Reset" button is available to revert the robot to its default appearance.
- An "Apply" button is used to confirm and save the new customization settings.

## Preset and Loadout Management System

### A. Saving Customization Presets
Players have the ability to save their robot customization setups for future use. These presets are collections of predefined customization choices. This system is designed to:
- Allow players to quickly change their robot’s appearance without manually reselecting each component.
- Encourage players to explore and experiment with different visual combinations.
- Save time for players who want to prepare quickly before a match.

**How the Preset System Works:**
- Players may save up to three different customization presets, accessible from the customization menu at any time.
- Each preset stores the selected color scheme, accessories, visual effects, and robot parts.
- Players may rename or delete their saved presets for better organization.

### B. Loadout Slots for Quick Appearance Switching
If the inventory is comparable to a wardrobe, then loadouts function as its shelves, where players can store and organize different preset appearances. Players can create and save multiple loadouts to enable quick transitions between various robot looks. This system is essential for players who wish to adapt their robot’s appearance based on the specific game mode or strategic approach they are pursuing. It also contributes to a more enjoyable and streamlined experience, allowing players to avoid the need to manually customize their robot before each match.

- Loadouts can be selected either before the match begins or from the customization menu.
- Loadouts may only be changed before a match starts and cannot be modified during a match.
- Each loadout slot may contain a different customization preset.
- There is a limit to how many loadouts can be saved. By default, players receive three slots, and additional slots may be purchased through in-game transactions.
- If a loadout is deleted, the configuration must be set up again from scratch, as it cannot be restored automatically.
- Loadouts can be renamed to help players differentiate between various saved presets.

**Examples of Loadout Usage:**
- **Loadout 1 – Speed Build**: Features a lightweight weapon, fast wheels, and accessories that enhance acceleration.
- **Loadout 2 – Tank Build**: Equipped with heavy armor, durable shields, and accessories that reduce knockback.
- **Loadout 3 – Trickster Build**: Utilizes deceptive visual effects and accessories to confuse or distract opponents.

---

## UI Flow – Avatar Customization

#### 1. Main Menu
- [ ] ➝ Tap "Customization" → navigates to the Avatar Customization scene

#### 2. Customization Menu
- Main layout displays the robot preview (2D Simple Flat style)
- Category tabs or sidebar options:
  - Base
  - Color
  - Accessories
  - Weapons
  - Armor
  - Special Items
  - Loadouts

#### 3. Customization Category Flow *(Example: Accessories)*
- Tap on a category → shows subcategories (e.g., Antennae, Wheels/Legs, Emblems, Visual Effects)
- Each subcategory → shown as a grid of icons
- Tap on any item → immediately updates robot preview in the center
- Available buttons:
  - Favorite (mark up to 5 items per category)
  - Zoom In (for detailed inspection)
- Locked item indicator + tooltip: *“Unlock via Quest / Purchase with ZNT”*

#### 4. Preset & Loadout System
- Save Preset button → saves the current robot appearance
- Loadouts tab shows available slots:
  - Loadout 1 / 2 / 3 (default)
  - Options: Rename, Delete, Apply
- Loadouts allow fast appearance switching based on gameplay strategy

#### 5. Bottom Action Buttons
- Reset → Reverts to default robot appearance
- Apply → Saves the new customization and exits the menu

#### 6. Unlock Mechanism UI
- Locked items show a lock icon
- Tapping on a locked item → shows pop-up:
  - *“Unlock this item for 150 ZNT?”*
  - Or: *“Unlock by completing the achievement: Win 10 matches without falling.”*

---

### Flowchart TD

```mermaid
flowchart TD
    A[Main Menu] --> B[Customization Menu]

    B --> C1[Base]
    B --> C2[Color]
    B --> C3[Accessories]
    B --> C4[Weapons]
    B --> C5[Armor]
    B --> C6[Special Items]
    B --> D[Loadouts]

    C3 --> C3A[Antennae]
    C3 --> C3B[Wheels / Legs]
    C3 --> C3C[Emblems / Stickers]
    C3 --> C3D[Visual Effects]

    D --> D1[Loadout 1]
    D --> D2[Loadout 2]
    D --> D3[Loadout 3]
    D1 --> D1A[Rename / Delete / Apply]
    D2 --> D2A[Rename / Delete / Apply]
    D3 --> D3A[Rename / Delete / Apply]

    B --> E[Preview Window]
    E --> F[Zoom In]
    E --> G[Reset]
    E --> H[Apply]

    C1 --> E
    C2 --> E
    C3 --> E
    C4 --> E
    C5 --> E
    C6 --> E

    C1 --> I[Favorite Item]
    C2 --> I
    C3 --> I
    C4 --> I
    C5 --> I
    C6 --> I

    I --> E

    C1 --> J[Locked Item]
    C2 --> J
    C3 --> J
    C4 --> J
    C5 --> J
    C6 --> J

    J --> K[Unlock with ZNT or Quests]
```

---

# Items and Inventory Design

## About Items in Sumobot
In Sumobot, items are not limited to visual aesthetics. Many items also have a direct impact on gameplay. These items can improve a robot's performance, modify combat strategies, and support player progression throughout the game.

- Players can choose items with effects that match their preferred combat style, whether aggressive, defensive, or strategic.
- Some items can enhance speed, strengthen defenses, or introduce unique effects during battles.
- New items can be obtained through purchases, match rewards, or crafting.
- With a variety of items offering special effects, players are encouraged to experiment with combinations to more effectively defeat opponents.
- Players may unlock new items by completing matches, leveling up, or achieving specific challenges.
- Items can be upgraded or fused to create stronger versions.

## Categories of Available Items

### 1. Weapons
Weapons in Sumobot are not conventional tools for direct attacks. Instead, they influence knockback, collisions, and physical interactions between robots.

**Gameplay Effects:**
- Increase Knockback - Opponents are pushed further upon impact.
- Apply Additional Effects - Such as reducing an opponent's control after being hit.
- Alter Attack Patterns - Some weapons suit aggressive tactics, while others assist in area control.

### 2. Shields / Armor
Shields and armor reduce the knockback received during collisions, helping robots stay stable and avoid being pushed out of the arena.

**Gameplay Effects:**
- Reduce Knockback - Robots are less likely to be thrown off balance.
- Improve Durability - Some shields absorb one strong hit before breaking.
- Adjust Robot Weight - Heavier armor increases stability but reduces speed.

### 3. Accessories — Buff Enhancers and Unique Effects
Accessories are supplementary items that provide small buffs or unique effects. Unlike weapons or armor, accessories do not directly affect combat but serve as supportive tools.

**Gameplay Effects:**
- Provide minor buffs, such as slight increases or decreases to stats.
- Cannot replace the role of weapons or shields, but add strategic depth.
- There is a limit to how many accessories can be equipped at once.

### 4. Full Set Items (Complete Costume Sets)
Full Set Items include a complete set of customization elements (e.g., body, wheels, special accessories). When all parts of a set are equipped, players receive an exclusive buff not available when using only parts of the set.

**Gameplay Effects:**
- Buffs are only granted when the full set is equipped.
- Sets support various playstyles: aggressive, defensive, or flexible.
- Some sets are only available during special events or challenges.
- Each set offers unique special effects.

### 5. [Upcoming] Battery
Batteries are temporary power-up items that activate for a limited time during a match. Unlike weapons or armor, their effects are triggered manually and have usage limits.

**Gameplay Mechanics:**
- Batteries do not appear visually on robots and can be used anytime during a match.
- Effects are temporary and expire after a short period.
- Players can bring 2–3 batteries per match.
- Batteries have cooldowns, preventing rapid reuse.
- Some batteries are single-use per round; others allow multiple uses with long cooldowns.
- Batteries are consumable items, so players must use them wisely.

## Rarity Tiers
> **Note**: 
> Item rarity will not be applied right from the start. The first update will only show common tier items and can evolve as updates are made.

### 1. Common (Yellow)
Basic items that are easy to obtain and frequently appear in early-stage matches.

**How to Obtain:**
- Purchasable with a small amount of Zenith (ZNT).
- Given as rewards in early campaigns or tutorials.

### 2. Special (Green)
Items with stronger effects or additional features compared to common items.

**How to Obtain:**
- Acquired after several matches or daily missions.
- Purchasable with a moderate amount of ZNT.

### 3. Rare (Blue)
Items that are harder to acquire and offer special advantages.

**How to Obtain:**
- Earned from limited-time events or weekly challenges.
- Purchasable with a large amount of ZNT.
- Craftable from multiple Common and Special items.

### 4. Epic (Orange)
Items with unique effects that can significantly alter the course of a match.

**How to Obtain:**
- Rewarded during exclusive events.
- Craftable from multiple Rare items.
- Granted as tournament rewards.
- Sometimes available for purchase from other players in the market.

### 5. Legendary (Red)
Top-tier items in the game, extremely rare and only obtainable through exclusive events or rewards.

**How to Obtain:**
- Exclusive to tournament prizes, leaderboard milestones, or special events.
- Cannot be purchased with regular ZNT, though may be found in player markets.
- Granted from major achievements.
- Craftable with special materials.

## Inventory System in Sumobot
The inventory system in Sumobot is designed for efficient item management without being overly complex. Each player has limited capacity, requiring strategic selection of items that suit their playstyle.

### Inventory Capacity
- Sumobot emphasizes strategy and loadout planning, so item storage is not unlimited.
- Players begin with 20 slots, expandable up to 100 through purchases or achievements.
- Storable item types include Weapons, Armor, Accessories, Batteries, and Full Set Items.
- Once full, players must sell, recycle, or delete items before acquiring new ones.
- Newly obtained or purchased items do not automatically enter the Loadout; they must be manually equipped.

### Inventory Sorting & Filtering

**A. Sorting Options:**
- By Category: Weapons, Armor, Accessories, Batteries, Full Set Items.
- By Rarity: Common to Legendary.
- By Usage Frequency: Frequently used items appear first.

**B. Filtering Options:**
- Players can choose to display only specific types of items.
- Filter by Loadout: Show items currently in use within the player's Loadout.
- Filter by Status: Show only items that are eligible to be sold, upgraded, or dismantled.

**C. Favorite Tagging:**
- Players can mark favorite items for quick access in the inventory.

## Item Recycling / Disassembly System
The Disassembly System allows players to break down unused items into Crafting Materials or ZNT. This provides an option for players with excess items or those seeking materials for upgrades and fusion.

### How Disassembly Works
1. Players select an item in the inventory.
2. The item is permanently destroyed and cannot be recovered.
3. Recycling output depends on the item’s rarity and type.

**Examples:**
- 3 Common items → 1 Basic Crafting Material
- 1 Rare item → ZNT + Rare Crafting Material
- 1 Epic item → Special Blueprint for Fusion
- 1 Legendary item → Exclusive Crafting Material (conditions apply)

### Disassembly Rules & Limitations
- Not all items can be dismantled.

**Eligible Items:**
- Common, Special, Rare, Epic items (in normal condition).
- Crafted items that have not been upgraded.

**Ineligible Items:**
- Exclusive event items or limited editions (to preserve rarity).
- Upgraded items.
- Certain Legendary items (can only be dismantled if the player owns duplicates).

## Upgrade System in Sumobot
The upgrade system allows players to enhance item effectiveness without replacing them. Weapons, armor, accessories, and batteries can all be upgraded using in-game resources.

### Resources Required for Upgrades & Fusion
- **Zenith (ZNT):** Primary currency for upgrades and fusion.
- **XP / Battle Points:** Required for some upgrades.
- **Crafting Materials:** Obtained from battles or unused items.
- **Blueprints (Optional):** Required for specific fusion outcomes.

As item rarity increases, more or rarer materials are required.

### Upgradable Items and Their Effects

**Weapons**
- Function: Increase knockback or apply special effects.
- Upgrades: Stronger knockback, shorter cooldown, or added side effects.

**Armor / Shields**
- Function: Reduce knockback or increase durability.
- Upgrades: Greater knockback resistance or more impact absorption.

**Accessories**
- Function: Provide minor buffs.
- Upgrades: Enhance buffs or add new effects.

**Batteries**
- Function: Temporary effects in battle.
- Upgrades: Longer effect durations or reduced cooldown times.

### How to Upgrade Items
1. Choose the item you wish to upgrade.
   - Navigate to the Inventory menu → Select an item available for upgrade.
   - Not all items can be upgraded, especially those that are already very powerful by default.
2. Use the required resources to perform the upgrade.
3. The upgrade effect will be applied immediately.
   - Each upgrade directly enhances the item's stats without changing its appearance.
   - Upgrades cannot be undone. There is a success rate for each upgrade, which decreases as the item’s rarity increases.

**Upgrade Success Rate:**
- Common = 100%
- Special = 80%
- Rare = 60%
- Epic = 40%
- Legendary = 20%

Failed upgrades result in loss of materials without any improvement to the item.

---

## Flowchart Items and Inventory Design

### Inventory & Item Interaction Flow 

```mermaid
flowchart TD

%% Inventory & Item Interaction Flow

A[Open Inventory] --> B{Is Inventory Full?}
B -- No --> C[View Item List]
B -- Yes --> D[Prompt: Sell / Recycle / Expand Slots]
D --> C

C --> E[Select Item]
E --> F{Choose Action}

F --> G1[Equip Item]
F --> G2[Upgrade Item]
F --> G3[Fuse Item]
F --> G4[Disassemble Item]
F --> G5[Sell Item]
F --> G6[Mark as Favorite]

G2 --> H1[Check Resources -- ZNT, Materials]
H1 --> H2{Enough Resources?}
H2 -- Yes --> H3[Upgrade Attempt]
H3 --> H4{Success?}
H4 -- Yes --> H5[Item Upgraded]
H4 -- No --> H6[Materials Lost, No Upgrade]
H2 -- No --> H7[Prompt: Missing Resources]

G3 --> I1[Choose Item + Fusion Material]
I1 --> I2[Check Compatibility + Resources]
I2 --> I3{Eligible to Fuse?}
I3 -- Yes --> I4[Fusion Attempt]
I4 --> I5{Success?}
I5 -- Yes --> I6[New Fused Item Created]
I5 -- No --> I7[Failure Outcome -- Randomized]
I3 -- No --> I8[Prompt: Ineligible Fusion]

G4 --> J1[Confirm Disassembly]
J1 --> J2[Item Destroyed → Gain Materials/ZNT]

G5 --> K1[Confirm Sell]
K1 --> K2[Gain ZNT → Item Removed]

G6 --> L1[Tag Item as Favorite → Affects Sorting]

%% Optional Path from Inventory
A --> M[Filter / Sort Items]
M --> C

style A fill:#f9f,stroke:#333,stroke-width:2
style F fill:#bbf,stroke:#333,stroke-width:2
```

---

### Item Enhancement Flow
> Notes: Further flow for Fusion Item can be found in the GDD section Fusion Item.

```mermaid
flowchart TD
    A[Start -- Inventory Menu] --> B{Choose Enhancement Type}

    %% === UPGRADE FLOW ===
    B --> C1[Upgrade Item]
    C1 --> D1[Select Upgradable Item]
    D1 --> E1[Check Required Resources -- ZNT, XP, Materials]
    E1 --> F1{Resources Available}
    F1 -- Yes --> G1[Attempt Upgrade]
    G1 --> H1{Success Rate Check}
    H1 -- Success --> I1[Item Upgraded]
    H1 -- Failed --> J1[Materials Lost]
    F1 -- No --> K1[Upgrade Unavailable]

    %% === FUSION FLOW (Simplified) ===
    B --> C2[Fuse Items]
    C2 --> D2[Select Items to Fuse]
    D2 --> E2[Confirm Fusion Requirements]
    E2 --> F2{Resources Available}
    F2 -- Yes --> G2[Fusion Attempted]
    G2 --> H2[Fusion Result -- Success or Failure]
    F2 -- No --> I2[Fusion Unavailable]

    %% === DISASSEMBLY FLOW ===
    B --> C3[Disassemble Item]
    C3 --> D3[Select Eligible Item]
    D3 --> E3[Confirm Disassembly]
    E3 --> F3[Process Output -- Materials or ZNT]

    %% === END ===
    I1 --> Z[Back to Inventory]
    J1 --> Z
    K1 --> Z
    H2 --> Z
    I2 --> Z
    F3 --> Z
```

---

### Item Acquisition Flow

```mermaid
flowchart TD
    A[Start -- Main Game Flow] --> B{Item Acquisition Method}

    %% === REWARD FLOW ===
    B --> C1[Match or Event Completed]
    C1 --> D1{Conditions Met?}
    D1 -- Yes --> E1[Reward Granted -- Item Added to Inventory]
    D1 -- No --> F1[No Item Reward]

    %% === SHOP FLOW ===
    B --> C2[Access Shop Menu]
    C2 --> D2{Purchase Type}
    D2 -- NPC Shop --> E2[Buy Item with ZNT]
    D2 -- Market --> F2[Buy Item from Player]
    E2 --> G2[Item Sent to Inventory]
    F2 --> G2

    %% === CRAFTING FLOW ===
    B --> C3[Access Crafting Menu]
    C3 --> D3[Select Craftable Item]
    D3 --> E3{Have Required Materials?}
    E3 -- Yes --> F3[Item Crafted]
    F3 --> G3[Item Sent to Inventory]
    E3 -- No --> H3[Crafting Unavailable]

    %% === END ===
    E1 --> Z[Back to Inventory]
    F1 --> Z
    G2 --> Z
    G3 --> Z
    H3 --> Z
```

---

### Loadout Management Flow

```mermaid
flowchart TD
    A[Start -- From Inventory Menu] --> B[Open Loadout Interface]

    B --> C[Current Loadout Displayed]
    C --> D{Edit Loadout?}

    D -- Yes --> E[Select Item Slot -- Weapon, Armor, Accessory, Battery, Set]
    E --> F[Choose Item from Inventory]
    F --> G{Item Compatible?}
    G -- Yes --> H[Item Equipped to Loadout]
    G -- No --> I[Show Error Message]

    H --> J{Add More Items?}
    J -- Yes --> E
    J -- No --> K[Save Loadout]

    D -- No --> Z[Exit to Main Menu]
    K --> Z
    I --> E
```

---

### Battery Usage — In-Match Flow 

```mermaid
flowchart TD
    A[Match Start] --> B[Player Has Battery in Loadout?]
    
    B -- No --> Z[No Battery Available During Match]
    B -- Yes --> C[Wait for Right Timing]

    C --> D{Use Battery?}
    D -- No --> C
    D -- Yes --> E[Activate Battery Effect]

    E --> F{Battery Type?}
    F -- Single-Use --> G[Effect Applied → Battery Removed from Match]
    F -- Multi-Use --> H[Effect Applied → Start Cooldown]

    G --> I[Continue Match]
    H --> J[Cooldown Timer Runs]

    J --> K{Cooldown Over?}
    K -- Yes --> C
    K -- No --> J

    I --> C
```

---

# Market Design

## Sumobot Trade Structure

The Market in Sumobot is designed as a hub where players can buy, sell, and trade items. It consists of two main sections: the **NPC Store (Official Store)** and the **Player Market**, each offering various transaction mechanisms such as direct sales, auctions, and barter.

> **Note:** 
> Player Store and advanced Neoz Store capabilities will only be unlocked after the update. The initial version of Sumobot will implement a simple one-way Neoz Store first
> Since item tiers won't be implemented right away, the items sold at the beginning are only common tiers

## Marketplace Type — Neoz Store (Official Store)

**Neoz Store** is the in-game shop managed by the system, where players can directly purchase items using the in-game currency **Zenith (ZNT)**.

### Neoz – Official Storekeeper in Sumobot
1. **Name:** Neoz  
2. **Type:** AI Merchant (Mascot Only)  
3. **Role:** NPC Shopkeeper in Sumobot  
4. **Personality:** Friendly, professional, slightly sarcastic

### Background
Neoz is a sophisticated robot created specifically to manage the official store in the world of Sumobot. Unlike combat robots, Neoz is uniquely designed as a merchant AI, capable of providing fast and efficient item transactions. With holographic antennae and color-changing LED eyes, Neoz is always ready to recommend the best items for every player.

Although its main job is selling items, Neoz has a distinct personality. It often slips in sarcastic comments, especially toward stingy players or those who try to haggle (even though prices are fixed). Behind the sharp tongue, however, Neoz is kind-hearted and occasionally shares secret tips about hidden items or special events to loyal customers.

### Neoz's Responsibilities
1. Provide basic items that are always available, independent of player supply.  
2. Regulate item circulation in the game economy by offering selected goods.  
3. Serve as a source for aesthetic items and crafting materials not available in the Player Market.  
4. Introduce exclusive event items to encourage participation.
> **Note:** Neoz does not purchase items from players.

### Neoz’s Signature Dialogue
1. "Oh, you need a weapon? Hope you don’t get knocked out within 5 seconds."  
2. "This exclusive color will make your robot look cool! Does it make you stronger? Of course not."  
3. "Looking for a discount? Yeah, try somewhere else. I don’t work for free."  
4. "Wanna know a secret? I sometimes hide rare items in stock. Don’t tell anyone."

### Key Features of Neoz Store
1. Unlimited item stock, no quantity limits for sold items.  
2. Fixed prices, unless during special events.  
3. Not all items in the game can be bought from the NPC Store.  
4. Items cannot be resold to the Neoz Store.

### Item Categories in Neoz Store
1. **Aesthetic Items**  
   - Exclusive Colors → Special colors only available at Neoz Store  
   - Patterns → Design skins for robots  
   - Visual Effects → Unique particles, aura, or glow effects  
   > **Note:** These items do not affect gameplay—only visual appearance.

2. **Gameplay Items**  
   - Standard Weapons → Basic weapons with standard stats  
   - Standard Armor → Basic armor with standard stats  
   - Standard Accessories → Simple accessories with standard effects  
   - Standard Batteries → Speed boosts, knockback reduction, etc.  
   > **Note:** More powerful and unique weapons are not sold in Neoz Store. They can only be obtained via events, crafting, or the Player Market.

3. **Crafting Materials**  
   - Basic materials for upgrading and crafting  
   - Simple blueprints for creating new items  
   > **Note:** Rare crafting materials are only obtainable through battles, events, or disassembly.

## Marketplace Type — Player Store

The Player Store is a trading platform between players that enables item buying, selling, and exchanging.

1. Empowers players with economic freedom  
2. Maintains supply & demand dynamics  
3. Offers rare and unique items not available in the NPC Store

### Key Features of Player Market
1. Item prices are player-defined  
2. Supply and demand directly influence item prices  
3. Certain items can only be sold in limited quantities  
4. Barter system allows item trading without ZNT, provided the items are of equal rank

### Types of Transactions in Player Market
1. **Buy & Sell (Direct Sales)**  
   - Players list items at fixed prices  
   - Payments are made using ZNT or alternative methods (if available)  
   - Items are instantly delivered upon successful transaction  
   *Example:* A player lists a Rare Armor for 100 ZNT. Another player can instantly purchase it.

2. **Auction (Upcoming Feature)**  
   - Sellers set a starting price and time limit  
   - Other players place bids during the auction period  
   - Highest bidder at the end wins the item  
   *Example:* A player auctions a Legendary Weapon starting at 1,500 ZNT. Others bid up to 1,750 ZNT before time expires.

3. **Trade (Upcoming Feature)**  
   - Players trade items directly without using ZNT  
   - Both parties must accept the trade to complete the transaction  
   - Only items of equal value/rank can be traded  
   *Example:* A player offers an Exclusive Event Skin in exchange for another player’s Epic Weapon

## Sumobot Market Regulations

To ensure fairness and economic stability, the following rules apply to player transactions, sales limits, and the overall in-game economy.

### A. Transaction Fees
To prevent economic abuse and transaction spam, each trading activity incurs a fee:

1. **Market Tax** → 5% fee on all sales made in the Player Market  
2. **Auction Fee** → 2% upfront cost based on the starting auction price  
3. **Trade Fee** → A flat fee (5 - 50 ZNT) applies to barters depending on item rarity

**Purpose of Transaction Fees:**
1. Prevent account-to-account transaction abuse  
2. Maintain price and market balance  
3. Discourage price manipulation by certain players

### B. Sales Limitations
Not all items are freely tradable. The following restrictions apply:

1. **Bound Items** — Certain exclusive items (e.g., tournament prizes, event rewards) are non-tradeable  
2. **Time-Limited Items** — Some can only be traded during active events (e.g., seasonal content)  
3. **Non-Resellable Items** — Crafted items may only be used or dismantled—not sold  
4. **Maximum Sales Limit** — Players cannot bulk-sell large quantities to avoid market inflation

**Purpose of Sales Limitations:**
1. Prevent market domination by a few wealthy players  
2. Preserve item rarity and exclusivity  
3. Ensure new players aren't overpowered by early purchases

### C. Anti-Inflation System
To ensure item prices remain stable and fair, the following mechanisms are in place:

1. **Dynamic Supply & Demand** — Prices rise with low supply & high demand, and fall otherwise  
2. **Limited Rare Items** — Epic to Legendary tier items are only available through events, limited Neoz Store drops, or auctions  
3. **Player Sales Caps** — Limits on buying/selling rare items within certain time windows  
4. **NPC Store Rotation** — Not all items are always available; some rotate with time/events

**Anti-Inflation Goals:**
1. Keep the value of in-game currency (ZNT) stable  
2. Prevent market control by wealthy players  
3. Maintain balance between veteran and new players

---

## Market UI Structure

The Market will have two main tabs:
1. **Neoz Store (NPC Store)** → Fixed-price official store  
2. **Player Market** → Peer-to-peer trading area

### Neoz Store UI
1. Header: Store name + Neoz mascot icon  
2. Item Categories (Tabs: Aesthetic, Gameplay, Crafting)  
3. Item List (Grid/List view with icons, names, prices)  
4. Item Details Popup (Description, preview, Buy button)  
5. Discount/Event Notifications

### Player Market UI
1. Filter Tabs:  
   - Search Bar (by item name or category)  
   - Sorting (lowest, highest, newest)  
   - Category filters (Weapons, Armor, Accessories, etc.)
2. Items for Sale List (seller name, price, stock)  
3. Item Details (stats, price, owner, Buy/Bid/Trade button)

### Action Buttons:
1. **Sell Item** → Open listing form  
2. **Trade** → Open barter form  
3. **Auction** → Set start price and time limit

## Player UX Flow

### Buying Items
1. Open Market → Select Neoz Store / Player Market  
2. Filter items → Click desired item  
3. View item details → Click Buy → Confirm payment  
4. Item delivered to inventory

### Selling Items
1. Open Player Market → Click Sell Item  
2. Select item from inventory → Set price & quantity  
3. Confirm listing → Item added to market

### Trade / Barter
1. Choose Trade → Select item to trade  
2. Send trade offer to another player  
3. If accepted, transaction is complete

### Auction
1. Choose Sell → Select Auction Mode  
2. Set starting price & time limit  
3. Other players place bids → Highest bid wins

### Visual Aesthetic
1. Minimalist, futuristic robotic hologram UI  
2. Dominant colors: Neon blue with purple/yellow accents (tech vibes)  
3. Neoz features dialogue bubbles for interaction  
4. Clear iconography (ZNT coin icon, weapon, armor icons, etc.)

---

## Flowchart Market

### In First Versions

```mermaid
flowchart TD
    A[Main Menu] --> B[Market]

    B --> C[Neoz Store - Basic]

    C --> C1[Aesthetic Items]
    C --> C2[Gameplay Items]
    C --> C3[Crafting Materials]

    C1 --> D1[Colors]
    C1 --> D2[Patterns]
    C1 --> D3[Visual Effects]

    C2 --> E1[Standard Weapons]
    C2 --> E2[Standard Armor]
    C2 --> E3[Standard Accessories]
    C2 --> E4[Standard Batteries]

    C3 --> F1[Basic Materials]
    C3 --> F2[Blueprints]

    C --> G[Item Details View]
    G --> H[Buy Item]
    H --> I[Item Delivered to Inventory]
```

---

### In Final Versions

```mermaid
flowchart TD
    A[Main Menu] --> B[Market Menu]
    
    B --> C1[Neoz Store - NPC Store]
    B --> C2[Player Market]

    %% Neoz Store
    C1 --> C1A[Aesthetic Items]
    C1 --> C1B[Gameplay Items]
    C1 --> C1C[Crafting Materials]

    C1A --> C1A1[Exclusive Colors]
    C1A --> C1A2[Patterns]
    C1A --> C1A3[Visual Effects]

    C1B --> C1B1[Standard Weapons]
    C1B --> C1B2[Standard Armor]
    C1B --> C1B3[Standard Accessories]
    C1B --> C1B4[Standard Batteries]

    C1C --> C1C1[Basic Materials]
    C1C --> C1C2[Simple Blueprints]

    %% Player Market
    C2 --> C2A[Buy and Sell]
    C2 --> C2B[Auction - Upcoming]
    C2 --> C2C[Trade or Barter - Upcoming]

    C2A --> C2A1[Set Price]
    C2A --> C2A2[List Item]
    C2A --> C2A3[Instant Purchase]

    C2B --> C2B1[Set Starting Price]
    C2B --> C2B2[Set Time Limit]
    C2B --> C2B3[Players Bid]

    C2C --> C2C1[Choose Items to Trade]
    C2C --> C2C2[Send Offer]
    C2C --> C2C3[Both Accept → Trade Complete]

    %% Flow Examples
    E1[Player Buys Item] --> B
    E1 --> C1
    E1 --> C1A1
    E1 --> F1[View Item Details]
    F1 --> F2[Click Buy → Confirm → Item Delivered]

    E2[Player Sells Item] --> C2
    E2 --> C2A
    E2 --> C2A1
    C2A1 --> G1[Confirm Listing → Item Listed]

    E3[Player Trades Item] --> C2C
    E3 --> C2C1
    E3 --> C2C2
    E3 --> G2[Offer Accepted → Trade Complete]

    E4[Player Auctions Item] --> C2B
    E4 --> C2B1
    E4 --> C2B2
    E4 --> C2B3
    E4 --> G3[Highest Bid Wins]
```

---

# Item Fusion Rules

Item Fusion is a system in which players can combine two or more distinct items to create a new, more powerful item with unique effects. Unlike Item Upgrades, which merely increase the level and statistics of the same item, Fusion allows for the creation of items with new abilities or special elements. The core concept is to create hybrid items with mixed properties, such as a weapon that carries electrical effects or a shield that reflects attacks.

To maintain balance and prevent the system from becoming overpowered, certain rules must be applied:

## A. Compatibility Requirements
Not all items can be fused. Only compatible items can undergo fusion. Each item must have an appropriate "Fusion Type." For example:

- **Weapon + Core Elemental** → Weapon with elemental effects
- **Armor + Reinforcement Material** → Enhanced armor
- **Booster + Cooling Module** → Turbo engine with automatic cooling

## B. Fusion Limits and Conditions
Items can only be fused once or at most twice. Furthermore, fusion results cannot be fused again with other fusion results. This is a limit for the initial version, but it is possible that this consideration may be expanded in future updates.

To perform fusion, additional materials beyond the items themselves are required, such as **Zenith (ZNT) and Crafting Materials** in order to evolve the item.

## C. Success Probability & Failure Risks
The success rate for fusion is similar to that of item upgrades, but with higher risks. If fusion fails, the following outcomes are possible:

- **The item is lost** (optional, if a more hardcore system is desired).
- **The item reverts to its original form** without any upgrades. The player loses the material and one of the items intended for fusion.
- **The fused item gains negative effects**, making it weaker than before.

## D. Randomized Stats of Fused Items
The stats of a fused item are randomized, calculated based on the fusion materials. 
Example: If Item A has 100 ATK and Item B has 50 ATK, the resulting fusion item could have an ATK value between **75 and 125**.

## Balancing Fusion Items
| Balancing System      | Description |
|-----------------------|-------------|
| Tier System           | Items can only evolve within the same or lower tier |
| Fusion Cost           | Fusion requires Zenith (ZNT) or crafting materials to prevent spam fusion |
| Fusion Cooldown       | Players must wait a certain time before fusing again (optional) |
| Fusion Success Rate   | The rarer the item, the lower the success chance |
| Stat Scaling          | Evolution results must stay balanced, e.g., +10% stat per evolution instead of extreme boosts |

---

## Flowchart Fusion Item

```mermaid
flowchart TD
    A[Start Fusion Process] --> B[Select Compatible Items]
    B --> C{Fusion Type Valid?}
    C -- Yes --> D[Add Additional Materials -- ZNT, Crafting Items]
    C -- No --> Z1[Error: Incompatible Items]

    D --> E[Check Fusion Limits]
    E --> F{Has Item Been Fused Before?}
    F -- No / Once --> G[Proceed to Fusion Attempt]
    F -- Already Twice --> Z2[Error: Fusion Limit Reached]

    G --> H{Fusion Success?}
    H -- Success --> I[Create New Fused Item]
    H -- Fail --> J{Failure Consequence?}

    J -- Item Lost --> K1[Item Destroyed]
    J -- Revert to Original --> K2[Item Reverts, Materials Lost]
    J -- Negative Effects --> K3[Item Gains Debuff]

    I --> L[Assign Randomized Stats]
    L --> M[Final Item Added to Inventory]

    %% Optional: Future cooldown/limiter
    M --> N[Apply Fusion Cooldown -- Optional]

    %% Legend / Info
    subgraph Notes
        O1[Fusion Type Examples:
        - Weapon + Element Core
        - Armor + Reinforcement
        - Booster + Cooling Mod]
        O2[Success Rate Depends On:
        - Item Tier
        - Fusion Cost
        - Rarity]
    end

```

---


