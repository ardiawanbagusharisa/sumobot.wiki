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

## Coding Style 
TBD soon 

## Code Design Pattern

#### 1. Game State Management → **State Pattern**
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

#### 2. Gameplay Loop & Event Handling → **Observer Pattern**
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

#### 3. AI & NPC Behavior → **State Machine + Behavior Tree**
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

#### 4. Item Fusion & PCG → **Factory Pattern + Weighted Randomization**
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

#### 5. Custom Avatar & Equipment → **Decorator Pattern**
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

#### 6. UI & Menu System → **MVC Pattern**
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

#### 7. Robot Movement & Control → **Strategy Pattern**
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

#### 8. Power-Up System → **Flyweight Pattern**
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

#### 9. Sound & Animation Effects → **Prototype Pattern**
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

#### 10. Leaderboard & Score System → **Singleton Pattern**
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

#### 11. In-Game Economy (Zenith/ZNT) → **Repository Pattern**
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
### Game System Overview 
TBD 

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

### Networking 
TBD