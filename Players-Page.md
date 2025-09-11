> [!NOTE]
> This page is dedicated for Sumobot players. 

# Outlines 
5. AI Templates 
6. API 
8. Programming Resources 
9. Future Features 

# 1. About 
In Sumobot, a player controls a sumo robot, compete another opponent by pushing the other opponent's robot out from the arena. The arena is circle-shaped, and there is limited timer of 60 seconds for each round. The game will be played as best-of-1, best-of-3, and best-of-5 rounds. There are 3 player modes: PvP, PvAI, and AIvAI. There is only one mode of gameplay: real-time. There are three control modes: UI buttons, live command, and AI script. All winning converts to XP or coins, and can be used in the in-game market.  
[Header image]  

Currently we have only implemented offline, local multiplayer mode. Player may choose to control the Sumo robot using one of these: UI buttons, live command, or AI script. When choosing UI buttons, players can also use keyboard keys. While using live command (especially when both players are using the same live command as inputs), players may switch manually after a player done performing one command because we have not implemented the turn mechanism yet. 

# 2. Mechanics 
## 2.1 Actions 
Sumobot is extremely simple to play, but yet offers strategic move patterns to master. There are only 4 actions the player can do:
* **Accelerate**: Robot accelerates forward for short distance and slow speed.
* **Turn (left or right)**: Robot rotates to left or right side. It can also move forward depending on the current acceleration.
* **Dash**: Robot accelerates forward for longer distance and faster speed.
* **Special skill**: Depends on the skill, robot can do special ability to enhance the winning rate. For now, there is only 2 special skill, Boost and Stone. See the Skill rules below.   
[Control image]

## 2.2 Rules 
* **Rounds**: Each battle is played for 3 rounds and each round must have a winner by deciding who is closest to the middle of area (for current development).
* **Timer**: Each round is played for 60 seconds. With the 10 seconds for the initial preparation before the 60 seconds-timer starts. The color of the timer font will change according to the condition of the timer closer to 0 seconds. For example, green color on 60-30s, orange on 29-15s, and red on 14-0s. The text may also shaken a little. Except single player (campaign) mode, there is no pause in timer in this game.
* **Win-lose Condition**: There is only one way to win: push the enemy robot or let it move out of the arena. In case both robots survived, no winner. 

## 2.3 Physics 
* **Collision**: When a robot A hit opposing robot B, the robot B will bounce relative to the reflective direction and the magnitude of the last velocity of robot A. However, we may also apply a random value to make the collision a little more unpredicted.
* **Slowing Down**: If there is no input action (except just turning) and there stopping delay timer is reached, robot start to slowing down until it stops. 

# 3. Controls 
## 3.1 UI Buttons 
The default key binding for UI buttons are as follows:  
| **Action** | **Player 1** | **Player 2** |
| --- | --- | --- |
| Accelerate | `W` | `O` |
| Turn left | `A` | `K` |
| Turn right | `D` | `;` (semicolon) |
| Dash | `E` | `I` |
| Skill | `Q` | `P` |

## 3.2 Live Command 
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

## 3.3 AI Script  
We have provided many AI templates using various algorithms you can modify. Within the template script, you can call our API to gather game states and feed them into your AI brain. 

**Available AI script templates**  
| **Categories** | **Algorithms** |
| --- | --- | 
| Template | `Dummy script` | 
| Rule-based | `Primitive (if-else)`, `FSM`, `BT`, `Utility`, `Fuzzy` |
| Computational Intelligence | `NN`, `MCTS`, `GA` |
| Machine Learning | `NN`, `DQN`, `PPO` |
| Language Model | `SLM-ActionGPT`, `Pre-builts` |

*For the detailed information, go to [players page - AI script & resources](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-AI-Scripts-&-Resources). 

# 4. AI Script Submission & Competition 
We intend to host a competition where we will open three leaderboards that are associated with the input types (UI buttons, live command, AI script). The first initial trial will be an AI script competition in February-March 2026. Because of our limitation, this initial competitions will be held as follows: 
1. Players (users) fork our main Sumobot repository, and clone it into player's local machine. 
2. Players modify an AI script template and do local simulations. 
3. Players submit the AI script by informing me Sumobot team through email, and then push a PR from the forked repository. Specifically, using this format: In the "`Competition`" folder, each player must create new folder "`<Developer name with no space>`". Then, put the modified script and rename it "`Bot<algorithm_name_with_no_space><version_if_any>`". 
4. Then, the Sumobot team will validate it through semi-auto validation using LLM. 
5. Once it reached the deadline, we will perform the simulations. We will make it as publicly available as possible. 