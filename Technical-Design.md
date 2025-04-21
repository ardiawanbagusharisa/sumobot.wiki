## Important! 
> [!IMPORTANT] 
> Please read this part before going any further! 
Before write any code, please read this document first. The section [Coding Style](#coding-style) provides the preferred coding style to contribute in this project. Please follow it strictly. Additionally, section [Code Design Pattern](#code-design-pattern) also provide preferred pattern on how we write our code pattern. Follow it as much as you can. For more technical analysis, read section [Debugging, Testing, and Profiling](#debugging-testing-and-profiling). Finally, the whole game architecture can be found in section [Architecture](#architecture).

## Our Git Flow 
If you want to do your task, follow these steps:   
1. After **cloning** the sumobot repository, create specific issue on GitHub, and choose the parent issue. 
2. Create your specific **branch** on GitHub according to the task (issue).  
Example branch name: **dev-name-task/ subtask-issue_no**  
3. Do **fetch** or **pull** from remote, and checkout to your destined branch. 
4. Do your task or **develop**, then **commit**. 
5. Create a **pull request** associated with the issue.  Then **push** to your dev branch. **Communicate** with team (PM). 
6. **PM merge the PR**. Communicate with team. 
7. **Team do pull or fetch**. 
<img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/Git%20Flow.png" width="600" title="Our Git Flow" alt="Our Git Flow"/>

### Folder architecture for collaboration

<img width="473" alt="image" src="https://github.com/user-attachments/assets/e0cd03ad-8a10-49a9-8bf7-c4cb91f87255" />

### Scene Naming Convention:

- formula: DevName_FeatureName_v[Major].[Minor]

- explanations:  DevName → our dev alias (dev_arby)

- FeatureName →  our objective feature name (game_ui)

- vMajor.Minor → Semantic Versioning to help us tracking the iteration  

example: devarby_robotphysics_v0.01.unity


### Guideline for versioning:

-  vX.Y → vX.(Y+1)   ––  example v0.1 to v0.2

For now, we limit the iteration to v1.0, meaning the v1.0 is a final version of our current target. 

If we have many small changes, it might be v0.100


### Use case
1. DevA creates pull from “dev” (dev is a branch for integrating on-going development across developers)
2. DevA creates branch “dev_devA” from branch “dev”
3. DevA is working on a task “core_robot_physics”, therefore DevA need to create folder inside Assets→Dev→here.
4. After done, DevA creates a Pull Request to “dev”
5. Project Manager (PM) would approve the Pull Request
6. DevA comments about the task he has done in Github issue with mentioning commit id-nya & Close the issue



## Coding Style

### Overview

We are using Unity 6000f with Visual Studio 2022 as the IDE to help us developing Sumobot. We follow standards C# conventions in [official](https://github.com/ktaranov/naming-convention/blob/master/C%23%20Coding%20Standards%20and%20Naming%20Conventions.md), In order to keep the code understandable by others. We stated our Coding Style, please follow the recommendation below: 

### **1. Naming Conventions**
- Use **PascalCase** for class, method, and property names.
  - Example: `class PlayerController`, `void StartGame()`
- Use **camelCase** for local variables and parameters.
  - Example: `int playerScore`, `void Move(float speed)`
  - Use `_` at the first of variable name for private property, for example "int _userData"
- Use **ALL_CAPS** for constants.
  - Example: `const int MAX_LIVES = 5;`.

### **2. Formatting & Structure**
- Use **four spaces** for indentation (no tabs).
- Keep **one statement per line**.
- Place **opening braces on the next line**.
  - Example:
    ```csharp
    if (isGameOver)
    {
        RestartGame();
    }
    ```
- Limit line length to **100 characters** where possible.

### **3. Code Organization**
- Order class members as follows:
  1. Fields (public first, then private)
  2. Properties
  3. Constructors
  4. Methods (public first, then private)
- Use **regions** to organize large classes:
  ```csharp
  #region Movement
  void Dash() { }
  void Bounce() { }
  #endregion
  ```

### **4. Best Practices**
- Avoid **magic numbers**; use named constants instead.
- Use **null checks** to prevent errors.
  - Example: `if (player != null)
    {
        player.Dash();
    }`
- Write **self-explanatory code**; prefer clarity over cleverness.
- Use **summary comments** for complex methods.
  ```csharp
  /// <summary>
  /// Moves the player forward based on input.
  /// </summary>
  void Move(float speed)
  {
  }
  ```

### **5. Control Flow Conventions**

#### If / Else

Always use braces, even for single-line statements.
```csharp
if (isReady)
{
    StartGame();
}
else
{
    WaitForPlayer();
}
```

#### Ternary Operator

Use only for simple conditional assignments.

```csharp
string status = isAlive ? "Alive" : "Dead";
```

#### Switch Statements

Use default case and braces for clarity.

```csharp
switch (currentState)
{
    case GameState.Playing:
        HandlePlaying();
        break;
    case GameState.Paused:
        HandlePaused();
        break;
    default:
        Debug.LogWarning("Unhandled state.");
        break;
}
```

#### For Loops

Avoid hardcoded values; use named constants or variable limits.

```csharp
for (int i = 0; i < maxEnemies; i++)
{
    SpawnEnemy();
}
```

#### While Loops

Ensure conditions will eventually evaluate to false.

```csharp
while (!isGrounded)
{
    Fall();
}
```

#### Do-While

Use sparingly and only when necessary.

```csharp
do
{
    AttemptReconnect();
} while (!isConnected);
```

#### Try-Catch

Catch specific exceptions and log meaningful messages.

```csharp
try
{
    LoadGameData();
}
catch (IOException ex)
{
    Debug.LogError("Failed to load game data: " + ex.Message);
}
```

### Performance Considerations
- Use **object pooling** for frequently instantiated objects.
- Avoid excessive use of `Update()`; use **event-driven programming** where possible.
- Cache **component references** instead of calling `GetComponent<T>()` repeatedly.

## Code Design Pattern

### 1. Game State Management → **State Pattern**
**Why?**
- Sumobot has many states such as Main Menu, Match Setup, Battle, Pause, Game Over.
- State Pattern separates the logic of each state, making it easy to expand.

**Implementation**
```csharp
interface IGameState {
    void EnterState();
    void UpdateState();
    void ExitState();
}

class MenuState : IGameState {
    public void EnterState() { Debug.Log("Enter Menu State"); }
    public void UpdateState() { /* Handle UI */ }
    public void ExitState() { Debug.Log("Exit Menu State"); }
}

class GameStateManager {
    private IGameState currentState;
    public void SetState(IGameState newState) {
        currentState?.ExitState();
        currentState = newState;
        currentState.EnterState();
    }
}
```

---

### 2. Gameplay Loop & Event Handling → **Observer Pattern**
**Why?**
- This game has many events, such as robot getting hit, winning, losing, power-up effects activating, etc.
- With the Observer Pattern, events are not hardcoded, and the system remains flexible.

**Implementation**
```csharp
public class EventManager {
    public static Action<int> OnPlayerHit; // Event for damage
}

public class Robot {
    void TakeDamage(int damage) {
        EventManager.OnPlayerHit?.Invoke(damage);
    }
}

public class UIHealthBar {
    void Start() {
        EventManager.OnPlayerHit += UpdateHealth;
    }
    void UpdateHealth(int damage) { /* Reduce HP in UI */ }
}
```

---

### 3. AI & NPC Behavior → **State Machine + Behavior Tree**
**Why?**
- AI must be able to attack, defend, evade, and search for power-ups automatically.
- A combination of State Machine (for basic behaviors) and Behavior Tree (for complex decisions) is ideal.

**Implementation**
```csharp
public enum AIState { Idle, Attack, Evade }

class AIController {
    AIState currentState = AIState.Idle;

    void Update() {
        switch (currentState) {
            case AIState.Idle:
                if (DetectEnemy()) ChangeState(AIState.Attack);
                break;
            case AIState.Attack:
                AttackEnemy();
                break;
            case AIState.Evade:
                EvadeDanger();
                break;
        }
    }

    void ChangeState(AIState newState) {
        currentState = newState;
    }
}
```

---

### 4. Item Fusion & PCG → **Factory Pattern + Weighted Randomization**
**Why?**
- Factory Pattern allows the addition of new weapon types without modifying the core code.
- Weighted Randomization determines the probability of effects appearing during fusion.

**Implementation**
```csharp
public abstract class Item {
    public string Name;
    public float AttackPower;
}

public class Weapon : Item { public float FireRate; }
public class Shield : Item { public float Defense; }

public class ItemFactory {
    public static Item CreateItem(string type) {
        switch (type) {
            case "Weapon": return new Weapon { Name = "Plasma Gun", AttackPower = 50, FireRate = 1.2f };
            case "Shield": return new Shield { Name = "Titanium Shield", Defense = 30 };
            default: return null;
        }
    }
}
```

---

### 5. Custom Avatar & Equipment → **Decorator Pattern**
**Why?**
- Players can add accessories, visual effects, or buffs to their robots.
- Decorator Pattern enables feature addition without breaking the base structure of the robot.

**Implementation**
```csharp
public interface IRobot {
    string GetDescription();
}

public class BasicRobot : IRobot {
    public string GetDescription() => "Basic Robot";
}

public class RobotDecorator : IRobot {
    protected IRobot robot;
    public RobotDecorator(IRobot r) { this.robot = r; }
    public virtual string GetDescription() => robot.GetDescription();
}

public class ArmorUpgrade : RobotDecorator {
    public ArmorUpgrade(IRobot r) : base(r) { }
    public override string GetDescription() => base.GetDescription() + " with Armor Upgrade";
}

// Example usage:
IRobot myRobot = new BasicRobot();
myRobot = new ArmorUpgrade(myRobot);
Debug.Log(myRobot.GetDescription()); // "Basic Robot with Armor Upgrade"
```

---

### 6. UI & Menu System → **MVC Pattern**
**Why?**
Separates Model (game data), View (UI), and Controller (player input) for cleaner structure.

**Implementation Structure**
```csharp
// Model
public class PlayerData {
    public int Score;
}

// View
public class ScoreView : MonoBehaviour {
    public Text scoreText;
    public void UpdateScore(int newScore) {
        scoreText.text = "Score: " + newScore;
    }
}

// Controller
public class GameController : MonoBehaviour {
    PlayerData data = new PlayerData();
    ScoreView scoreView;

    void UpdateScore(int amount) {
        data.Score += amount;
        scoreView.UpdateScore(data.Score);
    }
}
```

---

### 7. Robot Movement & Control → **Strategy Pattern**
**Why?**
- Sumobot supports manual control, AI-driven movement, and scripted movement (for coding mode).
- Strategy Pattern allows easy addition or replacement of movement strategies without changing core logic.

**Implementation**
```csharp
// Interface for robot movement strategy
public interface IMovementStrategy {
    void Move(Robot robot);
}

// Manual movement strategy (player-controlled)
public class ManualMovement : IMovementStrategy {
    public void Move(Robot robot) {
        robot.transform.Translate(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical"));
    }
}

// AI movement strategy
public class AIMovement : IMovementStrategy {
    public void Move(Robot robot) {
        // AI finds nearest enemy
        robot.transform.position = Vector3.MoveTowards(robot.transform.position, robot.Target.position, robot.Speed * Time.deltaTime);
    }
}

// Scripted movement strategy
public class ScriptedMovement : IMovementStrategy {
    public void Move(Robot robot) {
        // Example live scripting code (can be integrated with player script)
        robot.transform.Rotate(0, 1, 0);
    }
}

// Implementation in robot
public class Robot {
    private IMovementStrategy movementStrategy;
    
    public void SetMovementStrategy(IMovementStrategy strategy) {
        movementStrategy = strategy;
    }

    public void Update() {
        movementStrategy?.Move(this);
    }
}

// Usage:
Robot myRobot = new Robot();
myRobot.SetMovementStrategy(new ManualMovement()); // Or new AIMovement(), new ScriptedMovement()
```

---

### 8. Power-Up System → **Flyweight Pattern**
**Why?**
- Saves memory by reusing the same effects for frequently appearing power-ups in the game.
- Instead of creating a new object every time, we store a reusable instance.

**Implementation**
```
// Flyweight class to store power-up effects
public class PowerUpEffect {
    private static Dictionary<string, PowerUpEffect> powerUpCache = new Dictionary<string, PowerUpEffect>();

    public string EffectType;
    public float EffectValue;

    private PowerUpEffect(string type, float value) {
        EffectType = type;
        EffectValue = value;
    }

    public static PowerUpEffect GetEffect(string type, float value) {
        if (!powerUpCache.ContainsKey(type))
            powerUpCache[type] = new PowerUpEffect(type, value);

        return powerUpCache[type];
    }
}

// Usage:
PowerUpEffect speedBoost = PowerUpEffect.GetEffect("SpeedBoost", 1.5f);
PowerUpEffect shield = PowerUpEffect.GetEffect("Shield", 50f);
```

---

### 9. Sound & Animation Effects → **Prototype Pattern**
**Why?**
- Makes it easier to duplicate sound and animation effects without recreating instances.
- Reduces garbage collection load and improves performance.

**Implementation**
```csharp
public class SoundEffect : ICloneable {
    public string Name;
    public float Volume;

    public SoundEffect(string name, float volume) {
        Name = name;
        Volume = volume;
    }

    public object Clone() {
        return this.MemberwiseClone();
    }
}

// Usage:
SoundEffect originalEffect = new SoundEffect("Explosion", 0.8f);
SoundEffect clonedEffect = (SoundEffect)originalEffect.Clone();
```

---

### 10. Leaderboard & Score System → **Singleton Pattern**
**Why?**
- Leaderboard and scores must be synchronized across the game without multiple instances.
- Singleton Pattern ensures only one global instance for the score system.

**Implementation**
```csharp
public class ScoreManager {
    private static ScoreManager instance;
    public int Score { get; private set; }

    private ScoreManager() { Score = 0; }

    public static ScoreManager Instance {
        get {
            if (instance == null) instance = new ScoreManager();
            return instance;
        }
    }

    public void AddScore(int points) {
        Score += points;
    }
}

// Usage:
ScoreManager.Instance.AddScore(10);
Debug.Log(ScoreManager.Instance.Score);
```

---

### 11. In-Game Economy (Zenith/ZNT) → **Repository Pattern**
**Why?**
- Manages item purchases, market prices, and player inventory with structure separated from core logic.
- Repository Pattern allows database/API management without modifying main game code.

**Implementation**
```csharp
public class Item {
    public string Name;
    public int Price;
}

public interface IItemRepository {
    Item GetItemByName(string name);
    void AddItem(Item item);
}

public class ItemRepository : IItemRepository {
    private List<Item> items = new List<Item>();

    public Item GetItemByName(string name) {
        return items.FirstOrDefault(item => item.Name == name);
    }

    public void AddItem(Item item) {
        items.Add(item);
    }
}

// Usage:
IItemRepository itemRepo = new ItemRepository();
itemRepo.AddItem(new Item { Name = "Laser Gun", Price = 200 });
Item myItem = itemRepo.GetItemByName("Laser Gun");
```

---

## Debugging, Testing, and Profiling

In order to develop Sumobot, we want to know that our codes are not troubling users by using Debugging and Testing. As well for the performance, memory allocation, and optimization we rely on Profiling.

### Preparing with Visual Studio 2022

from the very first-time Unity released, Visual Studio 2022 was the IDE that supports Unity in Development Game. If you are using Visual Studio Code, it's okay to follow our guideline because the approach is quite similar.

To start, you can follow this steps:  
1. Make sure that your Unity has installed *Visual Studio Editor* (Window -> Package Manager)
2. Set External Script Editor with Visual Studio (Unity -> Settings/Preferences -> External Tools -> External Script Editor)   
3. Open Script Editor (Right click on Assets folder -> Open C# Project)
4. You can see that Visual Studio 2022 has successfully attached with our Unity runtime
5. Last step, enable Development Build & Script Debugging in Unity (File -> Build Profiles / Build Settings)

Now you must seen Debugger Attached indicator in Unity in the Bottom-Right of the window, meaning we are successfuly setup Unity's Script Editor. Let's jump with our main topics.

### Debugging

Debugging is an essential part when it comes to software & game development. Because, to know our code works with our minimal expectations is by debugging. When there's error, we gather what possibilities that make the error occured is by debugging. 

Sometimes we dont know what causes the error occured, so we can put any breakpoints in the relevant context. Let's say we have a problem in using a null variable that supposed to be a game object.

I've already created a nullable game object named `enemy`, and I want to use it to calculate the distance between the enemy and Player in Robot.cs
```C#
    [SerializeField] private GameObject enemy;

    void FixedUpdate()
    {
        HandleInput();
        UpdateDashState();
        HandleStopping();

        CalcuateEnemyDistance();
    }

    public void CalcuateEnemyDistance()
    {
        var dist = enemy.transform.position - transform.position;
        Debug.Log("Your distance to enemy: " + dist.ToString());
    }
```  
Run the program, and we will get UnassignedReferenceExeception at enemy variable.

`UnassignedReferenceException: The variable enemy of Robot has not been assigned.`

What if the problem is actually more complex than a null variable?, we can use Breakpoints. Let's dig deeper.

At the line of 51, we add a Breakpoint by clicking in the left side of line numbers

<img width="674" alt="image-8" src="https://github.com/user-attachments/assets/2e7da824-0ad7-4580-aa07-8fa4dc19c6ca" />

If we Run the game, it will stopped just straight into the breakpoints that we added at that line 51, you can see the indicator that the breakpoint is reached by yellow arrow-right icon

**Let's fix and test it while running the Unity**

1. Add new Breakpoint at the line that got affected (line 56), so we can step up and step in while running Unity.  
2. Then press Continue Debugging, Unity will be stopped and moved to the line 56 as the problem occured.   
   
<img width="574" alt="image-14" src="https://github.com/user-attachments/assets/9bfcdb3c-2514-4ef9-8e68-28df6ad83529" />  

3. Fix by adding conditional if-else case, which checking the enemy game object whether it's null or not.  

![image-16](https://github.com/user-attachments/assets/8cb5ac2e-dc54-4b31-87fe-7e3c651cbc18)  

4. Since C# is compiled programming language, we have to Restart Debugging to apply the changes we made to Unity.
5.  Run then we will see the "No Enemy!" is printed, meaning the error is solved
   
        No Enemy!
        UnityEngine.Debug:Log (object)
        Robot:CalcuateEnemyDistance () (at Assets/Scripts/Robot.cs:69)
        Robot:FixedUpdate () (at Assets/Scripts/Robot.cs:57)

### Testing

After we've done with our code, we need to test our code to match our expectations. Imagine developing a small function and it's used by many references, or the usability is in the deep of game flow that you have to Run the game and come over the function just to test it. It's painful apparently when it's actually repeating. 

With testing we can shorthen the phase of debugging using Unit Testing. In this case, I've created InputHandlingTest class which covers player's input values in order to move their robots. Let's create for the Dash() behaviour.

1.  In order to create a testing, we have to prepare "Tests" folder under "Scripts" folder
2.  Then create InputHandlingTest and a function that similar to the real function. In this case, I named "RobotDashTest()"

    ```[Test]
    public void RobotDashTest()
    {
        var robot = new GameObject()
        .AddComponent<Rigidbody2D>()
        .AddComponent<Robot>();

        robot.Initalize();

        robot.GetComponent<Rigidbody2D>().linearVelocity = Vector2.zero;

        Assert.AreEqual(new Vector2(0, 10f), robot.Dash());
    }

Then we can open Test Runner from Unity (Window -> General -> Test Runner) to test. Click Run All to test all the test codes we've created but in this case we only have one.

![image-19](https://github.com/user-attachments/assets/e2e53a8f-1a0b-4f00-a6cc-d527ea9b92e4)

You will see the test would be passed since we've already know that `robot.Dash()` has return of `transform.up * dashSpeed` which is Vector(0,10f)

### Profiling

As per the official documentation, Visual Studio 2022 in Mac doesn't support profiling (Diagnostic Tools window), If you are using Mac device, Unity Profiler can be a solution to look at the allocation and performance of Sumobot Game.

To start profiling, you can open through Window -> Analysis -> Profiler. Run the game, and you can see graphics of movement allocation data per frame.

For example, Im curious about functions inside Robot.cs, how much time that the functions inside Robot.cs is handled by our hardware, then we can optimize the code.

Click on the FixedUpdate.ScriptRunBehaviourFixedUpdate usage inside Main Thread, and press F

<img width="766" alt="image-24" src="https://github.com/user-attachments/assets/41e11764-b148-4a99-b323-d6584571e350" />

Then you will see the expanded views of which functions are taken in such time

<img width="898" alt="image-23" src="https://github.com/user-attachments/assets/e497530f-9286-4dad-8b53-6a72ae25b198" />


## Architecture 
## Game System Overview

### 1. Scene Flow

<img width="331" alt="Image" src="https://github.com/user-attachments/assets/3edcb76f-c77e-482d-a168-5247ae7e653c" />

#### Overview

The scene flow defines the transitions between different game states

1. Main Scene
- Splash Screen: The first screen displayed upon launching the game.
- Main Menu: Provides access to game modes
- Game Mode Selection: Players choose between Multiplayer and Campaign.
- Campaign Mode: Leads to the Map, where players select their mission before proceeding.

2. Game Scene
- Control Mode: Manages the transition from the game mode selection to battle preparation.
- Matchmaking: For Multiplayer, the system pairs players based on predefined criteria.
- Pre-battle: Players prepare their loadout and strategy before combat.
- Battle: The main gameplay phase where players engage in combat.
- Post-battle: Displays results, rewards, and statistics after combat.

Return to Game Mode: After the battle, players return to the Game Mode Selection, allowing them to start another match or exit to the main menu.

### Battle System 
The followings figures of battle system are self explanatories. For more detail about the battle, read the [Battle Rules on GDD](https://github.com/ardiawanbagusharisa/sumobot/wiki/Game-Design#rules) instead.  
In each match (battle), there is either human player or AI agent to play the robot. For human player, he/she can use UI buttons or live command as the control input. AI player is of course scripted by a human player. Due to our team capabilities, we only implement a real-time mode (no more turn-based mode). But, for the live command mode, it can only be executed 1 seconds per action. 
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/17%20battlesystem%20modesoverview.png" width="600" title="Battle" alt="Battle"/>  

1. In the pre-battle phase, all information related to the players or robots are initialized and shown. The 30 seconds timer starts. If both player ready, proceed to the next phase. If not, just redirected to previous menu.  
2. In battle mode, all of in-scene game objects are instantiated and the 15 seconds timer starts, and start pop-up text appears. Player play their actions until the game ends: (1) one player out of the arena, or (2) time is up. The winner is the one who can survives (1) or the one who can stay closest to the center of arena (2). Then both player get rewards (XP, Coins), and the leaderboards and game data are updated. 
  <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/18%20battlesystem.png" title="Battle Flow" alt="Battle Flow"/>


### UI 
TBD

### Modules 
#### Live Command Control Module  
Live command is one of the control mode player can use as an alternative control to do actions and gain game information. First, player need to write a command on the command terminal. The terminal can also be unfolded by clicking the small arrow on the right. Then the terminal UI will get the command text and parse to the live command system. Here, the system will do initial checking if there is an error on the command text structure.  Both pass command and error command will trigger a notification to the player.  In case the command is exist and clean, the system will try to perform the action and it will directly impact the gameplay. Additionally, a Log system will try to push a log data.  
<img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/15%20livecommandflow.png" width="600" title="Live Command Flow" alt="Live Command Flow"/>  
There are two kind of structures for now, one is UI and another is the program structure. On the UI structure, we have 1 object as the root. This object is just a placeholder. Hierarchically, it contains the triangle folding button, the command text input field, and the log field to show the command log and the notification. Refer to the associated figure. On the program strcuture, there is a regex to check the input syntax, the general functions that contains mostly the UI functionalities, and lastly the main command and public API functions that the player can use to perform in the live command mode and probably in the AI script mode.  
<img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/16%20livecommandstructure.png" width="600" title="Live Command Structure" alt="Live Command Structure"/> 



#### Interactive Tutorial 
It is likely that we will make the interactive tutorial as a standalone module. Generally, there are UI structure, and the class structure. 
1. UI Structure: contains of UI elements such as background overlay, textbox, pointer, progress indicator, next & skip buttons. 
2. Class: `properties={target objects/ position, trigger types (button, timer), text/ message, progress/ steps}, behaviour={trigger(),display(),next()}`.  
<img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/22%20interactive%20tutorial.png" width="600" title="Tutorial" alt="Tutorial"/> 

#### SFX & VFX
The SFX and VFX managers should be designed as simple, modular, standalone, as possible. So that the core game manager can interact with it with simple API.  
<img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/23%20sfxandvfx.png" width="600" title="SFX and VFX" alt="SFX and VFX"/> 

---

### SFX System Configuration in Sumobot

#### Purpose of the SFX System
- Provide audio feedback for player actions (attacks, collisions, victories).
- Help player orientation (UI sounds, effects when receiving power-ups).
- Enhance game atmosphere (robot movement sounds, electric sparks during stun).
- Optimize performance to prevent overloading the game (avoiding excessive sound playback).

---

#### Main Components in the SFX System

#### A. Sound Manager (Singleton)
**Why?**
Uses the Singleton Pattern to ensure only one Sound Manager controls all SFX in the game.

**Functions:**
- Load, play, and stop sound effects.
- Control volume & effects based on game conditions.
- Prevent excessive sound playback (e.g., rapid repeated collisions).

**Example Implementation in C# (Unity)**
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
```

**Usage:**
```csharp
SoundManager.Instance.PlaySFX(SoundManager.Instance.hitSound);
```

---

#### B. SFX Categories in Sumobot

#### 1. UI Sounds (User Interface Sound Effects)
##### Functions:
- Provide audio confirmation when the player interacts with the UI.
- Improve menu navigation responsiveness.
- Help players understand when an action is completed.

##### Examples of UI SFX:
- Button Click → "click" or "beep" sound when pressing a button.
- Menu Navigation → soft whoosh or beep sound when switching between options.
- Confirmation & Error → short tone for success (e.g., saving settings), lower/glitchy tone for error.
- Notifications & Pop-ups → sound when a message appears, e.g., receiving a new item.

#### 2. Movement (Robot Movement)
##### Functions:
- Provide a physical sensation of the robot's movement in the arena.
- Help players feel speed changes and movement modes.
- Add depth to the gameplay experience.

##### Examples of Movement SFX:
- Spinning Wheels → friction sound of wheels on arena floor, can vary by speed.
- Boost Dash → jet or electric sound when the robot speeds up.
- Sudden Stop → harsh friction sound when stopping suddenly.
- Slip / Loss of Control → slippery or scraping sound when losing balance.

#### 3. Collisions (Physical Collisions & Interactions)
##### Functions:
- Provide strong feedback during robot collisions or with the environment.
- Enhance the sense of impact and attack power.

##### Examples of Collision SFX:
- Robot Collision → metallic sound on impact, varying by collision speed.
- Hitting Walls → heavier sound when hitting the arena wall hard.
- Bumped by Opponent → lighter sound during small contact.
- Falling Off Arena → muffled or echo effect when falling off a platform.

##### PCG Variations in Collision SFX:
- Volume & Tone Based on Speed → the faster the collision, the louder and deeper the sound.
- Vibration Effects → large collisions may produce reverb or rumble effects.

#### 4. Combat (Battle & Power-Ups)
##### Functions:
- Clarify combat actions with dynamic sound effects.
- Provide feedback for successful or failed attacks.
- Indicate activation or effects of power-ups.

##### Examples of Combat SFX:
- Robot Attack → thrusting, mechanical punch, or energy effects when attacking.
- Block Attack → shield absorption sound or clink when perfectly blocking.
- Power-Up Activation → electronic tones or charging sound when activating a buff.
- Special Effects (Burn, Shock, Freeze) → fire sound for burn, electric sound for stun, etc.

##### PCG Variations in Combat SFX:
- Randomized Impact Sounds → each hit sounds slightly different to avoid repetition.
- Dynamic Pitch Shift → sound pitch changes based on attack power.

#### 5. Special Effects (Atmospheric & Special Sounds)
##### Functions:
- Enhance world atmosphere with unique sound effects.
- Add drama to certain in-game events.

##### Examples of Special SFX:
- Electricity → used for stun effects or malfunctioning robots.
- Explosion → large sound effect for eliminations or robot destruction.
- Gravitational Effect → "whoosh" sounds for magnetic pull or push.
- Victory & Defeat Sounds → win or loss tones at the end of matches.

##### PCG Variations in Special Effects:
- Reverb & Echo Effects → adds grandeur with echoing sounds.
- Layering → combine multiple sounds to add depth and realism.

---

#### C. Optimization (Preventing Lag & Delay)
To maintain stable performance, we must optimize how sound effects are played.

#### 1. Using Audio Pooling
Instead of creating a new AudioSource every time a sound is needed, recycle existing instances to save memory and reduce delay.

**Benefits:**
- Reduces unnecessary audio object creation.
- Prevents audio delay due to memory allocation.

**Example Implementation in Unity:**
```csharp
public class AudioPool : MonoBehaviour
{
    private List<AudioSource> audioSources = new List<AudioSource>();

    public void PlaySound(AudioClip clip)
    {
        AudioSource source = GetAvailableAudioSource();
        source.clip = clip;
        source.Play();
    }

    private AudioSource GetAvailableAudioSource()
    {
        foreach (AudioSource source in audioSources)
        {
            if (!source.isPlaying) return source;
        }

        AudioSource newSource = gameObject.AddComponent<AudioSource>();
        audioSources.Add(newSource);
        return newSource;
    }
}
```

#### 2. Setting Audio Priorities
Too many simultaneous sounds can make important effects unclear.
Assign high priority to important sounds (collisions, attacks) and low to minor effects (UI clicks).

**Benefit:**
- Only essential sounds are heard when there are too many effects.

**Implementation in Unity:**
```csharp
sfxSource.priority = 128; // 0 (highest) to 256 (lowest)
```

#### 3. Using Compression & Streaming
**Compression** → reduces SFX file size to avoid RAM overload.  
**Streaming** → plays sound directly from disk without loading it all into memory.

**Unity Implementation:**
- Use `.ogg` or `.mp3` formats to save memory.
- For short SFX: use *Load into Memory*.
- For long SFX (e.g., background music): use *Stream from Disk*.

**Benefits:**
- Reduces game memory consumption.
- Prevents lag caused by large audio loading.

---

### Procedural Audio (PCG in SFX)

#### A. Random Pitch Variation
This technique randomly alters pitch (frequency) within a range.

**Example:** robot collision sounds slightly higher or lower each time.

**Implementation in Unity (C#):**
```csharp
using UnityEngine;

public class CollisionSound : MonoBehaviour
{
    public AudioSource audioSource;
    public AudioClip collisionClip;

    void PlayCollisionSound()
    {
        audioSource.pitch = Random.Range(0.9f, 1.1f);
        audioSource.PlayOneShot(collisionClip);
    }

    void OnCollisionEnter(Collision collision)
    {
        PlayCollisionSound();
    }
}
```

**Explanation:**
- When a collision happens, the sound is played with a random pitch from 0.9x to 1.1x.
- Makes each hit sound more unique.

#### B. Volume Scaling (Dynamic Audio Response)
Sound intensity varies based on collision strength or other game conditions.

**Example:**
- Small hit → soft sound  
- Big hit → louder sound

**Implementation in Unity:**
```csharp
void OnCollisionEnter(Collision collision)
{
    float impactForce = collision.relativeVelocity.magnitude;
    float volume = Mathf.Clamp(impactForce / 10f, 0.2f, 1.0f);
    audioSource.volume = volume;

    PlayCollisionSound();
}
```

**Explanation:**
- `relativeVelocity.magnitude` measures collision speed.
- `Mathf.Clamp()` keeps volume within safe limits.
- Small hits = softer sound, big hits = louder.

#### C. Layered SFX (Dynamic Sound Mixing)
This technique combines multiple sounds into one rich effect.

**Example:**
- While wheels spin, add subtle friction sound if on rough terrain.
- Hard impacts → metallic + vibration sound combined.

**Implementation in Unity:**
```csharp
public AudioSource impactSource;
public AudioSource vibrationSource;
public AudioClip impactClip;
public AudioClip vibrationClip;

void PlayLayeredCollisionSound(float impactForce)
{
    impactSource.volume = Mathf.Clamp(impactForce / 10f, 0.5f, 1.0f);
    impactSource.PlayOneShot(impactClip);

    if (impactForce > 5.0f)
    {
        vibrationSource.PlayOneShot(vibrationClip);
    }
}
```

**Explanation:**
- The main collision sound (impactClip) always plays.
- Additional vibration sound (vibrationClip) plays only if the impact is strong enough (`impactForce > 5.0f`).

---

### Visualisasi

#### System Architecture Diagram

```mermaid
graph TD
    GameEvents -->|Trigger| SoundManager
    SoundManager --> AudioPool
    SoundManager -->|Play SFX| AudioSource
    SoundManager -->|Uses| SFXDatabase
    AudioPool --> AudioSource
    SFXDatabase -->|Includes| UI_SFX
    SFXDatabase --> Movement_SFX
    SFXDatabase --> Collision_SFX
    SFXDatabase --> Combat_SFX
    SFXDatabase --> Special_SFX

```
---

#### Sequence Diagram

```mermaid
sequenceDiagram
    participant GameEvent as Game Event
    participant SoundManager
    participant SFXDatabase
    participant AudioPool
    participant AudioSource

    GameEvent->>SoundManager: TriggerSFX(eventType)
    SoundManager->>SFXDatabase: GetClip(eventType)
    SFXDatabase-->>SoundManager: Return AudioClip

    SoundManager->>AudioPool: RequestAvailableSource()
    AudioPool-->>SoundManager: Return AudioSource

    SoundManager->>AudioSource: Play(clip)

    AudioSource-->>User: Output Sound

```

---

#### System Architecture Diagram

```mermaid
flowchart TD
    A[Event Occurs] --> B{Is Sound Manager Active?}
    B -- No --> Z[Abort: No sound will be played]
    B -- Yes --> C[Retrieve AudioClip from SFX Database]
    C --> D{Is AudioClip Found?}
    D -- No --> Z
    D -- Yes --> E[Request AudioSource from Audio Pool]
    E --> F{Is AudioSource Available?}
    F -- No --> G[Abort: All AudioSources are in use]
    F -- Yes --> H[Play AudioClip via AudioSource]
    H --> I[Done: Sound Played]

```

## UI System

### Components

#### Panel

This is a technical design for a UI Panel system in Unity with hierarchical structure, optimized for 16:9 aspect ratio in landscape orientation. The panel includes:

- Header Section: Contains back button and title text
- Background: Main content area
- Aspect Ratio: Fixed 16:9 landscape layout

<img width="232" alt="Image" src="https://github.com/user-attachments/assets/2bcf426d-5f20-4421-a9f4-d065e97c555d" />

##### Abstraction

- **UIPanel**
  - *Hierarchy*:
    - `Header` (parent container)
      - `BackButton` (navigation element)
      - `TitleText` (display text)
    - `Background` (main content area)
  - *Properties*:
    - `aspectRatio`: 16:9 (fixed)
    - `orientation`: Landscape (fixed)
    - `title`: string - Panel title text
    - `showBackButton`: boolean - Back button visibility
  - *Methods*:
    - `SetTitle(string)` - Updates panel title
    - `ToggleBackButton(bool)` - Shows/hides back button
    - `Initialize()` - Sets up default panel state
    - `OnBackPressed()` - Back button click handler

#### Loader (ProgressBar)

This design outlines a loading screen component with progress bar functionality, featuring:

- Background: Full-screen or container-filling element
- Progress Bar: Visual loading indicator
- Configuration: Fixed dimensions (80% width, 30px height)
- Callbacks: Loading progress and completion events

<img width="182" alt="Image" src="https://github.com/user-attachments/assets/06a110e9-8a89-4f0d-bb43-833ab659fa2f" />

##### Abstraction

- **Loader**
  - *Hierarchy*:
    - `Background` (full container element)
    - `ProgressBar` (loading indicator)
  - *Properties*:
    - `width`: 80% of screen width
    - `height`: 30px (fixed)
    - `progress`: float (0-1)
  - *Methods*:
    - `SetProgress(float)` - Updates loading progress
    - `Show()` - Displays the loader
    - `Hide()` - Hides the loader
  - *Callbacks*:
    - `OnLoading` - Called with progress updates
    - `OnFinish` - Called when loading completes

#### Button System

This will be the Base Button abstraction to button-like component

##### Abstraction

- **BaseButton** (Base Class)
  - *Properties*:
    - `width`: 120 (default)
    - `height`: 40 (default)
    - `buttonText`: string - Display text
    - `isPositive`: boolean - Visual/style flag
  - *Methods*:
    - `Initialize()` - Sets up default button
    - `SetText(string)` - Updates button text
    - `SetSize(width, height)` - Updates dimensions
    - `SetPositive(bool)` - Toggles positive/negative style
  - *Events*:
    - `OnClick` - Click callback


#### Control Button

<img width="146" alt="Image" src="https://github.com/user-attachments/assets/4529c7fa-a1bd-49bc-bb59-642fde033631" />

##### Abstraction

- **ControlButton** (Extends GeneralButton)
  - *Special Properties*:
    - `isEnabled`: boolean - If button is interactable
    - `countdown`: int - Cooldown timer in seconds
    - `defaultSize`: 100x100 (overrides GeneralButton defaults)
  - *Methods*:
    - `SetEnabled(bool)` - Toggles interactivity
    - `StartCountdown(int)` - Begins cooldown timer
    - `UpdateCountdown()` - Handles timer logic
    - `OnCountdownComplete()` - Called when cooldown finishes
  - *Inherited*:
    - All GeneralButton properties/methods
    - OnClick event

#### Card

<img width="237" alt="Image" src="https://github.com/user-attachments/assets/582c6cf8-d3ec-4ca3-acb8-f678f48c7475" />

##### Abstraction

- **CardMenu** (Extends GeneralButton)
  - *Card Types*:
    - `GameMode`
    - `MultiplayerMode`
    - `ControlMode`
    - `Campaign`
    - `Tutorial`
  - *Properties*:
    - `cardType`: enum - Type of card
    - `overlayText`: string - Additional information display
    - `mapReference`: CampaignMap - Associated map data
    - `isLocked`: bool - If card is interactable
  - *Methods*:
    - `InitializeCard()` - Sets up card visuals
    - `SetOverlayText(string)` - Updates overlay text
    - `SetLockState(bool)` - Toggles interactivity
    - `ShowOverlay()` - Displays additional info
    - `HideOverlay()` - Hides additional info
  - *Inherited*:
    - All GeneralButton properties/methods
    - OnClick event

#### ListView - Vertical Layout Group

<img width="290" alt="Image" src="https://github.com/user-attachments/assets/bb1f4a54-6b55-4399-b12b-15e4c10220a3" />

##### Abstraction

##### Core Components
- **Base ListView**
  - *Layout Components*:
    - `VerticalLayoutGroup` - Handles vertical stacking
  - *Configuration*:
    - Child alignment (UpperCenter)
  - *Methods*:
    - `CreateListItem()` - Instantiates list items
    - `Clear()` - Removes all items
  - *Prefabs*:
    - `listItemPrefab` - Base template for all items

##### List Types

##### 1. UnlabeledListView
- *Structure*:
  - Vertical stack of free-form items
  - Optional section headers
- *Features*:
  - Key-value pair display
- *Methods*:
  - `CreateStats()` - Populates with dictionary data
  - `AddHeader()` - Inserts section title
- *Visual*:
  - Center-aligned text
  - Header/bold styling option

##### 2. LabeledListView
- *Structure*:
  - Vertical stack of horizontal rows
  - Column-based layout
- *Features*:
  - Tabular data display
- *Methods*:
  - `CreateTable()` - Builds complete table
  - `AddRow()` - Appends data row
- *Visual*:
  - Center-aligned cells
  - Distinct header row

## Log System

In order to achieve our GDD in LogSystem section, i've created the concept of implementation LogSystem Component in Sumobot. There are properties (sessions and current_session), and methods or behaviour to handle logging in gameplay session and all events given from Players and their robots.

### LogManager component

A structured log is our main purpose since we want to use the data and feed to our ML. Players may have multiple session or battle when they are playing Sumobot, therefore we need simple database to capture players' log. 

### Sessions 
is a set of gameplayID and the LogSession, storing metadata, Players action, and Robot information

<img width="576" alt="Image" src="https://github.com/user-attachments/assets/a4d99fad-e3f8-43ed-a6a8-698e4cc6907d" />

### Current Session 

is a LogSession itself. When the Session is ended, it will be added to the Sessions

### LogManager methods / behaviour

- Gameplay State

<img width="485" alt="Image" src="https://github.com/user-attachments/assets/08fb5c6f-8c61-43cf-9618-0534422b1994" />

- Global State

<img width="217" alt="Image" src="https://github.com/user-attachments/assets/69fdcaf5-8aad-47e1-afe5-713d1b7b4fd1" />

### LogManager usecase

<img width="532" alt="Image" src="https://github.com/user-attachments/assets/d7f697fd-f727-44ab-906b-6cf4608f4c79" />


### Networking

To support multiplayer setup, we will use Mirror Networking (formerly UNET). Mirror is a system for building multiplayer capabilities for Unity games. It is built on top of the lower level transport real-time communication layer, and handles many of the common tasks that are required for multiplayer games. While the transport layer supports any kind of network topology, Mirror is a server authoritative system; although it allows one of the participants to be a client and the server at the same time, so no dedicated server process is required. Working in conjunction with the internet services, this allows multiplayer games to be played over the internet with little work from developers.

Mirror is focused on ease of use and iterative development and provides useful functionality for multiplayer games, such as:

- Message handlers
- General purpose high performance serialization
- Distributed object management
- State synchronization
- Network classes: Server, Client, Connection, etc.

Source: https://mirror-networking.gitbook.io/docs/manual/general

### Networking Role

A role represents what device that supposed to give an act.

<img width="396" alt="Image" src="https://github.com/user-attachments/assets/5907691e-8614-45f5-8f5f-bdc864090467" />

- Server: Act as a servant that provides interaction between clients & host
- Host: In this case, this role act as a controller of the clients
- Client: Mostly known as the player common itself. In Private Local Server, a Host can be client as well.

#### Private Local Server - Local couch multiplayer

This method will use Local Network from one of clients' device. For example, in order to play game in multiplayer mode, clientA's device needs to enable hotspot wifi to be the Server then the other clients should be connected to the clientA. It allows other clients to access clientA device address. Host role will be assigned to one of clients that initiated to create a room. 

**For now, if we want to enable connection using a wifi router**, we need to configure port-forwardding in router setting and point the Mirror's port.
This will allow incoming connection from clients that want to access to the private server address

#### Dedicated Server - Online multiplayer (Future enhancement)

Contradicts with the Private Local Server, the server itself will be built as an engine that should deployed on a machine. The machine should has static public IP to allow players around the world access the multiplayer mode

### Scene management

<img width="1066" alt="Image" src="https://github.com/user-attachments/assets/7302332d-94a4-4304-b7be-ddd10a6cbf01" />


**Offline scene** is a scene that players didn't involved with connectivity, such as Splash, Main Menu, select game modes, turn mode, control mode.

**Online scene** is a scene where players has joined to the server, either being host / client.


### Use Case

<img width="308" alt="Image" src="https://github.com/user-attachments/assets/300bd0c7-bffe-4f54-a7c6-ea40bb084a3a" />

#### Explanations:

1. After player pressed **Play** button, the player would enter Online scene and client will be the default role.
2. Player entered Online scene, and Search for a room. If any, it will be joined to the existing room. If not, this Player would be switched to be a Host and create a Room.
3. There will be an event listener to the Room whether someone has joined or not, then it will let us know which the room is Full (2 players). To decide whether all players are ready or not, we will use the Room metadata. A countdown might be added if theres no other clients joining the room.
4. After all players are ready there will be a countdown to help server syncing the players state.
5. Then a gameplay scene is running, pre-battle state must be entered by all players
6. After the battle is ended, there will be post-battle showcase to sums-up the battle. There might be a Rematch button.

## AI Script & Submission

In order to achieve our AI vs AI mode, I have to decide what's method that can allow Player create / submit their own AI Script. Since our time is running out and there's many way to achieve this issue, I want to limit our early-phase development.

By submitting AI Scripts, Sumobot allows players to define AI behaviors using a Domain-Specific Language (DSL) formatted in JSON. Players can script AI movements and actions dynamically. 

A Domain Specific Language is a programming language with a higher level of abstraction optimized for a specific class of problems. DSL uses the concepts and rules from the field or domain. There are two fundamentally different ways of how traditional code and DSL code can be integrated. The first one keeps DSL code and regular code in separate files. The DSL code is then transformed into programming language code by an automated code generator, or alternatively the program loads the domain-specific code and executes it [Jetbrains](https://www.jetbrains.com/mps/concepts/domain-specific-languages/)

### 2. System Architecture
#### 2.1 Components
- **AI Script Parser**: Parses the DSL-formatted AI script and translates it into executable commands.
- **AI Executor**: Executes the parsed commands and applies them to the AI character.
- **Game State Manager**: Provides real-time data such as enemy position, health, and environmental conditions.
- **Effect System (Future Expansion)**: Allows modification of action/movement effects dynamically.

### 3. AI Script Format (DSL Commands)
Each AI script consists of **conditions**, **actions**, and **movements** defined using simple textual commands.

### Example DSL Script
```
MOVE Forward 5
WHILE enemy_in_front
    PUSH Forward 10
    WHILE near_edge
        TURN Left 90
    END
END
MOVE Backward 3
```


### Parser Flow

1. Execute MOVE Forward 5         ✅
2. WHILE enemy_in_front?          🔁
   └ If true:
     a. Execute PUSH Forward 10   ✅
     b. WHILE near_edge?          🔁
        └ If true:
          - Execute TURN Left 90 ✅
        └ Repeat until false
   └ Repeat until enemy not in front
3. Execute MOVE Backward 3        ✅


### Execution Pipeline

![Image](https://github.com/user-attachments/assets/fef3e67a-48bb-4ff9-91ae-632d08966867)


### Parser Script

```c#
using System;
using System.Collections.Generic;

public class SumobotAIScriptParser
{
    // Constructor
    public SumobotAIScriptParser()
    {
    }

    // Public method to parse and execute script
    public void ParseAndExecute(string script)
    {
    }

    // Condition evaluation methods
    private bool IsEnemyInFront()
    {
        return false;
    }

    private bool IsNearEdge()
    {
        return false;
    }

    // Action methods
    private void Move(string direction, int speed)
    {
    }

    private void Push(string direction, int force)
    {
    }

    private void Turn(string direction, int angle)
    {
    }
}
```

### 5. Security Considerations
Since the action and condition scripts are provided by us, we can ensure scripts cannot execute harmful or unintended operations. 

As per this issue is still being developed, therefore we still need discuss about what's boundaries & capability of the player  can modify their robot's behaviour. Even though the DSL looks pretty simple, but we could even allow players to create their own list of *actions*  and *conditions*.

---

## **Modules System in Sumobot (Including Several Features and PCG)**  
The modular system in Sumobot allows the robot to be configured with various modules that affect appearance, performance, and gameplay strategy. In addition, many elements in the game will be procedurally generated (Procedural Content Generation, PCG).

---

### **Dynamic AI Modules**  
AI opponents in Sumobot have adaptive intelligence that enables them to develop strategies dynamically based on match conditions. With dynamic AI modules, they can adjust movement patterns, attacks, and skill usage in real-time.

### **How Does Adaptive AI Work?**  
AI in Sumobot uses procedural content generation (PCG) and machine learning to analyze player gameplay patterns, then adjust their strategy to be more competitive.

AI can do the following:
- Learn the player’s movement patterns and look for gaps in their defense.
- Avoid danger zones or traps in the arena.
- Adjust the intensity of attacks according to the opponent's strength.
- Optimize skill usage at the right time.

#### **AI Movement Based on Danger Zones**  
AI uses a heatmap of dangerous areas to determine safe and unsafe spots.

Danger Zones may include:
- Edge of the arena → Higher risk of falling.
- Areas with active traps → For example, slippery floors or electric fields.
- Close to enemies with strong push power → Avoid robots that can easily knock the AI off.

**AI Strategy to Avoid Danger Zones**  
- If the AI detects the arena is getting smaller, it will move to a safer position.
- If the AI is hit and nearly falls, it will use counter-movement or dash to survive.
- The AI can trap players by luring them into dangerous areas, then launching a surprise attack.

#### **AI Attack Adjustment Based on Enemy Strength**  
AI can adjust the frequency and type of attack based on analysis of the enemy’s strength.

#### **How Does the AI Analyze Enemy Strength?**
- If the opponent has high armor, the AI will use attacks that bypass defenses (such as penetration weapons).
- If the opponent has large knockback, the AI will be more cautious and use counterattacks instead of direct fighting.
- If the AI is stronger in close combat, it will play aggressively and try to get close to the opponent.
- If the AI is weaker in close combat, it will keep its distance and rely on defensive strategies.

#### **AI Strategy Based on Enemies:**
| Enemy Type              | AI Strategy                                                                 |
|-------------------------|------------------------------------------------------------------------------|
| Enemy with high knockback | AI will be more defensive, avoid the edge of arena, and counter-dash.      |
| Enemy with strong armor   | AI will use armor-penetrating weapons or look for openings to attack weaker parts. |
| Fast enemy                | AI will play more defensively and try to set traps.                        |
| Slow but strong enemy     | AI will maneuver more and attack from hard-to-reach sides.                |

#### **Optimal Use of Skills & Power-Ups**  
The AI will choose the right time to use buffs for maximum advantage.

#### **How Does the AI Decide When to Use Skills & Power-Ups?**  
- When in a dangerous situation → For example, the AI uses a speed boost when at risk of falling off the arena.  
- When spotting a major attack opportunity → For example, the AI activates a damage buff before attacking a weak enemy.  
- When having a chance to survive longer → For example, the AI uses a shield or knockback resistance when its HP is low.

#### **Examples of Power-Ups & How the AI Uses Them Strategically:**
| Power-Up                          | How does the AI use them?                                                                 |
|----------------------------------|-------------------------------------------------------------------------------------------|
| Speed Boost (Speed Increase)     | Used to chase enemy or escape from dangerous situations.                                 |
| Damage Buff (Attack Increase)    | Used before launching a major attack to make it more effective.                          |
| Shield/Armor Buff (Defense Increase) | Used when the AI is being attacked repeatedly to survive longer.                     |
| Knockback Resistance (Reduce Knockback) | Used if the AI is about to fall out of the arena to reduce the knockback effect. |

#### **Adaptation Based on Match History**  
The AI can use data from previous matches to adapt to the player's patterns.

#### **How Does the AI Learn the Player's Playstyle?**  
- If the player frequently uses fast attacks, the AI will rely more on dodging and counterattacks.  
- If the player prefers to defend and wait for the right moment to strike, the AI will play more aggressively to force them out of their comfort zone.  
- The AI can avoid frequently used attack patterns by analyzing the timing and range patterns of the player's moves.


---


### **AI Behavior Model: AI Level 1–3 (Basic AI – Dummy & Clumsy)**

The AI at this level is the most basic and easiest to defeat. However, there are small differences between Level 1, 2, and 3, especially in movement patterns, speed, and slight improvements in reacting to enemies.

#### **Objective**  
This AI is designed to be a very easy enemy, suitable for beginners who are just learning the game mechanics.

#### **Skill Usage**  
**Can't Use Boost & Stone**  
This AI level has no access to Boost or Stone, so its movement is limited to basic mechanics only.

#### **Core Abilities & Differences Between Levels**
| Ability          | Level 1 (Dummy)                                           | Level 2 (Weak Fool)                                           | Level 3 (Slightly Smarter Fool)                               |
|------------------|-----------------------------------------------------------|---------------------------------------------------------------|---------------------------------------------------------------|
| Movement         | Super linear, only moves straight with no variation.     | Still linear, but sometimes moves slightly sideways.           | Starts to slightly adjust direction but remains predictable.  |
| Speed            | Slow (the slowest among all AI).                         | Slightly faster than Level 1.                                  | Almost like a beginner player but still quite slow.           |
| Reaction to Enemy| Ignores enemy’s position, always moves straight.         | Starts to slightly adjust direction if the enemy is too far.   | Sometimes can turn slightly to chase the enemy but is still easy to evade. |
| Attack           | Crashes into the enemy without considering the situation.| Still crashes randomly but hits the enemy more often.          | Starts to understand knockback a little, but still makes frequent mistakes. |
| Arena Awareness  | Doesn't recognize the arena boundaries, can fall off on its own. | Sometimes stops before falling, but still makes mistakes often. | Slightly more aware, but can still fall if pressured.         |
| Evasion          | Cannot evade, only moves straight.                       | Still cannot evade, but moves sideways more often.             | Occasionally steps back slightly, but still easily pushed.    |

#### **Detailed Abilities Per Level**

**AI Level 1: Dummy (Super Dumb)**  
**Characteristics:**
- Only moves straight toward the enemy with no change in direction at all.  
- Very slow, even new players can easily dodge it.  
- Can fall off the arena on its own because it doesn't recognize the arena boundaries.  
- Cannot read enemy movement, just keeps moving forward without thinking.

**AI Level 2: Dumb**  
**Characteristics:**
- Still moves toward the enemy, but occasionally shifts slightly to the side.  
- Slightly faster than Level 1, but still easy to beat.  
- Can slightly react if the enemy moves too far away, but still makes frequent blunders.  
- Hits the enemy more often when bumping, but still can fall off the arena on its own.

**AI Level 3: Clumsy But Slightly Smarter**  
**Characteristics:**
- More aggressive than Level 1 and 2, more frequently chases the enemy.  
- Can turn slightly to try approaching the target.  
- Falls off the arena less often, but still easily pushed out.  
- Sometimes stops briefly before falling, but still makes many mistakes.  
- Almost like a beginner player, but still easy to exploit.

#### **General Limitations of AI Level 1–3**

- **Can't use boost or stone**  
  These AI levels do not have access to any skills.  
  They cannot perform extra pushes or resist knockback using Stone.

- **Cannot Defend & Always Move Forward**  
  The AI doesn’t know when to defend, so it always moves forward regardless of the situation.  
  It will never move backward to avoid attacks or regroup its strategy.

- **Easily Falls Off the Arena**  
  - Level 1 almost always falls off by itself.  
  - Level 2 sometimes stops before falling, but still dumb.  
  - Level 3 starts to pause slightly before falling, but still often gets trapped near the edge.

#### **Example Situations & Gameplay**

**Situation 1: AI Falls Off On Its Own**  
(*All levels, but especially bad in Level 1–2*)  
- The player stands still in the center of the arena.  
- AI moves straight forward and tries to bump into the player.  
- Player dodges slightly to the side → AI keeps moving forward and falls off.

**Situation 2: AI Trapped Near the Arena Edge**  
(*Happens in Level 2–3*)  
- The player lures the AI near the edge of the arena.  
- AI keeps moving forward but stops briefly before falling.  
- Player bumps it a little → AI panics and ends up falling anyway.

**Situation 3: AI Tries to Follow the Player, But Is Too Slow**  
(*Happens in Level 3, slightly smarter but still weak*)  
- Player moves quickly in a different direction.  
- AI tries to chase but reacts slowly.  
- Player can easily trick the AI and hit it from the side.

#### **AI Algorithm & Techniques Used**

**Techniques Used:**  
Finite State Machine (FSM) + Hardcoded Rules  
- FSM is used to create simple transitions between AI states, for example:  
  `"Move Forward"` → `"Fall"` → `"Reset"`  
- The AI only follows hardcoded rules, without analyzing the enemy.

**Level 1:** No additional logic, the AI just moves forward without thinking.  
**Level 2–3:** Slightly smarter AI, with a probability of turning before falling.

**FSM Structure:**
- **State 1: Move Forward** → AI moves forward without changing direction.  
- **State 2: Random Turn (Level 2 & 3)** → Slight change in direction based on a random function.  
- **State 3: Fall / Get Stuck** → If the AI reaches the arena edge, it might fall or keep going.

**Basic Algorithm:**
```
if (atArenaEdge)
{
    if (level == 1)
    {
        Fall();
    }
    else if (level >= 2)
    {
        if (Random.value < 0.5f)
        {
            Turn();
        }
    }
}

MoveForward();
```

---


### **AI Behavior Model: Level 4–6 (Intermediate AI – Basic Competitive)** 

#### **Objective** 
These AI levels are designed to provide a greater challenge than the earlier ones. The AI begins to demonstrate basic gameplay patterns, can read enemy positions, and makes better use of the arena. However, they still have many limitations, especially in complex strategies and **CANNOT** use Skill Boost or Stone.

#### **Skill Usage**  
**Can't use Skill Boost or Stone**  
These AIs still do not have access to any skill mechanics. All movements and attacks are based on basic patterns, without performance enhancements from items or special effects.

#### **Core Abilities & Level Differences**  
- AI can start avoiding the edge of the arena and no longer falls off easily.  
- AI begins to intentionally push enemies toward the arena edge.  
- AI can read enemy positions and tries to attack from more advantageous angles.  
- If the AI is about to fall, it will try to return to the center of the arena.

| Ability            | Level 4 (Basic Competitive - Weak)                         | Level 5 (Basic Competitive - Normal)                         | Level 6 (Basic Competitive - Strong)                          |
|--------------------|-------------------------------------------------------------|----------------------------------------------------------------|----------------------------------------------------------------|
| Movement           | More flexible than beginner AI but still quite predictable. | Starts moving sideways more often to find better attack positions. | Can move more variably and adjust direction faster if the enemy moves. |
| Speed              | Almost as fast as a beginner player but still slightly slower. | Faster and can start performing simple maneuvers.              | Nearly matches human player speed but still lags in quick reactions. |
| Reaction to Enemy  | Can approach the enemy better but often loses momentum.      | Starts to read enemy movement direction slightly and tries to adjust attacks. | More aggressive in chasing the enemy and can predict their movement better. |
| Attack             | Still crashes into the enemy directly without much variation. | Starts trying to attack from angles that are harder for the enemy to avoid. | Can attack from multiple directions and is more effective in pushing enemies. |
| Arena Awareness    | Can recognize the arena edges but still falls often when pressured. | More frequently attempts to return to the center if about to fall. | Almost never falls on its own and can use the arena edges to trap the enemy. |
| Evasion            | Still struggles to avoid aggressive enemies.               | Can start backing away slightly if threatened.                 | Can perform simple evasive movements when attacked from certain directions. |

#### **Detailed Abilities Per Level**

**AI Level 4: Basic Competitive – Weak**
**Characteristics:**
- Performs better than Level 3 but is still quite predictable. If the enemy moves sideways, the AI often struggles to adjust its direction.  
- Almost comparable to a beginner player but still slower than higher-level AI.  
- Understands the need to approach the enemy more properly, but often loses momentum during attacks.  
- Still crashes into the enemy without much variation, but more effectively than previous AIs.  
- Can recognize the edge of the arena but still frequently falls if pressured by a more aggressive enemy.  
- Still cannot actively dodge, but is harder to predict than beginner AIs.

**AI Level 5: Basic Competitive – Normal**
**Characteristics:**
- Starts moving sideways more often to find better attacking angles.  
- Faster than Level 4 and begins to perform simple maneuvers.  
- More responsive to enemy movement and can slightly read the enemy’s direction before attacking.  
- Starts attacking from harder-to-avoid angles instead of directly head-on.  
- More frequently returns to the center if close to falling, but can still be defeated with strong pressure.  
- Can retreat slightly if threatened, though it still lacks advanced dodging behavior.

**AI Level 6: Basic Competitive – Strong**
**Characteristics:**
- Moves with more variation and corrects direction faster when enemies shift.  
- Almost matches human player speed, but still lacks the fast reaction time of higher-level AI.  
- More aggressive in chasing enemies and better at predicting enemy direction.  
- Capable of attacking from multiple angles and is more effective at pushing enemies out of the arena.  
- Rarely falls off by itself and can use the arena edge to trap enemies.  
- Can perform basic dodging when attacked from certain directions, but still lacks the complexity of advanced dodging.

### **General Limitations of AI Level 3-6**
- Still can't use boost or stone
- Cannot deeply analyze enemy patterns → AI only reacts to the enemy’s position, but can’t predict their strategies or attack patterns effectively.
- Still easy to defeat with aggressive playstyles → If the enemy attacks constantly without giving space, this AI level struggles to respond properly.


#### **Example Situations & Gameplay**
- **Situation 1**: AI Level 4-6 can start turning slightly before attacking, making it less predictable than AI Level 1-3.
- **Situation 2**: If pushed to the edge of the arena, the AI will try to retreat and return to the center, but can still be forced out if pressured.
- **Situation 3**: AI attempts to find better attack angles, such as attacking from the side or behind, rather than directly from the front like beginner AI.

#### **AI Algorithms and Techniques Used**
**Techniques used**: FSM + Rule-Based AI + Simple Pathfinding
- FSM is still used, with additional rules based on enemy and arena position.
- AI can recognize the arena edges and attempt to turn back before falling.
- AI tries to find strategic positions before attacking.
- Smarter than beginner AI, but still unable to analyze enemy patterns.
  - Level 4-5: AI still struggles to dodge enemy attacks.
  - Level 6: Starts moving back to the center after nearly falling.

#### **Additional Logic**
- Avoiding the arena edge (basic position-based pathfinding).
- AI starts trying to push enemies (detects distance and adjusts direction accordingly).

#### **Basic Algorithm**

```
if (atArenaEdge)
{
    ReturnToCenter();
}
else if (distanceToEnemy < attackThreshold)
{
    MoveTowardEnemy();
}
else
{
    FindStrategicPosition();
}
```


---


### **AI Behavior Model: AI Level 7–9 (Advanced AI – Competitive)**

#### *Objective**
AI at this level starts becoming a serious opponent, offering a significant challenge to players. They begin to read enemy patterns, use more adaptive strategies, and—most importantly—start using skills. However, their usage is still imperfect and some weaknesses remain.

#### **Skill Usage**
Can use skill, but still in the learning phase.  
- Boost → Only used when the AI is very close to the enemy or in certain situations.  
- Stone → Used when the AI feels threatened or is close to losing.

#### **Core Capabilities & Differences Between Levels**
- AI tries to read the player’s strategy. For example, if the player frequently uses Boost attacks, the AI will try to avoid them.
- Able to adapt attacks based on enemy movement.
- Instead of always charging, AI begins choosing when to attack and when to defend.
- Can seek strategic positions to push the enemy to the edge of the arena.
- **Boost:** Used only when AI is really close to the enemy, but not yet fully optimized in all scenarios.
- **Stone:** Used only in emergency situations, like nearly falling or under heavy pressure.

#### **Detailed Abilities Per Level**
| Ability           | Level 7 (Advanced - Weak)                                                                 | Level 8 (Advanced - Normal)                                                            | Level 9 (Advanced - Strong)                                                                 |
|-------------------|-------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| Movement          | Can move more dynamically but is still slightly stiff when avoiding fast attacks.        | Starts to perform smoother maneuvers to evade attacks.                                  | Moves very flexibly, difficult to predict for average players.                               |
| Speed             | Almost matches human players in speed but still slightly slow in reaction time.          | Speed is more stable and adapts to combat situations.                                   | Nearly as fast as expert AI, capable of quick reactions in various conditions.               |
| Reaction to Enemy | Can read the enemy’s direction but often loses momentum in duels.                        | Can analyze enemy movement better and find attack openings.                             | Quick reaction to enemies, can immediately adapt to the player’s playstyle.                  |
| Attack            | Starts using more effective attack angles but still sometimes attacks head-on.           | Can attack from more difficult angles and use pushing techniques more intelligently.     | Can execute tactical attacks by utilizing the arena and the enemy’s position.                |
| Arena Awareness   | Can avoid falling on its own but can still be trapped under pressure.                    | Rarely falls on its own and can return to the center of the arena efficiently.           | Very difficult to push off the arena, can use the edge to trap enemies.                      |
| Evasion           | Sometimes too slow to avoid strong pushes from enemies.                                  | Can back off and evade attacks but can still be tricked by certain strategies.           | Can effectively dodge attacks and counter if the enemy is too aggressive.                    |

**AI Level 7: Getting Smarter, But Still Flawed**  
**Characteristics:**
- The AI is more adaptive but still frequently makes small mistakes.
- Can read enemy patterns, but responses are not perfect.
- Uses Boost only when very close to the enemy, often activating it too late.
- Often fails to use Stone due to hesitation.
- Rarely falls on its own anymore, but can still be defeated by quick push strategies.
- Experienced players can still outsmart it with sudden moves or bait tactics.

**AI Level 8: Tactical, But Inconsistent**  
**Characteristics:**
- Smarter in analyzing player patterns and can slightly adjust strategies.
- Boost is used more often and in better moments, but still sometimes too early or too late.
- Stone is used more appropriately, but sometimes the AI holds on to it for too long.
- More flexible movement, can back away if feeling threatened.
- Harder to push out of the arena but still vulnerable in some situations.
- Players must start using smarter strategies, as this AI can apply real pressure.

**AI Level 9: A Serious Opponent, Almost Like an Experienced Player**  
**Characteristics:**
- Can read attack patterns well and starts making smarter decisions.
- Boost is used more optimally, often at the right moment to attack.
- Stone is used tactically, helping the AI survive when under real threat.
- Reacts quickly to player movement, making it hard to fool with basic attacks.
- Very hard to push off the arena, as it always tries to return to the center when in danger.
- Can execute simple bait strategies, like luring the player to a certain area before counterattacking.
- Average players will likely struggle to win, as this AI can respond well to various playstyles.

### **General Limitations of AI Level 7–9**
- Still makes mistakes in the timing of Boost and Stone usage.
- Sometimes holds onto Stone for too long, eventually failing to use it at all.
- Not yet fully capable of countering smarter aggressive player strategies.

#### **Example Situations & Gameplay**
- The enemy is near the edge of the arena → AI uses Boost for a final push.
- AI is about to fall off the arena → AI uses Stone to knock back the enemy and attempt to recover.
- The opponent frequently uses Boost to attack → AI tries to sidestep to avoid a direct hit.
- When under pressure, AI may choose to retreat to the center of the arena instead of charging forward.

#### **AI Algorithms and Techniques Used**
**Techniques Used:** Behavior Tree (BT) + Decision Tree + Reinforcement Learning (RL) *(optional)*  
- **Behavior Tree** allows more flexible decision-making and strategy selection.  
- **Decision Tree** helps the AI determine when to attack, defend, or evade.  
- **Reinforcement Learning (optional):** Enables AI to learn and improve through match experience.

**Level Progression:**
- **Level 7:** AI can use Boost and Stone, but often mistimes them.
- **Level 8:** AI uses skills more frequently and with better timing.
- **Level 9:** AI nearly resembles a pro player, capable of reading enemy patterns effectively.

**Additional Logic:**
- AI reads enemy movement patterns and chooses whether to attack or retreat.
- Boost & Stone are used **tactically**, not spammed randomly.
- Begins to **deceive players** with movement strategies.

#### **Behavior Tree Structure:**
```
Root  
 ├── Check Enemy Distance  
 │    ├── Close → Attack  
 │    ├── Far → Chase  
 │    ├── Threatened → Defend  
 │  
 ├── Check Skills  
 │    ├── Use Boost (if range is right)  
 │    ├── Use Stone (if near falling)  
 │  
 ├── Check Arena  
      ├── Near Edge? → Return to Center  
      ├── Strategic Position? → Hold
```

#### **Basic Algorithm:**
```
if (nearArenaEdge) returnToCenter();
else if (distanceToEnemy < attackRange) {
   if (canUseBoost) useBoost();
   else attackEnemy();
}
else if (aboutToFall) useStone();
else findStrategicPosition();
```

---


### **AI Behavior Model AI Level 10+ (Expert AI - Master)**

#### **Objective**  
This AI is designed to be an opponent that can rival pro players, with the ability to read the opponent’s patterns, use adaptive strategies, and most importantly, utilize skills perfectly. This AI doesn’t just react but can also plan and deceive the enemy, making it the highest challenge in the Sumobot game.

#### **Skill Usage**  
- Can use skill, used strategically.  
- AI waits for the best moment to attack or defend.  
- No wasted skills, every usage has a clear purpose.

#### **Main Capabilities**

**Opponent Pattern Prediction**  
- AI can recognize the opponent’s playstyle.  
- If the opponent often uses Boost, AI will not fight head-on, but will look for a way to dodge or take advantage of the opponent’s momentum.  
- If the opponent plays defensively, AI can pretend to be passive to bait an attack and then launch a strong counterattack.

**Avoiding Knockback**  
- AI won’t get knocked back easily.  
- If the AI sees the enemy preparing to use Boost, it will position itself so that the impact is minimal or use the momentum to counter.

**Perfect Skill Management**  
**Boost Usage**  
- Only used when the enemy is in a vulnerable position.  
- Not used carelessly for attacking, but for a final blow to push the enemy out.  
**Stone Usage**  
- Only used if there’s a big chance to turn the tide.  
- AI won’t waste Stone if the situation is not favorable.  
- Can be used reactively or offensively depending on the situation.

#### **Advanced Strategy**  
- AI can pretend to be passive to lure the opponent, then suddenly attack with high speed.  
- Can control the rhythm of the game and bait the opponent into making mistakes.  
- Utilizes the arena and enemy’s position to gain a tactical advantage.

#### **Limitations of AI Level 10+**  
- Can still be defeated by very unpredictable human players.  
- Cannot fully read the player’s intent, if the player deliberately plays unpredictably, AI can lose its rhythm.

#### **Example Situations & Gameplay**

**Situation 1: AI Fighting a Player Who Often Uses Boost**  
- AI recognizes the opponent’s pattern of frequently using Boost to attack.  
- Instead of fighting directly, the AI adjusts its position so the enemy’s Boost is ineffective.  
- AI waits for the opponent to lose momentum, then launches a counterattack with Boost.

**Situation 2: AI Waiting for the Right Moment to Use Boost**  
- AI doesn’t randomly use Boost to attack.  
- If the AI sees the enemy in a bad position (e.g. near the edge, off balance, or making a wrong move), then it uses Boost for a final hit.  
- This ensures that Boost has maximum impact and isn’t wasted.

**Situation 3: Knockback Duel**  
- If AI is involved in a knockback duel, it doesn’t immediately use Stone.  
- AI only uses Stone if it’s confident it can win the knockback and push the enemy out.  
- If the chance of winning is low, AI will look for another alternative, such as dodging or repositioning.

### **AI Algorithms and Techniques Used**

**Techniques used:** Behavior Tree (BT) + Monte Carlo Tree Search (MCTS) + Machine Learning (ML) (Optional: Deep Reinforcement Learning - DRL)  
- At this level, the AI learns and adapts to the opponent.  
- The AI mimics pro player playstyles, sets up strategies, and can predict enemy movement based on patterns observed during the match.

### **Behavior Tree (BT) + Decision Tree (DT)**  
- The AI chooses actions based on the opponent’s state and the arena condition.  
- The Behavior Tree structure is more complex, covering a variety of dynamic strategies:

```
Root  
 ├── Analyze Opponent  
 │    ├── Learn Movement Patterns  
 │    ├── Analyze Speed and Direction  
 │  
 ├── Choose Strategy  
 │    ├── If opponent is aggressive → Defend  
 │    ├── If opponent is passive → Attack aggressively  
 │  
 ├── Execute Action  
      ├── If opponent is close → Attack / Push  
      ├── If AI is about to fall → Use Stone  
      ├── If position is bad → Reposition to center  
```

#### **AI Pseudo Code:**

```
string strategy = "";

if (DetectMovementPattern(opponent) == "aggressive") {
    strategy = "defend";
} else if (DetectMovementPattern(opponent) == "passive") {
    strategy = "attack";
}

if (strategy == "attack" && distanceToOpponent < pushRange) {
    UseBoost();
    PushOpponent();
} else if (strategy == "defend" && atArenaEdge) {
    UseStone();
    ReturnToCenter();
}
```

#### **Monte Carlo Tree Search (MCTS)**  
The AI uses Monte Carlo Tree Search (MCTS) to predict the best move in the game by simulating many possible actions before choosing the most beneficial one.

**How MCTS works:**  
- Simulation → AI tests several possible actions in a simulated scenario.  
- Evaluation → AI calculates the success probability of each action.  
- Choose Best Move → AI selects the move with the highest chance of winning.

**Example:**  
The AI is near the edge of the arena, and the opponent is in the center.  
The AI simulates several possibilities:
- Direct attack → Might succeed but risks falling.
- Wait for the opponent to move → Safer option.
- Step back, then counterattack → Might trick the opponent.  
The AI picks the option with the highest win probability.

### **MCTS Pseudo Code for Move Selection:**

```
move = selectMoveWithMCTS()
executeMove(move)
```

#### **Machine Learning (Optional: Deep Reinforcement Learning - DRL)**  
- The AI plays thousands of matches and learns win patterns.  
- It learns optimal positioning, the best timing to attack, and how to avoid enemy attacks.

**Suitable RL algorithms:** Deep Q-Learning (DQL) or Proximal Policy Optimization (PPO).

**RL Implementation:**  
- AI receives a reward (+1) if it pushes the enemy out.  
- AI receives a penalty (-1) if it falls off on its own.  
- The AI tries different strategies and learns from the outcomes.  
Over time, the AI finds the most effective way to play.

**Reward Structure in DRL:**

```
if (win) {
    reward += 1f;
}
if (fall) {
    reward -= 1f;
}
if (SuccessfullyOutsmartedOpponent()) {
    reward += 0.5f;
}
```

---


### **Avatar Customization System**  
**Procedural Avatar Generation in Sumobot**

In Sumobot’s Avatar Customization, there is a “Recommendation” option. This system allows players to procedurally generate avatars. This means the system will automatically select or adjust the robot avatar elements based on specific rules. With this method, each player can get a unique robot appearance without having to choose every element one by one.

#### **How Does This System Work?**  
The system uses basic rules and certain parameters to generate combinations of color, accessories, and visual effects for the robot avatar. The data for this is gathered during Tutorial and Campaign matches. The system can learn from the player’s playstyle and choose colors, accessories, and effects accordingly.

The AI will analyze patterns such as:  
- How often does the player dash?  
- How often does the player win or lose?  
- Does the player frequently use defensive or offensive actions?

The AI then uses this information to generate unique recommendations for each player.

**Examples:**  
- If a player finishes matches quickly and with trickery, the system will recommend black and gray colors.  
- If the player often uses aggressive strategies (frequent dashing and hard collisions), the system may offer horn-shaped antennas or fire effects.  
- If the player tends to play defensively (rarely gets hit, often dodges), the system may offer accessories like extra shields or energy field effects.  
- If the player completes several matches without losing, the system can automatically add small visual effects such as electric sparks or an aura around the robot.  
- If the player constantly loses, visual effects may be reduced or changed into small smoke puffs, giving the impression that the robot needs repairs.

To prevent the system from getting confused while providing recommendations, the recommendation option will only read data from **one season** and will reset when the season changes.  
Data for the first recommendation is taken from Tutorial and Campaign matches. After that, each season will use different data.  
Recommendations are only reset when the season changes, and the data read comes from the **previous** season.

#### **Procedural Dialog Generation in Sumobot**

In Sumobot, avatars and enemies can automatically respond to the player’s robot appearance. This means in-game dialogue will change based on the player's avatar customization, such as color, shape, visual effects, and accessories used.

#### **Objective of This System:**
- Make avatar interactions feel more alive and personal.  
- Increase immersion by giving the impression that avatars and enemies notice the player's appearance.  
- Connect avatars and dialogue to the player’s gameplay and strategy.

#### **How Does This System Work?**

The automatic dialog system can be created using **rule-based conditions** or with **AI-based Natural Language Processing (NLP)** for more complex interactions.

#### **Rule-Based Dialog System (Rule-Based PCG)**

Each avatar and enemy has predefined dialog categories, and their lines will adjust according to the player’s avatar appearance.

Avatars and enemies will check player avatar parameters such as:  
- Robot color  
- Visual effects used  
- Accessories equipped  
- Active event theme  

Based on these parameters, avatars and enemies will give relevant comments.

#### **AI-Driven Dialog System (AI/NLP-Based PCG)**

This system uses AI to create more dynamic dialog based on the player’s appearance and playstyle. The AI can read player history and deliver unique responses. It can also adapt the tone and speaking style of avatars and enemies, depending on player customization.

#### **Examples of AI-Driven Dialog Implementation:**

- **If the player uses flame effects and has many victories**, the enemy avatar might say:  
  *“I’ve seen robots with flame effects before… They’re usually super aggressive. Are you one of them?”*

- **If an enemy uses bright colors and cute accessories**, your avatar might say:  
  *“Haha, don’t be fooled by their cute looks! The friendliest-looking ones are often the backstabbers.”*

- **If the player frequently loses and uses smoke effects**, the enemy might comment:  
  *“Hmm… Looks like your robot needs some repairs. Or maybe you just need a new strategy?”*

- **If the player often wins and has rare visual effects**, the enemy might be more cautious:  
  *“I’ve seen you win 10 matches in a row. You must have some kind of secret strategy, huh?”*

#### **Impact of the System**

- Makes interactions more personal, as players will feel like the AI actually notices them.  
- Can be used to give strategic hints. For example, if an AI Avatar sees the enemy using a specific color or shape, they might give advice on how to counter it.  
- On the flip side, players can use this system to deceive enemies—designing an avatar that *looks* defensive but is actually used for an aggressive strategy.  
- If the AI detects this kind of pattern, it can become “suspicious” and say things like:  
  *“I won’t fall for that again. Your red paint doesn’t scare me anymore.”*

#### **Future Updates & Features**

- **Avatars are expected to recognize the opponent’s history.**  
  - If the player frequently encounters the same enemy, the AI can give more personal dialog based on past experiences.  
  - Example: *“Haha, you were so weak last time. Let’s see how much you’ve improved.”*
- Players can receive reactions from enemy robots based on their customization in **PvP mode**.  
- There may be special **challenges or events** where players must use certain customizations to unlock new dialog or missions.

#### **Algorithms and Techniques for Procedural Content Generation (PCG)**

**Perlin Noise or Simplex Noise**  
**Used for:**
- Colors and textures (e.g., gradient patterns or metallic effects on avatars).  
- Procedural visual effects like glow or electric patterns.  

**How it works:**  
Generates smooth and natural-looking color or effect patterns, compared to harsh random outputs.  

**Implementation:**  
Can be used to create camouflage patterns, metallic effects, or unique textures on robots.

**Genetic Algorithm (GA) for Avatar Recommendation**  
**Used for:**
- Suggesting optimal color and shape combinations based on player preferences.  
- Evolving avatar designs based on previous player choices.  

**How it works:**  
Uses a fitness score system, where combinations frequently chosen by the player are more likely to be recommended in the future.

**Rule-Based System + PCG for Accessories**  
**Used for:**
- Limiting the number of accessories equipped at once (e.g., 1 antenna, 1 visual effect, etc.).  
- Generating visually appealing color combinations (e.g., avoiding color clashes).  

**How it works:**  
A rule-based system tied to color and shape guidelines ensures the procedural results still look appealing.

#### **Modular Structure & Slot System**  

**Main Module Slots:**
- Weapon (1 Slot): Determines primary attack style.  
- Armor (1 Slot): Provides additional defense or special effects.  
- Wheels/Legs (1 Slot): Affects robot mobility.  
- Accessory (1 Slot): Purely aesthetic or grants small bonus effects.

**Note:**  
- Players cannot equip all modules at once due to slot limitations.  
- Some modules come in heavy/light variants, affecting the robot’s speed and balance.  
- Modules can be obtained through purchases, crafting, or match rewards.

---



### **Physics-Based Interactions**  
#### **Key Elements of Physics-Based Interactions with PCG**

#### **Procedural Collision Effects**  
When two robots collide, effects are generated based on several variables such as:  
- **Impact speed** → The faster the robot, the greater the knockback and collision sound.  
- **Robot mass** → Heavier robots deliver stronger knockback.  
- **Collision angle** → A side collision will produce different effects compared to a frontal hit.  

**PCG Implementation:**  
Use **Impulse Physics formula** to calculate knockback:
```
void OnCollisionEnter(Collision collision) {
    float impactForce = collision.relativeVelocity.magnitude;
    float knockback = impactForce * Random.Range(0.8f, 1.2f); // PCG determines knockback
    Vector3 knockbackDirection = -collision.contacts[0].normal;
    Rigidbody rb = collision.rigidbody;
    if (rb != null) {
        rb.AddForce(knockbackDirection * knockback, ForceMode.Impulse);
    }
}
```

- Add Procedural Visual Effects: Spark particles only appear if `impactForce > 50`.  
- Use PCG Audio: Collision sound pitch varies slightly to avoid repetition.

#### **Force Calculation**  
Pushes and collisions between robots are not calculated using static attack strength, but are generated **procedurally** by considering:  
- Robot momentum before impact (speed × mass).  
- Robot material → Different materials have varying elasticity:  
  - Iron → Less knockback due to higher mass.  
  - Rubber → Higher knockback due to increased bounce.  
- Power-Up status → If the robot has an "Extra Boost" power-up, knockback can increase by 1.5x.  

**PCG Implementation:**
```
float CalculateKnockbackForce(float speed, float mass, float powerUpMultiplier) {
    float baseForce = speed * mass;
    return baseForce * powerUpMultiplier * Random.Range(0.9f, 1.1f); // PCG variation
}
```

#### **Procedural Friction & Traction System**  
Friction between robot wheels and arena surfaces can be made dynamic using PCG. Some arenas have varying friction levels:  
- Ice Arena → Low friction → Robots slide more easily.  
- Sand Arena → High friction → Robots move slower but more stably.  
- Metal Arena → Normal friction → Balanced movement.  
- Variations within one arena → Some spots can be more slippery than others. Use **Perlin Noise** to generate a random friction map.  

**PCG Implementation:**
```
float GetFrictionLevel(Vector3 position) {
    return Mathf.PerlinNoise(position.x * 0.1f, position.z * 0.1f) * 0.5f + 0.5f;
}
```

#### **Adaptive AI Response**  
With PCG, AI can adjust strategies based on arena conditions and physical effects happening during the match:  
- AI becomes more cautious in icy arenas due to slipperiness.  
- AI acts more aggressively when a boost power-up is active.  
- AI can use walls to absorb knockback from enemy attacks.  

**PCG Implementation:**
```
if (arenaType == "Ice") {
    aiMovementSpeed *= 0.8f;  // AI slows down movement
}
if (playerUsingBoost) {
    aiDefensiveMode = true;   // AI avoids collisions
}
```

#### **Algorithms or PCG Techniques Used**

**Noise Function (Perlin/Simplex Noise)**  
Used to create procedural variation in terrain and friction effects within the arena.  
- **Perlin Noise** → For more natural friction distribution.  
- **Simplex Noise** → For more complex terrain with unique effect zones.

**Physics-Based Procedural Animation**  
Used to control robot animations based on real-time physical interactions.  
- **Inverse Kinematics (IK)** → Ensures robot animations adjust when hit by knockback.  
- **Procedural Shaking** → Adds realism when the robot experiences strong impacts.

**State-Based PCG Adjustments**  
PCG dynamically adjusts physical effects based on match conditions:  
- If many robots are in the arena → Knockback is reduced to avoid chaos.  
- If only two robots remain → Knockback may be increased for a more dramatic duel.  
- If the match lasts too long → The arena may change (e.g., the floor becomes more slippery).


---


### **Randomized Item Drops**

The item drop system in Sumobot uses Procedural Content Generation (PCG) to prevent players from receiving the same items repeatedly. With PCG, each drop can have unique rarity, stats, special effects, and visual appearance.

> **Note**: Rarity is a feature expected to be added in a future update. In the early game, rarity will either not be applied or will only include basic rarity levels.

### **Basic PCG Mechanism in Item Drops**
Each time a player receives a drop, the PCG algorithm determines:
- Rarity (how rare the item is)  
- Type of item (e.g., Armor, Weapon, etc.)  
- Main stats & additional attributes
- Chance of special effects (e.g., burn, shock, shield regen)  
- Item design & visual appearance based on stats & rarity  

#### **Rarity System in Randomized Items**
PCG can assign item rarity using a Weighted Probability System, where stronger items have a lower drop chance.

| Rarity     | Drop Percentage | Special Features                                               |
|------------|------------------|----------------------------------------------------------------|
| Common     | 50%              | Basic stats, no special effects                                |
| Special    | 30%              | Slightly better than Common, can have small additional attributes |
| Rare       | 15%              | Can have mild special effects                                  |
| Epic       | 4%               | Has a combination of high stats & unique special effects       |
| Legendary  | 1%               | Items with very rare special abilities                         |

> **Note**:  
> - Drop rates may change based on player progress (e.g., higher ranks increase the chance of getting Rare or Epic items).  
> - Some items may only be available during specific events.  

#### **Stat & Attribute Variation via PCG**
To ensure no two items are exactly the same, equipment stats are generated **procedurally** within specific value ranges.
**Example: Stat PCG for an "Energy Core"**  
- The system randomly picks values within a defined min-max range.  
- Some stats may scale with item rarity (e.g., Rare items tend to have higher stats than Common ones).  

#### **Special Effects & Augmentations via PCG**
Besides base stats, some equipment can gain special effects generated procedurally.
> **Note**:  
> - Each item can have 0 to 2 special effects (depending on its rarity).  
> - Rarer effects have lower probabilities of appearing.  

#### **Procedural Visuals & Item Models**
To make items feel more unique, their visuals can change based on their attributes.

#### **PCG System for Color & Texture**
- Common → Basic color  
- Special & Rare → Added accent colors  
- Epic → Subtle glow effects  
- Legendary → Glowing + unique particle effects  

#### **Visual Effects Based on Item Powers**
- Shockwave Effect → Blue aura  
- Overclock Effect → Electric sparks  

**Implementation**:  
- The system blends color & texture based on item stats.  
- Procedural shaders or particle effects can be used to enhance visual variety.  

#### **Loot Table System & AI-Driven Adaptive Loot**
Loot drops can be adjusted based on the player’s condition using two main methods:

#### **1. Pure Random Drop**  
All items have chances to drop based on their rarity and probabilities.  

#### **2. Context-Based Drop (Adaptive Loot)**  
Drops are tailored to player needs using AI/ML.  

**Examples**:  
- If a player frequently loses due to knockback, the system may increase drop rates for stabilizers or heavy armor.  
- If a player is highly aggressive, the system may increase the chances of dropping power-up weapons.  

**Implementation Example**:  
- **Machine Learning** can analyze a player's playstyle and adjust drop rates based on habits.  
- The system learns from past matches to provide more relevant loot.

#### **PCG Algorithm Example**

**Weighted Randomization Example in Unity (C#):**
```
public Item GenerateItem()
{
    float roll = Random.value;

    if (roll < 0.01f) return GenerateLegendaryItem();
    else if (roll < 0.05f) return GenerateEpicItem();
    else if (roll < 0.20f) return GenerateRareItem();
    else if (roll < 0.50f) return GenerateUncommonItem();
    else return GenerateCommonItem();
}
```

---



### **Item Fusion System**

### **Stat & Attribute Variation via PCG (Procedural Content Generation)**

Rather than assigning static stats to items, PCG allows each fusion to generate items with varied attributes, depending on several factors:

#### **A. Base Stats from Fusion Materials**
- The resulting item’s stats are not just an average of the two input items.  
- PCG introduces controlled randomness using probability-based algorithms to produce more diverse outcomes.

**Example Implementation:**  
When a player fuses a Fast Weapon (*+20% Attack Speed*) with a Heavy Weapon (*+50% Damage*), PCG can generate multiple possible results:
| Fusion Result                | Attack Speed | Damage  |
|-----------------------------|--------------|---------|
| Medium Weapon (Average Stats)      | +10%        | +25%    |
| New Weapon with Random Bias        | +15%        | +30%    |
| Speed-Dominant Weapon              | +18%        | +20%    |
| Damage-Dominant Weapon            | +5%         | +40%    |

- PCG considers the weight of each input material, meaning the same fusion attempt can produce different results.
- Special or rare items may receive bonus stats or unique buffs.

#### **B. Elemental Effects & Buffs**

- Fused items have a chance to gain additional effects through PCG-generated probabilities.
- These effects are modular and may only appear if certain conditions are met (e.g. a strong Core Fusion).

**Examples of Elemental Effects:**
| Elemental Effect      | Appearance Chance | Special Condition                                      |
|------------------------|-------------------|--------------------------------------------------------|
| Stun Effect           | 20%               | If one of the fusion materials has an electric effect |
| Durability +10%       | 10%               | If there's a Core Fusion or rare material              |
| Poison Damage         | 5%                | If fusion materials have high attack stats             |

- This system encourages players to experiment with different combinations to discover rare or unique effects.
- Some effects are exclusive and may only appear on higher-tier items.

### **PCG-Driven Visual Design System**
PCG also influences the visual design of fused items, aiming to provide a unique visual experience based on the materials used in the fusion process.

#### **A. Color & Texture**

- PCG can generate the fused item’s color and texture based on the color attributes of its source materials.
- This can include automatic gradients, transparency effects, or unique texture patterns.
- PCG algorithms can blend colors using HSV/RGB models, ensuring the resulting visual output isn’t random, but has logical, consistent blending rules.
- Higher quality items may include special visual effects, such as:
  - Glow effects
  - Transparency
  - Animated patterns

#### **B. Special Visuals for Rare Items**
- If the fusion yields a rare or high-tier item, PCG can apply exclusive cosmetic effects to that item.
- These effects are purely visual, but offer a sense of prestige and achievement.
- PCG may also alter the item shape/design based on the number of times an item has been fused. For example: A multi-fusion item may appear larger or have a more unique silhouette.

### **Algorithms and PCG Techniques Used**

#### **Weighted Randomization for Stats & Effects**
**Used for:**  
- Generating varied fusion stats based on certain probabilities.  
- Determining the chance of elemental effects appearing (e.g., Poison 5%, Stun 10%).  
- Maintaining balance between randomness and control, as rare effects only appear when their probability conditions are met.  

**How it works:**  
Each attribute is assigned a probability weight that affects the chance of it appearing.

**Sample Implementation:**  
```
string RollEffectChance(Dictionary<string, float> probabilities) {
    float roll = Random.Range(0f, 100f);
    float cumulative = 0;
    foreach (var entry in probabilities) {
        cumulative += entry.Value;
        if (roll < cumulative)
            return entry.Key;
    }
    return "No Effect"; // If no effect is triggered
}
```

#### **Interpolation & Blend Functions for Stat Combination**
**Used for:**  
Determining fusion stats by interpolating between two base stats.  

**How it works:**  
Can use methods like Linear Interpolation (Lerp) or Weighted Blend.

**Sample Implementation:**  
```
float FusionStat(float stat1, float stat2, float weight1, float weight2) {
    return (stat1 * weight1 + stat2 * weight2) / (weight1 + weight2);
}
```

**Example Output:**  
If Weapon A (Damage 50, Speed 10) and Weapon B (Damage 30, Speed 20) are fused, the result could be:  
- `Damage = (50 × 0.7) + (30 × 0.3) = 44`  
- `Speed = (10 × 0.7) + (20 × 0.3) = 13`

#### Genetic Algorithm for Unique & Rare Fusion Stats  
**Used for:**  
- Determining stronger stat combinations after multiple fusions.  
- Producing mutations or special effects based on the player's fusion patterns.  

**How it works:**  
If a player frequently fuses certain weapon types, the system evolves to increase the chance of producing matching effects.  

**Example:**  
A player who regularly fuses electric weapons will have a higher chance of triggering paralysis effects in future fusions.

#### Texture & Color Blending for Visual Design of Fused Items  
**Used for:**  
Generating new colors and textures from two fusion materials.

**Methods That Can Be Used:**  
- RGB/HSV Blending to produce mixed colors  
- Gradient Mapping to create visual effects like glowing or metallic looks  
- Noise Generation for procedural textures

**Sample RGB Blending Implementation:**  
```
Color BlendColors(Color color1, Color color2) {
    return new Color(
        (color1.r + color2.r) / 2,
        (color1.g + color2.g) / 2,
        (color1.b + color2.b) / 2
    );
}
```

---


### **Automated Event System**

In Sumobot, in-game events are not always manually created by developers. Instead, events can appear automatically based on community activity and certain conditions within the game.

#### **How the Automated Event System Works — Event Triggers**

This event system operates by dividing events into several components, then using **procedural content generation** to create variations. An event cannot appear at random; it must be triggered by specific conditions. The following are several types of triggers that can be used:

#### **Time-Based Triggers**
- **Daily, Weekly, or Monthly Events**  
  Example: Every Friday, a special mode called "Robot Rampage" becomes available.

- **Seasonal or Special Events**  
  Example: The "Summer Tournament" event appears only in the middle of the year.

#### **Player Activity-Based Triggers**
- **Total Number of Matches Played**  
  Example: If the total number of matches played by the entire community exceeds 100,000, a community event will be triggered.

- **Overdominant Strategies**  
  Example: If in the past week more than 70 percent of players are using one specific type of weapon, a special event will appear to shift the game meta.

#### **Game World State-Based Triggers**
- If too many players possess a high amount of Zenith (ZNT) currency, the system may trigger a special event that consumes ZNT in order to control inflation.
- If a specific weapon type becomes too common in the market, the system may trigger an event that provides incentives for using alternative weapons.

### **Examples of Procedurally Generated Events**

#### **AI Invasion**
A special mode in which AI opponents become increasingly intelligent over time.  
- Players must fight adaptive AI that learns from previous matches.  
- The longer a player survives, the stronger the AI becomes.  
- Exclusive rewards are granted to players who succeed in defeating the final AI wave.

**Trigger Conditions:**
- This event may appear if too many players are defeating AI opponents too easily.
- It may also appear if too few players are playing against AI, in order to attract more interest to the mode.

#### **Arena Chaos**
All matches include random arena modifications, such as:
- **High Gravity**: Robots become heavier and harder to move.
- **Slippery Terrain**: The arena becomes slick, changing how players control their robots.
- **Phase Walls**: Some walls can be passed through, creating new combat strategies.

**Trigger Conditions:**
- This event may appear if too many players are using the same strategies, forcing them to adapt.
- It may also appear if the number of active players decreases, to reintroduce excitement and variety.

#### **Limited Time Shop**
An in-game shop that offers exclusive items generated procedurally.  
- Items are only available for a limited duration.

**Trigger Conditions:**
- This event may appear if the system detects a decline in item purchases, in order to boost the in-game economy.
- It may also appear if many players are active during a specific time frame, as a form of community reward.

#### **Player vs Player Warzone**
A special mode in which only Player versus Player matches are available during the event period.  
- All players who win receive double rewards.  
- An exclusive event leaderboard is displayed to show who the best players are during the event.  
- Special rewards are granted to the top ten players at the end of the event.

**Trigger Conditions:**
- This event may appear if the number of Player versus Player matches decreases, to encourage player engagement.
- It may also appear if the community is actively discussing competitive Player versus Player topics.

#### **Endurance Challenge**
A mode where players must survive as long as possible through a series of battles without being able to change their robot modules.  
- The longer a player survives, the greater the rewards become.  
- Fewer power-ups are available, requiring players to rely more heavily on their skills.

**Trigger Conditions:**
- This event may appear if many matches are being completed too quickly, to offer a more challenging experience.
- It may also appear if the system detects a large number of veteran players, as a way to test their abilities.


### **PCG Mechanism in the Event System**

Procedural Content Generation (PCG) will automatically generate new events by varying:
- Event Duration → For example, some events may last only 24 hours, while others can run for an entire week.  
- Difficulty Level → If many players succeeded in the previous event, the next one will become more challenging.  
- Rewards → Rewards can be adjusted based on the number of participating players.  

#### **Example of the PCG Process in Event Creation**

1. **The system checks recent game data**  
   For instance, it examines meta trends, match count, or the in-game economy.

2. **Determine the event category**  
   Based on the data, the system decides whether to create a tournament, bonus drop, challenge mode, or another event type.

3. **Define specific parameters**  
   - Special event rules  
   - Map or arena modifications  
   - Types of rewards offered  

### **PCG Mechanism for the Event Reward System**

Rewards can be determined based on:
- Player performance in the event → Players who contribute more will receive greater rewards.  
- Event difficulty → If the event is harder, the rewards will be more valuable.  
- Community participation rate → The more players that join, the larger the reward pool for everyone.  

#### **Example of Reward Generation with PCG**

If the "Destroy 1 Million Robots" event is active, the system can provide:
- General Reward: All players receive 50 Zenith (ZNT).  
- Top Contributor Reward: The top 10 players who destroy the most robots receive a Rare Item.  
- Random Reward: 5 percent of participants may receive a Mystery Prize randomly selected by the system.  

### **PCG Mechanism for Adaptive Event Scaling**
If an event is too easy or too difficult, PCG can dynamically adjust:
- Increase or decrease the number of enemies in AI-based events.  
- Change the event time limit if it is completed too quickly.  
- Rebalance the rewards if too many players are winning.  

**Example:**  
If in the "Survival Challenge" event, players are surviving for more than 10 minutes on average:
- In the next iteration, enemies will be more aggressive.  
- The arena will shrink after 5 minutes.

### **Suitable PCG Algorithms and Techniques**

#### **Rule-Based Generation**
Events are created from a combination of predefined rules and templates. Similar to grammar-based PCG, but with an emphasis on logic and conditions.

**Used for:**
- Maintaining control and quality of events.  
- Determining when events appear based on specific triggers.  

**Example Implementation:**
```
IF (player_winrate_global > 70%) AND (mode == PvP) → Trigger: Titan Event  
IF (ZNT_total_in_game > 1,000,000) → Trigger: Economic Sink Event  
```

#### **Weighted Random Selection**
Similar to a gacha system, but using weighted probabilities. Used to select event types, rewards, or slight variations in event rules.

**Used for:**
- Reward selection.  
- Arena or rule variations based on templates.  
- Enemy selection or spawn configuration in challenge modes.  

**Example Implementation:**
```
List<EventTemplate> templates = {A, B, C, D};  
float[] weights = {0.4f, 0.3f, 0.2f, 0.1f};  
// 40% chance to spawn event A, 30% for event B, and so on  
```

#### **Markov Chain**  
Builds events based on the sequence of previous states, suitable for creating seasonal event cycles or progressions.

**Used for:**
- Determining the rotation or sequence of weekly/monthly events.  
- Creating the impression that events have a "progressive storyline" or evolving theme.

#### **Constraint-Based PCG**
Events are only generated if a set of constraints is met, ensuring that all events remain playable and balanced.

**Used for:**
- Preventing events from making gameplay overly complicated.  
- Distributing rewards fairly without risk of exploitation.  

**Example Implementation:**
```
IF (event_reward_total < max_economy_inflation_threshold) AND (event_duration < 5 days)  
→ Event is valid for execution  
```

#### **Data-Driven Adaptive Tuning (AI-Enhanced)**
Events are scaled based on player data, including the number of active players, difficulty, and the in-game economy.

**Used for:**
- Scaling enemies in survival events.  
- Adjusting rewards according to supply and demand.  
- Creating responsive events that adapt to player behavior.


##
