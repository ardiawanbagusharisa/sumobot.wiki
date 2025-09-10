> [!NOTE]
> This page is dedicated to developers who want to contribute in building this platform. 

[Delete later]
# Outlines 
4. Technical Design 
   - Architecture 
     - System Overview 
     - Battle System 
     - Input System 
     - Log System 
     - Replay System 
     - SFX System 
     - UI System 
     - API 
     - AI Templates 
     - AI Script Submission 
5. Future Features 

---

# 1. Architecture 
## 1.1 System Overview 
If you haven't see our [game flow](https://github.com/ardiawanbagusharisa/sumobot/wiki/Developers-Page-%E2%80%90-Game-Design#2-game-flow), please read it first. In this section, we define some sub-systems (or modules) for more modular and comprehensible read, including: battle system, input system, log system, replay system, sfx system, UI system, API, AI templates, and AI script submission.  
[Overview image]

## 1.2 Battle System 
In each match (battle), a robot could be played by either human player or AI agent. Human player can use UI buttons or live command as a control input. AI agent is of course a pre-written script. Due to our team capabilities, we only implement a real-time mode (no more turn-based mode). At the moment, live command mode can only executes 1 terminal at a time, therefore local multiplayer players need to switch the turn manually. For more detail about the battle rules, read the [game design about rules](https://github.com/ardiawanbagusharisa/sumobot/wiki/Developers-Page-%E2%80%90-Game-Design#33-rules).  
<img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/17%20battlesystem%20modesoverview.png" width="600" title="Battle" alt="Battle"/>  

* In the pre-battle, all information related to the players or robots are initialized. If both player ready, proceed to the next phase by pressing `Start Battle` button. 
* In battle scene, all of game objects are instantiated, and then 3-seconds initial timer starts. Then, the 60-seconds timer starts, and pop-up text appears to indicate the game is starting. Players play their actions until the game ends: either (1) one player out of the arena, or (2) time is up. The winner is the one who can survives. Then both player get rewards (XP, Coins), and the leaderboards and game data are updated. In case of both robot survived, no winner for the round. 
<img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/18%20battlesystem.png" title="Battle Flow" alt="Battle Flow"/>

## 1.3 Input System 
### 1.3.1 UI Buttons 
The default key binding for UI buttons are as follows:   
| Action | Player 1 | Player 2|
| --- | --- | --- |
| Accelerate | `W` | `O` |
| Turn left | `A` | `K` |
| Turn right | `D` | `;` (semicolon) |
| Dash | `E` | `I` |
| Skill | `Q` | `P` |

### 1.3.2 Live Command 
Live command is one of the control mode player can use as an alternative control to do actions and gain game information. 
* First, player need to write a command on the command terminal. The terminal can also be unfolded by clicking the small arrow on the right. 
* Then the terminal UI will get the command text and parse to the live command system. Here, the system will do initial checking if there is an error on the command text structure. 
* Both pass command and error command will trigger a notification to the player. In case the command is exist and clean, the system will try to perform the action and it will directly impact the gameplay. Additionally, a Log system will try to push a log data.  
<img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/15%20livecommandflow.png" width="600" title="Live Command Flow" alt="Live Command Flow"/>  

**Available commands**  
| **Command** | **Description** |
| --- | --- |
| `accelerate(d)` | Accelerate the robot forward within duration `d` (`0.1` to `n`) (second). Default duration = `0.1`. |
| `turnleft(d)` | Turn the robot to the left (counter-clockwise) direction with given duration `d` (`0.1` to `n`) (second). Default duration = `0.1`. |
| `turnright(d)` | Turn the robot to the right (clockwise) direction with given duration `d` (`0.1` to `n`) (second). Default duration = `0.1`. |
| `dash()` | Dash the robot forward with a faster forward velocity. |
| `skill()` | Activate robot's special skill (`Boost` or `Stone`). |
| `clear()` | Clear the text on the command terminal. |
| `open` | Open the command terminal. |
| `close` | Close the command terminal. |
| `help` | Show all available terminal commands. |
| `API` | [TBD] |

### 1.3.3 AI Script 
We have provided many AI templates using various algorithms that the players can modify. Within the template script, players can call our API to gather game states and feed them into your AI brain. 

**Available AI script templates**  
| **Categories** | **Algorithms** |
| --- | --- | 
| Template | `Dummy script` | 
| Rule-based | `Primitive (if-else)`, `FSM`, `BT`, `Utility`, `Fuzzy` |
| Computational Intelligence | `NN`, `MCTS`, `GA` |
| Machine Learning | `NN`, `DQN`, `PPO` |
| Language Model | `SLM-ActionGPT`, `Pre-builts` |

## 1.4 Log System 
## 1.5 Replay System 
## 1.6 API 
## 1.7 Competition 
## 1.8 AI Script Submission & Competition 
We intend to host a competition where we will open three leaderboards that are associated with the input types (UI buttons, live command, AI script). The first initial trial will be an AI script competition in February-March 2026. Because of our limitation, this initial competitions will be held as follows: 
1. Players (users) fork our main Sumobot repository, and clone it into player's local machine. 
2. Players modify an AI script template and do local simulations. 
3. Players submit the AI script by informing me Sumobot team through email, and then push a PR from the forked repository. Specifically, using this format: In the "`Competition`" folder, each player must create new folder "`<Developer name with no space>`". Then, put the modified script and rename it "`Bot<algorithm_name_with_no_space><version_if_any>`". 
4. Then, the Sumobot team will validate it through semi-auto validation using LLM. 
5. Once it reached the deadline, we will perform the simulations. We will make it as publicly available as possible. 

## 1.9 SFX System 
## 1.10 UI System 
All UI elements on the scene should be under a panel parent depending on the functionality. All the panels should be under the same canvas root to make sure they are responsive and manageable. 
[UI image]