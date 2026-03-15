# SumoBot Framework - Core Concepts

## Introduction 

This page is for you who want to implement your own bot either by modifying our existing template or write from scratch. 

Think of it like building an autonomous vehicle driver:
- **Bot class** = Your decision-making algorithm
- **SumoAPI** = Sensors (cameras, distance meters, angle gauges)
- **Actions** = Actuators (accelerate, turn, dash, use skill)
- **Logging** = Black box recorder (track why you made decisions)

```
┌─────────────────────────────────────┐
│        Your Bot Implementation      │
│         (Decision Algorithm)        │
├─────────────────────────────────────┤
│                                     │
│  OnBotInit()            ← Setup     │
│  OnBotUpdate()          ← Decisions │
│  OnBotCollision()       ← Events    │
│  OnBattleStateChanged() ← Status    │
│                                     │
└─────────────────┬───────────────────┘
                  │ Reads via SumoAPI
                  │ Executes via Actions
                  ↓ Records via Logging
┌─────────────────────────────────────┐
│          Game Engine State          │
│      (position, velocity, etc.)     │
└─────────────────────────────────────┘
```

---

## Part 1: Bot Base Class

### What is Bot?

`Bot` is an abstract base class that defines the interface for all decision-making algorithms in Sumobot. It provides:

1. **Lifecycle hooks** - Called at specific moments during gameplay
2. **Action submission** - Way to queue up movements/skills
3. **Properties** - Metadata about your bot

### The Bot Lifecycle

```
               Game Starts
                    ↓
            OnBotInit(SumoAPI)    ← Called ONCE when bot spawns
                    │               (Setup, pre-allocate memory, load models)
                    │
┌───────────────────┴─────────────────────┐
│ Battle Loop (Every ~100ms)              │
│                                         │
├─ OnBattleStateChanged(state, winner)    │ (When battle phase changes)
│                                         │
├─ OnBotUpdate()                          │ (Make decisions)
│   ├─ Read game state via SumoAPI        │
│   ├─ Decide action                      │
│   └─ Enqueue action                     │
│                                         │
├─ OnBotCollision(bounceEvent)            │ (When collision happens)
│                                         │
└─────────────────────────────────────────┘
                    ↻ (Loop repeats until battle ends)
                    ↓
              OnBotDestroy()      ← Called ONCE when bot is destroyed
                                    (Cleanup, save state, release resources)
```

### Core Methods to Implement

#### 1. OnBotInit(SumoAPI botAPI)

**When it's called:** Once, at bot spawn during battle preparation.

**Purpose:** Initialize your bot's internal state.

**Example: Save API reference**
```csharp
public class MyBot : Bot
{
    private SumoAPI api;
    
    public override void OnBotInit(SumoAPI botAPI)
    {
        api = botAPI;
        Debug.Log($"✅ Bot initialized at position {api.MyRobot.Position}");
    }
}
```

**Common initialization tasks:**
- Store the `SumoAPI` reference (needed later in OnBotUpdate)
- Load machine learning models (neural networks, decision trees)
- Pre-compute lookup tables
- Initialize game state trackers (history, patterns)
- Set up logging

**Example: Neural Network Bot**
```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;
    
    // Load pre-trained neural network
    neuralNetwork = NeuralNetwork.Load("path/to/model.bin");
    
    // Initialize hidden state for recurrent layers
    hiddenState = Vector128.Zeros;
    
    // Prepare logger for tracking decisions
    decisionLog = new List<(float, string)>();
}
```

---

#### 2. OnBotUpdate()

**When it's called:** Every battle tick (~100ms default), as long as battle is ongoing.

**Purpose:** Main decision loop. Read state, decide action, enqueue.

**Pattern:**
```csharp
public override void OnBotUpdate()
{
    // 1. Extract game state
    var myPos = api.MyRobot.Position;
    var enemyPos = api.EnemyRobot.Position;
    var angleToEnemy = api.Angle();
    
    // 2. Run decision algorithm
    var action = DecideNextAction(myPos, enemyPos, angleToEnemy);
    
    // 3. Queue action
    Enqueue(action);
    
    // 4. Submit queued actions
    Submit();
}
```

**Important Rules:**
- `Enqueue()` can be called multiple times per frame (adds to queue)
- `Submit()` MUST be called exactly once per `OnBotUpdate()` (flushes the queue to game)
- If you don't call `Submit()`, no actions execute
- `Submit()` can only be called inside `OnBotUpdate()`

**Example: Simple reactive bot**
```csharp
public override void OnBotUpdate()
{
    // Check if enemy is ahead
    float angleToEnemy = api.Angle();
    
    if (Mathf.Abs(angleToEnemy) < 15f)
    {
        // Enemy ahead: accelerate towards them
        Enqueue(new AccelerateAction(InputType.Script, duration: 0.1f));
    }
    else if (angleToEnemy > 0)
    {
        // Enemy to the right: turn left
        Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, duration: 0.1f));
    }
    else
    {
        // Enemy to the left: turn right
        Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, duration: 0.1f));
    }
    
    // Always submit to execute queued actions
    Submit();
}
```

---

#### 3. OnBotCollision(BounceEvent bounceEvent)

**When it's called:** When your bot collides with an obstacle or enemy.

**Purpose:** React to unexpected physical events.

**What BounceEvent contains:**
- Which bots collided
- Impact velocity
- Surface normal
- Bounce direction

**Example: Log collisions**
```csharp
public override void OnBotCollision(BounceEvent bounceEvent)
{
    var otherBot = bounceEvent.Other;
    var impactForce = bounceEvent.ImpactForce;
    
    Logger.Info($"⚠️  Collided with {otherBot.ID} at force {impactForce:F2}");
    
    // Optional: trigger special behavior on collision
    if (impactForce > 100f)
    {
        // High-impact collision - might want to dash away
        Enqueue(new DashAction(InputType.Script));
    }
}
```

---

#### 4. OnBattleStateChanged(BattleState state, BattleWinner? winner)

**When it's called:** When battle phase changes (Setup → Ongoing → Finished).

**Purpose:** Adapt behavior to match game phase.

**Example: Different strategies per phase**
```csharp
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    switch (state)
    {
        case BattleState.Preparing:
            Logger.Info("📋 Battle preparing... no actions yet");
            break;
            
        case BattleState.Battle_Ongoing:
            Logger.Info("⚔️  Battle started! Begin decision-making");
            battleInProgress = true;
            break;
            
        case BattleState.Battle_End:
            Logger.Info($"🏆 Battle ended. Winner: {winner?.Side}");
            battleInProgress = false;
            
            // Save training data (if learning-based bot)
            SaveTrainingData();
            break;
    }
}
```

---

#### 5. Abstract Properties

```csharp
public abstract string ID { get; }
```
**Unique identifier** for your bot. Used in logs and UI.

```csharp
public virtual SkillType DefaultSkillType { get; }
```
**Which skill to use** when `Skill` action is triggered. Options: `None`, `Stone`, `Boost`.

```csharp
public virtual bool UseAsync { get; } = false;
```
**Whether your bot uses async** operations (e.g., HTTP requests, async file I/O). If true, actions can take multiple frames to complete.

**Example: Complete property setup**
```csharp
public class MyMLBot : Bot
{
    public override string ID => "Bot_ML_v2";
    public override SkillType DefaultSkillType => SkillType.Stone;
    public override bool UseAsync => true;  // Use async for API calls
    
    // ... rest of implementation
}
```

---

## Part 2: SumoAPI - Your Sensors

### What is SumoAPI?

`SumoAPI` is your **sensor interface** to the game state. It provides read-only access to:
- Your robot's state (position, velocity, rotation)
- Enemy robot's state
- Battle information (time remaining, round number, winner)
- Utility functions (distance calculation, angle calculation, physics simulation)
- Historical log data

### Core API Structure

```
SumoAPI
├── MyRobot : SumoBotAPI          (Your robot state)
│   ├── Position : Vector2
│   ├── Rotation : float
│   ├── LinearVelocity : Vector2
│   ├── MoveSpeed : float
│   ├── DashSpeed : float
│   ├── IsDashOnCooldown : bool
│   └── Skill : SumoSkillAPI
│
├── EnemyRobot : SumoBotAPI       (Enemy robot state)
│   └── (same as MyRobot)
│
├── BattleInfo : BattleInfoAPI    (Match data)
│   ├── TimeLeft : float
│   ├── CurrentState : BattleState
│   ├── LeftWinCount : int
│   ├── RightWinCount : int
│   ├── ArenaRadius : float
│   └── ArenaPosition : Vector2
│
├── Log : LogAPI                  (Historical events)
│
├── Distance() : Vector2          (Utility: displacement vector)
├── DistanceNormalized() : float  (Utility: distance as 0-1 ratio)
├── Angle() : float               (Utility: angle to target)
└── Simulate() : (Vector2, float) (Utility: predict future position)
```

### Reading Robot State

**Your Robot:**
```csharp
public override void OnBotUpdate()
{
    // Position and rotation
    Vector2 myPos = api.MyRobot.Position;
    float myRotation = api.MyRobot.Rotation;  // 0-360 degrees
    
    // Velocity and movement
    Vector2 myVelocity = api.MyRobot.LinearVelocity;
    float myAngularVelocity = api.MyRobot.AngularVelocity;
    
    // Movement capabilities
    float moveSpeed = api.MyRobot.MoveSpeed;      // units/second
    float dashSpeed = api.MyRobot.DashSpeed;      // units/second
    float rotateSpeed = api.MyRobot.RotateSpeed;  // degrees/second
    
    // Skill state
    bool canDash = !api.MyRobot.IsDashOnCooldown;
    bool isDashing = api.MyRobot.IsDashActive;
    bool canAttack = api.MyRobot.Skill.IsActive;
}
```

**Enemy Robot:**
```csharp
public override void OnBotUpdate()
{
    Vector2 enemyPos = api.EnemyRobot.Position;
    float enemyRotation = api.EnemyRobot.Rotation;
    
    // Check if enemy is using their skill
    bool enemySkillActive = api.EnemyRobot.Skill.IsActive;
    
    // Check if enemy is dashing
    bool enemyDashing = api.EnemyRobot.IsDashActive;
}
```

### Distance & Angle Calculations

**Distance vector (displacement):**
```csharp
Vector2 displacement = api.Distance();
// Returns: enemyPos - myPos

// Example: Enemy is 50 units away at 45° northeast
Vector2 displacement = api.Distance();
// displacement = (35.4, 35.4)  ← components in x,y
```

**Normalized distance (0 to 1 scale):**
```csharp
float distanceRatio = api.DistanceNormalized();
// Returns: actual_distance / (2 * arena_radius)
// 0.0 = very close, 1.0 = far edge, 2.0 = outside arena

if (distanceRatio < 0.3f)
    Debug.Log("🔴 Enemy very close!");
else if (distanceRatio < 0.7f)
    Debug.Log("🟡 Enemy at medium range");
else
    Debug.Log("🟢 Enemy far away");
```

**Angle to enemy (signed):**
```csharp
float angleRaw = api.Angle(normalized: false);
// Returns: -180 to +180 degrees
// Negative = enemy to left
// Positive = enemy to right
// 0 = enemy directly ahead

// Normalized angle (cosine):
float angleNorm = api.Angle(normalized: true);
// Returns: -1.0 to +1.0
// -1.0 = enemy behind
// 0.0 = enemy to side
// +1.0 = enemy directly ahead
// Good for neural network input (bounded)

if (angleRaw < -90f)
    Debug.Log("Enemy far behind and to the left");
else if (angleRaw < -45f)
    Debug.Log("Enemy behind and to the left");
else if (angleRaw < 45f)
    Debug.Log("Enemy roughly ahead");
```

**Example: Complete state extraction**
```csharp
public override void OnBotUpdate()
{
    // Relative geometry
    Vector2 toEnemy = api.Distance();
    float distance = toEnemy.magnitude;
    float angle = api.Angle();
    
    // Own state
    Vector2 myPos = api.MyRobot.Position;
    Vector2 myVel = api.MyRobot.LinearVelocity;
    float mySpeed = myVel.magnitude;
    
    // Battle info
    float timeLeft = api.BattleInfo.TimeLeft;
    bool amIWinning = api.BattleInfo.LeftWinCount > api.BattleInfo.RightWinCount;
    
    // Example decision logic
    if (distance < 20f && Mathf.Abs(angle) < 30f && api.MyRobot.IsDashActive == false)
    {
        // Enemy close + I'm facing them + dash available
        Enqueue(new DashAction(InputType.Script));
    }
}
```

### Physics Simulation

**Predict future position:**
```csharp
public override void OnBotUpdate()
{
    var actions = new List<ISumoAction>
    {
        new AccelerateAction(InputType.Script, 0.1f),
        new TurnAction(InputType.Script, ActionType.TurnRight, 0.1f),
    };
    
    // What will my position be after these actions?
    var (predictedPos, predictedRot) = api.Simulate(actions, isEnemy: false);
    
    // Is the predicted position out of bounds?
    float distFromCenter = Vector2.Distance(predictedPos, api.BattleInfo.ArenaPosition);
    if (distFromCenter > api.BattleInfo.ArenaRadius)
    {
        Debug.Log("❌ This sequence would push me out!");
        // Don't execute, choose different action
    }
    else
    {
        Debug.Log("✅ Safe to execute");
        foreach (var action in actions)
            Enqueue(action);
    }
    
    Submit();
}
```

### Battle Information

```csharp
public override void OnBotUpdate()
{
    // Time info
    float timeRemaining = api.BattleInfo.TimeLeft;
    float totalDuration = api.BattleInfo.Duration;
    float progress = 1f - (timeRemaining / totalDuration);
    
    // Scoring
    int myWins = api.BattleInfo.LeftWinCount;
    int enemyWins = api.BattleInfo.RightWinCount;
    int roundsNeeded = api.BattleInfo.BestOf;
    
    // Current phase
    BattleState state = api.BattleInfo.CurrentState;
    
    // Arena geometry
    Vector2 arenaCenter = api.BattleInfo.ArenaPosition;
    float arenaRadius = api.BattleInfo.ArenaRadius;
    
    // Example: Adjust strategy if losing
    if (progress > 0.8f && myWins < enemyWins)
    {
        Debug.Log("⚠️  Late game and losing - play aggressively!");
        // Switch to risky/aggressive tactics
    }
}
```

---

## Part 3: Actions - Your Actuators

### What are Actions?

Actions are **commands** you send to control your robot. They translate your decisions into game movements.

### Action Types

```
ISumoAction
├── AccelerateAction     (Move forward at moveSpeed)
├── DashAction           (Quick burst forward at dashSpeed)
├── TurnAction           (Rotate left or right)
│   ├── TurnLeft
│   └── TurnRight
└── SkillAction          (Use equipped skill - Stone or Boost)
    ├── SkillStone       (Stun zone)
    └── SkillBoost       (Speed multiplier)
```

### Creating and Enqueueing Actions

**Pattern: Enqueue → Submit**
```csharp
public override void OnBotUpdate()
{
    // Method 1: Create and enqueue in one line
    Enqueue(new AccelerateAction(InputType.Script, duration: 0.1f));
    
    // Method 2: Create, store, enqueue later
    var turnAction = new TurnAction(InputType.Script, ActionType.TurnLeft, duration: 0.05f);
    Enqueue(turnAction);
    
    // Multiple enqueues per frame are OK
    Enqueue(new AccelerateAction(InputType.Script, duration: 0.15f));
    Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, duration: 0.05f));

    // MUST submit once at the end
    Submit();
}
```

### Action Details

#### AccelerateAction
**Purpose:** Move forward in your current facing direction.

```csharp
public void Accelerate(float duration)
{
    Enqueue(new AccelerateAction(
        inputType: InputType.Script,  // "Script" = automated, not player input
        duration: duration             // How long to accelerate (seconds)
    ));
    Submit();
}

// Example: Accelerate for 0.5 seconds
Accelerate(0.5f);
// Effect: Bot moves forward at MyRobot.MoveSpeed for 0.5 seconds
```

**Key Points:**
- Only moves in direction you're currently facing
- Use `TurnAction` first to face the right direction
- Movement stops after duration OR if another action overrides it

#### DashAction
**Purpose:** Burst forward quickly (5-10x faster than normal movement).

```csharp
public void Dash()
{
    // Dash has fixed duration (no parameter)
    Enqueue(new DashAction(InputType.Script));
    Submit();
}

// Example: Check if dash is available first
if (!api.MyRobot.IsDashOnCooldown)
{
    Dash();
}
```

**Key Points:**
- Fixed duration (~0.5-1s depending on game settings)
- Has cooldown timer (can't dash again immediately)
- Much faster than acceleration

#### TurnAction
**Purpose:** Rotate left or right.

```csharp
public void TurnLeft(float duration)
{
    Enqueue(new TurnAction(
        inputType: InputType.Script,
        direction: ActionType.TurnLeft,  // or TurnRight
        duration: duration
    ));
    Submit();
}

// Example: Turn left for 0.2 seconds
TurnLeft(0.2f);
// Effect: Rotates at RotateSpeed for 0.2 seconds
```

**Key Points:**
- Rotation speed: `api.MyRobot.RotateSpeed`
- Can combine with movement (turn + accelerate simultaneously)

#### SkillAction
**Purpose:** Activate equipped skill (Stone or Boost).

```csharp
public void UseSkill()
{
    // Skill type determined by bot's DefaultSkillType
    Enqueue(new SkillAction(InputType.Script));
    Submit();
}

// Check skill readiness first
if (api.MyRobot.Skill.IsActive && !api.MyRobot.Skill.IsSkillOnCooldown)
{
    UseSkill();
}
```

**Skill Types:**
- **Stone**: Creates a stun zone, immobilizes nearby robots
- **Boost**: Increases move/dash speeds temporarily

### Queue Management

**Multiple actions in sequence:**
```csharp
public override void OnBotUpdate()
{
    // Queue 1: Turn towards enemy
    Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 0.1f));
    
    // Queue 2: After turning, move forward
    Enqueue(new AccelerateAction(InputType.Script, 0.2f));
    
    // Execute all queued actions
    Submit();
}
// Result: Turn left for 0.1s, then accelerate for 0.2s
```

**Clear queue if needed:**
```csharp
public override void OnBotUpdate()
{
    if (api.EnemyRobot.Skill.IsActive)
    {
        // Enemy using skill - abort previous plan
        ClearCommands();  // Discard all queued actions
        
        // New emergency response
        Enqueue(new DashAction(InputType.Script));
        Submit();
    }
}
```

### Complete Action Example

```csharp
public override void OnBotUpdate()
{
    float angleToEnemy = api.Angle();
    float distanceToEnemy = api.DistanceNormalized();
    bool canDash = !api.MyRobot.IsDashOnCooldown;
    
    // Decision tree: What should I do?
    
    if (distanceToEnemy > 0.8f)
    {
        // Enemy far away: chase them
        Debug.Log("🏃 Chasing enemy");
        
        // First: turn to face
        Enqueue(new TurnAction(InputType.Script, 
            angleToEnemy > 0 ? ActionType.TurnRight : ActionType.TurnLeft, 
            duration: 0.1f));
        
        // Then: accelerate
        Enqueue(new AccelerateAction(InputType.Script, duration: 0.2f));
    }
    else if (distanceToEnemy < 0.2f && canDash)
    {
        // Enemy close & dash ready: use skill to win
        Debug.Log("⚔️  Close combat - using skill!");
        Enqueue(new SkillAction(InputType.Script));
    }
    else
    {
        // Medium range: circle them
        Debug.Log("🔄 Circling enemy");
        Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 0.15f));
    }
    
    // CRITICAL: Always submit
    Submit();
}
```

---

## Part 4: Logging - Your Black Box Recorder

### What is Logging?

Logging is the **historical eventing system** that records what happened during a match. Two main purposes:

1. **Debugging**: View action history to understand bot behavior
2. **Training Data**: Export logs to train machine learning models

### Types of Logs

```
Game Log
└── GameLog (complete match data)
    └── RoundLog (per-round data)
        ├── PlayerEvents (list of events)
        │   ├── EventLog (single action/collision)
        │   │   ├── Type (Accelerate, Dash, Skill, Collision)
        │   │   ├── Actor (Left or Right bot)
        │   │   ├── Timestamp
        │   │   └── Details (JSON)
        │   └── ...
        └── StateSnapshots (frame-by-frame game state)
```

### Reading Logs During Gameplay

**Get recent events:**
```csharp
public override void OnBotUpdate()
{
    // Last 10 events from current round
    var recentEvents = api.Log.GetLastEvents(count: 10);
    
    foreach (var evt in recentEvents)
    {
        Debug.Log($"Event: {evt.Type} by {evt.Actor} at {evt.Timestamp:F2}s");
    }
}
```

**Filter by side:**
```csharp
// Only my bot's actions (assuming I'm Left side)
var myActions = api.Log.GetLastEvents(
    count: 20,
    side: PlayerSide.Left
);
```

**Get by category:**
```csharp
// Only collision events
var collisions = api.Log.GetLastEvents(
    category: EventCategory.Collision
);

// Only movement events
var movements = api.Log.GetLastEvents(
    category: EventCategory.Movement
);
```

**Check event history for patterns:**
```csharp
public override void OnBotUpdate()
{
    // How many times has enemy collided in last 5 seconds?
    var recentCollisions = api.Log.GetLastEvents(
        count: 100,
        category: EventCategory.Collision,
        side: PlayerSide.Right  // Enemy
    );
    
    if (recentCollisions.Count > 5)
    {
        Debug.Log("⚠️  Enemy colliding repeatedly - probably panicking!");
        // Take advantage: aggressive strategy
    }
}
```

### Writing Logs (From Your Bot)

**Access the Logger:**
```csharp
using SumoManager;

public override void OnBotUpdate()
{
    // Log at different severity levels
    Logger.Debug("Detailed info for debugging");
    Logger.Info("Important milestone reached");
    Logger.Warn("Something unexpected but recoverable");
    Logger.Error("Something went wrong");
}
```

**Log decision reasoning:**
```csharp
public override void OnBotUpdate()
{
    float angleToEnemy = api.Angle();
    float distance = api.DistanceNormalized();
    
    if (distance < 0.3f && angleToEnemy < 30f)
    {
        Logger.Info($"Decision: DASH (angle={angleToEnemy:F1}°, dist={distance:F2})");
        Enqueue(new DashAction(InputType.Script));
    }
    else
    {
        Logger.Debug($"Decision: ACCELERATE (angle={angleToEnemy:F1}°, dist={distance:F2})");
        Enqueue(new AccelerateAction(InputType.Script, 0.1f));
    }
    
    Submit();
}

// Output:
// [INFO]    Decision: DASH (angle=12.5°, dist=0.28)
// [DEBUG]   Decision: ACCELERATE (angle=45.2°, dist=0.65)
```

**Log training data:**
```csharp
public List<(Vector2 state, string action)> trainingBuffer = new();

public override void OnBotUpdate()
{
    // Capture state-action pair
    string state = $"angle={api.Angle():F2},dist={api.DistanceNormalized():F2}";
    string action = "Accelerate";
    
    trainingBuffer.Add((Vector2.zero, state));
    
    Enqueue(new AccelerateAction(InputType.Script, 0.1f));
    Submit();
}

public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    if (state == BattleState.Battle_End)
    {
        // Export training data when battle ends
        string json = JsonConvert.SerializeObject(trainingBuffer);
        System.IO.File.WriteAllText("training_data.json", json);
        Logger.Info($"📊 Saved {trainingBuffer.Count} training examples");
    }
}
```

---

## Complete Integration Example

### Step 1: Create Your Bot Class

```csharp
using System.Collections.Generic;
using SumoBot;
using SumoCore;
using SumoManager;
using UnityEngine;

public class MyCustomBot : Bot
{
    // ===== PROPERTIES =====
    public override string ID => "Bot_Custom_v1";
    public override SkillType DefaultSkillType => SkillType.Stone;
    public override bool UseAsync => false;
    
    // ===== STATE =====
    private SumoAPI api;
    private List<string> decisionLog = new();
    
    // ===== INITIALIZATION =====
    public override void OnBotInit(SumoAPI botAPI)
    {
        api = botAPI;
        Logger.Info($"✅ Bot initialized at {api.MyRobot.Position}");
    }
    
    // ===== MAIN DECISION LOOP =====
    public override void OnBotUpdate()
    {
        if (api.BattleInfo.CurrentState != BattleState.Battle_Ongoing)
            return;
        
        // Extract state
        float angleToEnemy = api.Angle();
        float distance = api.DistanceNormalized();
        Vector2 myPos = api.MyRobot.Position;
        Vector2 enemyPos = api.EnemyRobot.Position;
        
        // Log analysis
        string decision = "";
        
        // Decision logic
        if (distance < 0.2f)
        {
            // Close: use skill
            decision = "SKILL";
            Enqueue(new SkillAction(InputType.Script));
        }
        else if (distance < 0.4f && Mathf.Abs(angleToEnemy) < 45f)
        {
            // Medium + facing: accelerate
            decision = "ACCELERATE";
            Enqueue(new AccelerateAction(InputType.Script, 0.15f));
        }
        else if (Mathf.Abs(angleToEnemy) > 90f)
        {
            // Not facing: turn
            decision = angleToEnemy > 0 ? "TURN_RIGHT" : "TURN_LEFT";
            var turnDir = angleToEnemy > 0 ? ActionType.TurnRight : ActionType.TurnLeft;
            Enqueue(new TurnAction(InputType.Script, turnDir, 0.1f));
        }
        else
        {
            // Default: move forward
            decision = "MOVE_DEFAULT";
            Enqueue(new AccelerateAction(InputType.Script, 0.1f));
        }
        
        Logger.Debug($"Decision: {decision} (angle={angleToEnemy:F1}°, dist={distance:F2})");
        decisionLog.Add(decision);
        
        // CRITICAL: Submit actions
        Submit();
    }
    
    // ===== EVENT HANDLERS =====
    public override void OnBotCollision(BounceEvent bounceEvent)
    {
        Logger.Warn($"⚠️  Collision detected!");
    }
    
    public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
    {
        switch (state)
        {
            case BattleState.Preparing:
                Logger.Info("📋 Battle preparing");
                break;
            case BattleState.Battle_Ongoing:
                Logger.Info("⚔️  Battle started");
                break;
            case BattleState.Battle_End:
                Logger.Info($"🏆 Battle ended: {winner?.Side} won");
                Logger.Info($"📊 Made {decisionLog.Count} decisions");
                break;
        }
    }
}
```

### Step 2: Register Your Bot

```csharp
// In Unity Editor:
// 1. Right-click in Assets
// 2. Create > Sumobot > MyCustomBot
// 3. Asset created: select in battle settings
```

### Step 3: Debug Output

```
[DEBUG] Decision: MOVE_DEFAULT (angle=45.2°, dist=0.65)
[DEBUG] Decision: TURN_RIGHT (angle=75.1°, dist=0.63)
[DEBUG] Decision: ACCELERATE (angle=8.5°, dist=0.58)
[DEBUG] Decision: ACCELERATE (angle=-12.3°, dist=0.42)
[WARN] ⚠️  Collision detected!
[DEBUG] Decision: SKILL (angle=-5.2°, dist=0.18)
[INFO] 🏆 Battle ended: Left won
[INFO] 📊 Made 47 decisions
```

---

## Best Practices & Common Patterns

### Pattern 1: Async Decision Making (ML Inference)

```csharp
public class MLBot : Bot
{
    public override bool UseAsync => true;  // Enable async mode
    
    private Task<string> inferenceTask;
    private SumoAPI api;
    
    public override void OnBotInit(SumoAPI botAPI)
    {
        api = botAPI;
        inferenceTask = Task.FromResult("");
    }
    
    public override void OnBotUpdate()
    {
        // If previous inference finished: use result
        if (inferenceTask.IsCompleted)
        {
            string actionName = inferenceTask.Result;
            Enqueue(GetActionFromName(actionName));
            
            // Start new inference
            inferenceTask = InferActionAsync();
        }
        
        // If inference still running: wait (don't submit)
        // Submit will be called next frame when ready
        
        Submit();  // Enqueues completed action or nothing if still waiting
    }
    
    private async Task<string> InferActionAsync()
    {
        // Call HTTP API, doesn't block game frame
        var response = await SendHTTPRequest(api.GenerateState());
        return response.action;
    }
}
```

### Pattern 2: Lookahead / Prediction

```csharp
public override void OnBotUpdate()
{
    // Try possible actions, see which leads to better position
    var bestAction = BestOf(
        new AccelerateAction(InputType.Script, 0.1f),
        new TurnAction(InputType.Script, ActionType.TurnLeft, 0.1f),
        new TurnAction(InputType.Script, ActionType.TurnRight, 0.1f)
    );
    
    Enqueue(bestAction);
    Submit();
}

private ISumoAction BestOf(params ISumoAction[] actions)
{
    float bestScore = float.MinValue;
    ISumoAction bestAction = actions[0];
    
    foreach (var action in actions)
    {
        var (predictedPos, predictedRot) = api.Simulate(
            new List<ISumoAction> { action }
        );
        
        float scoreForThisAction = EvaluatePosition(predictedPos, predictedRot);
        
        if (scoreForThisAction > bestScore)
        {
            bestScore = scoreForThisAction;
            bestAction = action;
        }
    }
    
    return bestAction;
}

private float EvaluatePosition(Vector2 pos, float rot)
{
    // How good is this position?
    // Lower distance to enemy = higher score
    float distToEnemy = Vector2.Distance(pos, api.EnemyRobot.Position);
    return 1f / distToEnemy;  // Closer = higher score
}
```

### Pattern 3: State Machine

```csharp
public enum BotState { Idle, Chasing, Attacking, Retreating }

public class StatefulBot : Bot
{
    private BotState state = BotState.Idle;
    private float stateTimer = 0;
    
    public override void OnBotUpdate()
    {
        stateTimer -= Time.deltaTime;
        
        // Decide next state
        if (state == BotState.Idle)
        {
            if (api.DistanceNormalized() < 0.5f)
                state = BotState.Chasing;
        }
        else if (state == BotState.Chasing)
        {
            if (api.DistanceNormalized() < 0.15f)
                state = BotState.Attacking;
            else if (stateTimer < 0)
                state = BotState.Retreating;
        }
        // ... etc
        
        // Execute state behavior
        ExecuteState(state);
        Submit();
    }
    
    private void ExecuteState(BotState state)
    {
        switch (state)
        {
            case BotState.Chasing:
                Enqueue(new AccelerateAction(InputType.Script, 0.1f));
                break;
            case BotState.Attacking:
                Enqueue(new SkillAction(InputType.Script));
                break;
            case BotState.Retreating:
                Enqueue(new DashAction(InputType.Script));
                break;
        }
    }
}
```

---

## Summary Table

| Component | Purpose | When to Use |
|-----------|---------|-------------|
| `OnBotInit` | Setup & initialization | Once at start, load models |
| `OnBotUpdate` | Main decision loop | Every frame, make decisions |
| `OnBotCollision` | React to impacts | Optional, special behaviors |
| `OnBattleStateChanged` | Adapt to phases | Phase transitions |
| `SumoAPI.MyRobot` | Read your state | Every update |
| `SumoAPI.EnemyRobot` | Read enemy state | Every update |
| `SumoAPI.BattleInfo` | Read match data | Every update |
| `AccelerateAction` | Move forward | Basic movement |
| `DashAction` | Quick burst | Offensive/defensive |
| `TurnAction` | Rotate | Change facing |
| `SkillAction` | Use ability | Strategic moments |
| `Logger` | Record events | Debug & training data |
| `api.Simulate` | Predict outcome | Lookahead planning |

---

## Next Steps

Now that you understand the core concepts:  
1. **Read the individual bot documentations** to see how each paradigm applies these concepts. 
2. **Implement your own bot** using one of the approaches (rule-based, search, neural network, reinforcement learning, language model, etc.).
3. **Export logs** and use them as training data for machine learning models.
4. **Iterate**: Improve your bot by analyzing what decisions led to wins vs. losses. 

