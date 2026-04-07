> [!NOTE]
> This page is dedicated to developers who want to contribute in building this platform. 

# 1. Development State 

| Milestone | Progress | Description | 
| --- | --- | --- |
| 1 | 60% | Focus on creating the initial MVP prototype, including: core gameplay, bot customization, three input systems, and AI templates. | 
| 2 | 0% | TBD | 
| 3 | 0% | TBD | 

For the live tasks, go to [project timeline](https://github.com/users/ardiawanbagusharisa/projects/2), and for complete roadmap go to [roadmap & timeline](https://github.com/ardiawanbagusharisa/sumobot/wiki/Roadmap-&-Timeline). 

# 2. How to Contribute 
> [!NOTE]
> Please read this section thoroughly before starting to contribute! 

## 2.1 Principles 
We have mentioned these simple principles many times, because we want you to make something that is comprehensible even for beginner. 

> [!IMPORTANT]
> Whether you are a **player** or a **developer**, please follow these principles: 
> 1. **Design it simple**: Make it minimum but works first, rather than complicated and you don’t know how it works. Make a proof-of-work out of it (your ideas). Ideas only doesn’t count. Proof does. 
> 2. **Visualize it**: Help your team and yourself to picture your imagination. Visualize the structure and its behavior using a simplest form. You can use simple mind map, class diagram, flow chart, or activity chart. Just use the one you are comfortable to work with. 
> 3. **Use design pattern**: Good code will be modular, which make it safer, reusable, clean looks, and optimized. 

## 2.2 Git Flow 

If you want to do your task, follow these steps:  
1. After **cloning** the Sumobot repository, create specific issue on GitHub (and choose the parent issue if possible). 
2. Create your specific **branch** on GitHub according to the task (issue). Example: **dev-name-<task or subtask>-issue_no**. 
3. Do **fetch** or **pull** from remote repository, and then in your local machine checkout to your destined branch. 
4. Do your task or **develop**, then **commit**. Please write a compact message when committing. 
5. Create a **pull request** associated with the issue. Then **push** to your remote dev branch and **communicate** with team (PM). 
6. **PM merge the PR** and communicate with team. 
7. **Team do pull or fetch**. 
<img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/Git%20Flow.png" width="600" title="Our Git Flow" alt="Our Git Flow"/>

```mermaid
sequenceDiagram
    participant DevA
    participant DevB
    box Sumobot repo
    participant Main as Sumobot/main
    participant BranchA as Sumobot/branch-A
    participant BranchB as Sumobot/branch-B
    end

    %% Clone (from main)
    Main->>DevA: Clone repository
    Main->>DevB: Clone repository

    %% Issue (conceptual, not a system actor)
    DevA->>DevA: Create Issue

    %% Branch creation (from main → branches)
    Main->>BranchA: Create branch-A
    Main->>BranchB: Create branch-B

    %% Checkout
    BranchA->>DevA: Fetch & checkout branch-A
    BranchB->>DevB: Fetch & checkout branch-B

    %% Development
    DevA->>DevA: Develop & commit (local branch-A)
    DevB->>DevB: Develop & commit (local branch-B)

    %% Push (local → remote branch)
    DevA->>BranchA: Push commits
    DevB->>BranchB: Push commits

    %% Pull Request (branch → main)
    BranchA->>Main: Create PR & request merge
    BranchB->>Main: Create PR & request merge

    %% Merge (main receives changes)
    Main->>Main: Merge branch-A
    Main->>Main: Merge branch-B

    %% Sync after merge (main → devs)
    Main->>DevA: Pull latest main
    Main->>DevB: Pull latest main

    %% Update local branches
    DevA->>DevA: Merge/Rebase main into branch-A
    DevB->>DevB: Merge/Rebase main into branch-B
```
## 2.3 Coding Style 

We are using Unity 6000f with Visual Studio 2022 as the IDE. Inspired by standards [C# conventions](https://github.com/ktaranov/naming-convention/blob/master/C%23%20Coding%20Standards%20and%20Naming%20Conventions.md), we provide our coding style you need to follow. Our intention is to provide comprehensive source code so that even beginner programmer can comprehend. 

### 2.3.1 Naming Conventions
- Use **PascalCase** for class, method, and property names. 
- Use **camelCase** for local variables and parameters. 
- Use `_` at the first of variable name for private property. 
- Use **ALL_CAPS** for constants. 
```csharp
class PlayerController 
{
    const int MAX_LIVES = 5;
    int playerScore;
    int _speed;
    
    void StartGame() {}
    void Move(float speed) {}
}
```

### 2.3.2 Formatting & Structure
- Keep **one statement per line**.
- Place **braces on the next line**.
- Limit line length to **100 characters** if possible.
```csharp
if (isGameOver)
{
    RestartGame();
}
```

### 2.3.3 Code Organization
- Order class members as follows:
  1. Fields (public first, then private; if possible)
  2. Properties
  3. Constructors
  4. Methods (public first, then private; if possible)
- Use **regions** to organize large classes. 
```csharp
#region Movement methods
void Dash() {}
void Bounce() {}
#endregion
```

### 2.3.4. Best Practices
- Avoid **hardcoded numbers**; use constants instead. 
- Always consider **null checks** to prevent errors.
- Use **summary comments** for complex methods.
```csharp 
/// <summary>
/// Moves the player forward based on input.
/// </summary>
void Move(float speed)
{
    if (player != null)
    {
        player.Dash();
    }
}
```

### 2.3.5 Control Flow Conventions
- If-else: always use braces, even for single-line statements.
- Ternary operator: use only for simple conditional assignments.
- Switch statements: use default case and braces for clarity.
- Try-catch logging: make exception catching a habit, even with simple Debug.Log(). 
```csharp
// Single if 
if (isReady)
{
    StartGame();
}

// Ternary operator
string status = isAlive ? "Alive" : "Dead";

// Switch 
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

// Try-catch exception
try
{
    LoadGameData();
}
catch (IOException ex)
{
    Debug.LogError("Failed to load game data: " + ex.Message);
}
```

## 2.4 Design Pattern 
Here are some common design patterns. 

### 2.4.1 Singleton pattern 
Singleton Pattern ensures only one global instance for the score system. This can be used for any object in the scene that has only certainly one instance.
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

### 2.4.2 State pattern 
State Pattern separates the logic of each state, making it easy to expand. This can be used widely, from scene to character states. 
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

### 2.4.3 Observer pattern 
With the Observer Pattern, events are not hardcoded, and the system remains flexible. This game has many events, such as robot getting hit, winning, losing, power-up effects activating, etc.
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

### 2.4.4 MVC (model-view-controller) pattern 
Separates Model (game data), View (UI), and Controller (player input) for cleaner structure. In real implementation, these could still written in the single script. By Unity's nature, it's better that way. 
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

## 2.5 Debugging, Testing, and Profiling

We need to make sure that our codes are not troubling contributors and players through debugging and testing. Additionally, the performance profiling is needed.

### Preparing with Visual Studio 2022

Although Unity can work with pretty much any IDE, we prefer Visual Studio 2022 as our default IDE. You may also use Visual Studio Code because its environment is quite similar, although Visual Studio has more powerful features.  

**To start, you can follow this steps:  **
1. Make sure that your Unity has installed *Visual Studio Editor* package (Window -> Package Manager)
2. Set External Script Editor with Visual Studio (Unity -> Settings/Preferences -> External Tools -> External Script Editor)   
3. Open Script Editor (Right click on Assets folder -> Open C# Project)
4. You can see that Visual Studio 2022 has successfully attached with our Unity runtime
5. Last step, enable Development Build & Script Debugging in Unity (File -> Build Profiles / Build Settings)

Now you must seen Debugger Attached indicator in Unity in the Bottom-Right of the window, meaning we are successfully setup Unity's Script Editor. 

### 2.5.1 Debugging

Debugging is an essential part when it comes to software & game development. Because, to know our code works with our minimal expectations is by debugging. When there's error, we gather what possibilities that make the error occurred is by debugging. Sometimes we don't know what causes the error occurred, so we can put any breakpoints in the relevant context. Let's say we have a problem in using a null variable that supposed to be a game object.

We've already created a nullable game object named `enemy`, and I want to use it to calculate the distance between the enemy and Player in Robot.cs
```csharp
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

Run the program, and we will get UnassignedReferenceExeception at enemy variable. `UnassignedReferenceException: The variable enemy of Robot has not been assigned.` What if the problem is actually more complex than a null variable?, we can use Breakpoints. Let's dig deeper. At the line of 51, we add a Breakpoint by clicking in the left side of line numbers. 

<img width="674" alt="image-8" src="https://github.com/user-attachments/assets/2e7da824-0ad7-4580-aa07-8fa4dc19c6ca" />

If we Run the game, it will stopped just straight into the breakpoints that we added at that line 51, you can see the indicator that the breakpoint is reached by yellow arrow-right icon. 

**Let's fix and test it while running the Unity**

1. Add new Breakpoint at the line that got affected (line 56), so we can step up and step in while running Unity.  
2. Then press Continue Debugging, Unity will be stopped and moved to the line 56 as the problem occurred.   
   
<img width="574" alt="image-14" src="https://github.com/user-attachments/assets/9bfcdb3c-2514-4ef9-8e68-28df6ad83529" />  

3. Fix by adding conditional if-else case, which checking the enemy game object whether it's null or not.  

![image-16](https://github.com/user-attachments/assets/8cb5ac2e-dc54-4b31-87fe-7e3c651cbc18)  

4. Since C# is compiled programming language, we have to Restart Debugging to apply the changes we made to Unity.
5.  Run then we will see the "No Enemy!" is printed, meaning the error is solved
   
```
No Enemy! 
UnityEngine.Debug:Log (object)
Robot:CalcuateEnemyDistance () (at Assets/Scripts/Robot.cs:69)
Robot:FixedUpdate () (at Assets/Scripts/Robot.cs:57)
````

### 2.5.2 Testing

After we've done with our code, we need to test our code to match our expectations. Imagine developing a small function and it's used by many references, or the usability is in the deep of game flow that you have to Run the game and come over the function just to test it. It's painful apparently when it's actually repeating. With testing we can shorten the phase of debugging using Unit Testing. In this case, I've created `InputHandlingTest` class which covers player's input values in order to move their robots. Let's create for the `Dash()` behaviour.

1.  In order to create a testing, we have to prepare "Tests" folder under "Scripts" folder
2.  Then create `InputHandlingTest` and a function that similar to the real function. In this case, I named "RobotDashTest()"

```csharp
[Test]
public void RobotDashTest()
{
    var robot = new GameObject().AddComponent<Rigidbody2D>().AddComponent<Robot>();

    robot.Initalize();
    robot.GetComponent<Rigidbody2D>().linearVelocity = Vector2.zero;
    Assert.AreEqual(new Vector2(0, 10f), robot.Dash());
}
``` 

Then we can open Test Runner from Unity (`Window -> General -> Test Runner`) to test. Click Run All to test all the test codes we've created but in this case we only have one.

![image-19](https://github.com/user-attachments/assets/e2e53a8f-1a0b-4f00-a6cc-d527ea9b92e4)

You will see the test would be passed since we've already know that `robot.Dash()` has return of `transform.up * dashSpeed` which is Vector(0,10f). 

### 2.5.3 Profiling

As per the official documentation, Visual Studio 2022 in Mac doesn't support profiling (Diagnostic Tools window), if you are using Mac device, Unity Profiler can be a solution to look at the allocation and performance of Sumobot.

To start profiling, you can open through `Window -> Analysis -> Profiler`. Run the game, and you can see graphics of movement allocation data per frame. For example, let's see how much time that the functions inside Robot.cs is handled by our hardware, then we can optimize the code.

Click on the `FixedUpdate.ScriptRunBehaviourFixedUpdate` usage inside `Main Thread`, and press 'F'. 

<img width="766" alt="image-24" src="https://github.com/user-attachments/assets/41e11764-b148-4a99-b323-d6584571e350" />

Then you will see the expanded views of which functions are taken in such time. 

<img width="898" alt="image-23" src="https://github.com/user-attachments/assets/e497530f-9286-4dad-8b53-6a72ae25b198" />


## 2.6 How to Clone
1. **Clone** this repo to your local. Open Git terminal on your local machine, then `git clone git@github.com:ardiawanbagusharisa/sumobot.git`.
2. Put it inside your local Unity project (create new project if none). 
3. Open your Unity, it will rebuild the project. You may need to install some packages manually, e.g., TMPro package. 

This repo will only contains unity mandatory folders: 
1. `Assets/` – Your game assets (scripts, prefabs, scenes, textures, etc.).
2. `Packages/` – Manages package dependencies.
3. `ProjectSettings/` – Stores project configurations.

For the folders and files that are ignored, please read [gitignore](https://github.com/ardiawanbagusharisa/sumobot/blob/main/.gitignore).

---

Now, that you are ready to contribute, please go to [game design](https://github.com/ardiawanbagusharisa/sumobot/wiki/Developers-Page-%E2%80%90-Game-Design) and then go to [technical design](https://github.com/ardiawanbagusharisa/sumobot/wiki/Developers-Page-%E2%80%90-Technical-Design/) page.