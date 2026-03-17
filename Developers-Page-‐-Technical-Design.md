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

---

# 1. Architecture 
## 1.1 System Overview 
If you haven't see our [game flow](https://github.com/ardiawanbagusharisa/sumobot/wiki/Developers-Page-%E2%80%90-Game-Design#2-game-flow), please read it first. In this section, we define some sub-systems (or modules) for more modular and comprehensible read, including: battle system, input system, log system, replay system, sfx system, UI system, API, AI templates, and AI script submission.  
[Overview image]  

### Folder Structure 
```csharp
Assets/                     
  Devs/                     // Sumobot developer folder
    <Developer folder>/     // A Sumobot developer folder which may includes: scripts, scenes, etc.
    Competition/            
      <Developer folder>    // A single developer for a player or a developer who want to compete in the AI competition. 
  Resources/                
    Logs/                   // All logs provided by the `LogManager` could be stored in here. 
    Materials/                
    Prefabs/               
    Sprites/                
    Models/                    
    Fonts/                  // This folder stores the AI models, not 3D models. 
  Scenes/
  Scripts/                  // All Sumobot scripts are stored in here. 
    Battle/ 
    Bot/ 
      Core/ 
      Examples/             // Folder to stores all AI script templates. 
    Editor/
    Helper/ 
  Tools/                    // Store any tools needed for the development of Sumobot. 
```

**How to name an in-progress scene**: <SceneName>_<FeatureName>_<version>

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
We have provided many AI templates using various algorithms that the players can modify. Within the template script, players can call our API to gather game states and feed them into your AI brain. Go to folder `Bot` > `Example` to find the following templates. 

**Available AI script templates**  
| **Categories** | **Algorithms** |
| --- | --- | 
| Template | `Dummy script` | 
| Rule-based | `Primitive (if-else)`, `FSM`, `BT`, `Utility`, `Fuzzy` |
| Computational Intelligence | `NN`, `MCTS`, `GA` |
| Machine Learning | `NN`, `DQN`, `PPO` |
| Language Model | `SLM-ActionGPT`, `Pre-builts` |

## 1.4 Log System 
[Deprecated, need update]  
In order to achieve our GDD in Log System section, i've created the concept of implementation Log System Component in Sumobot. There are properties (`sessions` and `current_session`), and methods or behaviour to handle logging in gameplay session and all events given from Players and their robots.

### 1.4.1 LogManager component
A structured log is our main purpose since we want to use the data and feed to our ML. Players may have multiple session or battle when they are playing Sumobot, therefore we need simple database to capture players' log. 

### 1.4.2 Sessions 
Session is a set of `gameplayID` and the `LogSession`, storing metadata, Players action, and Robot information.  
<img width="576" alt="Image" src="https://github.com/user-attachments/assets/a4d99fad-e3f8-43ed-a6a8-698e4cc6907d" />

### 1.4.3 Current Session 
Current session is a `LogSession` itself. When the Session is ended, it will be added to the `Sessions`.  

### 1.4.4 LogManager methods/ behaviour
* Gameplay State  
<img width="485" alt="Image" src="https://github.com/user-attachments/assets/08fb5c6f-8c61-43cf-9618-0534422b1994" />

* Global State  
<img width="217" alt="Image" src="https://github.com/user-attachments/assets/69fdcaf5-8aad-47e1-afe5-713d1b7b4fd1" />

* Usecase  
<img width="532" alt="Image" src="https://github.com/user-attachments/assets/d7f697fd-f727-44ab-906b-6cf4608f4c79" />

## 1.5 Replay System 
## 1.6 API 
## 1.7 AI Script Submission & Competition 
We intend to host a competition where we will open three leaderboards that are associated with the input types (UI buttons, live command, AI script). The first initial trial will be an AI script competition in February-March 2026. Because of our limitation, this initial competitions will be held as follows: 
1. Players (users) fork our main Sumobot repository, and clone it into player's local machine. 
2. Players modify an AI script template and do local simulations. 
3. Players submit the AI script by informing me Sumobot team through email, and then push a PR from the forked repository. Specifically, using this format: In the "`Competition`" folder, each player must create new folder "`<Developer name with no space>`". Then, put the modified script and rename it "`Bot<algorithm_name_with_no_space><version_if_any>`". 
4. Then, the Sumobot team will validate it through semi-auto validation using LLM. 
5. Once it reached the deadline, we will perform the simulations. We will make it as publicly available as possible. 

## 1.8 SFX & VFX System 
The SFX and VFX managers should be designed as simple, modular, standalone, as possible. So that the core game manager can interact with it with simple API.  
<img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/23%20sfxandvfx.png" width="600" title="SFX and VFX" alt="SFX and VFX"/> 

### 1.8.1 SFX System
Here are some sfxs that we need:  
- Player actions: acceleration, turn, brake/ drift, dash, boost, stone. 
- Collisions: slow collision, fast collision. 
- UI: accept, cancel, battle start, battle end, get ready. 
- BGM: lofi robotic, tech style. 

Implementation of SFXManager, using singleton. 
```csharp
public class SoundManager : MonoBehaviour
{
    public static SoundManager Instance;
    public AudioSource sfxSource;
    public AudioClip hitSound, powerUpSound, explosionSound;

    void Awake()
    {
        if (Instance == null) Instance = this;
    }

    public void PlaySFX(AudioClip clip)
    {
        sfxSource.PlayOneShot(clip);
    }
}

// call 
SoundManager.Instance.PlaySFX(SoundManager.Instance.hitSound);
```

### 1.8.2 VFX System
Here are some vfxs that we need:  
- Player actions: acceleration (trail), turn (darker trail), dash (smoke; dash icon), boost (bigger smoke; boost icon), stone (stone icon). 
- Collisions: slow collision (small spark), fast collision (bigger spark). 

## 1.9 UI System 
All UI elements on the scene should be under a panel parent depending on the functionality. All the panels should be under the same canvas root to make sure they are responsive and manageable.  
[UI image]

---

# Future Features 
- Upgradeable Bot Modules: Sensors, Brain, Cosmetic
- Procedural Arena & obstacle 
- Periodical tournament (quarter) 