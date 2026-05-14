# SumoBot Player API Documentation

## Table of Contents

1. [Introduction](#introduction)
2. [Quick Start](#quick-start)
3. [Core Components](#core-components)
   - [Bot Base Class](#bot-base-class)
   - [SumoAPI](#sumoapi)
   - [Actions System](#actions-system)
   - [Logging System](#logging-system)
4. [Bot Implementation Guide](#bot-implementation-guide)
   - [Required Properties](#required-properties)
   - [Lifecycle Methods](#lifecycle-methods)
   - [Decision Making](#decision-making)
5. [SumoAPI Reference](#sumoapi-reference)
   - [Battle Information](#battle-information)
   - [Robot State](#robot-state)
   - [Utility Functions](#utility-functions)
   - [Logging API](#logging-api)
6. [Actions Reference](#actions-reference)
   - [Movement Actions](#movement-actions)
   - [Skill Actions](#skill-actions)
   - [Action Queue Management](#action-queue-management)
7. [Advanced Techniques](#advanced-techniques)
   - [Physics Simulation](#physics-simulation)
   - [State Prediction](#state-prediction)
   - [Pattern Recognition](#pattern-recognition)
8. [Example Bots](#example-bots)
   - [Simple Reactive Bot](#simple-reactive-bot)
   - [Neural Network Bot](#neural-network-bot)
   - [State Machine Bot](#state-machine-bot)
9. [Best Practices](#best-practices)
10. [Debugging Tips](#debugging-tips)

---

## Introduction

Welcome to the SumoBot Framework! This guide will help you create your own AI bot to compete in sumo battles. Think of your bot as an autonomous vehicle driver that needs to:
- **Observe** the game state through sensors (SumoAPI)
- **Decide** what action to take (your algorithm)
- **Act** by executing movements and skills (Actions)
- **Learn** from the results (Logging)

### Architecture Overview

```
┌─────────────────────────────────────┐
│        Your Bot Implementation      │
│         (Decision Algorithm)        │
├─────────────────────────────────────┤
│  OnBotInit()      ← Setup           │
│  OnBotUpdate()    ← Decisions       │
│  OnBotCollision() ← Events          │
│  OnBattleStateChanged() ← Status    │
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

## Quick Start

### Minimal Bot Implementation

```csharp
using SumoBot;
using SumoCore;
using SumoInput;
using UnityEngine;

public class MyFirstBot : Bot
{
    public override string ID => "MyBot_v1";
    public override SkillType DefaultSkillType => SkillType.Boost;

    private SumoAPI api;

    public override void OnBotInit(SumoAPI botAPI)
    {
        api = botAPI;
        Logger.Info($"Bot initialized at {api.MyRobot.Position}");
    }

    public override void OnBotUpdate()
    {
        // Simple aggressive strategy
        float angle = api.Angle();

        if (Mathf.Abs(angle) < 30f)
        {
            // Enemy ahead - charge!
            Enqueue(new AccelerateAction(InputType.Script, 0.2f));
        }
        else
        {
            // Turn towards enemy
            var turnDir = angle > 0 ? ActionType.TurnRight : ActionType.TurnLeft;
            Enqueue(new TurnAction(InputType.Script, turnDir, 0.1f));
        }

        Submit(); // CRITICAL: Always submit actions
    }
}
```

---

## Core Components

### Bot Base Class

The `Bot` class is your entry point. All bots must inherit from this abstract class.

```csharp
public abstract class Bot
{
    // Required Properties
    public abstract string ID { get; }
    public virtual SkillType DefaultSkillType { get; }

    // Lifecycle Methods
    public abstract void OnBotInit(SumoAPI botAPI);
    public abstract void OnBotUpdate();
    public virtual void OnBotCollision(BounceEvent bounceEvent) { }
    public virtual void OnBattleStateChanged(BattleState state, BattleWinner? winner) { }

    // Action Management
    protected void Enqueue(ISumoAction action);
    protected void Submit();
    protected void ClearCommands();
}
```

### SumoAPI

Your window into the game world. Provides read-only access to all game state.

```csharp
public class SumoAPI
{
    public BattleInfoAPI BattleInfo { get; }    // Match metadata
    public SumoBotAPI MyRobot { get; }          // Your robot's state
    public SumoBotAPI EnemyRobot { get; }       // Enemy robot's state
    public LogAPI Log { get; }                  // Historical events

    // Utility Methods
    public Vector2 Distance(...);               // Displacement vector
    public float DistanceNormalized(...);       // Distance ratio (0-1)
    public float Angle(...);                    // Angle to target
    public (Vector2, float) Simulate(...);      // Physics prediction
    public bool CanExecute(ISumoAction);        // Action validation
}
```

---

## Bot Implementation Guide

### Required Properties

#### ID Property
```csharp
public override string ID => "MyBot_v1";
```
Unique identifier for your bot. Used in logs and UI.

#### DefaultSkillType Property
```csharp
public override SkillType DefaultSkillType => SkillType.Boost;
```
Options:
- `SkillType.None` - No skill
- `SkillType.Stone` - Creates stun zone
- `SkillType.Boost` - Speed multiplier

### Lifecycle Methods

#### OnBotInit(SumoAPI botAPI)

Called once when bot spawns. Use for initialization.

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;

    // Load resources
    neuralNetwork = LoadModel("model.bin");

    // Initialize state
    stateHistory = new Queue<GameState>();

    // Setup logging
    Logger.Info($"Bot {ID} initialized");
}
```

#### OnBotUpdate()

Main decision loop. Called every ~100ms during battle.

```csharp
public override void OnBotUpdate()
{
    // 1. Read game state
    var state = ExtractState();

    // 2. Make decision
    var action = DecideAction(state);

    // 3. Queue action
    Enqueue(action);

    // 4. Submit queue (REQUIRED!)
    Submit();
}
```

**Important Rules:**
- Must call `Submit()` exactly once per update
- Can call `Enqueue()` multiple times
- Actions execute in order queued

#### OnBotCollision(BounceEvent)

React to collisions.

```csharp
public override void OnBotCollision(BounceEvent bounceEvent)
{
    if (bounceEvent.MyInfo.IsActor)
    {
        Logger.Info("I hit the enemy!");
    }
    else
    {
        Logger.Info("Enemy hit me!");
        // Defensive reaction
        if (!api.MyRobot.IsDashOnCooldown)
        {
            ClearCommands();
            Enqueue(new DashAction(InputType.Script));
        }
    }
}
```

#### OnBattleStateChanged(BattleState, BattleWinner?)

Track battle phases.

```csharp
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    switch (state)
    {
        case BattleState.Battle_Preparing:
            Logger.Info("Preparing for battle");
            break;

        case BattleState.Battle_Ongoing:
            Logger.Info("Battle started!");
            battleActive = true;
            break;

        case BattleState.Battle_End:
            Logger.Info($"Battle ended. Winner: {winner?.Side}");
            SaveLearningData();
            break;
    }
}
```

---

## SumoAPI Reference

### Battle Information

Access match metadata through `api.BattleInfo`:

```csharp
// Timing
float timeLeft = api.BattleInfo.TimeLeft;           // Seconds remaining
float duration = api.BattleInfo.Duration;           // Total round time
float actionInterval = api.BattleInfo.ActionInterval; // Update frequency

// Score
int leftWins = api.BattleInfo.LeftWinCount;
int rightWins = api.BattleInfo.RightWinCount;
int bestOf = api.BattleInfo.BestOf;                 // Rounds to win

// Arena
Vector2 arenaCenter = api.BattleInfo.ArenaPosition;
float arenaRadius = api.BattleInfo.ArenaRadius;

// State
BattleState state = api.BattleInfo.CurrentState;
BattleWinner? winner = api.BattleInfo.GetBattleWinner();
```

### Robot State

Access robot properties through `api.MyRobot` and `api.EnemyRobot`:

```csharp
// Position & Movement
Vector2 position = api.MyRobot.Position;
float rotation = api.MyRobot.Rotation;              // Degrees
Vector2 velocity = api.MyRobot.LinearVelocity;
float angularVelocity = api.MyRobot.AngularVelocity;

// Capabilities
float moveSpeed = api.MyRobot.MoveSpeed;            // Units/second
float dashSpeed = api.MyRobot.DashSpeed;
float rotateSpeed = api.MyRobot.RotateSpeed;        // Degrees/second

// Dash State
bool dashReady = !api.MyRobot.IsDashOnCooldown;
bool isDashing = api.MyRobot.IsDashActive;
float dashDuration = api.MyRobot.DashDuration;
float dashCooldown = api.MyRobot.DashCooldown;

// Skill State
SumoSkillAPI skill = api.MyRobot.Skill;
bool skillReady = skill.IsActive && !skill.IsSkillOnCooldown;
float skillCooldown = skill.Cooldown;
float boostMultiplier = skill.BoostMultiplier;

// Status
bool isOutOfBounds = api.MyRobot.IsOutFromArena;
bool movementLocked = api.MyRobot.IsMovementDisabled;

// Active Actions (what's currently executing)
Dictionary<ActionType, float> activeActions = api.MyRobot.ActiveActions;
```

### Utility Functions

#### Distance Calculation

```csharp
// Displacement vector (enemy - me)
Vector2 toEnemy = api.Distance();
float distance = toEnemy.magnitude;

// Custom positions
Vector2 toArena = api.Distance(
    oriPos: api.MyRobot.Position,
    targetPos: api.BattleInfo.ArenaPosition
);

// Normalized distance (0 = touching, 1 = far)
float distRatio = api.DistanceNormalized();
```

#### Angle Calculation

```csharp
// Signed angle to enemy (-180 to +180)
float angleToEnemy = api.Angle(normalized: false);
// Negative = enemy to left
// Positive = enemy to right
// 0 = enemy directly ahead

// Normalized angle (cosine, -1 to +1)
float angleNorm = api.Angle(normalized: true);
// -1.0 = enemy behind
//  0.0 = enemy to side
// +1.0 = enemy ahead

// Custom target
float angleToArena = api.Angle(
    oriPos: api.MyRobot.Position,
    oriRot: api.MyRobot.Rotation,
    targetPos: api.BattleInfo.ArenaPosition
);
```

#### Physics Simulation

Predict future position after actions:

```csharp
var actions = new List<ISumoAction>
{
    new TurnAction(InputType.Script, ActionType.TurnRight, 0.1f),
    new AccelerateAction(InputType.Script, 0.2f)
};

// Simulate my robot
var (futurePos, futureRot) = api.Simulate(actions, isEnemy: false);

// Check if safe
float distFromCenter = Vector2.Distance(futurePos, api.BattleInfo.ArenaPosition);
bool wouldFallOff = distFromCenter > api.BattleInfo.ArenaRadius;
```

#### Action Validation

```csharp
var dashAction = new DashAction(InputType.Script);
if (api.CanExecute(dashAction))
{
    Enqueue(dashAction);
}

var skillAction = new SkillAction(InputType.Script, ActionType.SkillBoost);
if (api.CanExecute(skillAction))
{
    Enqueue(skillAction);
}
```

### Logging API

Access match history through `api.Log`:

```csharp
// Get recent events
var recentEvents = api.Log.GetLastEvents(
    count: 10,
    side: PlayerSide.Left,
    category: EventCategory.Action
);

// Get current round events
var currentRound = api.Log.GetCurrentRound();
var allEvents = currentRound?.PlayerEvents;

// Filter by time
var eventsInRange = api.Log.GetEventsInTimeRange(
    start: 0f,
    end: 5f,
    gameIndex: 0,
    roundIndex: 0
);

// Get player statistics
var myStats = api.Log.GetPlayerStats(PlayerSide.Left);
int actionCount = myStats.ActionTaken;
int winCount = myStats.WinPerGame;
```

---

## Actions Reference

### Movement Actions

#### AccelerateAction

Move forward in current facing direction.

```csharp
// Move forward for 0.3 seconds
Enqueue(new AccelerateAction(
    inputType: InputType.Script,
    duration: 0.3f  // Seconds
));
```

Properties:
- Speed: `api.MyRobot.MoveSpeed`
- Can be boosted by skill
- Stops when duration expires

#### TurnAction

Rotate left or right.

```csharp
// Turn left for 0.1 seconds
Enqueue(new TurnAction(
    inputType: InputType.Script,
    direction: ActionType.TurnLeft,  // or TurnRight
    duration: 0.1f
));
```

Properties:
- Speed: `api.MyRobot.RotateSpeed` degrees/second
- Can combine with movement

#### DashAction

Quick burst forward.

```csharp
// Dash (fixed duration)
Enqueue(new DashAction(InputType.Script));
```

Properties:
- Speed: `api.MyRobot.DashSpeed` (5-10x normal)
- Duration: `api.MyRobot.DashDuration` (fixed)
- Cooldown: `api.MyRobot.DashCooldown`

### Skill Actions

```csharp
// Use equipped skill
Enqueue(new SkillAction(
    inputType: InputType.Script,
    type: ActionType.SkillBoost  // or SkillStone
));
```

Skill Types:
- **Stone**: Stuns nearby enemies, locks movement
- **Boost**: Multiplies move/dash speed

### Action Queue Management

#### Sequential Actions

```csharp
public override void OnBotUpdate()
{
    // Turn, then move
    Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 0.1f));
    Enqueue(new AccelerateAction(InputType.Script, 0.2f));
    Submit();
}
// Result: Turn for 0.1s, then accelerate for 0.2s
```

#### Clear Queue

```csharp
public override void OnBotUpdate()
{
    if (emergency)
    {
        ClearCommands();  // Discard queued actions
        Enqueue(new DashAction(InputType.Script));
        Submit();
    }
}
```

---

## Advanced Techniques

### Physics Simulation

#### Lookahead Planning

```csharp
ISumoAction SelectBestAction()
{
    var candidates = new[]
    {
        new AccelerateAction(InputType.Script, 0.1f),
        new TurnAction(InputType.Script, ActionType.TurnLeft, 0.1f),
        new TurnAction(InputType.Script, ActionType.TurnRight, 0.1f),
        new DashAction(InputType.Script)
    };

    float bestScore = float.MinValue;
    ISumoAction bestAction = null;

    foreach (var action in candidates)
    {
        var (futurePos, futureRot) = api.Simulate(
            new List<ISumoAction> { action }
        );

        float score = EvaluatePosition(futurePos, futureRot);
        if (score > bestScore)
        {
            bestScore = score;
            bestAction = action;
        }
    }

    return bestAction;
}

float EvaluatePosition(Vector2 pos, float rot)
{
    // Closer to enemy = better
    float enemyDist = Vector2.Distance(pos, api.EnemyRobot.Position);

    // Not falling off = better
    float arenaDist = Vector2.Distance(pos, api.BattleInfo.ArenaPosition);
    bool safe = arenaDist < api.BattleInfo.ArenaRadius * 0.9f;

    return safe ? (100f / enemyDist) : -1000f;
}
```

### State Prediction

#### Enemy Movement Prediction

```csharp
Vector2 PredictEnemyPosition(float timeAhead)
{
    Vector2 enemyPos = api.EnemyRobot.Position;
    Vector2 enemyVel = api.EnemyRobot.LinearVelocity;

    // Simple linear prediction
    return enemyPos + enemyVel * timeAhead;
}

public override void OnBotUpdate()
{
    // Aim where enemy will be
    Vector2 futureEnemyPos = PredictEnemyPosition(0.5f);
    float angleToFuture = api.Angle(targetPos: futureEnemyPos);

    // Turn towards predicted position
    if (angleToFuture > 5f)
        Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, 0.1f));
    else if (angleToFuture < -5f)
        Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 0.1f));
    else
        Enqueue(new AccelerateAction(InputType.Script, 0.2f));

    Submit();
}
```

### Pattern Recognition

#### Detect Enemy Patterns

```csharp
class PatternDetector
{
    private Queue<EventLog> enemyHistory = new Queue<EventLog>();
    private const int PATTERN_LENGTH = 10;

    public string DetectPattern(LogAPI log)
    {
        var recentActions = log.GetLastEvents(
            count: PATTERN_LENGTH,
            side: PlayerSide.Right,
            category: EventCategory.Action
        );

        // Count action types
        var actionCounts = recentActions
            .GroupBy(e => e.Type)
            .ToDictionary(g => g.Key, g => g.Count());

        // Classify behavior
        if (actionCounts.GetValueOrDefault("Dash", 0) > 3)
            return "Aggressive";
        if (actionCounts.GetValueOrDefault("Turn", 0) > 5)
            return "Evasive";
        if (actionCounts.GetValueOrDefault("Skill", 0) > 2)
            return "Skill-Heavy";

        return "Balanced";
    }
}
```

---

## Example Bots

### Simple Reactive Bot

```csharp
public class SimpleBot : Bot
{
    public override string ID => "Simple_v1";
    public override SkillType DefaultSkillType => SkillType.Boost;

    private SumoAPI api;

    public override void OnBotInit(SumoAPI botAPI)
    {
        api = botAPI;
    }

    public override void OnBotUpdate()
    {
        float angle = api.Angle();
        float distance = api.DistanceNormalized();

        // State machine
        if (distance < 0.2f && !api.MyRobot.IsDashOnCooldown)
        {
            // Close range: dash attack
            Enqueue(new DashAction(InputType.Script));
        }
        else if (Mathf.Abs(angle) > 45f)
        {
            // Not facing: turn
            var dir = angle > 0 ? ActionType.TurnRight : ActionType.TurnLeft;
            Enqueue(new TurnAction(InputType.Script, dir, 0.1f));
        }
        else
        {
            // Facing: charge
            Enqueue(new AccelerateAction(InputType.Script, 0.2f));
        }

        Submit();
    }
}
```

### Neural Network Bot

```csharp
public class NeuralBot : Bot
{
    public override string ID => "Neural_v1";
    public override SkillType DefaultSkillType => SkillType.Stone;

    private SumoAPI api;
    private NeuralNetwork network;

    public override void OnBotInit(SumoAPI botAPI)
    {
        api = botAPI;
        network = NeuralNetwork.Load("Assets/Models/bot_model.nn");
    }

    public override void OnBotUpdate()
    {
        // Extract features
        float[] inputs = new float[]
        {
            api.MyRobot.Position.x / 100f,
            api.MyRobot.Position.y / 100f,
            api.Angle(normalized: true),
            api.DistanceNormalized(),
            api.MyRobot.LinearVelocity.magnitude / 10f,
            api.EnemyRobot.LinearVelocity.magnitude / 10f,
            api.MyRobot.IsDashOnCooldown ? 0f : 1f,
            api.MyRobot.Skill.IsSkillOnCooldown ? 0f : 1f
        };

        // Get network output
        float[] outputs = network.Forward(inputs);
        int actionIndex = GetMaxIndex(outputs);

        // Execute action
        switch (actionIndex)
        {
            case 0:
                Enqueue(new AccelerateAction(InputType.Script, 0.1f));
                break;
            case 1:
                Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 0.1f));
                break;
            case 2:
                Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, 0.1f));
                break;
            case 3:
                if (!api.MyRobot.IsDashOnCooldown)
                    Enqueue(new DashAction(InputType.Script));
                break;
            case 4:
                if (api.CanExecute(new SkillAction(InputType.Script)))
                    Enqueue(new SkillAction(InputType.Script));
                break;
        }

        Submit();
    }

    private int GetMaxIndex(float[] array)
    {
        int maxIndex = 0;
        for (int i = 1; i < array.Length; i++)
            if (array[i] > array[maxIndex])
                maxIndex = i;
        return maxIndex;
    }
}
```

### State Machine Bot

```csharp
public class StateMachineBot : Bot
{
    public override string ID => "FSM_v1";
    public override SkillType DefaultSkillType => SkillType.Boost;

    private enum BotState
    {
        Searching,
        Approaching,
        Attacking,
        Retreating
    }

    private SumoAPI api;
    private BotState currentState = BotState.Searching;
    private float stateTimer = 0f;

    public override void OnBotInit(SumoAPI botAPI)
    {
        api = botAPI;
    }

    public override void OnBotUpdate()
    {
        UpdateState();
        ExecuteState();
        Submit();
    }

    private void UpdateState()
    {
        float distance = api.DistanceNormalized();
        float angle = Mathf.Abs(api.Angle());

        switch (currentState)
        {
            case BotState.Searching:
                if (angle < 45f)
                    ChangeState(BotState.Approaching);
                break;

            case BotState.Approaching:
                if (distance < 0.2f)
                    ChangeState(BotState.Attacking);
                else if (angle > 90f)
                    ChangeState(BotState.Searching);
                break;

            case BotState.Attacking:
                if (distance > 0.5f)
                    ChangeState(BotState.Approaching);
                else if (stateTimer > 3f)
                    ChangeState(BotState.Retreating);
                break;

            case BotState.Retreating:
                if (stateTimer > 2f)
                    ChangeState(BotState.Searching);
                break;
        }

        stateTimer += 0.1f; // Approximate frame time
    }

    private void ExecuteState()
    {
        switch (currentState)
        {
            case BotState.Searching:
                // Spin to find enemy
                Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 0.1f));
                break;

            case BotState.Approaching:
                // Move towards enemy
                float angle = api.Angle();
                if (Mathf.Abs(angle) > 10f)
                {
                    var dir = angle > 0 ? ActionType.TurnRight : ActionType.TurnLeft;
                    Enqueue(new TurnAction(InputType.Script, dir, 0.05f));
                }
                Enqueue(new AccelerateAction(InputType.Script, 0.15f));
                break;

            case BotState.Attacking:
                // Use skills and dash
                if (api.CanExecute(new SkillAction(InputType.Script)))
                    Enqueue(new SkillAction(InputType.Script));
                else if (!api.MyRobot.IsDashOnCooldown)
                    Enqueue(new DashAction(InputType.Script));
                else
                    Enqueue(new AccelerateAction(InputType.Script, 0.1f));
                break;

            case BotState.Retreating:
                // Back away
                Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 0.2f));
                break;
        }
    }

    private void ChangeState(BotState newState)
    {
        currentState = newState;
        stateTimer = 0f;
        Logger.Info($"State changed to: {newState}");
    }
}
```

---

## Best Practices

### 1. Always Call Submit()

```csharp
public override void OnBotUpdate()
{
    // Your logic here
    Enqueue(someAction);

    Submit(); // NEVER FORGET THIS!
}
```

### 2. Validate Actions Before Execution

```csharp
if (!api.MyRobot.IsDashOnCooldown)
{
    Enqueue(new DashAction(InputType.Script));
}

if (api.CanExecute(skillAction))
{
    Enqueue(skillAction);
}
```

### 3. Check Boundaries

```csharp
var (futurePos, _) = api.Simulate(actions);
float distFromCenter = Vector2.Distance(futurePos, api.BattleInfo.ArenaPosition);
bool isSafe = distFromCenter < api.BattleInfo.ArenaRadius * 0.9f;
```

### 4. Use Appropriate Action Durations

```csharp
// Short turns for precision
Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 0.05f));

// Longer acceleration for distance
Enqueue(new AccelerateAction(InputType.Script, 0.3f));
```

### 5. Handle Edge Cases

```csharp
public override void OnBotUpdate()
{
    // Safety check
    if (api.MyRobot.IsOutFromArena)
    {
        Logger.Error("Bot out of bounds!");
        return;
    }

    if (api.BattleInfo.CurrentState != BattleState.Battle_Ongoing)
    {
        return; // Don't act outside battle
    }

    // Normal logic
    // ...
    Submit();
}
```

---

## Debugging Tips

### 1. Use Logging Extensively

```csharp
Logger.Info($"State: angle={angle:F1}, dist={distance:F2}");
Logger.Info($"Decision: {actionName}");
Logger.Debug($"Detailed state: {JsonConvert.SerializeObject(state)}");
```

### 2. Track Decision History

```csharp
private List<string> decisionHistory = new List<string>();

public override void OnBotUpdate()
{
    string decision = MakeDecision();
    decisionHistory.Add($"{Time.time}: {decision}");

    if (decisionHistory.Count % 10 == 0)
    {
        Logger.Info($"Last 10 decisions: {string.Join(", ", decisionHistory.TakeLast(10))}");
    }
}
```

### 3. Visualize State

```csharp
public override void OnBotUpdate()
{
    // Create state string for visualization
    string state = $@"
    === BOT STATE ===
    Position: {api.MyRobot.Position}
    Angle to Enemy: {api.Angle():F1}°
    Distance: {api.DistanceNormalized():F2}
    Dash Ready: {!api.MyRobot.IsDashOnCooldown}
    Skill Ready: {!api.MyRobot.Skill.IsSkillOnCooldown}
    =================";

    Logger.Info(state);
}
```

### 4. Test Edge Cases

```csharp
void TestSimulation()
{
    // Test falling off
    var pushActions = new List<ISumoAction>
    {
        new AccelerateAction(InputType.Script, 5f) // Long acceleration
    };

    var (pos, rot) = api.Simulate(pushActions);
    Logger.Info($"Would end up at: {pos}, safe: {IsInBounds(pos)}");
}
```

### 5. Profile Performance

```csharp
private System.Diagnostics.Stopwatch stopwatch = new System.Diagnostics.Stopwatch();

public override void OnBotUpdate()
{
    stopwatch.Restart();

    // Your logic
    var action = ComplexAlgorithm();

    stopwatch.Stop();
    if (stopwatch.ElapsedMilliseconds > 50)
    {
        Logger.Warn($"Update took {stopwatch.ElapsedMilliseconds}ms - too slow!");
    }

    Enqueue(action);
    Submit();
}
```

---

## Summary

You now have all the tools to create a competitive SumoBot! Remember:

1. **Inherit from Bot** and implement required methods
2. **Use SumoAPI** to read game state
3. **Queue Actions** to control your robot
4. **Always Submit()** to execute actions
5. **Log everything** for debugging
6. **Test thoroughly** with different strategies

Good luck in the arena!

---

## Quick Reference

| Component | Purpose | Usage |
|-----------|---------|-------|
| `OnBotInit` | Setup | Load models, initialize state |
| `OnBotUpdate` | Main loop | Read state, decide, act |
| `api.MyRobot` | Your state | Position, velocity, skills |
| `api.EnemyRobot` | Enemy state | Track opponent |
| `api.Distance()` | Measure | Get displacement vector |
| `api.Angle()` | Aim | Get angle to target |
| `api.Simulate()` | Predict | Test action outcomes |
| `AccelerateAction` | Move | Forward movement |
| `TurnAction` | Rotate | Change facing |
| `DashAction` | Burst | Quick charge |
| `SkillAction` | Special | Use abilities |
| `Submit()` | Execute | Run queued actions |

---

*For more examples and advanced techniques, explore the example bots in `Assets/Resources/Bot/Example/`*