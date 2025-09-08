> [!NOTE]
> This page is dedicated to developers who want to contribute in building this platform. 

# Outlines 
1. Development State 
2. How to Contribute 
   - Principles 
   - Git Flow 
   - Coding Style 
   - Design Pattern 
   - Tasks 
3. Game Design 
   - About 
   - Game Flow 
   - Mechanics 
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

# 1. Development State 

| Milestone | Progress | Description | 
| --- | --- | --- |
| 1 | 60% | Focus on creating the initial MVP prototype, including: core gameplay, bot customization, three input systems, and AI templates. For more detail, go to project's Gantt chart [link]. | 
| 2 | 0% | TBD | 
| 3 | 0% | TBD | 

# 2. How to Contribute 
> [!IMPORTANT]
> Please read this section thoroughly. 

## 2.1 Principles 
We have mentioned these simple principles many times, because we want you to make something that is comprehensible even for beginner. 

> [!NOTE]
> Whether you are a **player** or a **developer**, please follow these principles: 
> 1. **Design it simple**: Make it minimum but works first, rather than complicated and you don’t know how it works. Make a proof-of-work out of it (your ideas). Have exciting ideas? Probably 1 million "ideas-people" also have exciting ideas too. But only few will make it real. Ideas doesn’t count. Proof does. For example, if we want to create new in-game skills, just try to make 2 or 3 different skills as proof-of-work. 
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

## 2.5 Tasks 