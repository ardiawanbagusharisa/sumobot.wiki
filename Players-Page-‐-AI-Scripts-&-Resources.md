# Overview 

As you know, in Sumobot, players can control the bot by using several inputs: UI buttons, terminal command, or AI script. As we mentioned, we aim to let the user gradually learning how to program a bot through game playing. Players may get into the game by using UI buttons, and once the are familiar with it, they can move to try writing a command, and ultimately write their own AI script. 

This page provides some AI script templates for the bots where player can easily modify and test it within the game against other bots. We categorize the templates into three categories: rule-based, evolutionary algorithm, and machine learning. Each template script has a certain complexity (⭐). If you are new to programming, start with a template with fewer ⭐. 

Each tutorial includes a complete source code and overview or flow diagrams so you can comprehend it easily. Once you finish understanding a tutorial on a template, we encourage you to experiment by modifying the template to make small changes on the variables' values, or even the bot decision process. 

Regardless of how advance your programming skills, start with reading the Template Bot and Primitive Bot templates to understand: 
* The `Bot` base class. 
* The `SumoAPI` interface. 
* Action queue system. 
* Basic game mechanics.  

| Category | Bot Script | Difficulty | Description |
| --- | --- | --- | --- |
| **Foundation** | 0. **[Template Bot](#0-template-bot)**  |  | Framework fundamentals, API reference, action system. |
| **Rule-Based** | 1. **[Primitive Bot](#1-primitive-bot)** | ⭐ | If-else logic, simple decision making → new to AI programming. |
| | 2. **[FSM Bot](#2-fsm-bot)** | ⭐ | Finite state machines, state transitions → easy to debug. |
| | 3. **[Behavior Tree Bot](#3-behavior-tree-bot)** | ⭐ | Hierarchical task decomposition → reusable hierarchical components. |
| | 4. **[Fuzzy Logic Bot](#4-fuzzy-logic-bot)** | ⭐ | Gradual membership functions → smooth, human-like decisions. |
| | 5. **[Utility AI Bot](#5-utility-ai-bot)**  | ⭐ | Score-based action selection → maximum flexibility . |
| **Evolution-based** | 6. **[GA Bot](#6-genetic-algorithm-bot)** | ⭐⭐ | Treat actions as a gene that can evolve using Genetic Algorithm. |
| **Tree-based** | 7. **[MCTS Bot](#7-monte-carlo-tree-search-bot)** | ⭐⭐ | Planning the actions using Monte Carlo tree search. |
| **ML - Traditional** | 8. **[Neural Network Bot](#8-neural-network-bot)** | ⭐⭐ | Feedforward NN from scratch. |
| | 9. **Classification Bot** | ⭐⭐ | Planning the actions using Monte Carlo tree search. |
| **ML - Reinforcement Learning** | 10. **DQN Bot** | ⭐⭐⭐ | Deep Q-Learning reinforcement learning. |
| | 11. **PPO Bot** | ⭐⭐⭐ | Proximal Policy Optimization RL. |
| **Language Model** | 12. **LLM Bot** | ⭐⭐⭐ | Large language model (API). |
| | 13. **SLM Bot** | ⭐⭐⭐ | Small language model (on-device). |

---

# 0. Template Bot  

Welcome! This doc will guide you through the `AIBot_Template.cs` and teach you everything you need to know to create your own AI bot from scratch.

As you may already know, in the AI Script mode, players can create their own AI script to control the robot. No matter the script you create or an algorithm you use to control your robot's behavior, it will always follow a template flow pattern which we call `bot lifecycle`. In that template, we already created the basic properties and functions which we refer to as `pre-build` properties and functions. 

When a battle is on, our system is responsible to handle these pre-build properties and functions so you don't need to create by yourself. However, you need to override (or modify) these functions later on. 

*In this document, we use term "robot" to refer to the robot object (game object on the game scene), and "bot" to refer to your AI agent defined by your script. However, we might as well interchangeably use those terms as they may refer to the same thing in many contexts.

An overview of a full bot lifecycle could be illustrated as follow: 

```
1. Game Start
   ↓
2. OnBotInit(api) - Initialize once
   ↓
3. Battle Countdown
   ↓
4. OnBattleStateChanged(Battle_Ongoing) - Battle starts
   ↓
5. OnBotUpdate() - A loop for the bot to: get game data, make choices, queue actions, and execute it. 
   ↓
6. OnBotCollision(event) - Handle collision, if any
   ↓
7. OnBattleStateChanged(Battle_End, winner) - Battle ends
   ↓
8. OnBotDestroy() - Cleanup
```

Let me explain a bit. A battle has several states, such as prepare, battle, and game end. You can see from the overview, there are functions (as indicated with prefix `On...`, such as `OnBotInit()`) that will be called automatically by our system. Generally these pre-build functions handle the behavior of your robot from the battle preparation to the battle end. 

From the overview, we can see after the game is initiated, our system calls `OnBotInit(api)` in which responsible to initiate or prepare our bot, such as setting up the values of speed, turning angle speed and so on. After few seconds, the game state changes to "Countdown". After the counter timer ends, the system will call `OnBattleStateChanged(Battle_Ongoing)` to indicates our robot that now the state of the game is "OnGoing", which means our robot can now do any actions. 

While the battle is ongoing, the system will calls `OnBotUpdate()` in which will be called many times in a game tick. A second of battle consists of a few ticks, by default our game applies 0.1s tick. This tick defines when it will evaluate or handle your bot actions. If there is any collisions between your bot and the enemy's, `OnBotCollision(event)` will automatically be called. Finally, when the timer is ended, `OnBattleStateChanged(Battle_End, winner)` is called and the state of the battle is changed to `End`. Then our bot is cleaned up from the battle as indicated by `OnBotDestroy()`. 

You need no worry if you want to know the detail of those pre-builds, as we will explain on the following sections. If you want to know the details, go to the following sections while also try to create the script by yourself even if your script is exactly the same with the template. Your mission now is just to get familiar with what's already exists to know the general flow of our bot template.  

---

**Step 1: Setting-up the bot script**

Open your IDE (VS Code, Visual Studio, etc), and create a new empty c# (.cs) file and name it "AIBot_Template.cs". 

> [!NOTE]
> Integrated Development Environment (IDE): a software application that provides the essential tools developers need to write, test, and debug software into a single, user-friendly graphical interface. It's analogous to _MS Word_ for a writer. 

Then write the following block of codes: 

```csharp
using SumoBot;
using SumoCore;
using SumoInput;
using SumoManager;
using UnityEngine;

namespace SumoBot
{
    public class AIBot_Template : Bot
    {
        // 1. Define your bot's identity
        public override string ID => "Bot_Template";
        public override SkillType DefaultSkillType => SkillType.Boost;

        // 2. Store API reference
        private SumoAPI api;

        // 3. Implement required methods
        public override void OnBotInit(SumoAPI botAPI) { }
        public override void OnBotUpdate() { }
        public override void OnBotCollision(BounceEvent bounceEvent) { }
        public override void OnBattleStateChanged(BattleState state, BattleWinner? winner) { }
    }
}
```

Let me explain a bit. So here we already have some required properties and methods for our bot script. Every AI bot in the Sumobot inherits from the `Bot` base class. It means the script you just created "AIBot_Template.cs" has block of codes to define the brain of your bot named `AIBot_Template` and it has all the properties and methods from `Bot`. 

For example the skill the bot possesses, which is `Boost`. Actually many other properties and methods are also inherited to our new bot. But because of simplicity of this tutorial, we will not show it all at once for now. 

Anyway, as we mentioned earlier in introduction, our newly created bot script extends everything from `Bot` which also implements these four key methods:

```csharp
public abstract class Bot : ScriptableObject
{
    ...
    public abstract void OnBotInit(SumoAPI botAPI);        // Setup
    public abstract void OnBotUpdate();                    // Main logic
    public abstract void OnBotCollision(BounceEvent e);    // Handle collisions
    public abstract void OnBattleStateChanged(...);        // Handle game states
    ...
}
```

Those methods or we could also refer to as functions, are the main functions in the bot lifecycle as they handle the most significant things happen in the battle. 

```csharp
public override string ID => "Bot_Template";
```
The code above define the unique identifier for your bot. You can also put any name on it such as: "Bot_Aggressive", "MyAwesomeBot", "TeamAlpha_v2". This will be used also as an ID in the competition. 

```csharp
public override SkillType DefaultSkillType => SkillType.Boost;
```

This code is to define the default skill or special ability of your bot. Generally, there are two options: `SkillType.Boost` or `SkillType.Stone`. However, in the competition you don't need to care about which one to use at the start as our simulation with explore all possible combinations for all bots from all players to make the competition remains fair. 
  - **Boost**: Increases movement and dash speed
  - **Stone**: Makes you immovable temporarily

---

**Step 2: Understanding the API** 

By now you may have thinking, what kind of data we can obtain from the battle and how can we leverage it? All of the runtime battle data can be accessed from our API class called `SumoAPI` which also already declared in our class `AIBot_Template`. 

The `SumoAPI` is your bot's interface to the game world. It provides everything you need to make decisions. An API may provide you important properties and methods (or functions). 

> [!NOTE]
> Application Programming Interface (API) is a set of rules and protocols that allows two different software programs to communicate with each other and exchange data. It acts as a intermediary, defining the methods and data formats that developers can use to access a service or a specific functionality without needing to know the underlying code or implementation details.  
> Think about this: we have Sumobot as a game AI competition platform, and you have the script (or we can also say a program) of your bot; thus we have two programs that serve purposes differently. Therefore, it is more convenient for you if you could use our pre-build functionalities and apply it to your bot script. For example, to calculate the distance between the bots, you don't really need to create your own function, as we already made one ready for you to use. 

**SumoAPI** 

Anyway, let's take a look at the simple simplified structure of our `SumoAPI`: 

```csharp
api.MyRobot        // Your bot's state
api.EnemyRobot     // Enemy bot's state
api.BattleInfo     // Arena and match information
api.Log            // Historical events and data
```

We can also extract all the details within them. For example, accessing the robot properties: 

```csharp
// Position & Rotation
api.MyRobot.Position           // Vector2 - Current position
api.MyRobot.Rotation           // float - Current rotation (degrees)
api.MyRobot.LinearVelocity     // Vector2 - Movement velocity
api.MyRobot.AngularVelocity    // float - Rotation velocity

// Movement Capabilities
api.MyRobot.MoveSpeed          // float - Forward movement speed
api.MyRobot.DashSpeed          // float - Dash speed
api.MyRobot.RotateSpeed        // float - Turn rate (degrees/second)
api.MyRobot.DashDuration       // float - How long dash lasts
api.MyRobot.DashCooldown       // float - Dash cooldown duration

// State Checks
api.MyRobot.IsDashOnCooldown   // bool - Can I dash?
api.MyRobot.IsDashActive       // bool - Am I currently dashing?
api.MyRobot.IsMovementDisabled // bool - Can I move?
api.MyRobot.IsOutFromArena     // bool - Am I outside the arena?

// Skill Information
api.MyRobot.Skill.Type                // SkillType - Boost or Stone
api.MyRobot.Skill.IsActive            // bool - Is skill active now?
api.MyRobot.Skill.IsSkillOnCooldown   // bool - Can I use skill?
api.MyRobot.Skill.Cooldown            // float - Time until ready
api.MyRobot.Skill.BoostMultiplier     // float - Speed multiplier
api.MyRobot.Skill.StoneMultiplier     // float - Immovability multiplier

// Active Actions
api.MyRobot.ActiveActions      // Dictionary<ActionType, float> - Currently executing actions
```

**BattleInfoAPI**

Other than API for the bot, we also provide you one for the battle information in `BattleInfoAPI` which you can use to access match and arena information:

```csharp
// Arena Properties
api.BattleInfo.ArenaPosition   // Vector2 - Center of arena
api.BattleInfo.ArenaRadius     // float - Arena size

// Time Information
api.BattleInfo.TimeLeft        // float - Seconds remaining in round
api.BattleInfo.Duration        // float - Total round duration

// Match Information
api.BattleInfo.CurrentState    // BattleState - Current game phase
api.BattleInfo.BestOf          // int - Best of N rounds
api.BattleInfo.CurrentRound    // int - Current round number
api.BattleInfo.LeftWinCount    // int - Left side wins
api.BattleInfo.RightWinCount   // int - Right side wins

// Action Timing
api.BattleInfo.ActionInterval  // float - Time between bot updates (default 0.1s)
api.BattleInfo.MinActionTime   // float - Minimum action duration
```

**Example Usage:**

Do action `Dash` if it's not cooling down:
 
```csharp
// Check if you can dash
if (!api.MyRobot.IsDashOnCooldown)
{
    // Dash is ready!
    Enqueue(new DashAction(InputType.Script));
}

// Get your current position
Vector2 myPos = api.MyRobot.Position;
Logger.Info($"I am at {myPos}");
```

Notify when our bot is too close to the edge of arena: 

```csharp
// Check if near arena edge
float distFromCenter = Vector2.Distance(
    api.MyRobot.Position, 
    api.BattleInfo.ArenaPosition
);

if (distFromCenter > api.BattleInfo.ArenaRadius * 0.9f)
{
    Logger.Info("Warning: Near arena edge!");
}
```

**Utility Functionalities**

Here are some API properties and methods that are highly needed for out bot script.  

**Distance calculation**:

```csharp
// Get distance vector to enemy
Vector2 distVector = api.Distance();

// Get distance from custom positions
Vector2 toArena = api.Distance(
    oriPos: api.MyRobot.Position,
    targetPos: api.BattleInfo.ArenaPosition
);

// Get normalized distance (0-1)
float normalizedDist = api.DistanceNormalized();
```

Returns:
- `Distance()`: Vector2 from origin to target
- `DistanceNormalized()`: float between 0.0 (touching) and 1.0 (far)

**Angle Calculation**:

```csharp
// Get signed angle to enemy (-180 to 180)
float angleToEnemy = api.Angle();

// Get normalized angle (cosine: 0 to 1)
float facingScore = api.Angle(normalized: true);

// Custom angle calculation
float angleToArena = api.Angle(
    oriPos: api.MyRobot.Position,
    oriRot: api.MyRobot.Rotation,
    targetPos: api.BattleInfo.ArenaPosition,
    normalized: false
);
```

Returns:
- `Angle()` (default): Signed angle in degrees
  - Positive = enemy on the left
  - Negative = enemy on the right
  - 0 = enemy directly in front
  - ±180 = enemy directly behind
- `Angle(normalized: true)`: Cosine of angle (0 to 1)
  - 1.0 = facing directly at enemy
  - 0.0 = perpendicular to enemy
  - -1.0 = facing away from enemy

Visual:
```
        Front
          ↑
   0°~90° | -90°~0°
          |
Left ←───Bot────→ Right 
          |
 90°~180° | -180°~-90°
          ↓
       Behind
```

**Action Checks**: 

```csharp
// Check if an action is currently active
bool isTurning = api.IsActionActive(turnAction);

// Check if you can execute an action
bool canDash = api.CanExecute(dashAction);
```

**Movement Simulation**:

```csharp
// Simulate where you'll be after actions
List<ISumoAction> plannedActions = new() {
    new AccelerateAction(InputType.Script, 0.5f),
    new TurnAction(InputType.Script, ActionType.TurnLeft, 0.3f)
};

(Vector2 newPos, float newRot) = api.Simulate(plannedActions);
Logger.Info($"I will be at {newPos} facing {newRot}°");
```

---

**Step 3: Initialization (`OnBotInit()`)**

Getting dizzy? That's great! Me too! 😅 
But, that's alright. It means we are processing the materials, we are learning. 
Enough with the theory. Let's back to our script. 

Let,s modify the `OnBotInit()` to be as below. This function is called **once** when your bot is created, before the battle starts. First, we assign the variable `api` with `botAPI`, to save the reference to a `SumoAPI` type. Then we try to save some information in the log system. Later on we can initialize the variables related to our AI algorithm. 

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    // 1. Store the API reference
    api = botAPI;

    // 2. Log initial state (optional)
    Logger.Info($"Bot initialized at {api.MyRobot.Position}");
    Logger.Info($"Arena center: {api.BattleInfo.ArenaPosition}");
    Logger.Info($"Arena radius: {api.BattleInfo.ArenaRadius}");

    // 3. Initialize any custom variables
    // (e.g., state machines, neural networks, etc.)
}
```

---

**Step 4: Main Logic (`OnBotUpdate()`)**

Let's move to the `OnBotUpdate()`. This function is called in every **tick** of the game (default: every 0.1 seconds) during the battle. You can think a tick as a time for our bot to think and to queue all of the decided actions. Actually, you can make your bot thinking much faster than the game tick. However, we want to make sure fairness for the opponents by set up the game tick to be as we mentioned to let their bot think and decide as well.

Remember the lifecycle of a bot script? You can edit and apply the behavior of the bot to be: 

```
OnBotUpdate() called
      ↓
// 1. Sense: Gather information (api.MyRobot, api.EnemyRobot)
     
// 2. Decide: Make decisions based on information
      ↓
// 3. Act: Queue actions (Enqueue)
      ↓
//4. Execute: Submit actions (Submit)
      ↓
Wait for next update...
```

using this

```csharp
public override void OnBotUpdate()
{
    // ===== SENSE: Gather Information =====
    float angleToEnemy = api.Angle();
    float distanceToEnemy = api.DistanceNormalized();
    float facingScore = api.Angle(normalized: true);
    
    // Calculate distance from arena center
    float distFromArena = api.Distance(
        targetPos: api.BattleInfo.ArenaPosition
    ).magnitude / api.BattleInfo.ArenaRadius;

    // ===== DECIDE & ACT: Make Decisions =====
    
    // Example 1: If facing enemy (90% aligned), accelerate
    if (facingScore > 0.9f)
    {
        Enqueue(new AccelerateAction(InputType.Script));
    }

    // Example 2: If enemy is close and aligned, dash
    if (distanceToEnemy > 0.8f && facingScore > 0.9f)
    {
        if (!api.MyRobot.IsDashOnCooldown)
        {
            Enqueue(new DashAction(InputType.Script));
        }
    }

    // Example 3: If near arena edge, turn toward center
    if (distFromArena > 0.9f)
    {
        float angleToCenter = api.Angle(
            targetPos: api.BattleInfo.ArenaPosition
        );
        
        if (angleToCenter > 0)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 0.3f));
        else
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, 0.3f));
    }

    // ===== EXECUTE: Submit All Actions =====
    Submit();
}
```

After you call `Submit()` our system will handle the performance of the queued actions you have submitted. 

> [!WARNING]  
> You have to call `Submit()`, otherwise the actions won't be executed.  
> The action is executed in FIFO (first in first out), or first queued first executed.  
> You can see other api functions such as `ClearCommands()` to that removes all queued actions.  

In the current Sumobot, there are only five actions a bot can do in the battle. 

| Action | Description | Parameters | Example |
|--------|-------------|------------|---------|
| **Accelerate()** | Move forward | `duration` (optional) | `new AccelerateAction(InputType.Script, 0.5f)` |
| **TurnLeft()** | Rotate left | `direction`, `duration` | `new TurnAction(InputType.Script, ActionType.TurnLeft, 0.3f)` |
| **TurnRight()** | Rotate right | `direction`, `duration` | `new TurnAction(InputType.Script, ActionType.TurnRight, 0.3f)` |
| **Dash()** | Quick forward burst | None | `new DashAction(InputType.Script)` |
| **Skill()** | Use special ability | `type` (optional) | `new SkillAction(InputType.Script)` |

Let's go deeper to the details of actions. 

**1. Accelerate Action** 

The following codes make the bot to: 
- Moves forward at `MoveSpeed` speed and continues until the duration ends. However, the actual performance of the action can be interrupted by collisions so the bot might be stopped or bounced. 

```csharp
// Accelerate for default duration
Enqueue(new AccelerateAction(InputType.Script));

// Accelerate for specific duration (seconds)
Enqueue(new AccelerateAction(InputType.Script, duration: 0.5f));
```

**2. Turn Actions**

Here is the simple example of how to make your bot turns by 0.3s duration to the expected direction. 

```csharp
// Turn left for 0.3 seconds
Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 0.3f));

// Turn right for 0.5 seconds
Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, 0.5f));
```

And here is how to calculate the turn duration. It might be important for your bot if it wants to accelerate on the exact angle towards the enemy. 

```csharp
float angleToTurn = 45f;  // degrees
float turnDuration = angleToTurn / api.MyRobot.RotateSpeed;
Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, turnDuration));
```

**3. Dash Action**

A dash is a fast forward movement with a fixed duration (`api.MyRobot.DashDuration`) which also goes on cooldown after use. The purpose to use dash is to create a high impact force towards the enemy and make it bounces so that there is high probability for your bot to penetrate the opponents out of arena. 

```csharp
// Dash forward (if not on cooldown)
if (!api.MyRobot.IsDashOnCooldown)
{
    Enqueue(new DashAction(InputType.Script));
}
```

**4. Skill Actions**

There are two types of skill: 

**Boost**: Increases `MoveSpeed` and `DashSpeed` by a certain amount defined by a multiplier `api.MyRobot.Skill.BoostMultiplier`. It can be use to create aggressive attacks and quick positioning. 

**Stone**: Makes the bot immovable to defend from an opponent's attack, and bounce the force back to the opponent instead by certain amount of force defined in `api.MyRobot.Skill.StoneMultiplier`. It is used for a defensive play, staying in arena. 

```csharp
// Use your default skill
if (!api.MyRobot.Skill.IsSkillOnCooldown)
{
    Enqueue(new SkillAction(InputType.Script));
}

// Specify skill type explicitly
Enqueue(new SkillAction(InputType.Script, ActionType.SkillBoost));
Enqueue(new SkillAction(InputType.Script, ActionType.SkillStone));
```
An example of actions sequence is as follow: 
 
```csharp
public override void OnBotUpdate()
{
    // Option 1: Clear previous actions
    ClearCommands();

    // Queue multiple actions
    Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 0.2f));
    Enqueue(new AccelerateAction(InputType.Script, 0.3f));
    Enqueue(new DashAction(InputType.Script));

    // Execute all
    Submit();
}
```

Those codes above will execute as the following order: 

```
Frame N:
  1. Turn left (0.2s)
  2. Accelerate (0.3s)
  3. Dash
  → All actions submitted to game
  
Frame N+1:
  → New update cycle begins
```

---

**Step 5: Collision Event Handling**

What your bot have to do if there is an event like collision happens? Well, `OnBotCollision()` is called when your bot collides with another bot and you can use this event to plan the bot's next actions. For example, keep pressuring the enemy if your bot is the hitter, and run away when your bot is the one that got struck. 

```csharp
public override void OnBotCollision(BounceEvent bounceEvent)
{
    PlayerSide hitter = bounceEvent.Actor;

    if (hitter == api.MyRobot.Side)
    {
        // You hit the enemy
        Logger.Info("I hit the enemy!");
        
        // Optional: Stay aggressive
        if (!api.MyRobot.IsDashOnCooldown)
        {
            Enqueue(new DashAction(InputType.Script));
        }
    }
    else
    {
        // Enemy hit you
        Logger.Info("I got hit!");
        
        // Optional: Clear current actions and dodge
        ClearCommands();
    }
}
```

Here are some information of the bounce event properties:

```csharp
bounceEvent.Actor         // PlayerSide - Who initiated the collision
bounceEvent.Receiver      // PlayerSide - Who received the collision
bounceEvent.ImpactForce   // float - Collision strength
```

---

**Step 6: Logging and Debugging**

Phew! We almost finish this tutorial. 

Now you may wonder how can we store all of the game information because it might be useful to train our bot for an advancement. It's not a big problem, as we already create logging system so that we can easily extract the game information in real-time. 

The most basic logging we can do: 

```csharp
Logger.Info("My message");
Logger.Info($"Distance: {distance:F2}");  // Format to 2 decimals
```

Update your `OnBotUpdate()` function to follow this template: 

```csharp
public override void OnBotUpdate()
{
    float distanceScore = api.DistanceNormalized();
    float angleScore = api.Angle(normalized: true);
    float angleToEnemy = api.Angle();
    
    Logger.Info($"[{api.MyRobot.Side}] Bot Update:");
    Logger.Info($"  Distance Score: {distanceScore:F2}");
    Logger.Info($"  Angle Score: {angleScore:F2}");
    Logger.Info($"  Angle To Enemy: {angleToEnemy:F2}°");
}
```

Which could produce the output:

```
[Left] Bot Update:
 Distance Score: 0.45
 Angle Score: 0.89
 Angle To Enemy: 15.3°
```

Another example of how to access historical events and data:

```csharp
// Get last 10 events
var recentEvents = api.Log.GetLastEvents(count: 10);

foreach (var evt in recentEvents)
{
    if (evt.RobotLog is ActionLog action)
    {
        Logger.Info($"Last action: {action.Action.Name} at {evt.StartedAt:F2}s");
    }
    
    if (evt.RobotLog is CollisionLog collision)
    {
        Logger.Info($"Collision impact: {collision.Impact:F2} at {evt.StartedAt:F2}s");
    }
}
```

 and calculate the facing direction: 

```csharp
// Custom formula: -1 (facing away) to +1 (facing toward)
float FacingFormula(
    Vector2? oriPos = null,
    float? oriRot = null,
    Vector2? targetPos = null)
{
    // Get direction to target
    var directionToTarget = api.Distance(
        targetPos: oriPos ?? api.MyRobot.Position, 
        oriPos: targetPos ?? api.BattleInfo.ArenaPosition
    ).normalized;
    
    // Get facing direction
    var zRot = oriRot ?? api.MyRobot.Rotation % 360f;
    if (zRot < 0) zRot += 360f;
    Vector2 facingDir = Quaternion.Euler(0, 0, zRot) * Vector2.up;
    
    // Dot product: 1 = same direction, -1 = opposite
    return Vector2.Dot(facingDir, directionToTarget);
}

// Usage
float faceTowardArena = FacingFormula(targetPos: api.BattleInfo.ArenaPosition);
float faceTowardEnemy = FacingFormula(targetPos: api.EnemyRobot.Position);

Logger.Info($"Facing Arena: {faceTowardArena:F2}");  // +1 = toward, -1 = away
Logger.Info($"Facing Enemy: {faceTowardEnemy:F2}");
```

Handle different phases of the battle:

```csharp
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    switch (state)
    {
        case BattleState.Battle_Preparing: //Pre-battle setup
            break;
 
        case BattleState.Battle_Countdown:
            Logger.Info("Battle starting soon!");
            break;
            
        case BattleState.Battle_Ongoing:
            Logger.Info("Battle has started!");
            // Do something
            break;
            
        case BattleState.Battle_End:
            if (winner.HasValue)
            {
                if (winner.Value.Side == api.MyRobot.Side)
                    Logger.Info("I won! 🏆");
                else
                    Logger.Info("I lost 😢");
            }
            break;
    }
}
```

---

**Final Script** 

Here is the final version of the script looks like. Make sure your C# script file name accordance to the `AIBot_Simple` as the defined class. Before the script can be executed by the system when you play the game, the script must be put in a specific folder, `Assets\Dev\Competition\Scripts\<Your_folder>`.

<details> 
<summary>
Click to open. 
</summary>


```csharp
using SumoBot;
using SumoCore;
using SumoInput;
using SumoManager;
using UnityEngine;

namespace SumoBot
{
    public class AIBot_Simple : Bot
    {
        public override string ID => "SimpleBot";
        public override SkillType DefaultSkillType => SkillType.Boost;

        private SumoAPI api;

        public override void OnBotInit(SumoAPI botAPI)
        {
            api = botAPI;
            Logger.Info("SimpleBot initialized!");
        }

        public override void OnBotUpdate()
        {
            // Sense
            float angleToEnemy = api.Angle();
            float facingScore = api.Angle(normalized: true);
            
            // Decide & Act
            
            // If facing enemy, accelerate
            if (facingScore > 0.7f)
            {
                Enqueue(new AccelerateAction(InputType.Script));
                
                // If very close and facing, dash
                if (api.DistanceNormalized() > 0.8f && !api.MyRobot.IsDashOnCooldown)
                {
                    Enqueue(new DashAction(InputType.Script));
                }
            }
            else
            {
                // Turn toward enemy
                if (angleToEnemy > 0)
                    Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 0.2f));
                else
                    Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, 0.2f));
            }
            
            // Execute
            Submit();
        }

        public override void OnBotCollision(BounceEvent bounceEvent)
        {
            if (bounceEvent.Actor == api.MyRobot.Side)
                Logger.Info("Hit the enemy!");
            else
                Logger.Info("Got hit!");
        }

        public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
        {
            if (state == BattleState.Battle_End && winner.HasValue)
            {
                bool won = winner.Value.Side == api.MyRobot.Side;
                Logger.Info(won ? "Victory!" : "Defeat!");
            }
        }
    }
}
```

</details>

Here are some example codes you can also try: 

1. Arena Awareness

```csharp
float distFromCenter = Vector2.Distance(
    api.MyRobot.Position, 
    api.BattleInfo.ArenaPosition
);

float edgeRatio = distFromCenter / api.BattleInfo.ArenaRadius;

if (edgeRatio > 0.9f)
{
    // Near edge! Turn toward center
    float angleToCenter = api.Angle(targetPos: api.BattleInfo.ArenaPosition);
    // ... turn logic
}
```

2. Tracking Enemy

```csharp
// Get recent enemy actions
var enemyEvents = api.Log.GetLastEvents(
    count: 5, 
    side: api.EnemyRobot.Side == PlayerSide.Left ? PlayerSide.Left : PlayerSide.Right
);

int dashCount = enemyEvents.Count(e => 
    e.RobotLog is ActionLog a && a.Action.Name.Contains("Dash")
);

if (dashCount > 2)
{
    Logger.Info("Enemy is aggressive - be careful!");
}
```

3. Time-Based Strategy

```csharp
float timeRemaining = api.BattleInfo.TimeLeft;
float timeRatio = timeRemaining / api.BattleInfo.Duration;

if (timeRatio < 0.2f)
{
    // Less than 20% time left - play aggressively!
    if (!api.MyRobot.IsDashOnCooldown)
    {
        Enqueue(new DashAction(InputType.Script));
    }
}
```

4. Common Calculations

```csharp
// Check if facing enemy
bool facingEnemy = api.Angle(normalized: true) > 0.9f;

// Calculate turn duration
float degreesToTurn = 45f;
float duration = degreesToTurn / api.MyRobot.RotateSpeed;

// Check if near arena edge
float edgeDistance = Vector2.Distance(
    api.MyRobot.Position, 
    api.BattleInfo.ArenaPosition
);
bool nearEdge = edgeDistance > api.BattleInfo.ArenaRadius * 0.9f;
```

Congrats! You have made a big start. 

What's the next step? try these things:  
1. Copy `AIBot_Template.cs` and rename it, as well as the name of the class. 
2. Modify the `OnBotUpdate()` logic as you wish. 
3. Test against other bots and observe the performance. 
4. Read the [Primitive Bot](#1-primitive-bot) tutorial and more.
5. And of course join our Sumobot AI competition 🤖🏆.

---

# 1. Primitive Bot 

> [!NOTE] 
> Make sure you've read the [Template Bot](#0-template-bot) first to understand the Bot framework, SumoAPI, and system basics.

This primitive bot uses simple rule-based logic to make decisions, like multiple `if-else` statements. 

The `AIBot_Primitive` script is a rule-based AI bot that:
- **Turns** toward the enemy
- **Accelerates** constantly toward the opponent
- **Dashes** when close enough and facing the enemy
- **Uses skills** when available and facing the enemy

This bot uses simple logic that makes decisions based on the current game state, so it is really comprehensible.

You may remember these important methods from the base class `Bot`:

| Method | Purpose | When It's Called |
|--------|---------|------------------|
| `OnBotInit()` | Initialize your bot | Once at the start of the match |
| `OnBotUpdate()` | Your AI decision-making logic | Every frame during the match |
| `OnBotCollision()` | Handle collision events | When your bot collides with something |
| `OnBattleStateChanged()` | Handle game state changes | When the battle state changes |

**Step 1: Setup the script** 

Let's setup the script by inherit our script from the `Bot` base class, give a proper namespace (recommended for organization). Later, we will also need to override specific methods to implement our AI logic. Don't forget to save it as `.cs` file format.

```csharp
namespace SumoBot.RuleBased.Primitive
{
    public class AIBot_Primitive : Bot
    {
        // Define the properties here 
        
        // Define the methods here

    }
}
```

Let's define the properties of the bot. Write it down under the comments as prepared above. 

```csharp
public override string ID => Name;
public override SkillType DefaultSkillType => SkillType.Boost;
public string Name = "Bot_Primitive";
```

This code  means we create an `ID`: a unique identifier for your bot, `DefaultSkillType`: the special ability your bot will use (Boost, Stone), and a `Name`: a friendly name for your bot. 

Then prepare the variables related to our bot states during the gameplay. 

```csharp
private const float actionInterval = 0.1f;
private SumoAPI api;
private BattleState currState;
```

This code define the `actionInterval`: time between actions (currently not used in this example), `api`: the interface to interact with the game (movement, sensing, etc.), `currState`: tracks the current battle state.

---

**Step 2: Initialization**

Override the `OnBotInit()` function to be:

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;
    Logger.Info($"api {api.BattleInfo.ArenaPosition}");
}
```

Based on the code, we store the `SumoAPI` reference for later use and also log information about the arena (useful for debugging). 

Remember the key concept from `SumoAPI`?  
The `SumoAPI` object is your bot's "eyes and hands". It provides some information such as:
- `api.MyRobot` - Your bot's state (position, speed, cooldowns)
- `api.EnemyRobot` - Enemy's state
- `api.BattleInfo` - Arena and match information
- `api.Angle()` - Angle calculation to the enemy

---

**Step 3: Main AI Logic** 

Now, we hav eto make our bot decide the actions for every game tick. Let's break it down step by step. 

**Calculate Angle to Enemy**

Override the `OnBotUpdate()` and write this block of codes:
```csharp
float angleToEnemy = api.Angle();
Logger.Info($"Angle To Enemy {angleToEnemy}");
Logger.Info($"Angle To Enemy Norm {api.Angle(normalized: true)}");
```

What the code does:
- Gets the angle between your bot's facing direction and the enemy (positive angle = enemy is to your left, negative angle = enemy is to your right). 
- The `normalized: true` option gives you an angle between -180° and 180°.

**Get Your Bot's State**

Now, get your bot's current state, calculates how long it will take to turn to face the enemy with the formula: `time = angle / rotation_speed`.

```csharp
SumoBotAPI myState = api.MyRobot;
float angleInDur = Mathf.Abs(angleToEnemy) / myState.RotateSpeed;
```

**Decision Making - Face the Enemy**

Then implement this simple **if-else** condition to define the behaviour of our primitive bot:  
- **If** facing enemy → attack
- **Else** → turn

```csharp
if (Mathf.Abs(angleToEnemy) < 20)
{
    // We're facing the enemy (within 20 degrees)
    // Execute offensive actions...
}
else
{
    // We're NOT facing the enemy
    // Turn toward them...
}
```

Update the `if` part to calculate the distance to the enemy `Vector2.Distance`, do dash if it's not on cooldown (`!IsDashOnCooldown`) AND enemy is close enough (`distance < 2.5f`). If a skill is not on cooldown (`!IsSkillOnCooldown`), then also use it. 

```csharp
if (Mathf.Abs(angleToEnemy) < 20)
{
    float distance = Vector2.Distance(api.EnemyRobot.Position, api.MyRobot.Position);

    if (!api.MyRobot.IsDashOnCooldown && distance < 2.5f)
        Enqueue(new DashAction(InputType.Script));

    if (!api.MyRobot.Skill.IsSkillOnCooldown)
        Enqueue(new SkillAction(InputType.Script));
}
```

> [!IMPORTANT]   
> Actions are queued using `Enqueue()`, not executed immediately.  

and update the else part to let our bot turning when it is not facing the enemy yet. 
* **If angle > 0** → enemy is on the left → turn left.
* **If angle < 0** → enemy is on the right → turn right.
* Pass the calculated duration (`angleInDur`) so the turn completes at the right time.

```csharp
else
{
    if (angleToEnemy > 0)
    {
        Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, angleInDur));
    }
    else
    {
        Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, angleInDur));
    }
}
```

After the previous block of codes, add these:  

```csharp
Enqueue(new AccelerateAction(InputType.Script));

Submit();
```

Meaning that the bot always moves forward, creating constant pressure on the opponent.  
Finally, we submit the queued actions to the system to handle. 

> [!IMPORTANT] 
> You must call `Submit()` to execute all queued actions. Without this, nothing happens!

---

**Step 4: Event Handling**

**Collision Handling**

When the bot collides with something, clear all queued commands. This prevents executing outdated actions after a collision. It also helps the bot respond to unexpected situations.

```csharp
public override void OnBotCollision(BounceEvent bounceEvent)
{
    OnPlayerBounce(bounceEvent.Actor);
}

void OnPlayerBounce(PlayerSide side)
{
    ClearCommands();
}
```

**Battle State Changes**

Update the internal state tracker and log the winner when the match ends. This is useful for tracking match phases (Starting, InProgress, Ended, etc). 

```csharp
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    currState = state;
    Logger.Info($"winner {winner}");
}
```

---

**Final Script**

Here's the full code. 

<details>
<summary>
Click to open. 
</summary>

```csharp
using SumoCore;
using SumoInput;
using SumoManager;
using UnityEngine;

namespace SumoBot.RuleBased.Primitive
{
    public class AIBot_Primitive : Bot
    {
        // ====== CONFIGURATION ======
        public override string ID => Name;
        public override SkillType DefaultSkillType => SkillType.Boost;
        public string Name = "Bot_Primitive";
        
        // ====== INTERNAL STATE ======
        private const float actionInterval = 0.4f;
        private SumoAPI api;
        private BattleState currState;

        // ====== INITIALIZATION ======
        public override void OnBotInit(SumoAPI botAPI)
        {
            api = botAPI;
            Logger.Info($"api {api.BattleInfo.ArenaPosition}");
        }

        // ====== MAIN AI LOGIC ======
        public override void OnBotUpdate()
        {
            // 1. Sense: Get angle to enemy
            float angleToEnemy = api.Angle();
            SumoBotAPI myState = api.MyRobot;
            float angleInDur = Mathf.Abs(angleToEnemy) / myState.RotateSpeed;

            // 2. Decide & Act
            if (Mathf.Abs(angleToEnemy) < 20)
            {
                // FACING ENEMY: Use offensive abilities
                float distance = Vector2.Distance(api.EnemyRobot.Position, api.MyRobot.Position);

                if (!api.MyRobot.IsDashOnCooldown && distance < 2.5f)
                    Enqueue(new DashAction(InputType.Script));

                if (!api.MyRobot.Skill.IsSkillOnCooldown)
                    Enqueue(new SkillAction(InputType.Script));
            }
            else
            {
                // NOT FACING ENEMY: Turn toward them
                if (angleToEnemy > 0)
                    Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, angleInDur));
                else
                    Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, angleInDur));
            }

            // Always move forward
            Enqueue(new AccelerateAction(InputType.Script));

            // 3. Execute all queued actions
            Submit();
        }

        // ====== EVENT HANDLERS ======
        public override void OnBotCollision(BounceEvent bounceEvent)
        {
            OnPlayerBounce(bounceEvent.Actor);
        }

        void OnPlayerBounce(PlayerSide side)
        {
            ClearCommands();
        }

        public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
        {
            currState = state;
            Logger.Info($"winner {winner}");
        }
    }
}
```

</details>

---

**Next Steps**

You may try implementing these improvements:  
- Make the bot avoid arena edges.
- Add a defensive mode when health is low.
- Implement prediction - attack where the enemy will be, not where they are.
- Create different strategies based on the enemy's behavior.
- Add a state machine with multiple modes (Aggressive, Defensive, Evasive).

Good luck! 🤖🏆

> [!NOTE]
> Check out other bot examples in `Assets\Scripts\Bot\Example\`.
> Review the SumoAPI documentation for all available methods. 

--- 

# 2. FSM Bot 

> [!NOTE] 
> Make sure you've read the [Template Bot](#0-template-bot) and/or [Primitive Bot](#1-primitive-bot) first to understand the Bot framework, SumoAPI, and system basics.

What is a Finite State Machine? 

A **Finite State Machine (FSM)** is an AI design pattern where your bot can be in one of several distinct **states** at any given time. The bot behaves differently depending on its current state and can **transition** between states based on specific conditions.

It's seems simple. Why use it? 

* **Organization**: Each behavior is isolated in its own state handler. 
* **Debugging**: Easy to track what the bot is doing at any moment. 
* **Maintainability**: Adding new behaviors means adding new states. 
* **Clarity**: State transitions make the bot's logic transparent. 

**FSM Advantages:**
- Clear, debuggable state transitions.
- Easy to understand and maintain.
- Good for behaviors with distinct phases.
- Predictable behavior.

**FSM Limitations:**
- Can become complex with many states.
- Rigid transitions (no blending).
- State explosion problem with many variables.

In this script, we are going to make our bot behaves as shown in the following state diagram. 

```
        [Start]
           ↓
        [Idle] ←───────────────────┐
           ↓                       │
      [Searching] ←────────────────┤
           ↓                       │
           ├→ (Enemy spotted)      │
           ↓                       │
      [Approaching] ←──────────────┤
           ↓                       │
           ├→ (Enemy in range)     │
           ↓                       │
      [Attacking]                  │
           ↓                       │
    (Collision detected)           │
           ↓                       │
       [Dodging]                   │
           ↓                       │
      [Recovering] ────────────────┘
```

The `AIBot_FSM` uses six distinct states:

| State | Purpose | When Active |
|-------|---------|-------------|
| **Searching** | Looking for the enemy | Don't know where enemy is. |
| **Approaching** | Moving toward the enemy | Enemy spotted but not in range. |
| **Attacking** | Aggressive offensive actions | Enemy is close and aligned. |
| **Dodging** | Evasive maneuvers after collision | Just collided with something. |
| **Recovering** | Stabilizing after dodge | Finishing dodge maneuver. |
| **Idle** | Waiting/inactive | Battle not started or ended. |

---

**Step 1: Setup the bot**

Setup the script similar to the template or primitive bot, rename the class, and assign the name of the bot to be "Bot_FSM".  

```csharp
namespace SumoBot.RuleBased.Primitive
{
    public class AIBot_Primitive : Bot
    {
        // Define the properties here 
        public string Name = "Bot_FSM";
        ...

        // Define the methods here

    }
}
```

Define the states using `enum` type. 

```csharp
public enum BotState
{
    Searching,
    Approaching,
    Attacking,
    Dodging,
    Recovering,
    Idle
}
```

and create a variable to track the current state, `currentState`: tracks which state the bot is currently in, and `stateTimer`: Tracks how long the bot has been in the current state (useful for timed transitions). 
 
```csharp
private BotState currentState = BotState.Searching;
private float stateTimer = 0f;
```

Next, we create some variables to define the state transition thresholds. The purposes of these values is to define when the bot should transition between states. 

```csharp
[Header("State Transition Thresholds")]
public float approachAngle = 20f;        // Max angle to start approaching
public float attackAngle = 15f;          // Max angle to start attacking
public float searchAngle = 45f;          // Max angle before losing track
public float approachDistance = 5.0f;    // Distance to start approaching
public float attackDistance = 2.5f;      // Distance to start attacking
public float searchRatio = 0.7f;         // Arena ratio for search behavior
```

We then also create variable to define the behavior threshold, to fine-tune bot behavior within each state.

```csharp
[Header("Action & Behavior Modifiers")]
public float focusAngle = 3f;            // Angle tolerance before adjusting
public float dashSkillAngle = 10f;       // Max angle to use dash/skill
public float searchTurnAngle = 15f;      // Turn amount while searching
public float minTurnDuration = 0.1f;     // Minimum turn duration
public float dodgeDuration = 0.2f;       // How long to dodge
public float recoveryDuration = 0.1f;    // How long to recover
public float minAccelerationRatio = 0.9f; // Speed threshold
public float stableLinearVelocity = 1.0f; // Velocity for "stable" check
public float stableAngularVelocity = 10.0f; // Angular velocity for "stable"
public float edgeAvoidDistance = 1f;     // Distance from edge to avoid
```

---

**Step 2: Initialization**

Other than to store the API reference and reset the state timer, we also set initial state to `Searching`. 

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;
    currentState = BotState.Searching;
    stateTimer = 0f;
}
```

---

**Step 3: Main Loop & State Transition** 

**Main Loop**

Go to `OnBotUpdate()` method and write the code below. The following code will do: 
1. Clear previous commands
2. Get robot states
3. Increment state timer
4. Call the appropriate handler based on current state
5. Submit actions
6. Log current state for debugging

Here's the full decision flow:

```
OnBotUpdate()
     ↓
Clear Commands
     ↓
Increment Timer
     ↓
Check Current State
     ↓
Execute State Handler
     ↓
   [In Handler]
     ↓
Check Transitions → Maybe change state
     ↓
Execute Behaviors → Queue actions
     ↓
Submit Actions
     ↓
Log State
```

```csharp
public override void OnBotUpdate()
{
    ClearCommands();
    SumoBotAPI myRobot = api.MyRobot;
    SumoBotAPI enemyRobot = api.EnemyRobot;
    stateTimer += Time.deltaTime; 

    switch (currentState)
    {
        case BotState.Searching:
            HandleSearching(myRobot, enemyRobot);
            break;
        case BotState.Approaching:
            HandleApproaching(myRobot, enemyRobot);
            break;
        case BotState.Attacking:
            HandleAttacking(myRobot, enemyRobot);
            break;
        case BotState.Dodging:
            HandleDodging(myRobot, enemyRobot);
            break;
        case BotState.Recovering:
            HandleRecovering(myRobot, enemyRobot);
            break;
        case BotState.Idle:
            HandleIdle(myRobot, enemyRobot);
            break;
    }
    
    Submit(); 
    Logger.Info($"Current State: {currentState}");
}
```

Create a `TransitionToState()` function, which has the following functionalities: 
- Prevents redundant transitions
- Logs transitions for debugging
- Resets the state timer
- Clears any queued commands

```csharp
private void TransitionToState(BotState newState)
{
    if (currentState == newState) return;
    
    Logger.Info($"Transitioning from {currentState} to {newState}");
    currentState = newState;
    stateTimer = 0f;
    ClearCommands();
}
```

**State Handling** 

**1. State 1: Searching**  

**Goal:** Find the enemy and track them.  
**Key Logic:**  
1. Check if enemy is visible and in range → transition to Approaching.
2. Move forward (especially if near arena edge).
3. Turn toward enemy in small increments.

```csharp
private void HandleSearching(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    float angleToEnemy = api.Angle();
    float distanceToEnemy = Vector3.Distance(enemyRobot.Position, myRobot.Position);

    // TRANSITION: Enemy found and in range → Approach
    if (Mathf.Abs(angleToEnemy) < approachAngle && distanceToEnemy < approachDistance)
    {
        TransitionToState(BotState.Approaching);
        return;
    }

    // BEHAVIOR: Move toward center if near edge
    if (myRobot.LinearVelocity.magnitude < myRobot.MoveSpeed * minAccelerationRatio)
    {
        if (Vector3.Distance(myRobot.Position, api.BattleInfo.ArenaPosition) > 
            api.BattleInfo.ArenaRadius * searchRatio || 
            distanceToEnemy > approachDistance)
        {
            Enqueue(new AccelerateAction(InputType.Script));
        }
    }

    // BEHAVIOR: Turn toward enemy
    if (Mathf.Abs(angleToEnemy) > focusAngle)
    {
        float turnAmount = Mathf.Min(Mathf.Abs(angleToEnemy), searchTurnAngle);
        turnAmount = Mathf.Max(turnAmount, minTurnDuration * myRobot.RotateSpeed);

        if (angleToEnemy > 0)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, turnAmount));
        else
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, turnAmount));
    }
}
```

**State 2: Approaching**

**Goal:** Close the distance to the enemy.   
**Key Logic:**
1. Check multiple transition conditions (close enough, lost track, too far).
2. Adjust facing direction with higher precision.
3. Accelerate toward enemy.


```csharp
private void HandleApproaching(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    float angleToEnemy = api.Angle();
    float distanceToEnemy = Vector3.Distance(enemyRobot.Position, myRobot.Position);

    // TRANSITION: Close enough → Attack
    if (distanceToEnemy < attackDistance && Mathf.Abs(angleToEnemy) < attackAngle)
    {
        TransitionToState(BotState.Attacking);
        return;
    }
    // TRANSITION: Lost track → Search
    else if (Mathf.Abs(angleToEnemy) > searchAngle)
    {
        TransitionToState(BotState.Searching);
        return;
    }
    // TRANSITION: Enemy too far → Search
    else if (distanceToEnemy > api.BattleInfo.ArenaRadius + 1f)
    {
        TransitionToState(BotState.Searching);
        return;
    }

    // BEHAVIOR: Fine-tune facing direction
    if (Mathf.Abs(angleToEnemy) > focusAngle)
    {
        float angleInDur = Mathf.Abs(angleToEnemy) / myRobot.RotateSpeed;
        angleInDur = Mathf.Max(angleInDur, minTurnDuration);

        if (angleToEnemy > 0)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, angleInDur));
        else
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, angleInDur));
    }

    // BEHAVIOR: Accelerate toward enemy
    if (myRobot.LinearVelocity.magnitude < myRobot.MoveSpeed * minAccelerationRatio)
        Enqueue(new AccelerateAction(InputType.Script));
}
```

**State 3: Attacking**

**Goal:** Execute offensive abilities.  
**Key Logic:**
1. Check if enemy escaped → transition to Approaching.
2. Fine-tune aim with precise turns.
3. Use Dash when aligned and available.
4. Use Skill when aligned and available.
5. Maintain forward momentum. 

```csharp
private void HandleAttacking(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    float angleToEnemy = api.Angle();
    float distanceToEnemy = Vector3.Distance(enemyRobot.Position, myRobot.Position);

    // TRANSITION: Enemy moved away → Approach
    if (distanceToEnemy > approachDistance || Mathf.Abs(angleToEnemy) > approachAngle)
    {
        TransitionToState(BotState.Approaching);
        return;
    }

    // BEHAVIOR: Fine-tune aim
    if (Mathf.Abs(angleToEnemy) > focusAngle)
    {
        float angleInDur = Mathf.Abs(angleToEnemy) / myRobot.RotateSpeed;
        angleInDur = Mathf.Max(angleInDur, minTurnDuration);

        if (angleToEnemy > 0)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, angleInDur));
        else
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, angleInDur));
    }

    // BEHAVIOR: Use Dash
    if (!myRobot.IsDashOnCooldown && Mathf.Abs(angleToEnemy) < dashSkillAngle)
    {
        Enqueue(new DashAction(InputType.Script));
    }

    // BEHAVIOR: Use Skill
    if (!myRobot.Skill.IsSkillOnCooldown && Mathf.Abs(angleToEnemy) < dashSkillAngle)
    {
        Enqueue(new SkillAction(InputType.Script));
    }

    // BEHAVIOR: Maintain speed
    if (myRobot.LinearVelocity.magnitude < myRobot.MoveSpeed * minAccelerationRatio)
    {
        Enqueue(new AccelerateAction(InputType.Script));
    }
}
```

**State 4: Dodging**

**Goal:** Evade after collision.  
**Key Logic:**
1. Calculate perpendicular direction to enemy (dodge sideways).
2. If near edge, dodge toward center instead.
3. Add randomness to make movement unpredictable.
4. Maintain speed during dodge.
5. After timeout → transition to Recovering.

```csharp
private void HandleDodging(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    Vector2 directionToEnemy = (enemyRobot.Position - myRobot.Position).normalized;
    Vector2 dodgeDirection = new Vector2(-directionToEnemy.y, directionToEnemy.x); 
    Vector2 arenaCenter = api.BattleInfo.ArenaPosition;

    // BEHAVIOR: Avoid arena edge
    if (Vector2.Distance(myRobot.Position, arenaCenter) > 
        api.BattleInfo.ArenaRadius - edgeAvoidDistance)
    {
        dodgeDirection = (arenaCenter - myRobot.Position).normalized;
    }
    else
    {
        // Add randomness to dodge direction
        float randomAngle = Random.Range(-Mathf.PI / 4, Mathf.PI / 4);
        dodgeDirection = Quaternion.Euler(0, 0, randomAngle) * dodgeDirection;
    }

    float dodgeTurnDuration = Random.Range(dodgeDuration / 2f, dodgeDuration * 2f);
    Enqueue(new TurnAction(InputType.Script, 
        dodgeDirection.x > 0 ? ActionType.TurnLeft : ActionType.TurnRight, 
        dodgeTurnDuration));

    // BEHAVIOR: Maintain speed while dodging
    if (myRobot.LinearVelocity.magnitude < myRobot.MoveSpeed * minAccelerationRatio)
        Enqueue(new AccelerateAction(InputType.Script));

    // TRANSITION: Dodge complete → Recover
    if (stateTimer >= dodgeDuration)
        TransitionToState(BotState.Recovering);
}
```

> [!NOTE]
> Math explanation: 
> Perpendicular vector: `(-y, x)` gives 90° rotation.  
> Random angle: adds unpredictability.

**State 5: Recovering**

**Goal:** Stabilize and reorient.  
**Key Logic:**
1. Check if stable (low velocity) OR timeout → transition to Searching. 
2. Turn toward arena center. 
3. Move toward center if safe. 

```csharp
private void HandleRecovering(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    // TRANSITION: Recovery complete → Search
    if (stateTimer >= recoveryDuration || 
        (myRobot.LinearVelocity.magnitude < stableLinearVelocity && 
         Mathf.Abs(myRobot.AngularVelocity) < stableAngularVelocity))
    {
        TransitionToState(BotState.Searching);
    }

    // BEHAVIOR: Orient toward center
    if (myRobot.LinearVelocity.magnitude < myRobot.MoveSpeed * minAccelerationRatio)
    {
        Vector2 directionToCenter = (api.BattleInfo.ArenaPosition - myRobot.Position).normalized;
        Vector2 forward = Quaternion.Euler(0, 0, myRobot.Rotation) * Vector2.up;
        float angleToCenter = Vector2.SignedAngle(forward, directionToCenter);
        
        if (angleToCenter < 0)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, 
                Mathf.Max(minTurnDuration, Mathf.Abs(angleToCenter) / myRobot.RotateSpeed)));
        else if (angleToCenter > 0)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, 
                Mathf.Max(minTurnDuration, Mathf.Abs(angleToCenter) / myRobot.RotateSpeed)));
        
        // BEHAVIOR: Move toward center if not too close to edge
        float distance = Vector2.Distance(myRobot.Position, api.BattleInfo.ArenaPosition);
        if (distance < api.BattleInfo.ArenaRadius - edgeAvoidDistance)
            Enqueue(new AccelerateAction(InputType.Script));
    }
}
```
**State 6: Idle**

**Goal:** Wait for battle to start.  
**Key Logic:** Simply wait and check if battle has started. 

```csharp
private void HandleIdle(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    // TRANSITION: Battle started → Search
    if (api.BattleInfo.CurrentState == BattleState.Battle_Ongoing)
        TransitionToState(BotState.Searching);
}
```

--- 

**Step 4: Collision Handling**

**Logic:** If collision with enemy (not your own bot), and check again if currently attacking → stay attacking (aggressive). Otherwise → start dodging (defensive). 

```csharp
public override void OnBotCollision(BounceEvent param)
{
    if (param.Actor != mySide)
    {
        ClearCommands();
        BotState newState = currentState == BotState.Attacking 
            ? BotState.Attacking 
            : BotState.Dodging;
        TransitionToState(newState);
    }
}
```

---

**Final Script**  

<details>
<summary>
Click to open. 
</summary>  

`<Todo>`


</details>


--- 

**Next Steps**

You can do additional behavior such as "Fleeing", "Ambushing", and so on. You can also create additional sub-states for more specific situation such as "Aggressive Attacking" vs "Defensive Attacking", "Quick Dodge" vs "Chill Dodge". For more advance behavior, you can save the history of enemy bot's state too for further improvement. 

You may add this helper function to visualize state flow:

```csharp
private void LogStateTransition(BotState from, BotState to)
{
    Logger.Info($"[{Time.time:F2}s] {from} → {to}");
}
```

and track the state duration. 

```csharp
private Dictionary<BotState, float> totalTimeInState = new();

public override void OnBotUpdate()
{
    if (!totalTimeInState.ContainsKey(currentState))
        totalTimeInState[currentState] = 0f;
    
    totalTimeInState[currentState] += Time.deltaTime;
    // ... rest of update logic
}
```

Some tips: 
> [!NOTE]
> Do:  
> Each state should have a clear purpose.   
> Validate conditions before transitioning.   
> Clear state-specific data when entering.  
> Log your state transition to make debugging and tuning much easier.  
> Consider to also add timer for the states to prevent getting stuck in states.  

> [!WARNING]
> Dont:  
> Make the system complex and hard to maintain. Keep it as simple as possible.  
> Duplicated logic: code should not be repeated across states.  
> Circular dependencies: States should not depend on each other.  
> No exit conditions that the bot can get stuck in a state.  
> Design the state combinations that are unreachable.  

---

# 3. Behavior Tree Bot

A **Behavior Tree** is a hierarchical structure that models decision-making through a tree of nodes. Each node either makes a decision (condition), performs an action, or controls flow (selector/sequence).

Why Use Behavior Trees?

* **Modularity**: Nodes are reusable building blocks. 
* **Hierarchy**: Complex behaviors composed of simple parts. 
* **Readability**: Tree structure is visual and intuitive. 
* **Flexibility**: Easy to add/remove/reorder behaviors. 
* **Reactive**: Re-evaluates tree every frame. 

However, it also has some limitations: 
* Can become large quickly
* Requires good organization
* Harder to blend behaviors
* More complex than simple rules


The `AIBot_BT` uses a hierarchical tree structure:

```
         [Selector - Root]
                |
    ┌───────────┼───────────┬───────┐
    ↓           ↓           ↓       ↓
[Sequence]  [Sequence]  [Action] [Action]
(Attack)    (Approach)  (Search) (Idle)
```

**Flow Logic:**
1. Try to attack (if in range)
2. If can't attack, try to approach
3. If can't approach, search for enemy
4. If all else fails, idle

**Core Concepts**

Every BT node returns one of three states:

| State | Meaning | Symbol |
|-------|---------|--------|
| **Success** | Node completed successfully | ✅ |
| **Failure** | Node could not complete | ❌ |
| **Running** | Node is still executing | ⏳ |

It has 4 types of node:

| Type | Purpose | Logic |
|------|---------|-------|
| **Selector** | Try children until one succeeds | OR logic |
| **Sequence** | Execute children until one fails | AND logic |
| **Condition** | Check if something is true | Boolean test |
| **Action** | Perform a behavior | Execute commands |

---

**Step 1: Understanding BT Nodes**

**Base Node Class**

```csharp
public abstract class BTNode
{
    public enum State { Success, Failure, Running }
    public abstract State Tick();
}
```

What this does:
- Defines the interface all nodes must implement
- `Tick()` is called to execute/evaluate the node

**Selector Node (OR Logic)**

```csharp
public class Selector : BTNode
{
    public List<BTNode> children;
    public Selector(params BTNode[] nodes) => children = new List<BTNode>(nodes);

    public override State Tick()
    {
        foreach (var child in children)
        {
            var result = child.Tick();
            if (result != State.Failure)
                return result;  // Return first Success or Running
        }
        return State.Failure;  // All children failed
    }
}
```

Logic Flow:
```
Try Child 1 → Failed? Try Child 2 → Failed? Try Child 3...
              Success/Running? Return immediately!
```

Use Case: "Try attack OR approach OR search".

---

**Sequence Node (AND Logic)**

```csharp
public class Sequence : BTNode
{
    public List<BTNode> children;
    public Sequence(params BTNode[] nodes) => children = new List<BTNode>(nodes);

    public override State Tick()
    {
        foreach (var child in children)
        {
            var result = child.Tick();
            if (result != State.Success)
                return result;  // Return first Failure or Running
        }
        return State.Success;  // All children succeeded
    }
}
```

Logic Flow:
```
Execute Child 1 → Success? Execute Child 2 → Success? Execute Child 3...
                  Failed/Running? Return immediately!
```

Use Case: "Check if in range AND attack". 

**Condition Node**

```csharp
public class ConditionNode : BTNode
{
    private Func<bool> condition;
    
    public ConditionNode(Func<bool> condition) => this.condition = condition;
    
    public override State Tick() => condition() ? State.Success : State.Failure;
}
```

What this does:
- Wraps a boolean function
- Returns Success if true, Failure if false

Example:
```csharp
new ConditionNode(IsEnemyInRange)  // Success if enemy is close
```

**Action Node**

```csharp
public class ActionNode : BTNode
{
    private Func<State> action;
    
    public ActionNode(Func<State> action) => this.action = action;
    
    public override State Tick() => action();
}
```

What this does:
- Wraps an action function
- Returns the result of the action

Example:
```csharp
new ActionNode(Attack)  // Execute attack behavior
```

---

**Step 2: Building the Tree Structure**

**The Root Tree**

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;

    root = new Selector(
        // First priority: Attack if possible
        new Sequence(
            new ConditionNode(IsEnemyInAttackRange),
            new ActionNode(Attack)
        ),
        
        // Second priority: Approach if visible
        new Sequence(
            new ConditionNode(IsEnemyInApproachRange),
            new ActionNode(Approach)
        ),
        
        // Third priority: Search for enemy
        new ActionNode(Search),
        
        // Last resort: Idle
        new ActionNode(Idle)
    );
}
```

Let's break it down. 

**Priority 1: Attack Sequence**

```csharp
new Sequence(
    new ConditionNode(IsEnemyInAttackRange),  // Check: Enemy close?
    new ActionNode(Attack)                     // Do: Attack!
)
```

Logic: "IF enemy in attack range THEN attack". 

**Priority 2: Approach Sequence**

```csharp
new Sequence(
    new ConditionNode(IsEnemyInApproachRange),  // Check: Enemy visible?
    new ActionNode(Approach)                     // Do: Move closer!
)
```

Logic: "IF enemy in approach range THEN approach". 

**Priority 3 & 4: Fallback Actions**

```csharp
new ActionNode(Search),  // Always succeeds: search for enemy
new ActionNode(Idle)     // Always succeeds: do nothing
```

Logic: "Search if nothing else works, idle as last resort"

---

**Step 3: Condition Nodes**

**Configuration Parameters**

```csharp
[Header("BT Parameters")]
public float approachAngle = 20f;
public float attackAngle = 15f;
public float dashSkillAngle = 10f;
public float approachDistance = 5.0f;
public float attackDistance = 2.5f;
public float minTurnDuration = 0.1f;
public float minAccelerationRatio = 0.9f;
```

1. Condition 1: Is Enemy Visible?

```csharp
private bool IsEnemyVisible()
{
    float angle = Mathf.Abs(api.Angle());
    float dist = Vector3.Distance(api.MyRobot.Position, api.EnemyRobot.Position);
    return angle < 90f && dist < 10f;
}
```

Returns true if:
- Enemy is within 90° in front
- AND enemy is within 10 units distance

---

2. Condition 2: Is Enemy in Approach Range?

```csharp
private bool IsEnemyInApproachRange()
{
    float angle = Mathf.Abs(api.Angle());
    float dist = Vector3.Distance(api.MyRobot.Position, api.EnemyRobot.Position);
    return angle < approachAngle && dist < approachDistance;
}
```

Returns true if:
- Enemy angle < 20° (facing roughly toward enemy)
- AND distance < 5.0 units

**3. Condition 3: Is Enemy in Attack Range?**

```csharp
private bool IsEnemyInAttackRange()
{
    float angle = Mathf.Abs(api.Angle());
    float dist = Vector3.Distance(api.MyRobot.Position, api.EnemyRobot.Position);
    return angle < attackAngle && dist < attackDistance;
}
```

Returns true if:
- Enemy angle < 15° (well-aligned)
- AND distance < 2.5 units (close range)

---

**Step 4: Action Nodes**

1. **Action 1: Search**

**Goal:** Look for the enemy by turning and moving

```csharp
private BTNode.State Search()
{
    float angle = api.Angle();
    
    // Calculate turn parameters
    float turnAmount = Mathf.Clamp(Mathf.Abs(angle), 5f, 30f);
    float duration = Mathf.Max(turnAmount / api.MyRobot.RotateSpeed, minTurnDuration);

    // Determine turn direction
    ActionType turn = angle >= 0 ? ActionType.TurnLeft : ActionType.TurnRight;
    Enqueue(new TurnAction(InputType.Script, turn, duration));

    // Move forward while searching
    if (api.MyRobot.LinearVelocity.magnitude < api.MyRobot.MoveSpeed * minAccelerationRatio)
        Enqueue(new AccelerateAction(InputType.Script));

    return BTNode.State.Success;
}
```

Logic:
1. Calculate angle to enemy (even if far)
2. Clamp turn amount between 5° and 30°
3. Turn in the correct direction
4. Accelerate forward
5. Always return Success (never give up searching)

**2. Action 2: Approach**

**Goal:** Move toward the enemy

```csharp
private BTNode.State Approach()
{
    float angle = api.Angle();
    float distance = Vector3.Distance(api.EnemyRobot.Position, api.MyRobot.Position);

    // Fine-tune facing direction
    if (Mathf.Abs(angle) > 3f)
    {
        float dur = Mathf.Max(Mathf.Abs(angle) / api.MyRobot.RotateSpeed, minTurnDuration);
        ActionType turn = angle > 0 ? ActionType.TurnLeft : ActionType.TurnRight;
        Enqueue(new TurnAction(InputType.Script, turn, dur));
    }

    // Accelerate toward enemy
    if (api.MyRobot.LinearVelocity.magnitude < api.MyRobot.MoveSpeed * minAccelerationRatio)
        Enqueue(new AccelerateAction(InputType.Script));

    return BTNode.State.Success;
}
```

Logic:
- If not well-aligned (> 3°), adjust facing  
- Accelerate toward enemy  
- Always return Success  

**3. Action 3: Attack**

**Goal:** Execute offensive abilities

```csharp
private BTNode.State Attack()
{
    float angle = Mathf.Abs(api.Angle());

    // Use Dash if available and aligned
    if (!api.MyRobot.IsDashOnCooldown && angle < dashSkillAngle)
        Enqueue(new DashAction(InputType.Script));

    // Use Skill if available and aligned
    if (!api.MyRobot.Skill.IsSkillOnCooldown && angle < dashSkillAngle)
        Enqueue(new SkillAction(InputType.Script));

    // Maintain forward momentum
    if (api.MyRobot.LinearVelocity.magnitude < api.MyRobot.MoveSpeed * minAccelerationRatio)
        Enqueue(new AccelerateAction(InputType.Script));

    return BTNode.State.Success;
}
```

Logic:
1. If aligned well (< 10°) and dash ready → dash
2. If aligned well and skill ready → use skill
3. Always maintain speed
4. Always return Success

**4. Action 4: Idle**

**Goal:** Do nothing (placeholder)

```csharp
private BTNode.State Idle()
{
    return BTNode.State.Success; // Do nothing for now
}
```

Logic:
- Simply return Success
- Can be expanded for battle end handling

---

**Step 5: Executing the Tree**

**The Main Update Loop**

```csharp
public override void OnBotUpdate()
{
    ClearCommands();  // Clear previous frame's commands
    root.Tick();      // Execute the behavior tree
    Submit();         // Submit queued commands
}
```

Flow:
1. Clear old commands
2. Start at root node (Selector)
3. Tree evaluates top-to-bottom
4. First successful branch executes
5. Submit all queued actions

**Visual Tree Structure**

Execution Example: Enemy Far Away

```
                    [Selector]
                        |
        ┌───────────────┼───────────────┬──────┐
        ↓               ↓               ↓      ↓
    [Sequence]      [Sequence]      [Search] [Idle]
   Attack Check   Approach Check       ✅
        |               |
    ┌───┴───┐       ┌───┴───┐
    ↓       ↓       ↓       ↓
[InRange?][Attack] [InRange?][Approach]
    ❌              ❌

Result: Search executes
```

Execution Example: Enemy in Attack Range

```
                    [Selector]
                        |
        ┌───────────────┼───────────────┬──────┐
        ↓               ↓               ↓      ↓
    [Sequence]      [Sequence]      [Search] [Idle]
   Attack Check   Approach Check
        ✅
        |
    ┌───┴───┐
    ↓       ↓
[InRange?][Attack]
    ✅       ✅

Result: Attack executes
```

**Full Tree Evaluation**

```csharp
// Frame N: Enemy far away
root.Tick()
  → Selector tries children in order:
    1. Attack Sequence
       → IsEnemyInAttackRange? → False → Sequence fails
    2. Approach Sequence
       → IsEnemyInApproachRange? → False → Sequence fails
    3. Search Action
       → Search() → Turns toward enemy, accelerates → Success
  → Selector returns Success (found a working child)

// Frame N+1: Enemy in approach range
root.Tick()
  → Selector tries children in order:
    1. Attack Sequence
       → IsEnemyInAttackRange? → False → Sequence fails
    2. Approach Sequence
       → IsEnemyInApproachRange? → True → Sequence continues
       → Approach() → Turns and accelerates → Success
  → Selector returns Success

// Frame N+2: Enemy in attack range
root.Tick()
  → Selector tries children in order:
    1. Attack Sequence
       → IsEnemyInAttackRange? → True → Sequence continues
       → Attack() → Dash, skill, accelerate → Success
  → Selector returns Success
```

---

**Next Steps**

Some example of further improvements for this behavior tree bot are shown below. 

1. Add More Conditions

```csharp
private bool IsNearArenaEdge()
{
    float dist = Vector2.Distance(api.MyRobot.Position, api.BattleInfo.ArenaPosition);
    return dist > api.BattleInfo.ArenaRadius * 0.9f;
}

private bool IsLowHealth()
{
    return api.MyRobot.Health < 30f;
}
```

2. Defensive Behaviors

```csharp
root = new Selector(
    // NEW: Flee if low health
    new Sequence(
        new ConditionNode(IsLowHealth),
        new ActionNode(Flee)
    ),
    
    // Existing behaviors...
    new Sequence(
        new ConditionNode(IsEnemyInAttackRange),
        new ActionNode(Attack)
    ),
    // ... rest of tree
);
```

3. Decorators

Decorators modify child behavior:

```csharp
public class Inverter : BTNode
{
    private BTNode child;
    public Inverter(BTNode child) => this.child = child;
    
    public override State Tick()
    {
        var result = child.Tick();
        if (result == State.Success) return State.Failure;
        if (result == State.Failure) return State.Success;
        return result;
    }
}

// Usage: Check if NOT in range
new Inverter(new ConditionNode(IsEnemyInAttackRange))
```

4. Add Repeaters

```csharp
public class Repeat : BTNode
{
    private BTNode child;
    private int times;
    
    public Repeat(BTNode child, int times)
    {
        this.child = child;
        this.times = times;
    }
    
    public override State Tick()
    {
        for (int i = 0; i < times; i++)
        {
            var result = child.Tick();
            if (result == State.Failure) return State.Failure;
        }
        return State.Success;
    }
}
```

5. Parallel Nodes

Execute multiple children simultaneously:

```csharp
public class Parallel : BTNode
{
    public List<BTNode> children;
    public Parallel(params BTNode[] nodes) => children = new List<BTNode>(nodes);
    
    public override State Tick()
    {
        bool anyFailed = false;
        bool allSucceeded = true;
        
        foreach (var child in children)
        {
            var result = child.Tick();
            if (result == State.Failure) anyFailed = true;
            if (result != State.Success) allSucceeded = false;
        }
        
        if (anyFailed) return State.Failure;
        if (allSucceeded) return State.Success;
        return State.Running;
    }
}

// Usage: Attack while dodging
new Parallel(
    new ActionNode(Attack),
    new ActionNode(Dodge)
)
```

6. Add Logging

```csharp
public class LogAction : BTNode
{
    private BTNode child;
    private string label;
    
    public LogAction(BTNode child, string label)
    {
        this.child = child;
        this.label = label;
    }
    
    public override State Tick()
    {
        Logger.Info($"[BT] Executing: {label}");
        var result = child.Tick();
        Logger.Info($"[BT] {label} returned {result}");
        return result;
    }
}

// Usage:
new LogAction(new ActionNode(Attack), "Attack Behavior")
```

7. Visualize Execution

```csharp
private void LogTreeExecution(BTNode node, int depth = 0)
{
    string indent = new string(' ', depth * 2);
    Logger.Info($"{indent}→ {node.GetType().Name}");
}
```

Other things you can also implement: 
* Add a "Dodge" behavior when enemy dashes.
* Implement an "Inverter" decorator node.
* Create a "Parallel" node that executes multiple behaviors.
* Add a "Flee" behavior when near arena edge.

lastly, some tips: 

> [!NOTE]   
> Do:   
> * Keep actions simple: Each action should do one thing well.  
> * Use clear condition names: `IsEnemyInRange()` not `Check1()`.  
> * Build trees bottom-up: Test small branches before combining.  
> * Reuse conditions: Don't duplicate condition logic.  
> * Start shallow: Begin with simple tree, add depth later.  

> [!WARNING]  
> Don't:  
> * Too deep trees: Hard to understand and debug.   
> * Complex conditions: Keep boolean checks simple.   
> * Stateful actions: Actions should be self-contained.  
> * Side effects: Don't modify bot state in conditions.   
> * No fallback: Always have a default action.   

---

# 4. Fuzzy Logic Bot 

**Fuzzy Logic** allows reasoning with imprecise concepts like "close", "far", "fast", "slow" instead of binary true/false. It models how humans think: "The enemy is somewhat close and slightly to the left."

Advantages include smooth transitions with no sudden behavior changes, more human-like decision making that mimics natural reasoning, the ability to handle uncertainty and imprecise data, flexible rule evaluation where multiple rules can fire simultaneously, and intuitive rule definitions such as “IF distance is close AND angle is front THEN attack.”

However, it also has some limitations: harder to debug and requires careful design and tuning. 

Here are the differences between fuzzy and crisp: 
| Crisp Logic | Fuzzy Logic |
|-------------|-------------|
| Distance < 2.5 → TRUE | Distance = 0.7 "close", 0.3 "medium" |
| Temperature = 20°C | Temperature = 0.6 "warm", 0.4 "cool" |
| Binary: ON or OFF | Gradual: 0.0 to 1.0 |


Anyway, let's implement a fuzzy logic with this pipeline:

```
Input Values → Fuzzification → Rule Evaluation → Defuzzification → Actions
   (crisp)      (fuzzy sets)    (rule strength)    (crisp scores)    (execute)
```

Example Flow:
```
Distance = 3.5 units
    ↓
Fuzzification: "far" (0.7), "medium" (0.3), "close" (0.0)
    ↓
Rules: "IF far THEN turn" (strength 0.7)
       "IF medium THEN accelerate" (strength 0.3)
    ↓
Defuzzification: Turn (score 2.1), Accelerate (score 0.9)
    ↓
Execute: Turn (highest score), Accelerate (second highest)
```

**Core Concepts**

**1. Fuzzy Sets**

Instead of "close" or "far", we have degrees of membership:

```
Distance = 3.0 units might be:
- 0.2 "close"
- 0.8 "medium"
- 0.0 "far"
```

**2. Membership Functions**

Triangular function defines fuzzy set:

```
Membership Degree
    1.0 |      /\
        |     /  \
    0.5 |    /    \
        |   /      \
    0.0 |__/________\__
        0   2   4   6   (Distance)
           Center: 4
           Spread: 2
```

**Sugeno System**

The bot uses **Sugeno fuzzy inference**:
1. **Fuzzify** inputs into membership degrees.
2. **Evaluate** rules using minimum (AND) operator.
3. **Defuzzify** using weighted average.

> [!NOTE]  
> There are other fuzzy systems and membership shapes you may take a look into.   

---

**Step 1: Understanding Fuzzy Sets**

**Fuzzy Triangle Value**

```csharp
public class FuzzyTriangleValue
{
    public string Label;      // "close", "medium", "far"
    public float Center;      // Peak of triangle
    public float Spread;      // Width of triangle

    public float EvaluateSet(float input)
    {
        return Mathf.Clamp01(1f - Mathf.Abs(input - Center) / Spread);
    }
}
```

How it works:
```csharp
// Example: "close" with center=1.0, spread=0.6
FuzzyTriangleValue close = new("close", center: 1f, spread: 0.6f);

close.EvaluateSet(1.0f);  // Returns 1.0 (at peak)
close.EvaluateSet(0.7f);  // Returns 0.5 (halfway down)
close.EvaluateSet(0.0f);  // Returns 0.0 (outside range)
close.EvaluateSet(1.3f);  // Returns 0.5 (other side)
```

Formula:
```
μ(x) = max(0, 1 - |x - center| / spread)
```

**Fuzzy Triangle Set**

```csharp
public class FuzzyTriangleSet
{
    public string Name;                      // "distance_from_enemy"
    public List<FuzzyTriangleValue> Sets;   // [far, medium, close]

    public Dictionary<string, float> EvaluateMembership(float input)
    {
        var result = new Dictionary<string, float>();
        foreach (var category in Sets)
        {
            result[category.Label] = category.EvaluateSet(input);
        }
        return result;
    }
}
```

For example: 
```csharp
var distanceSet = new FuzzyTriangleSet("distance_from_enemy", new()
{
    new FuzzyTriangleValue("far",    center: 0f,  spread: 0.3f),
    new FuzzyTriangleValue("medium", center: 0.6f, spread: 0.25f),
    new FuzzyTriangleValue("close",  center: 1f,  spread: 0.6f)
});

// Evaluate for distance = 0.4 (normalized)
var membership = distanceSet.EvaluateMembership(0.4f);
// Result: { "far": 0.0, "medium": 0.2, "close": 0.0 }
```

---

**Step 2: Membership Functions**

**Distance From Enemy**

```csharp
new("distance_from_enemy", new()
{
    new FuzzyTriangleValue(label: "far",    center: 0f,  spread: 0.3f),
    new FuzzyTriangleValue(label: "medium", center: 0.6f, spread: 0.25f),
    new FuzzyTriangleValue(label: "close",  center: 1f,  spread: 0.6f),
})
```

**Visual:**
```
Membership
1.0 |  far       medium      close
    |\       /\    / \
0.5 | \     /  \ /    \
    |  \   /   / \     \
0.0 |___\_/_/_____X_____\
   0.0 0.3  0.6    1.0  (normalized)
```

*The diagram is not exactly correct. That is just to show a simple visualization. 

**Enemy Position**

```csharp
new("enemy_position", new()
{
    new FuzzyTriangleValue(label: "front",       center: 0,     spread: 0.25f),
    new FuzzyTriangleValue(label: "right",       center: -0.5f, spread: 0.25f),
    new FuzzyTriangleValue(label: "left",        center: 0.5f,  spread: 0.25f),
    new FuzzyTriangleValue(label: "back",        center: 1,     spread: 0.25f),
    new FuzzyTriangleValue(label: "front_left",  center: 0.25f, spread: 0.25f),
    new FuzzyTriangleValue(label: "front_right", center: -0.25f, spread: 0.25f),
    new FuzzyTriangleValue(label: "back_left",   center: 0.75f, spread: 0.25f),
    new FuzzyTriangleValue(label: "back_right",  center: -0.75f, spread: 0.25f),
})
```

**Enemy Side**

Show the normalized angle (0-1) indicating how "head-on" the enemy is. 

```csharp
new("enemy_side", new()
{
    new FuzzyTriangleValue(label: "behind", center: 0f,  spread: 0.4f),
    new FuzzyTriangleValue(label: "side",   center: 0.7f, spread: 0.3f),
    new FuzzyTriangleValue(label: "front",  center: 1f,  spread: 0.7f),
})
```

**Distance From Arena**

Detect when near edge to avoid falling off. 

```csharp
new("distance_from_arena", new()
{
    new FuzzyTriangleValue(label: "near_border",  center: 0f,  spread: 0.3f),
    new FuzzyTriangleValue(label: "close_border", center: 0.6f, spread: 0.2f),
    new FuzzyTriangleValue(label: "center",       center: 1f,  spread: 0.8f),
})
```

**Facing to Arena**

Check if facing toward or away from center. 

```csharp
new("facing_to_arena", new()
{
    new FuzzyTriangleValue("front",  center: -1f, spread: 1f),
    new FuzzyTriangleValue("behind", center:  1f, spread: 1f),
})
```

---

**Step 3: Fuzzy Rules**

**Rule Structure**

```csharp
public class SugenoRule
{
    public Dictionary<string, string> Conditions = new();  // IF part
    public ISumoAction Action;                              // THEN part
    public float CrispOutput;                               // Output score
}
```

**1. Rule 1: Avoid Arena Edge**

Reads as: "IF near border AND facing away THEN accelerate (toward center) with score 0.9".

```csharp
new SugenoRule {
    Conditions = new()
    {
        { "distance_from_arena", "near_border" },
        { "facing_to_arena", "front" },
    },
    Action = new TurnAction(InputType.Script, ActionType.Accelerate, 0.2f),
    CrispOutput = 0.9f
}
```

**2. Rule 2: Turn Toward Enemy (Back Left)**

Reads as: "IF enemy is behind-left THEN turn left for 0.65s with score 0.9".

```csharp
new SugenoRule {
    Conditions = new()
    {
        { "enemy_position", "back_left" },
    },
    Action = new TurnAction(InputType.Script, ActionType.TurnLeft, 0.65f),
    CrispOutput = 0.9f
}
```

**3. Rule 3: Attack When Close**

Reads as: "IF enemy is close AND in front THEN dash with score 5.0". 

```csharp
new SugenoRule {
    Conditions = new()
    {
        { "distance_from_enemy", "close" },
        { "enemy_side", "front" },
    },
    Action = new DashAction(InputType.Script),
    CrispOutput = 5f
}
```

**4. Rule 4: Use Skill**

Reads as: "IF enemy in front AND medium distance THEN use boost skill with score 1.0". 

```csharp
new SugenoRule {
    Conditions = new()
    {
        { "enemy_side", "front" },
        { "distance_from_enemy", "medium" },
    },
    Action = new SkillAction(InputType.Script, ActionType.SkillBoost),
    CrispOutput = 1f
}
```

---

**Step 4: Fuzzification**

**1. Input Preparation**

```csharp
public override void OnBotUpdate()
{
    ClearCommands();

    // 1. Calculate crisp inputs
    float distanceFromEnemy = api.DistanceNormalized();
    float enemyPosition = api.Angle() / 180;
    float enemySide = api.Angle(normalized: true);
    float distanceFromArena = api.Distance(targetPos: api.BattleInfo.ArenaPosition).magnitude 
                              / api.BattleInfo.ArenaRadius;

    var centerToMe = api.Distance(targetPos: api.MyRobot.Position, 
                                  oriPos: api.BattleInfo.ArenaPosition).normalized;

    var zRot = api.MyRobot.Rotation % 360f;
    if (zRot < 0) zRot += 360f;
    Vector2 facingDir = Quaternion.Euler(0, 0, zRot) * Vector2.up;

    var facingToOutside = Vector2.Dot(facingDir, centerToMe);

    // 2. Package inputs
    List<float> inputs = new() {
        distanceFromEnemy,
        enemyPosition,
        enemySide,
        distanceFromArena,
        facingToOutside
    };

    // 3. Run fuzzy system
    var result = Fuzzy.Run(inputs: inputs, topActionsNum: 2);
    // ... enqueue and submit
}
```

**2. Fuzzification Process**

```csharp
public virtual Dictionary<string, Dictionary<string, float>> Fuzzification(List<float> inputs)
{
    var result = new Dictionary<string, Dictionary<string, float>>();

    for (int i = 0; i < inputs.Count; i++)
    {
        result[Membership[i].Name] = Membership[i].EvaluateMembership(inputs[i]);
    }
    return result;
}
```

Example:
```
Input: distanceFromEnemy = 0.4 (normalized)

Output: {
    "distance_from_enemy": {
        "far": 0.0,
        "medium": 0.4,
        "close": 0.0
    }
}
```

---

**Step 5: Defuzzification**

**Rule Evaluation**

```csharp
public float GetOutputScore(
    Dictionary<string, Dictionary<string, float>> fuzzyInputs,
    out float strength)
{
    strength = 1f;
    
    // Evaluate each condition using AND (minimum)
    foreach (var (varName, label) in Conditions)
    {
        if (!fuzzyInputs.TryGetValue(varName, out var v) || 
            !v.TryGetValue(label, out float membershipMiu))
        {
            strength = 0f;
            return 0f;
        }
        strength *= membershipMiu;  // AND operation
    }
    
    return CrispOutput;
}
```

Example:
```
Rule: IF distance="close" AND enemy_side="front" THEN dash (output=5.0)

Fuzzy Inputs:
- distance="close": 0.7
- enemy_side="front": 0.9

Rule Strength = min(0.7, 0.9) = 0.7
Weighted Score = 0.7 * 5.0 = 3.5
```

**Defuzzification (Weighted Average)**

```csharp
public List<(ISumoAction action, float score)> Defuzzification(
    Dictionary<string, Dictionary<string, float>> inputResult)
{
    Dictionary<ISumoAction, (float sumWeightScore, float sumWeight)> actionMap = new();

    // Aggregate all rules for each action
    foreach (var rule in Rules)
    {
        float z = rule.GetOutputScore(inputResult, out float w);

        if (w > 0f)
        {
            if (!actionMap.TryGetValue(rule.Action, out var agg))
                agg = (0f, 0f);

            agg.sumWeightScore += w * z;  // Numerator
            agg.sumWeight += w;            // Denominator

            actionMap[rule.Action] = agg;
        }
    }

    // Calculate final scores
    List<(ISumoAction action, float score)> scoredActions = new();
    foreach (var (action, (wz, w)) in actionMap)
    {
        if (w > 0f)
            scoredActions.Add((action, wz / w));  // Weighted average
    }

    return scoredActions;
}
```

Example:
```
Action: TurnLeft

Rule 1: strength=0.7, output=1.0 → weighted=0.7
Rule 2: strength=0.3, output=0.9 → weighted=0.27

Final Score = (0.7 + 0.27) / (0.7 + 0.3) = 0.97 / 1.0 = 0.97
```

---

**Step 6: Implementation**

**Initialization**

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;
    Fuzzy.Rules.GenerateSugenoRule();        // Generate rule base
    Fuzzy.Membership.GenerateTriangular();   // Generate membership functions
}
```

**Main Update Loop**

```csharp
public override void OnBotUpdate()
{
    ClearCommands();

    // 1. Calculate crisp inputs (shown earlier)
    List<float> inputs = new() { /* ... */ };

    // 2. Run fuzzy system
    var result = Fuzzy.Run(inputs: inputs, topActionsNum: 2);

    // 3. Enqueue top actions
    foreach (var act in result)
    {
        // Skip if skill on cooldown
        if (act is SkillAction)
        {
            if (act.Type != DefaultSkillType.ToActionType() || 
                api.MyRobot.Skill.IsSkillOnCooldown)
            {
                continue;
            }
        }

        // Skip if dash on cooldown
        if (act.Type == ActionType.Dash && api.MyRobot.IsDashOnCooldown)
        {
            continue;
        }

        // Skip if turn already active
        if (act is TurnAction && api.IsActionActive(act))
        {
            continue;
        }

        Enqueue(act);
    }

    Submit();
}
```

Full execution flow:

```
Frame N:
    ↓
[Input Values]
- distanceFromEnemy = 0.4
- enemyPosition = 0.2
- enemySide = 0.8
- distanceFromArena = 0.9
- facingToOutside = -0.5
    ↓
[Fuzzification]
- distance_from_enemy: {"far": 0.0, "medium": 0.4, "close": 0.0}
- enemy_position: {"front": 0.2, "front_left": 0.8, ...}
- enemy_side: {"behind": 0.0, "side": 0.2, "front": 0.8}
- distance_from_arena: {"near_border": 0.0, "close_border": 0.0, "center": 0.9}
- facing_to_arena: {"front": 0.5, "behind": 0.0}
    ↓
[Rule Evaluation]
Rule: "IF enemy_position=front_left THEN TurnLeft"
  → strength = 0.8
  → score = 0.8 * 0.9 = 0.72

Rule: "IF distance_from_enemy=medium AND enemy_side=front THEN Accelerate"
  → strength = min(0.4, 0.8) = 0.4
  → score = 0.4 * 2.5 = 1.0
    ↓
[Defuzzification]
Actions ranked by score:
1. Accelerate: 1.0
2. TurnLeft: 0.72
3. ...
    ↓
[Action Selection]
Select top 2: Accelerate, TurnLeft
    ↓
[Execution]
Enqueue(AccelerateAction)
Enqueue(TurnLeft(0.3f))
Submit()
```

Finally, log the membership values for further analysis. 

```csharp
public override void OnBotUpdate()
{
    // ... inputs ...
    
    var fuzzified = Fuzzy.Fuzzification(inputs);
    
    foreach (var (varName, memberships) in fuzzified)
    {
        Logger.Info($"[Fuzzy] {varName}:");
        foreach (var (label, value) in memberships)
        {
            if (value > 0.1f)  // Only log significant values
                Logger.Info($"  {label}: {value:F2}");
        }
    }
}
```

Also log rule activations. 

```csharp
foreach (var rule in Rules)
{
    float z = rule.GetOutputScore(inputResult, out float w);
    if (w > 0.1f)
        Logger.Info($"[Rule] {rule.Action.Type} (strength: {w:F2}, score: {z:F2})");
}
```

---

**Next Steps**

Several improvements you can do: 

1. Add More Membership Functions

Try trapezoidal or Gaussian:

```csharp
public class FuzzyTrapezoidValue
{
    public float a, b, c, d;  // Trapezoid points
    
    public float EvaluateSet(float input)
    {
        if (input <= a || input >= d) return 0f;
        if (input >= b && input <= c) return 1f;
        if (input < b) return (input - a) / (b - a);
        return (d - input) / (d - c);
    }
}
```

2. Tune Membership Functions

Visualize and adjust:
- **Center**: Where peak membership occurs
- **Spread**: How wide the fuzzy set is
- **Overlap**: How much sets overlap (smooth vs crisp)

3. Add More Rules

```csharp
new SugenoRule {
    Conditions = new()
    {
        { "distance_from_arena", "near_border" },
        { "enemy_side", "behind" },
    },
    Action = new SkillAction(InputType.Script, ActionType.SkillStone),
    CrispOutput = 3f
}
```

4. Adjust Rule Outputs

Higher `CrispOutput` = higher priority:
- Defensive actions: 0.5 - 1.0
- Normal actions: 1.0 - 3.0
- Aggressive actions: 3.0 - 5.0
- Emergency actions: 5.0+

5. Add Dynamic Rule Weights

```csharp
public class SugenoRule
{
    public float BaseOutput;
    public Func<float> DynamicWeight;
    
    public float CrispOutput => BaseOutput * (DynamicWeight?.Invoke() ?? 1f);
}

// Usage: boost attack when low on time
new SugenoRule {
    Conditions = ...,
    Action = new DashAction(...),
    BaseOutput = 3f,
    DynamicWeight = () => timeRemaining < 30f ? 2f : 1f
}
```

Some tips: 

> [!NOTE]
> Do: 
> * Overlapping sets: Ensures smooth transitions. 
> * Clear labels: "close" not "set_1". 

> [!WARNING]
> Don't: 
> * Complex conditions**: Keep rules simple (2-3 conditions max). 
> * Ignoring normalization**: Inputs must be normalized (0-1). 

---

# 5. Utility AI Bot 

**Utility AI** evaluates all possible actions by calculating a **utility score** for each based on multiple **considerations**. The action with the highest score is selected.

Utility AI is useful because it provides flexibility, allowing developers to easily add, remove, or adjust considerations when designing behaviors. It is also transparent, since the calculated scores clearly show why a particular action was chosen. Additionally, Utility AI is dynamic because it naturally responds to changing conditions in the environment. 

The utility system is tunable as well, meaning response curves can be adjusted to fine-tune how the AI behaves. Finally, it enables emergent behavior, where complex and interesting actions arise from relatively simple rules and scoring mechanisms.

Example decision:

```
Current State:
- Enemy Distance: 0.8 (close)
- Enemy Angle: 0.3 (slightly off-center)
- Dash Ready: Yes

Action Scores:
- Dash:       0.85 ← BEST CHOICE
- Accelerate: 0.72
- Turn Left:  0.45
- Skill:      0.30

Selected: Dash
```

We will apply a simple utility AI pipeline as follow:

```
Game State → Considerations → Response Curves → Utility Score → Action
  (inputs)      (evaluate)      (transform)       (combine)    (execute)
```

Architecture:

```
UtilityAI
    ├── UtilityAction #1
    │   ├── Consideration A (inputs + curve)
    │   ├── Consideration B (inputs + curve)
    │   └── Final Score = A × B
    │
    ├── UtilityAction #2
    │   ├── Consideration C
    │   └── Final Score = C
    │
    └── Select Top N Actions by Score
```

There are some concepts or terms you must know. 

**Considerations**

A **consideration** evaluates one aspect of the game state:
- "How close is the enemy?"
- "Is my dash ready?"
- "Am I near the arena edge?"

**Response Curves**

A **response curve** transforms raw values (0-1) into utility scores (0-1):
- Linear: Direct relationship
- Exponential: Extreme values matter more
- Inverse: Lower input = higher utility

**Utility Score**

The final **utility score** combines all considerations:
```
Score = Consideration₁ × Consideration₂ × ... × Considerationₙ
```

---

**Step 1: Understanding Considerations**

**Consideration Types**

```csharp
public enum ConsiderationType
{
    DistanceFromCenter,       // How far from arena center
    DistanceToEnemy,          // How close to enemy
    EnemyInSideLeft,          // Enemy to the left side
    EnemyInSideRight,         // Enemy to the right side
    EnemyInFront,             // Enemy in front
    EnemyInBack,              // Enemy behind
    EnemyInFrontAndClose,     // Enemy close AND in front
    DashIsReady,              // Dash off cooldown
    SkillIsReady,             // Skill off cooldown
    NearArena,                // Near arena edge
    NotNearArena,             // Not near arena edge
}
```

**Consideration Class**

```csharp
[Serializable]
public class Consideration
{
    public List<ConsiderationType> InputType;           // What to evaluate
    public AnimationCurve ResponseCurve;                // How to score it

    public float Evaluate(Func<List<ConsiderationType>, float> evaluator)
    {
        float rawValue = evaluator.Invoke(InputType);   // Get raw value (0-1)
        return ResponseCurve.Evaluate(Mathf.Clamp01(rawValue));  // Transform
    }
}
```

---

**Step 2: Response Curves**

**Linear Curve**

```csharp
AnimationCurve.Linear(0f, 0f, 1f, 1f)
```

Visual:
```
Output
1.0 |           ╱
0.5 |        ╱
0.0 |     ╱
    └───────────── Input
    0.0       1.0
```

Use: Direct proportional relationship (e.g., "closer = better").

**Exponential Curve (Aggressive)**

```csharp
new AnimationCurve(
    new Keyframe(0f, 0f),
    new Keyframe(0.3f, 0.1f),
    new Keyframe(0.7f, 0.4f),
    new Keyframe(1f, 1f)
)
```

Visual:
```
Output
1.0 |             _╱
0.5 |        ____╱
0.0 |   ____╱
    └───────────── Input
    0.0       1.0
```

Use: Only high values matter (e.g., "only attack if very close")

**Inverse Curve (Defensive)**

```csharp
new AnimationCurve(
    new Keyframe(0f, 1f),
    new Keyframe(0.5f, 0.3f),
    new Keyframe(1f, 0f)
)
```

Visual:
```
Output
1.0 | ╲
0.5 |   ╲___
0.0 |       ╲___
    └───────────── Input
    0.0       1.0
```

Use: Lower values preferred (e.g., "flee when enemy close").

---

**S-Curve (Threshold)**

```csharp
new AnimationCurve(
    new Keyframe(0f, 0f),
    new Keyframe(0.4f, 0.1f),
    new Keyframe(0.6f, 0.9f),
    new Keyframe(1f, 1f)
)
```

Visual:
```
Output
1.0 |        ╱‾‾‾‾‾
0.5 |      ╱
0.0 | ___╱
    └───────────── Input
    0.0       1.0
```

Use: Sudden decision at threshold (e.g., "engage when close enough")

---

**Step 3: Utility Actions**

**Utility Action Structure**

```csharp
[Serializable]
public class UtilityAction
{
    public ISumoAction Action;                    // What to do
    public List<Consideration> Considerations;    // How to evaluate it

    public float Evaluate(Func<List<ConsiderationType>, float> evaluator)
    {
        float score = 1f;
        
        // Multiply all consideration scores
        foreach (var consideration in Considerations)
        {
            float value = consideration.Evaluate(evaluator);
            score *= value;

            if (score == 0f) break;  // Short-circuit if any is 0
        }
        
        return score;
    }
}
```

**Key Insight:** Multiplying scores means **all considerations must be satisfied** for high utility.

Example: Dash Action

```csharp
new UtilityAction {
    Action = new DashAction(InputType.Script),
    Considerations = new List<Consideration>
    {
        new Consideration {
            InputType = new() {
                ConsiderationType.EnemyInFront,
                ConsiderationType.DashIsReady,
                ConsiderationType.NotNearArena,
            },
            ResponseCurve = AnimationCurve.Linear(0f, 0f, 1f, 1f)
        }
    }
}
```

Evaluation:
```
EnemyInFront: 0.9
DashIsReady: 1.0
NotNearArena: 0.8

Score = (0.9 + 1.0 + 0.8) / 3 = 0.9   (average in Evaluator)
Curve = Linear(0.9) = 0.9
Final = 0.9
```

---

Example: Turn Left Action

```csharp
new UtilityAction {
    Action = new TurnAction(InputType.Script, ActionType.TurnLeft, 0.35f),
    Considerations = new List<Consideration>
    {
        new Consideration {
            InputType = new() { ConsiderationType.EnemyInSideLeft },
            ResponseCurve = AnimationCurve.Linear(0f, 0f, 1f, 1f)
        }
    }
}
```

Evaluation:
```
EnemyInSideLeft: 0.7

Score = 0.7
Curve = Linear(0.7) = 0.7
Final = 0.7
```

---

**Step 4: Evaluator Function**

**The Evaluator**

```csharp
public float Evaluator(List<ConsiderationType> types)
{
    float result = 0;

    float angleToEnemy = api.Angle();
    float distanceFromArena = api.Distance(targetPos: api.BattleInfo.ArenaPosition).magnitude;
    bool isNearArena = distanceFromArena >= (api.BattleInfo.ArenaRadius * 0.9f);
    
    foreach (var type in types)
    {
        switch (type)
        {
            case ConsiderationType.DistanceFromCenter:
                result += 1 - api.DistanceNormalized(targetPos: api.BattleInfo.ArenaPosition);
                break;
            
            case ConsiderationType.DistanceToEnemy:
                result += 1 - api.DistanceNormalized();
                break;
            
            case ConsiderationType.EnemyInFront:
                {
                    float angle = api.Angle(normalized: true);
                    result += angle > 0.7f ? angle : -1;
                    break;
                }
            
            case ConsiderationType.DashIsReady:
                result += api.MyRobot.IsDashOnCooldown ? -1 : 1;
                break;
            
            // ... more cases
        }
    }
    
    return result / types.Count;  // Average
}
```

Let's break it down. 

**Distance Evaluations**

```csharp
case ConsiderationType.DistanceToEnemy:
    result += 1 - api.DistanceNormalized();
    break;
```

Logic:
- Far (0.0 normalized) → score = 1 - 0.0 = 1.0 (high)
- Close (1.0 normalized) → score = 1 - 1.0 = 0.0 (low)

**Angular Evaluations**

```csharp
case ConsiderationType.EnemyInSideLeft:
    {
        float delta = Mathf.Abs(Mathf.DeltaAngle(90, angleToEnemy));
        result += Mathf.Clamp01((90 - delta) / 90);
        break;
    }
```

Logic:
- If angle = 90° (perfect left) → delta = 0 → score = 1.0
- If angle = 0° (front) → delta = 90 → score = 0.0
- If angle = 180° (back) → delta = 90 → score = 0.0

Visual (Top View):
```
              0° (front)
              |
   90° ───── bot ───── -90°
              |
            -+180° (back)
```

**Boolean Evaluations**

```csharp
case ConsiderationType.DashIsReady:
    result += api.MyRobot.IsDashOnCooldown ? -1 : 1;
    break;
```

Logic:
- Ready → +1 (encourage action)
- On cooldown → -1 (discourage action)

**Combined Evaluations**

```csharp
case ConsiderationType.EnemyInFrontAndClose:
    {
        float dist = 1 - api.DistanceNormalized();
        float angle = api.Angle(normalized: true);
        float val = (angle + dist) / 2;
        result += val > 0.8f ? val : -1;
        break;
    }
```

Logic:
- Both close AND in front → high score
- Either far OR not in front → negative score (discourage)

---

**Step 5: Action Selection**

The Run method flow: 
1. Evaluate every action's utility score.  
2. Attach reason strings (for debugging).  
3. Sort by score (descending).  
4. Return top N actions.  

```csharp
public List<(ISumoAction, float score, string Reason)> Run(int topNumAction = 2)
{
    List<(ISumoAction action, float score, string Reason)> result = new();

    // Evaluate all actions
    Actions.ForEach((x) =>
    {
        List<string> reasons = x.Considerations
            .Select((types) => string.Join(", ", types.InputType.Select(t => t.ToString())))
            .ToList();
        
        result.Add((x.Action, x.Evaluate(Evaluator), string.Join(":", reasons)));
    });

    // Return top N by score
    return result.OrderByDescending(x => x.score)
        .Take(topNumAction)
        .ToList();
}
```

Example Scoring: 

```
Frame N:

Action Evaluations:
- Dash:           0.85 (EnemyInFront, DashIsReady, NotNearArena)
- Accelerate:     0.72 (DistanceToEnemy, NotNearArena)
- Turn Left:      0.45 (EnemyInSideLeft)
- Turn Right:     0.38 (EnemyInSideRight)
- Skill (Boost):  0.30 (EnemyInFront, SkillIsReady)

Top 2 Selected:
1. Dash (0.85)
2. Accelerate (0.72)
```

---

**Step 6: Implementation**

**Initialization**

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;

    // Create utility system with evaluator
    utility = new UtilityAI(Evaluator);
    
    // Generate action library
    utility.Actions.GenerateUtilityAction();
}
```

**Action Library Generation**

```csharp
public static void GenerateUtilityAction(this List<UtilityAction> actions)
{
    actions.AddRange(new List<UtilityAction>
    {
        // Accelerate when enemy distant and not near edge
        new() {
            Action = new AccelerateAction(InputType.Script, 0.1f),
            Considerations = new List<Consideration>
            {
                new() {
                    InputType = new() {
                        ConsiderationType.DistanceToEnemy,
                        ConsiderationType.NotNearArena,
                    },
                    ResponseCurve = AnimationCurve.Linear(0f, 0f, 1f, 1f)
                }
            }
        },

        // Dash when enemy in front and dash ready
        new() {
            Action = new DashAction(InputType.Script),
            Considerations = new List<Consideration>
            {
                new() {
                    InputType = new() {
                        ConsiderationType.EnemyInFront,
                        ConsiderationType.DashIsReady,
                        ConsiderationType.NotNearArena,
                    },
                    ResponseCurve = AnimationCurve.Linear(0f, 0f, 1f, 1f)
                }
            }
        },

        // Turn left when enemy on left side
        new() {
            Action = new TurnAction(InputType.Script, ActionType.TurnLeft, 0.35f),
            Considerations = new List<Consideration>
            {
                new() {
                    InputType = new() { ConsiderationType.EnemyInSideLeft },
                    ResponseCurve = AnimationCurve.Linear(0f, 0f, 1f, 1f)
                }
            }
        },

        // Use skill when near arena edge
        new() {
            Action = new SkillAction(InputType.Script),
            Considerations = new List<Consideration>
            {
                new() {
                    InputType = new() {
                        ConsiderationType.SkillIsReady,
                        ConsiderationType.NearArena,
                    },
                    ResponseCurve = AnimationCurve.Linear(0f, 0f, 1f, 1f)
                }
            }
        },

        // Use skill when enemy close and in front
        new() {
            Action = new SkillAction(InputType.Script),
            Considerations = new List<Consideration>
            {
                new() {
                    InputType = new() {
                        ConsiderationType.EnemyInFrontAndClose,
                        ConsiderationType.SkillIsReady,
                    },
                    ResponseCurve = AnimationCurve.Linear(0f, 0f, 1f, 1f)
                }
            }
        }
    });
}
```

**Main Update Loop**

```csharp
public override void OnBotUpdate()
{
    ClearCommands();

    // 1. Run utility system
    var scoredActions = utility.Run(2);  // Get top 2 actions

    // 2. Filter and enqueue
    foreach (var (action, score, reason) in scoredActions)
    {
        // Skip if turn already active
        if (action is TurnAction && api.IsActionActive(action))
            continue;

        // Add debug info
        action.Reason = reason;
        Enqueue(action);
    }

    Submit();
}
```

Full execution flow: 

```
Frame N:

[Game State]
- Enemy Distance: 3.5 units (normalized: 0.4)
- Enemy Angle: 15° (front-ish)
- Dash Ready: Yes
- Near Arena: No (0.8 from center)

[Evaluate All Actions]

Action: Dash
  Consideration 1:
    - EnemyInFront: angle=15° → 0.9
    - DashIsReady: yes → 1.0
    - NotNearArena: 0.8 from center → 1.0
    - Average: (0.9 + 1.0 + 1.0) / 3 = 0.93
    - Curve: Linear(0.93) = 0.93
  Final Score: 0.93

Action: Accelerate
  Consideration 1:
    - DistanceToEnemy: 0.4 → 1-0.4 = 0.6
    - NotNearArena: 1.0
    - Average: (0.6 + 1.0) / 2 = 0.8
    - Curve: Linear(0.8) = 0.8
  Final Score: 0.8

Action: TurnLeft
  Consideration 1:
    - EnemyInSideLeft: angle=15° → delta=75° → (90-75)/90 = 0.16
  Final Score: 0.16

[Action Selection]
Top 2:
1. Dash (0.93)
2. Accelerate (0.8)

[Execute]
Enqueue(DashAction)
Enqueue(AccelerateAction)
Submit()
```

Don't forget the powerful logging. 

**Log Action Scores**

```csharp
public override void OnBotUpdate()
{
    var scoredActions = utility.Run(10);  // Get all actions
    
    Logger.Info("[Utility AI] Action Scores:");
    foreach (var (action, score, reason) in scoredActions)
    {
        Logger.Info($"  {action.Type}: {score:F2} ({reason})");
    }
    
    // Use top 2
    foreach (var (action, score, reason) in scoredActions.Take(2))
    {
        action.Reason = reason;
        Enqueue(action);
    }
    
    Submit();
}
```

**Visualize Response Curves**

```csharp
// Unity Editor: Inspector shows AnimationCurve visually
[SerializeField] private AnimationCurve debugCurve;

void OnValidate()
{
    for (float x = 0f; x <= 1f; x += 0.1f)
    {
        Debug.Log($"Curve({x:F1}) = {debugCurve.Evaluate(x):F2}");
    }
}
```
---

**Next Steps**

Other improvements you can do: 

1. Add More Considerations

```csharp
case ConsiderationType.HealthPercentage:
    result += api.MyRobot.Health / api.MyRobot.MaxHealth;
    break;

case ConsiderationType.VelocityTowardEnemy:
    {
        Vector2 toEnemy = (api.EnemyRobot.Position - api.MyRobot.Position).normalized;
        float dot = Vector2.Dot(api.MyRobot.LinearVelocity.normalized, toEnemy);
        result += (dot + 1f) / 2f;  // Normalize -1..1 to 0..1
        break;
    }

case ConsiderationType.TimeRemaining:
    result += api.BattleInfo.TimeRemaining / api.BattleInfo.TotalTime;
    break;
```

2. Advanced Response Curves

**Exponential Boost:**
```csharp
// Only care if VERY close
new AnimationCurve(
    new Keyframe(0f, 0f, 0f, 0f),
    new Keyframe(0.8f, 0.2f, 2f, 2f),
    new Keyframe(1f, 1f, 3f, 0f)
)
```

**Boolean Threshold:**
```csharp
// Either 0 or 1, no middle ground
new AnimationCurve(
    new Keyframe(0f, 0f),
    new Keyframe(0.49f, 0f),
    new Keyframe(0.51f, 1f),
    new Keyframe(1f, 1f)
)
```

3. Multiple Considerations per Action

```csharp
new UtilityAction {
    Action = new DashAction(InputType.Script),
    Considerations = new List<Consideration>
    {
        // Must be close AND in front
        new Consideration {
            InputType = new() {
                ConsiderationType.EnemyInFrontAndClose,
                ConsiderationType.DashIsReady
            },
            ResponseCurve = AnimationCurve.Linear(0f, 0f, 1f, 1f)
        },
        
        // AND not near edge
        new Consideration {
            InputType = new() { ConsiderationType.NotNearArena },
            ResponseCurve = AnimationCurve.Linear(0f, 0f, 1f, 1f)
        }
    }
}

// Final Score = Consideration1 × Consideration2
```

4. Context-Aware Scoring

```csharp
case ConsiderationType.AggressiveContext:
    {
        bool winning = api.MyRobot.Health > api.EnemyRobot.Health;
        bool timeRunningOut = api.BattleInfo.TimeRemaining < 30f;
        
        if (winning && !timeRunningOut)
            result += 1.0f;  // Play aggressive
        else if (!winning && timeRunningOut)
            result += -1.0f; // Play desperate
        else
            result += 0.0f;  // Neutral
        break;
    }
```

---

5. Dynamic Action Generation

```csharp
// Generate turn actions for different angles
for (int angle = 15; angle <= 90; angle += 15)
{
    float duration = angle / api.MyRobot.RotateSpeed;
    
    actions.Add(new UtilityAction {
        Action = new TurnAction(InputType.Script, ActionType.TurnLeft, duration),
        Considerations = new List<Consideration> {
            new() {
                InputType = new() { ConsiderationType.EnemyInSideLeft },
                ResponseCurve = CreatePeakCurveAt(angle / 180f)
            }
        }
    });
}
```

---

Some tips. 

> [!NOTE]
> * Normalize inputs: Keep all values 0-1. 
> * Log scores: Debug why actions were chosen.
> * Balance considerations: Too many → always 0, too few → not nuanced. 
> * Start with linear curves and only add complexity when needed. 

> [!WARNING]
> * Only linear curves: Defeats the purpose of utility AI. 
> * Forgetting cooldowns: Check before queuing. 
> * Too many actions: Performance + hard to tune. 

---

# 6. Genetic Algorithm Bot

**Genetic Algorithms** or GA, are inspired by natural evolution. They create a population of potential solutions, evaluate them, and breed the best ones to create improved offspring - all happening **in real-time during each bot update**.

Why Use Genetic Algorithms?

Genetic Algorithms are adaptive methods that evolve strategies based on the current situation, allowing systems to improve their behavior without requiring pre-training. They learn during execution by evaluating the performance of different solutions and selecting the most effective ones. This makes them suitable for dynamic environments where conditions change frequently.

They also encourage exploration by generating new variations through crossover and mutation, which can lead to unexpected yet effective solutions. Because of this, Genetic Algorithms are robust for solving complex, multi-objective problems and can support real-time evolution, enabling strategies to continuously adapt to changing environments or opponent behaviors.

Natural Selection Analogy

Genetic Algorithms are inspired by natural selection in biological evolution. In this analogy, individuals represent genomes (possible solutions), survival of the fittest corresponds to fitness evaluation, and reproduction is modeled through crossover. Random mutations introduce variation, helping maintain diversity in the population.

Over time, these processes produce new generations of solutions that gradually improve. The environment that determines survival in nature is equivalent to the system’s context, such as the game state or opponent behavior, which influences which solutions perform best.

Let's see the overview of our GA implementation. 

**GA Bot Pipeline (Every Update)**

```
OnBotUpdate() Called
      ↓
Create Initial Population (40 genomes)
      ↓
┌─────────────────────────────────┐
│   FOR Each Generation (1-7)     │
│                                 │
│   1. Evaluate All Genomes       │
│      (simulate & score)         │
│   2. Sort by Fitness            │
│   3. Select Best 50%            │
│   4. Breed New Generation       │
│      - Crossover                │
│      - Mutation                 │
│                                 │
└─────────────────────────────────┘
      ↓
Select Best Genome
      ↓
Execute Its Actions
      ↓
Submit()
```

**Core Concepts**

**1. Genome**

A **genome** represents a potential solution (bot strategy):

```csharp
public class AIBot_GA_Genome
{
    public float[] weights;    // One weight per possible action
    public float fitness;      // How good is this genome?
}
```

**Example Genome:**
```
Possible Actions:
[0] TurnLeft (0.1s)   → weight: 0.8
[1] TurnLeft (0.3s)   → weight: -0.3
[2] TurnRight (0.1s)  → weight: 0.5
[3] Accelerate (0.1s) → weight: 0.9  ← HIGHEST
[4] Dash              → weight: 0.7

Best Action: Accelerate (weight 0.9)
```

**2. Population**

A **population** is a collection of genomes:

```csharp
List<AIBot_GA_Genome> population = new();

// Create 40 random genomes
for (int i = 0; i < 40; i++)
{
    population.Add(new AIBot_GA_Genome());
}
```

**Why Multiple Genomes?**
- Explore different strategies simultaneously
- Avoid local optima (getting stuck in "good enough" solutions)
- Increase chance of finding optimal strategy

**3. Fitness Function**

**Fitness** measures how good a genome is:

```csharp
fitness = angleScore + distanceScore + bonuses - penalties
```

**Higher fitness = better strategy**

**4. Selection**

Keep the **best performers**, discard the rest:

```csharp
population.Sort((a, b) => b.fitness.CompareTo(a.fitness));

// Keep top 50%
List<AIBot_GA_Genome> survivors = population.Take(20).ToList();
```

**5. Crossover (Breeding)**

Combine two parent genomes to create offspring:

```csharp
Parent A: [0.8, -0.3,  0.5,  0.9]
Parent B: [0.2,  0.7, -0.1,  0.4]
          ─────────────────────────
Child:    [0.8,  0.7,  0.5,  0.4]
           ↑A   ↑B    ↑A    ↑B
```

**6. Mutation**

Add random changes to prevent stagnation:

```csharp
weights[i] += Random.Range(-mutationRate, mutationRate);
```

**Before:** `[0.8, 0.7, 0.5, 0.4]`  
**After:**  `[0.9, 0.6, 0.5, 0.5]` (with mutationRate = 0.5)

**The Evolution Cycle**

```
Generation 1: Random population
   ↓
Evaluate fitness (who performs best?)
   ↓
Select best 50%
   ↓
Breed new generation (crossover + mutation)
   ↓
Generation 2: Mix of good parents + mutated children
   ↓
Repeat...
   ↓
Generation 7: Highly optimized population
   ↓
Use the BEST genome's strategy
```

Now that you have understand the concept and terms in GA, let's go deeper into the implementation. 

---

**1. Step1: Setup GA bot script**

```csharp
using System.Collections.Generic;
using System.Linq;
using SumoCore;
using SumoInput;
using SumoManager;
using UnityEngine;

namespace SumoBot.EA.GA
{
    public class AIBot_EA_GA : Bot
    {
        public AIBot_EA_GA_Config config = new();

        public override string ID => config.Name;
        public override SkillType DefaultSkillType => config.DefaultSkillType;

        private List<AIBot_GA_Genome> population = new();
        private AIBot_GA_Genome brain;
        private SumoAPI api;

        public override void OnBotInit(SumoAPI botAPI)
        {
            api = botAPI;
        }

        public override void OnBotUpdate()
        {
            // Evolve and find best strategy
            brain = Run();
            
            // Get best actions
            List<ISumoAction> actions = brain.GetBestAction(config.ActionsPerInterval);
            
            // Execute
            actions.ForEach(action => Enqueue(action));
            Submit();
        }

        public override void OnBotCollision(BounceEvent bounceEvent)
        {
            ClearCommands();
        }

        public override void OnBattleStateChanged(BattleState state, BattleWinner? winner) { }

        // ... Evaluate() and Run() methods from above
    }
}
```

Default configuration for our GA bot. 

```csharp
[System.Serializable]
public class AIBot_EA_GA_Config
{
    public int PopulationSize = 40;        // Number of genomes per generation
    public int GenerationCount = 7;        // How many evolution cycles
    public float MutationRate = 0.5f;      // How much random change
    public int ActionsPerInterval = 2;     // Actions to execute per update
    public string Name = "Bot_GA";
    public SkillType DefaultSkillType = SkillType.Boost;
}
```

**Tuning Tips:**
- **PopulationSize**: Larger = more exploration but slower
- **GenerationCount**: More generations = better solutions but slower
- **MutationRate**: Higher = more exploration, lower = more exploitation
- **ActionsPerInterval**: How many actions to execute (1-3 recommended)

---

**Step 2: Genome Representation**

**Genome Class**

```csharp
public class AIBot_GA_Genome
{
    public float[] weights = new float[PossibleActions.Count];
    public float fitness;

    // Constructor initializes with random weights
    public AIBot_GA_Genome()
    {
        for (int i = 0; i < weights.Length; i++)
        {
            weights[i] = Random.Range(-1f, 1f);
        }
    }
}
```

---

**Possible Actions**

```csharp
public static List<ISumoAction> PossibleActions = new() 
{
    new TurnAction(InputType.Script, ActionType.TurnLeft, 0.1f),
    new TurnAction(InputType.Script, ActionType.TurnLeft, 0.3f),
    new TurnAction(InputType.Script, ActionType.TurnRight, 0.1f),
    new TurnAction(InputType.Script, ActionType.TurnRight, 0.3f),
    new AccelerateAction(InputType.Script, 0.1f),
    new AccelerateAction(InputType.Script, 0.2f),
    new AccelerateAction(InputType.Script, 0.3f),
    new DashAction(InputType.Script),
    new SkillAction(InputType.Script),
};
```

**Design Choice:**
- Multiple turn durations (0.1s, 0.3s) for fine vs coarse adjustments
- Multiple accelerate durations for distance control
- Dash and Skill for special moves

**Getting Best Action**

```csharp
public List<ISumoAction> GetBestAction(int amount = 1)
{
    List<ISumoAction> actions = new();
    
    // Find indices of highest weights
    var sortedIndices = weights
        .Select((weight, index) => (weight, index))
        .OrderByDescending(x => x.weight)
        .Select(x => x.index)
        .Take(amount);
    
    foreach (var index in sortedIndices)
    {
        actions.Add(PossibleActions[index]);
    }
    
    return actions;
}
```

Example:
```
Weights: [0.8, -0.3, 0.5, 0.9, 0.7, -0.1, 0.2, 0.6, 0.4]
         
Top 2 Weights: 0.9 (index 3), 0.8 (index 0)

Actions:
- PossibleActions[3] = Accelerate (0.1s)
- PossibleActions[0] = TurnLeft (0.1s)
```

---

**Step 3: Fitness Evaluation**

**Fitness Function**

```csharp
public float Evaluate(AIBot_GA_Genome genome)
{
    float fitness = 0f;

    // Get the actions this genome suggests
    List<ISumoAction> actions = genome.GetBestAction(config.ActionsPerInterval);

    foreach (var action in actions)
    {
        // Simulate where this action would take us
        (Vector2 aiPos, float aiDir) = api.Simulate(new() { action });

        // ===== PENALTY: Falling off arena =====
        if (api.Distance(api.BattleInfo.ArenaPosition, aiPos).magnitude 
            > api.BattleInfo.ArenaRadius)
        {
            return -999f;  // Terrible strategy!
        }

        // ===== BONUS: Using abilities when available =====
        if (action is DashAction && api.CanExecute(action))
        {
            fitness += 2f;
        }

        if (action is SkillAction && api.CanExecute(action))
        {
            fitness += 2f;
        }

        // ===== CORE SCORING: Position quality =====
        
        // How well aligned with enemy after action?
        float angleScore = api.Angle(oriPos: aiPos, oriRot: aiDir, normalized: true);
        
        // How close to enemy after action?
        float distScore = 1 - api.DistanceNormalized(oriPos: aiPos);

        fitness += angleScore + distScore;
    }

    genome.fitness = fitness;
    return fitness;
}
```

**Fitness Breakdown**

**1. Angle Score (0.0 - 1.0)**

```csharp
float angleScore = api.Angle(oriPos: aiPos, oriRot: aiDir, normalized: true);
```

- **1.0**: Facing directly at enemy (perfect)
- **0.5**: 90° off from enemy
- **0.0**: Perpendicular to enemy

**2. Distance Score (0.0 - 1.0)**

```csharp
float distScore = 1 - api.DistanceNormalized(oriPos: aiPos);
```

- **1.0**: Touching the enemy (very close)
- **0.5**: Medium distance
- **0.0**: Far from enemy

**3. Bonuses**

| Condition | Bonus |
|-----------|-------|
| Use dash when available | +2.0 |
| Use skill when available | +2.0 |

**4. Penalties**

| Condition | Penalty |
|-----------|---------|
| Fall off arena | -999.0 (disqualify) |

Example Fitness Calculation: 

```
Genome suggests: [Accelerate(0.2s), Dash]

Action 1: Accelerate(0.2s)
  Simulate → New Position: (2.5, 1.0), New Rotation: 45°
  Angle Score: 0.9 (facing enemy well)
  Distance Score: 0.7 (closer to enemy)
  Bonus: 0 (just accelerate)
  Subtotal: 1.6

Action 2: Dash
  Simulate → New Position: (3.0, 1.5), New Rotation: 45°
  Angle Score: 0.95 (facing enemy better)
  Distance Score: 0.85 (very close to enemy)
  Bonus: 2.0 (can execute dash)
  Subtotal: 3.8

Total Fitness: 1.6 + 3.8 = 5.4
```

---

**Step 4: Selection and Breeding**

**1. Selection (Survival of the Fittest)**

```csharp
// Evaluate all genomes
foreach (var genome in population)
{
    Evaluate(genome);
}

// Sort by fitness (best first)
population.Sort((a, b) => b.fitness.CompareTo(a.fitness));

// Example sorted population:
// population[0]  → fitness: 5.4  ← BEST
// population[1]  → fitness: 4.8
// ...
// population[19] → fitness: 2.1  ← 50th percentile
// population[20] → fitness: 1.5  ← Dies out
// ...
// population[39] → fitness: -2.3 ← WORST (dies out)
```

---

**2. Crossover (Breeding)**

```csharp
public static AIBot_GA_Genome Crossover(AIBot_GA_Genome a, AIBot_GA_Genome b)
{
    var child = new AIBot_GA_Genome();
    
    for (int i = 0; i < child.weights.Length; i++)
    {
        // Randomly pick from parent A or B
        child.weights[i] = Random.value < 0.5f ? a.weights[i] : b.weights[i];
    }
    
    return child;
}
```

Example:
```
Parent A: [ 0.8, -0.3,  0.5,  0.9,  0.7]
Parent B: [ 0.2,  0.7, -0.1,  0.4,  0.3]
          ────────────────────────────────
Pick:     [  A    B     A     B     A  ]
Child:    [ 0.8,  0.7,  0.5,  0.4,  0.7]
```

**Why Random Selection?**
- Preserves good traits from both parents
- Creates diverse offspring
- Balances exploitation and exploration

**3. Creating Next Generation**

```csharp
List<AIBot_GA_Genome> nextGen = new();

// Strategy: Keep best 50%, breed new 50%
for (int i = 0; i < config.PopulationSize / 2; i++)
{
    // 1. Elite: Keep the best performers unchanged
    nextGen.Add(population[i].Clone());

    // 2. Offspring: Breed two good parents
    var child = AIBot_GA_Genome.Crossover(
        population[i],  // Best parent
        population[Random.Range(0, config.PopulationSize / 2)]  // Another good parent
    );

    // 3. Mutate child for diversity
    child.Mutate(config.MutationRate);
    
    nextGen.Add(child);
}

population = nextGen;
```

**Result:**
- 20 elite genomes (unchanged)
- 20 mutated offspring (from crossover)

---

**Step 5: Mutation**

**Mutation Function**

```csharp
public void Mutate(float rate)
{
    for (int i = 0; i < weights.Length; i++)
    {
        // Add random noise
        weights[i] += Random.Range(-rate, rate);
    }
}
```

Example: 

```
Before Mutation (mutationRate = 0.5):
[ 0.8,  0.7,  0.5,  0.4,  0.2]

Random Changes:
[+0.3, -0.2, +0.1, -0.4, +0.5]

After Mutation:
[ 1.1,  0.5,  0.6,  0.0,  0.7]
```

Why Mutation is Important? 

Without mutation, a population in a genetic algorithm tends to converge quickly to a local optimum and can become stuck in a “good enough” solution with little to no diversity in strategies—for example, repeatedly discovering a simple behavior like “always turn left.” With mutation, however, the algorithm can explore new strategies and maintain genetic diversity, which increases the chance of discovering more effective behaviors, such as “turn left, then dash.” 

The mutation rate also affects how the search behaves: a low mutation rate (0.1–0.3) promotes stability and focuses on exploiting known good solutions, a medium rate (0.4–0.6) balances exploration and exploitation, while a high rate (0.7–1.0) encourages aggressive exploration but can lead to unstable or inconsistent results.

---

**Step 6: Evolution Loop**

**The Complete Run Method**

```csharp
public AIBot_GA_Genome Run()
{
    // 1. Initialize random population
    for (int i = 0; i < config.PopulationSize; i++)
    {
        population.Add(new AIBot_GA_Genome());
    }

    // 2. Evolve for N generations
    for (int gen = 0; gen < config.GenerationCount; gen++)
    {
        // Evaluate all genomes
        foreach (var genome in population)
        {
            Evaluate(genome);
        }

        // Sort by fitness
        population.Sort((a, b) => b.fitness.CompareTo(a.fitness));

        // Create next generation
        List<AIBot_GA_Genome> nextGen = new();

        for (int i = 0; i < config.PopulationSize / 2; i++)
        {
            // Elite preservation
            nextGen.Add(population[i].Clone());

            // Crossover
            var child = AIBot_GA_Genome.Crossover(
                population[i],
                population[Random.Range(0, config.PopulationSize / 2)]
            );

            // Mutation
            child.Mutate(config.MutationRate);
            nextGen.Add(child);
        }

        population = nextGen;
    }

    // 3. Return the best genome
    return population[0];
}
```

**Main Update Loop**

```csharp
public override void OnBotUpdate()
{
    // Run evolution and get best genome
    brain = Run();
    
    // Get top N actions from best genome
    List<ISumoAction> actions = brain.GetBestAction(config.ActionsPerInterval);
    
    // Queue actions
    actions.ForEach(action => Enqueue(action));

    // Execute
    Submit();
}
```

**Evolution Timeline**

```
Frame 1: OnBotUpdate()
  ↓
Generation 0: Create 40 random genomes
  Average Fitness: 1.2
  Best: Genome #17 (fitness 2.8)

Generation 1: Evolve
  Keep: Top 20 genomes
  Breed: 20 children
  Average Fitness: 2.1
  Best: Genome #3 (fitness 4.2)

Generation 2: Evolve
  Average Fitness: 3.5
  Best: Genome #1 (fitness 5.6)

Generation 3-6: Continue evolving...

Generation 7: Final
  Average Fitness: 4.8
  Best: Genome #0 (fitness 6.3) ← USE THIS
  
Execute: TurnLeft(0.1s), Accelerate(0.2s)
Submit()
```

**Fitness Progression Graph**

```
Fitness
  6.0 |                              * (Gen 7 Best)
  5.0 |                      *     * *
  4.0 |              *   * *   * *
  3.0 |      *   * *   *
  2.0 |  * *   *
  1.0 |*
      └────────────────────────────────────
      Gen0 Gen1 Gen2 Gen3 Gen4 Gen5 Gen6 Gen7
```

Expected observation: Fitness improves as generations progress. If not, something is wrong. 

---

**Next Steps**

You can also improve your GA bot script with the following suggestions. 

1. Better Fitness Function

```csharp
// Add more factors
float edgeAvoidance = CalculateEdgeDistance();
float velocityScore = CalculateVelocityAlignment();
float timeBasedUrgency = GetTimeBasedModifier();

fitness += angleScore + distScore + edgeAvoidance + velocityScore + timeBasedUrgency;
```

2. Multi-Objective Fitness

```csharp
// Weighted objectives
float offensiveFitness = angleScore + distScore;
float defensiveFitness = edgeAvoidance + stabilityScore;
float tacticalFitness = abilityUsageScore;

fitness = (offensiveFitness * 0.6) + (defensiveFitness * 0.3) + (tacticalFitness * 0.1);
```

3. Tournament Selection

Instead of always picking top 50%, use tournaments:

```csharp
AIBot_GA_Genome TournamentSelection(int tournamentSize = 3)
{
    var tournament = new List<AIBot_GA_Genome>();
    
    for (int i = 0; i < tournamentSize; i++)
    {
        tournament.Add(population[Random.Range(0, population.Count)]);
    }
    
    return tournament.OrderByDescending(g => g.fitness).First();
}
```

4. Adaptive Mutation

Adjust mutation rate based on performance:

```csharp
float adaptiveMutationRate = config.MutationRate;

if (population.Average(g => g.fitness) < targetFitness)
{
    // Not finding good solutions → explore more
    adaptiveMutationRate *= 1.5f;
}
else
{
    // Found good solutions → exploit them
    adaptiveMutationRate *= 0.8f;
}
```

5. Elitism with Diversity

Keep best N genomes AND most diverse genomes:

```csharp
// Elite (best performers)
var elite = population.Take(5).ToList();

// Diversity (genomes different from elite)
var diverse = population
    .OrderByDescending(g => CalculateDiversity(g, elite))
    .Take(5)
    .ToList();

nextGen.AddRange(elite);
nextGen.AddRange(diverse);
```

Log Evolution Progress

```csharp
for (int gen = 0; gen < config.GenerationCount; gen++)
{
    // ... evolution code ...
    
    float avgFitness = population.Average(g => g.fitness);
    float maxFitness = population.Max(g => g.fitness);
    
    Logger.Info($"Gen {gen}: Avg={avgFitness:F2}, Max={maxFitness:F2}");
}
```

**Output:**
```
Gen 0: Avg=1.20, Max=2.80
Gen 1: Avg=2.10, Max=4.20
Gen 2: Avg=3.50, Max=5.60
Gen 3: Avg=4.10, Max=5.90
Gen 4: Avg=4.60, Max=6.10
Gen 5: Avg=4.80, Max=6.20
Gen 6: Avg=4.90, Max=6.30
```

Visualize Weights

```csharp
var best = population[0];
Logger.Info($"Best Genome Weights: {string.Join(", ", best.weights.Select(w => w.ToString("F2")))}");
```

Some tips. 

> [!NOTE] 
> Do:  
> * Balance population size and generations: More of both = better but slower.  
> * Tune mutation rate: Critical parameter for exploration.  
> * Normalize fitness scores: Makes comparison meaningful.  
> * Log evolution progress. 

> [!WARNING] 
> Don't  
> * Too few generations: No time to evolve.  
> * Too large population: Exceeds time budget.  
> * Zero mutation: Gets stuck in local optima.  

---

# 7. Monte Carlo Tree Search Bot 

**MCTS** is a search algorithm that builds a decision tree by **simulating** possible futures and **backpropagating** results. It balances exploring new strategies with exploiting known good ones.

It is a powerful decision-making method because it enables forward planning, allowing an AI to think several actions ahead before making a move. It is simulation-based, meaning it can test different strategies through simulated play before executing them in the actual environment. 

MCTS also builds an asymmetric search tree, focusing computational effort on the most promising branches rather than exploring every possibility equally. Using formulas such as the Upper Confidence Bound (UCB), it balances exploration and exploitation, ensuring the algorithm both investigates new options and refines known good strategies. 

As a result, the search tree gradually grows toward better strategies, making the system highly adaptive. MCTS has been used in many well-known applications, including systems like AlphaGo that defeated a world Go champion, as well as in game AI for chess, poker, and other strategy games, and in real-time planning systems.

Let's see the overview of MCTS pipeline.  
The key insight is that each iteration makes the tree "smarter" about which actions work best. 

```
OnBotUpdate() Called
      ↓
┌─────────────────────────────────┐
│   FOR 100 Iterations            │
│                                 │
│   1. SELECT: Pick promising     │
│      leaf node using UCB        │
│                                 │
│   2. EXPAND: Add child node     │
│      with new action            │
│                                 │
│   3. SIMULATE: Test action      │
│      sequence and score it      │
│                                 │
│   4. BACKPROPAGATE: Update      │
│      all ancestor nodes         │
│                                 │
└─────────────────────────────────┘
      ↓
Select Best Child (highest avg reward)
      ↓
Execute Its Actions
      ↓
Submit()
```

**Core Concepts**

**1. Tree Structure**

```
                    [Root]
                      |
        ┌─────────────┼─────────────┐
        |             |             |
    [TurnLeft]  [Accelerate]   [TurnRight]
        |             |             |
    ┌───┴───┐     ┌───┴───┐     ┌───┴───┐
    |       |     |       |     |       |
 [Accel] [Dash] [TurnL] [Dash] [Accel] [Dash]
```

- **Root**: Starting position (current game state)
- **Nodes**: Action sequences (e.g., "TurnLeft → Accelerate")
- **Edges**: Actions that lead to new states
- **Leaves**: Unexplored or terminal nodes

**2. Node Properties**

```csharp
public class EA_MCTS_Node
{
    public string ID;                      // "TurnLeft:Accelerate"
    public EA_MCTS_Node parent;            // Parent node
    public List<EA_MCTS_Node> children;    // Child nodes
    
    public int visits;                     // Times visited
    public float totalReward;              // Cumulative score
    public List<ISumoAction> actions;      // Action sequence
}
```

Example Node:
```
ID: "TurnLeft:Accelerate"
Actions: [TurnLeft(0.1s), Accelerate(0.3s)]
Visits: 15
TotalReward: 42.5
Average Reward: 42.5 / 15 = 2.83
```

**3. UCB (Upper Confidence Bound)**

The **UCB formula** decides which node to explore:

```
UCB(node) = (Exploitation) + (Exploration)

         = (totalReward / visits) + C * sqrt(log(parent.visits) / visits)
            ─────────────────────   ───────────────────────────────────
            How good is it?          How under-explored is it?
```

Components:
- **Exploitation**: Prefer nodes with high average reward
- **Exploration**: Prefer nodes visited less often
- **C**: Balance parameter (default: 1.41, √2)

**4. Action Sequences**

Unlike GA, MCTS builds **sequences** of actions:

```
Root
 ├─ TurnLeft (0.1s)                    ← Single action
 │   ├─ TurnLeft:Accelerate (0.1s)    ← Sequence of 2
 │   │   └─ TurnLeft:Accelerate:Dash  ← Sequence of 3
 │   └─ TurnLeft:Dash
 └─ Accelerate (0.3s)
     └─ Accelerate:TurnRight
```

**Why Sequences?**
- Plans multiple steps ahead
- Combines actions for better strategies
- Discovers synergies (e.g., "turn then dash")

---

**Step 1: Understanding the Tree**

**Tree Growth**

The tree grows more in promising directions towards the expected solution but of course it is asymetrical growth. 

```
Iteration 1:
    [Root]
      |
   [TurnLeft]  ← New leaf

Iteration 2:
    [Root]
      |
   [TurnLeft]
      |
   [Accelerate]  ← Expanded from TurnLeft

Iteration 3:
    [Root]
     / \
[TurnLeft] [Accelerate]  ← New branch

Iteration 10:
    [Root]
     /  |  \
   [T] [A] [D]
   / \  |  / \
  ...  ...  ...
```

**Node States**

| State | Description | Action |
|-------|-------------|--------|
| **Unexplored** | visits = 0 | Expand immediately |
| **Leaf** | No children yet | Candidate for expansion |
| **Internal** | Has children | Used for selection |
| **Terminal** | Fully expanded | No more expansion |

---

**Step 2: The Four Phases**

**1. Phase 1: SELECTION**

Walk down the tree using UCB to pick the most promising leaf.

```csharp
public EA_MCTS_Node Select(AI_MCTS_Config config)
{
    if (children.Count == 0) return this;  // Leaf node
    
    float C = config.UCBConstant;

    return children.OrderByDescending(child =>
    {
        if (child.visits == 0) return double.MaxValue;  // Prioritize unexplored
        
        float exploitation = child.totalReward / child.visits;
        double exploration = C * Math.Sqrt(Math.Log(visits + 1) / child.visits);
        
        return exploitation + exploration;
    }).FirstOrDefault();
}
```

Selection Example:
```
Current Node: Root (visits: 100)

Children:
1. TurnLeft    (visits: 30, reward: 60) → UCB = 2.0 + 1.41*√(log(100)/30) = 2.92
2. Accelerate  (visits: 50, reward: 80) → UCB = 1.6 + 1.41*√(log(100)/50) = 2.26
3. TurnRight   (visits: 20, reward: 30) → UCB = 1.5 + 1.41*√(log(100)/20) = 3.22 ← BEST

Select: TurnRight (highest UCB)
```

**2. Phase 2: EXPANSION**

Add a new child node with an unexplored action.

```csharp
public EA_MCTS_Node Expand(Dictionary<string, EA_MCTS_Node> AllNodes)
{
    // Find unexplored actions
    var unexploredActs = PossibleActions.Where(x =>
    {
        var newActNames = $"{ID}:{x.FullName}";
        return !AllNodes.ContainsKey(newActNames);
    }).ToList();

    if (unexploredActs.Count == 0)
        return null;  // Fully expanded

    // Pick random unexplored action
    var randomAction = unexploredActs[Random.Next(unexploredActs.Count)];
    
    // Create new node
    var newActs = new List<ISumoAction>(actions) { randomAction };
    string newActNames = $"{ID}:{randomAction.FullName}";

    EA_MCTS_Node newNode = new(this, newActs)
    {
        ID = newActNames
    };
    
    children.Add(newNode);
    AllNodes.Add(newActNames, newNode);
    
    return newNode;
}
```

Expansion Example:
```
Current Node: "TurnLeft"
  Actions: [TurnLeft(0.1s)]
  
Possible Next Actions:
- TurnLeft (0.3s)     ← Not tried yet
- Accelerate (0.1s)   ← Already has child
- Dash                ← Not tried yet

Random Selection: Dash

New Node: "TurnLeft:Dash"
  Actions: [TurnLeft(0.1s), Dash]
```

**Phase 3: SIMULATION**

Evaluate the new action sequence.

```csharp
public (float, float, float) Simulate(SumoAPI api, AI_MCTS_Config config)
{
    float bonusOrPenalty = 0;
    float angleScore = 0;
    float distScore = 0;

    foreach (var action in actions)
    {
        // Simulate action
        (Vector2 predPos, float predRot) = api.Simulate(new() { action });

        // Calculate position quality
        float preAngleScore = api.Angle(oriPos: predPos, oriRot: predRot, normalized: true);
        float preDistScore = 1 - api.DistanceNormalized(oriPos: predPos);

        angleScore += preAngleScore;
        distScore += preDistScore;

        // Bonuses for good actions
        if (action is AccelerateAction && preAngleScore > 0.85f)
        {
            bonusOrPenalty += 3f;
        }
        
        if (action is DashAction && !api.MyRobot.IsDashOnCooldown && preAngleScore > 0.95f)
        {
            bonusOrPenalty += 5f;
        }

        // Penalty for arena edge
        Vector2 distanceFromArena = api.Distance(
            targetPos: api.BattleInfo.ArenaPosition, 
            oriPos: predPos
        );

        if (distanceFromArena.magnitude >= api.BattleInfo.ArenaRadius)
        {
            bonusOrPenalty -= 100f;  // Fall off = very bad
        }
    }

    // Normalize by sequence length
    float normAngleScore = angleScore / actions.Count;
    float normDistScore = distScore / actions.Count;
    float normBonusOrPenalty = bonusOrPenalty / actions.Count;

    return (normAngleScore, normDistScore, normBonusOrPenalty);
}
```

---

**Phase 4: BACKPROPAGATION**

Update all ancestor nodes with the simulation result.

```csharp
public void Backpropagate((float, float, float) reward)
{
    visits++;
    totalReward += reward.Item1 + reward.Item2 + reward.Item3;
    
    // Recursively update parent chain
    parent?.Backpropagate(reward);
}
```

Backpropagation Example:
```
Simulated Node: "TurnLeft:Dash"
  Reward: (0.9, 0.7, 2.0) = 3.6

Update Node "TurnLeft:Dash":
  visits: 0 → 1
  totalReward: 0 → 3.6

Update Parent "TurnLeft":
  visits: 5 → 6
  totalReward: 12.0 → 15.6

Update Parent "Root":
  visits: 30 → 31
  totalReward: 80.0 → 83.6
```

---

**Step 3: Node Structure**

**Node Class**

```csharp
public class EA_MCTS_Node
{
    public string ID;
    public EA_MCTS_Node parent;
    public List<EA_MCTS_Node> children = new();
    
    // Statistics
    public int visits = 0;
    public float totalReward = 0f;
    public float angleScore = 0f;
    public float distScore = 0f;
    public float bonusOrPenalty = 0f;
    
    // Actions
    public List<ISumoAction> actions = new();
    
    // History (optional)
    public List<ISumoAction> goodAction;   // Last successful sequence
    public List<ISumoAction> badAction;    // Last failed sequence

    public EA_MCTS_Node(EA_MCTS_Node parent, List<ISumoAction> actions)
    {
        this.parent = parent;
        this.actions = actions;
    }
}
```

**Tree Initialization**

```csharp
private void InitNode()
{
    AllNodes.Clear();
    
    root = new EA_MCTS_Node(
        null,
        new List<ISumoAction>(PossibleActions),
        goodAction: lastActionsToEnemy,     // Bias toward previous success
        badAction: lastActionsFromEnemy     // Avoid previous failure
    )
    {
        ID = "Root"
    };
    
    root.Init(AllNodes);
}
```

---

**Step 4: UCB Formula**

**Mathematical Breakdown**

```
UCB(node) = X̄ + C * √(ln(N) / n)

Where:
- X̄ = Average reward (totalReward / visits)
- C = Exploration constant (default: 1.41)
- N = Parent's visit count
- n = Node's visit count
```

Why UCB Works? 

1. Exploitation Term: `X̄`

```
Node A: visits=10, totalReward=20 → X̄ = 2.0
Node B: visits=10, totalReward=35 → X̄ = 3.5 ← Better average

Exploitation prefers Node B
```

2. Exploration Term: `C * √(ln(N) / n)`

```
Parent visits N = 100

Node A: visits=50 → √(ln(100)/50) = 0.68
Node B: visits=10 → √(ln(100)/10) = 1.48 ← Less explored

Exploration prefers Node B
```

3. Combined

```
Node A: X̄=2.0, exploration=0.68 → UCB = 2.0 + 1.41*0.68 = 2.96
Node B: X̄=3.5, exploration=1.48 → UCB = 3.5 + 1.41*1.48 = 5.59 ← WINNER

Node B has both good average AND needs more exploration!
```

**Tuning C**

| C Value | Behavior |
|---------|----------|
| **C = 0** | Pure exploitation (greedy) |
| **C = 0.7** | Favor exploitation |
| **C = 1.41** | Balanced (√2, recommended) |
| **C = 2.0** | Favor exploration |
| **C = 5.0** | Heavy exploration |

---

## Step 5: Simulation and Evaluation

**Scoring System**

```csharp
float angleScore = 0;
float distScore = 0;
float bonusOrPenalty = 0;

foreach (var action in actions)
{
    (Vector2 predPos, float predRot) = api.Simulate(new() { action });
    
    // ===== BASE SCORES =====
    float preAngleScore = api.Angle(oriPos: predPos, oriRot: predRot, normalized: true);
    float preDistScore = 1 - api.DistanceNormalized(oriPos: predPos);
    
    angleScore += preAngleScore;
    distScore += preDistScore;
    
    // ===== SKILL BONUSES =====
    if (action.Type == ActionType.SkillBoost)
    {
        if (api.CanExecute(action))
            bonusOrPenalty += 10f;
        else
            bonusOrPenalty -= 0.1f;
    }
    
    // ===== DASH BONUSES =====
    if (action is DashAction && !api.MyRobot.IsDashOnCooldown)
    {
        if (preAngleScore > 0.95f)
            bonusOrPenalty += 5f;  // Well-aimed dash
    }
    
    // ===== TURN PENALTIES =====
    if (action is TurnAction)
    {
        if (api.Angle(normalized: true) > preAngleScore)
            bonusOrPenalty -= 5f;  // Turning away from enemy
    }
    
    // ===== ACCELERATE BONUSES =====
    if (action is AccelerateAction)
    {
        if (preAngleScore > 0.85f)
            bonusOrPenalty += 3f;  // Accelerating toward enemy
    }
    
    // ===== ARENA EDGE PENALTY =====
    Vector2 distanceFromArena = api.Distance(
        targetPos: api.BattleInfo.ArenaPosition, 
        oriPos: predPos
    );
    
    if (distanceFromArena.magnitude >= api.BattleInfo.ArenaRadius)
    {
        bonusOrPenalty -= 100f;  // Critical failure
    }
}

// Normalize by sequence length
float normAngleScore = angleScore / actions.Count;
float normDistScore = distScore / actions.Count;
float normBonus = bonusOrPenalty / actions.Count;

return (normAngleScore, normDistScore, normBonus);
```

Example Simulation:

```
Action Sequence: [TurnLeft(0.1s), Accelerate(0.2s), Dash]

Action 1: TurnLeft(0.1s)
  Predicted Position: (2.0, 1.5), Rotation: 50°
  Angle Score: 0.85
  Distance Score: 0.6
  Bonus: 0
  
Action 2: Accelerate(0.2s)
  Predicted Position: (2.5, 2.0), Rotation: 50°
  Angle Score: 0.92
  Distance Score: 0.75
  Bonus: +3 (well-aimed accelerate)
  
Action 3: Dash
  Predicted Position: (3.5, 2.5), Rotation: 50°
  Angle Score: 0.95
  Distance Score: 0.9
  Bonus: +5 (well-aimed dash)

Total:
  Angle: (0.85 + 0.92 + 0.95) / 3 = 0.91
  Distance: (0.6 + 0.75 + 0.9) / 3 = 0.75
  Bonus: (0 + 3 + 5) / 3 = 2.67

Final Reward: 0.91 + 0.75 + 2.67 = 4.33
```

---

**Step 6: Action Sequences**

**Building Sequences**

```
Root (no actions)
  ↓
First Level (1 action)
- TurnLeft(0.1s)
- TurnRight(0.1s)
- Accelerate(0.1s)
- Dash
  ↓
Second Level (2 actions)
- TurnLeft:TurnLeft
- TurnLeft:Accelerate ← Good combo!
- TurnLeft:Dash
- Accelerate:Accelerate
- Accelerate:Dash ← Good combo!
  ↓
Third Level (3 actions)
- TurnLeft:Accelerate:Dash ← Even better!
```

**Selecting Best Sequence**

```csharp
public EA_MCTS_Node GetBestChild()
{
    if (children.Count == 0) return null;

    var highest = children.OrderByDescending(child =>
    {
        double exploitation = child.totalReward / (child.visits + double.Epsilon);
        return exploitation;
    }).FirstOrDefault();

    // Recursively get deepest best node
    if (highest.children.Count == 0)
        return highest;
    
    return highest.GetBestChild();
}
```

Result: Returns the deepest node in the best branch!

**Main Decision Loop**

```csharp
EA_MCTS_Node Decide()
{
    // Run MCTS iterations
    for (int i = 0; i < config.Iterations; i++)
    {
        // 1. Select promising leaf
        EA_MCTS_Node selected = root.Select(config);
        
        // 2. Expand with new action
        var expanded = selected.Expand(AllNodes);
        
        if (expanded != null)
        {
            // 3. Simulate and evaluate
            var result = expanded.Simulate(api, config);
            
            // 4. Backpropagate results
            expanded.Backpropagate(result);
        }
    }
    
    // Get best action sequence
    EA_MCTS_Node bestChild = root.GetBestChild();
    
    if (bestChild == null) return null;
    
    // Check if score is too low (bad strategy)
    if (bestChild.totalReward <= config.ScoreLimit)
    {
        InitNode();  // Reset tree
        return null;
    }

    // Remember for next iteration
    lastActionsToEnemy = bestChild.actions;

    // Queue actions
    foreach (var act in bestChild.actions)
    {
        Enqueue(act);
    }
    
    return bestChild;
}
```

**Bot Implementation**

```csharp
using UnityEngine;
using System.Collections.Generic;
using SumoInput;
using SumoCore;
using SumoManager;

namespace SumoBot.EA.MCTS
{
    public class AIBot_EA_MCTS : Bot
    {
        public AI_MCTS_Config config = new();
        public override string ID => config.Name;
        public override SkillType DefaultSkillType => config.DefaultSkillType;

        private EA_MCTS_Node root;
        private SumoAPI api;
        private int elapsedInterval = 0;

        public override void OnBotInit(SumoAPI botAPI)
        {
            api = botAPI;
            InitNode();
        }

        public override void OnBotUpdate()
        {
            elapsedInterval++;

            // Periodically reset tree (fresh start)
            if (elapsedInterval >= config.ResetIterationAt)
            {
                elapsedInterval = 0;
                InitNode();
            }

            Decide();
            Submit();
        }

        public override void OnBotCollision(BounceEvent bounceEvent)
        {
            ClearCommands();
            InitNode();  // Collision = reset tree
        }

        public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
        {
            if (state == BattleState.Battle_Countdown)
            {
                InitNode();
            }
        }

        // ... InitNode() and Decide() from above
    }
}
```

---

## Next Steps

Some potential improvements for MCTS bot: 

1. Progressive Widening

Limit expansion to focus search:

```csharp
// Only expand if node has been visited enough
if (node.visits > Math.Pow(node.children.Count, 2))
{
    // Allow expansion
}
```

2. Rapid Action Value Estimation (RAVE)

Track individual action performance across tree:

```csharp
Dictionary<string, (float total, int count)> actionValues = new();

// Update on backprop
foreach (var action in node.actions)
{
    actionValues[action.FullName].total += reward;
    actionValues[action.FullName].count++;
}
```

3. Domain Knowledge

Bias initial values based on heuristics:

```csharp
public EA_MCTS_Node(EA_MCTS_Node parent, List<ISumoAction> actions, 
                     List<ISumoAction> goodAction = null)
{
    this.parent = parent;
    this.actions = actions;
    
    // Bias toward previously successful actions
    if (goodAction != null && SequenceMatches(actions, goodAction))
    {
        this.totalReward = 10;  // Optimistic initialization
        this.visits = 1;
    }
}
```

4. Transposition Tables

Cache node evaluations to avoid duplicate work:

```csharp
Dictionary<string, float> transpositionTable = new();

string stateHash = GetStateHash(position, rotation);
if (transpositionTable.ContainsKey(stateHash))
{
    return transpositionTable[stateHash];  // Reuse cached value
}
```

5. Parallelization

Run multiple MCTS iterations simultaneously (advanced):

```csharp
Parallel.For(0, config.Iterations, i =>
{
    // Each thread runs independent MCTS iteration
    // Merge results at the end
});
```

**Debugging & Tree Visualization**

```csharp
void VisualizeTree(EA_MCTS_Node node, int depth = 0)
{
    string indent = new string(' ', depth * 2);
    float avgReward = node.visits > 0 ? node.totalReward / node.visits : 0;
    
    Logger.Info($"{indent}{node.ID} (v:{node.visits}, r:{avgReward:F2})");
    
    foreach (var child in node.children.OrderByDescending(c => c.totalReward))
    {
        VisualizeTree(child, depth + 1);
    }
}
```

**Output:**
```
Root (v:100, r:3.2)
  TurnLeft (v:40, r:3.8)
    TurnLeft:Accelerate (v:20, r:4.2) ← Best path
      TurnLeft:Accelerate:Dash (v:10, r:5.1)
    TurnLeft:Dash (v:15, r:3.5)
  Accelerate (v:35, r:2.9)
  TurnRight (v:25, r:2.5)
```

**Iteration Logging**

```csharp
if (i % 20 == 0)  // Every 20 iterations
{
    var best = root.GetBestChild();
    Logger.Info($"Iter {i}: Best={best?.ID}, Reward={best?.totalReward:F2}");
}
```

---

Some tips. 

> [!NOTE]  
> Do:  
> * Balance iterations and depth: More iterations = better decisions, but slower.   
> * Cache tree between updates: Reuse previous work.   
> * Tune UCB constant: Critical for exploration.  
> * Prune unpromising branches early. 

> [!WARNING]
> Don't: 
> * Complex simulation: Exceeds time budget.   
> * Ignore terminal states: Misses critical failures.  
> * No diversity: Gets stuck in local optima.  

---

# 8. Neural Network Bot

This tutorial explains how `AIBot_NN.cs` works, block by block, for readers who are new to machine learning.

This script creates a Unity sumobot that:  

1. Reads the game state.  
2. Sends those values into a small neural network.  
3. Uses the neural network outputs to decide what actions to perform.
4. Trains the neural network during play using hand-crafted target values.
5. Optionally saves the trained model and logs training data.

In simple terms: The bot looks at the arena, guesses what to do, performs actions, and then slightly adjusts its neural network so it can make better guesses next time.

**Big Picture**

```text
+------------------+
|  Game State      |
|  - position      |
|  - angle         |
|  - distance      |
|  - cooldowns     |
+---------+--------+
          |
          v
+------------------+
|  Neural Network  |
|  Input -> Hidden |
|  -> Output       |
+---------+--------+
          |
          v
+------------------+
|  Bot Actions     |
|  - turn          |
|  - accelerate    |
|  - dash          |
|  - skill         |
+---------+--------+
          |
          v
+------------------+
|  Training Step   |
|  Compare output  |
|  with targets    |
|  then update     |
|  weights         |
+------------------+
```

---

**Machine Learning Idea Behind This Script**

Before reading the code, it helps to understand the core ML idea.

**1. Inputs**

The neural network needs numbers as input. In this script, those numbers describe the current state of the bot and its opponent.

Examples:  
- where the bot is
- what angle the bot should correct
- how far the enemy is
- whether dash or skill is on cooldown

**2. Outputs**

The neural network produces five output values. These represent action preferences.

- accelerate
- turn left
- turn right
- dash
- use skill

**3. Training**

The script also creates a target output array. This target is a rule-based answer to the question:

> “Given the current situation, what should the bot probably do?”

The network compares:

- what it predicted
- what the target says it should do

Then it updates internal weights using backpropagation.

This means the bot is not learning from reward signals like reinforcement learning. Instead, it is learning from target labels generated directly by the script.

That is closer to supervised learning.

---

**File Structure**

The file contains two classes:

1. `AIBot_NN`
2. `NeuralNetwork`

```text
AIBot_NN.cs
|
+-- AIBot_NN
|   |
|   +-- Bot setup
|   +-- Game loop update
|   +-- Decision making
|   +-- Training
|   +-- Logging and saving
|
+-- NeuralNetwork
    |
    +-- Initialize weights
    +-- Forward pass
    +-- Backpropagation training
    +-- Save and load model
```

**Part 1: Using Statements**

```csharp
using UnityEngine;
using SumoBot;
using SumoCore;
using SumoManager;
using SumoInput;
using System.IO;
using System;
```

These `using` statements import namespaces so the script can access Unity features, the sumobot framework, file handling, and standard C# utilities.

- `UnityEngine` gives access to Unity types like `Mathf`, `SerializeField`, and `Application`.
- `System.IO` allows reading and writing files.
- `System` provides utilities such as `Math`, `MathF`, and `Serializable`.
- The `Sumo...` namespaces provide the bot API and action system.

> [!NOTE]  
> Think of `using` statements as telling the script which toolboxes it can open.  

**Part 2: Class Declaration and Bot Identity**

```csharp
public class AIBot_NN : Bot
{
    #region Bot Template Properties
    public override string ID => "Bot_NN";
    public override SkillType DefaultSkillType => SkillType.Boost;
    private SumoAPI api;
    #endregion
```

This creates a bot class named `AIBot_NN` that inherits from `Bot`.

- `public class AIBot_NN : Bot`
  This bot uses the base behavior and lifecycle provided by the game framework.

- `public override string ID => "Bot_NN";`
  Gives the bot a unique identifier.

- `public override SkillType DefaultSkillType => SkillType.Boost;`
  Sets the bot's default skill to `Boost`.

- `private SumoAPI api;`
  Stores a reference to the game API so the bot can query the game state and act.

Visualization: 

```text
AIBot_NN
   |
   +-- inherits from Bot
   |
   +-- has ID: Bot_NN
   +-- has default skill: Boost
   +-- keeps API reference: api
```

> [!NOTE]  
> Inheritance means this class receives standard bot behavior from `Bot`, then customizes it.

**Part 3: Neural Network Configuration Variables**

```csharp
    #region NN Configs
    public bool loadModel = true;
    public bool saveModel = false;
    public string modelFileName = "NN_Model";
    public string csvLogFileName = "NN_LearningLog.csv";
    public float learningRate = 0.01f;
    public float maxEpisodeTime = 10f;
    public float angleThreshold = 10f;
    public int totalEpisodes = 0;

    public int input = 4; // Position X, Position Y, Angle, Distance Normalized
    public int hidden = 16; // Hidden layer size
    public int output = 5; // Accelerate, TurnLeft, TurnRight, Dash, Skill

    private NeuralNetwork NN;
    [SerializeField]
    private float timer = 0f;

    #endregion
```

This block defines all the settings for loading, saving, training, and structuring the neural network.

Important variables:

- `loadModel`
  If `true`, the bot tries to load a saved model instead of making a fresh one.

- `saveModel`
  If `true`, the bot saves the model when the battle ends or the application closes.

- `learningRate`
  Controls how strongly the weights are updated during training.

- `maxEpisodeTime`
  Defines how long one episode lasts before a reset counter is triggered.

- `angleThreshold`
  Used to decide when the bot is pointing close enough to the target to move forward or use abilities.

- `totalEpisodes`
  Counts how many episodes have completed.

**About the neural network size**

The intended design is:

- input layer: state features
- hidden layer: 16 neurons
- output layer: 5 action values

```text
Input Layer         Hidden Layer        Output Layer

[x]                 [o]                 [accelerate]
[y]      ------>    [o]      ------>    [turn left]
[angle]             [o]                 [turn right]
[distance]          [o]                 [dash]
[cooldown?]         ...                 [skill]
[cooldown?]         [o]
```

**Important observation**

There is a mismatch here:

```csharp
public int input = 4;
```

But later the script actually sends **6 input values** into the network:

- position X
- position Y
- angle
- normalized distance
- dash cooldown
- skill cooldown

The actual input being used is 4, after some little experiments. 

If `loadModel` is `false` and a new network is created with `input = 4`, but `Forward(inputs)` receives 6 values, the code becomes logically inconsistent and can fail or behave unpredictably depending on how the loops interact.
 
> [!NOTE]  
> In machine learning, input size must always match the number of features you provide.

---

**Part 4: Bot Initialization**

```csharp
    public override void OnBotInit(SumoAPI botAPI)
    {
        api = botAPI;

        //string path = Path.Combine(Application.persistentDataPath, modelFileName);
        string path = "ML/Models/NN/" + modelFileName;
        if (loadModel)
        {
            NN = NeuralNetwork.Load(path);
            Logger.Info($"Loaded NN from {path}");
            return;
        }
        else
        {
            // 4 Inputs: Position X, Position Y, Angle, Distance Normalized
            // 5 Outputs: Accelerate, TurnLeft, TurnRight, Dash, Skill 
            NN = new NeuralNetwork(input, hidden, output);
            Logger.Info("Created new NN");
        }

        totalEpisodes = 0;
    }
```

This method runs when the bot is initialized.  
1. Store the API reference.
2. Build the model path.
3. If `loadModel` is `true`, load a saved network from Unity `Resources`.
4. Otherwise, create a new network with random weights.
5. Reset the episode counter.

Visualization:

```text
OnBotInit
   |
   +-- save API reference
   |
   +-- loadModel ?
       |
       +-- yes -> load saved model
       |
       +-- no  -> create new random network
```

> [!NOTE]  
> A neural network starts with random weights if there is no saved model. At that point, its decisions are basically guesses.

**Important detail**

The load path is:

```text
ML/Models/NN/NN_Model
```

This matches how Unity `Resources.Load` works, where you usually omit the `.json` extension when loading a `TextAsset` from the `Resources` folder.

---

**Part 5: Per-Frame Update Loop**

```csharp
    public override void OnBotUpdate()
    {
        ThinkAndAct();

        Submit();

        timer += 0.1f;
        if (timer >= maxEpisodeTime)
        {
            ResetEpisode();
            Logger.Info($"Angle: {api.Angle()}, Dist: {api.Distance().magnitude} {api.Distance()}, DistN: {api.DistanceNormalized()}");
            Logger.Info($"MyPos: {api.MyRobot.Position}, MyRot: {api.MyRobot.Rotation}, EnemyPos: {api.EnemyRobot.Position}, EnemyRotation: {api.EnemyRobot.Rotation}");
        }
    }
```

This method runs repeatedly during the match.
1. Call `ThinkAndAct()` to decide what to do.
2. Call `Submit()` to send the queued actions to the game.
3. Increase the timer.
4. If the timer reaches the maximum episode time, reset the episode and log debug information.

Visualization: 

```text
Each update tick
   |
   +-- ThinkAndAct()
   +-- Submit()
   +-- timer += 0.1
   +-- if timer >= maxEpisodeTime
          |
          +-- ResetEpisode()
          +-- print debug info
```

### Beginner note

An "episode" is a chunk of experience. Here, it is time-based rather than ending only when the battle finishes.

### Technical note

The timer increases by a fixed `0.1f` each update instead of using Unity time like `Time.deltaTime`. That means episode length depends on how often `OnBotUpdate` is called by the game framework.

---

**Part 6: Handling Battle State Changes**

```csharp
    public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
    {
        Logger.Info($"{state}. Winner: {winner}");

        if (state == BattleState.Battle_End)
        {
            ClearCommands();
#if UNITY_EDITOR
            if (saveModel)
            {
                string path = "Assets/Resources/ML/Models/NN/" + modelFileName + ".json";
                NN.Save(path);
                Logger.Info($"Saved NN to {path}");
            }
#endif
        }
    }
```

This method reacts when the battle state changes.
- Log the current battle state and winner.
- If the battle ended:
  - clear queued commands
  - save the model if running in the Unity Editor and `saveModel` is enabled

Why the `UNITY_EDITOR` check exists?

The save operation is only compiled in the editor. This is often done to avoid platform-specific file handling issues in builds.

Visualization:

```text
Battle state changes
   |
   +-- log state
   +-- if Battle_End
          |
          +-- clear commands
          +-- if saveModel
                 |
                 +-- save JSON model file
```

---

**Part 7: Collision Handling**

```csharp
    public override void OnBotCollision(BounceEvent bounceEvent)
    {
        ClearCommands();
    }
```
When the bot collides with something, it clears queued commands.

If the bot is already committed to actions and a collision changes the situation suddenly, clearing commands helps prevent stale actions from continuing. This is a simple safety behavior rather than machine learning.

---

**Part 8: The Main AI Method - `ThinkAndAct()`**

This is the most important part of the script.

**Part 8.1: Reading Inputs From the Game**

```csharp
    private void ThinkAndAct()
    {
        float posX = api.MyRobot.Position.x / api.BattleInfo.ArenaRadius;
        float posY = api.MyRobot.Position.y / api.BattleInfo.ArenaRadius;
        float angle = api.Angle();
        float distanceNormalized = api.DistanceNormalized();
        float isDashCD = api.MyRobot.IsDashOnCooldown ? 1f : 0f;
        float isSkillCD = api.MyRobot.Skill.IsSkillOnCooldown ? 1f : 0f;
```

This section gathers the current state of the bot.

**Input meanings**

- `posX`
  Bot X position, normalized by arena radius.

- `posY`
  Bot Y position, normalized by arena radius.

- `angle`
  The angle difference used for aiming or steering.

- `distanceNormalized`
  The distance to the target in normalized form.

- `isDashCD`
  `1` if dash is on cooldown, otherwise `0`.

- `isSkillCD`
  `1` if skill is on cooldown, otherwise `0`.

Normalization keeps values in a smaller and more consistent range. Neural networks usually train better when inputs are not wildly different in scale.

Visualization: 

```text
Raw game data
   |
   +-- position x
   +-- position y
   +-- angle
   +-- distance
   +-- dash cooldown
   +-- skill cooldown
   |
   v
Normalized numeric features
```

**Part 8.2: Building the Input Array and Running the Network**

```csharp
        // Get inputs and outputs for NN
        // [Edit later] Consider to use IsDashCD and IsSkillCD as inputs too
        float[] inputs = new float[] { posX, posY, angle, distanceNormalized, isDashCD, isSkillCD };

        float[] outputs = NN.Forward(inputs);
```

This creates the input vector and passes it through the neural network.

The comment says cooldown inputs may be used later, but they are already being used now.

**Interpretation**

The array `inputs` is the feature vector.

The line:

```csharp
float[] outputs = NN.Forward(inputs);
```

means:

> "Take the current game state and let the neural network produce action scores."

Visualization:

```text
inputs = [posX, posY, angle, distance, dashCD, skillCD]
                     |
                     v
             NeuralNetwork.Forward
                     |
                     v
outputs = [accel, left, right, dash, skill]
```

**Part 8.3: Reading the Output Values**

```csharp
        float accelerate = outputs[0];      // 0 to 1
        float turnLeft = outputs[1];        // -1 to 1
        float turnRight = outputs[2];       // -1 to 1
        float dash = outputs[3];          // 0 or 1
        float skill = outputs[4];         // 0 or 1

        float angleInDur = Mathf.Abs(angle) / api.MyRobot.RotateSpeed;
```

This translates the neural network output array into named variables.

Meaning of outputs: 

- `accelerate`
  How strongly the bot wants to move forward.

- `turnLeft`
  How strongly the bot wants to turn left.

- `turnRight`
  How strongly the bot wants to turn right.

- `dash`
  Whether the bot wants to dash.

- `skill`
  Whether the bot wants to use its skill.

- `angleInDur`
  This estimates turn duration from angle difference and rotate speed.

> [!NOTE]  
> The network does not directly return action objects. It only returns numbers. The script still needs to convert those numbers into actual game commands.

**Part 8.4: Turning Logic**

```csharp
        if (angle > 0 && turnLeft > 0.05f)
        {
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, Mathf.Max(0.1f, Mathf.Clamp01(angleInDur))));
        }
        else if (angle < 0 && turnRight > 0.05f)
        {
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, Mathf.Max(0.1f, Mathf.Clamp01(angleInDur))));
        }
```

This decides whether to turn left or right.  
- If the angle is positive and the network gives a sufficiently strong `turnLeft` output, the bot turns left.
- If the angle is negative and the network gives a sufficiently strong `turnRight` output, the bot turns right.

The script uses the angle sign to decide the correct direction. The network output acts more like a permission or confidence value.

Visualization: 

```text
if angle > 0
   and network says left strongly enough
      -> turn left

if angle < 0
   and network says right strongly enough
      -> turn right
```

This means the network is not fully free to control turning direction. Some decision logic is still hard-coded.

---

**Part 8.5: Forward Movement Logic**

```csharp
        if (Mathf.Abs(angle) < angleThreshold && accelerate > 0.05f)
        {
            Enqueue(new AccelerateAction(InputType.Script, Mathf.Max(0.1f, Mathf.Clamp01(accelerate))));
        }
```

The bot only accelerates when:  
- it is roughly facing the correct direction
- the network output says acceleration should happen

If the bot accelerates while facing the wrong direction, it may move badly or waste time.

Visualization: 

```text
Is angle close enough?
   |
   +-- no  -> do not accelerate
   +-- yes -> check network accelerate output
                |
                +-- strong enough -> accelerate
```

**Part 8.6: Dash and Skill Logic**

```csharp
        if (!api.MyRobot.IsDashOnCooldown && dash > 0.05f)  // && angle < dashSkillAngle
        {
            Enqueue(new DashAction(InputType.Script));
        }
        if (!api.MyRobot.Skill.IsSkillOnCooldown && skill > 0.05f) // && angle < dashSkillAngle
        {
            if (DefaultSkillType == SkillType.Boost || (DefaultSkillType == SkillType.Stone && api.DistanceNormalized(api.MyRobot.Position, api.BattleInfo.ArenaPosition) > 0.8f))
            {
                Enqueue(new SkillAction(InputType.Script));
            }
        }
```

This block decides whether to dash or use the skill.

**Dash conditions**  
- dash must not be on cooldown
- neural output for dash must be above threshold

**Skill conditions**  
- skill must not be on cooldown
- neural output for skill must be above threshold
- skill-specific rules must allow it

**About the skill rule**

The bot allows skill use if:  
- the default skill is `Boost`
- or the default skill is `Stone` and the bot is near the arena edge

Again, the neural network does not have full control. Rule-based checks still decide whether an output can become a real action.

This kind of hybrid design is common in game AI.

---

**Part 8.7: Creating the Target Outputs for Training**

```csharp
        // Train 
        float[] targetOutputs = new float[5]; //{ accelerate, turnLeft, turnRight, dash, skill };
        targetOutputs[0] = Mathf.Clamp01(accelerate);
        targetOutputs[1] = angle > 0 ? Mathf.Abs(angle) / 180f : 0f;
        targetOutputs[2] = angle < 0 ? Mathf.Abs(angle) / 180f : 0f;
        targetOutputs[3] = !api.MyRobot.IsDashOnCooldown && Mathf.Abs(angle) < angleThreshold ? 1f : 0f;
        targetOutputs[4] = !api.MyRobot.Skill.IsSkillOnCooldown && Mathf.Abs(angle) < angleThreshold ? 1f : 0f;
```

This creates the desired answer that the network should learn from.

**Target meanings**

- `targetOutputs[0]`
  Uses the current acceleration output but clamps it to `0..1`.

- `targetOutputs[1]`
  If the target is to the left, produce a left-turn target based on angle size.

- `targetOutputs[2]`
  If the target is to the right, produce a right-turn target based on angle size.

- `targetOutputs[3]`
  Suggest dash if dash is available and the bot is facing close enough.

- `targetOutputs[4]`
  Suggest skill if skill is available and the bot is facing close enough.

This target is not coming from player labels or match rewards. It is created by rules.

So the network is learning to imitate the logic expressed in the target formulas.

Visualization: 

```text
Current state
   |
   +-- rule formulas
   |
   v
targetOutputs
   |
   +-- desired accelerate
   +-- desired turn left
   +-- desired turn right
   +-- desired dash
   +-- desired skill
```

This is useful when you already know some reasonable behavior rules and want the network to approximate them.

---

**Part 8.8: Training the Neural Network**

```csharp
        NN.Train(inputs, targetOutputs, learningRate);
```

This is the actual learning step.

The network:  
1. looks at the current input
2. compares its output with `targetOutputs`
3. changes internal weights slightly to reduce the error

Visualization: 

```text
Prediction
   |
   +-- compare with target
   |
   +-- compute error
   |
   +-- update weights
```

---

**Part 8.9: Optional Logging**

```csharp
#if UNITY_EDITOR
        if (saveModel)
            LogNNLearning(inputs, outputs, targetOutputs, CalculateLoss(outputs, targetOutputs));
#endif
    }
```

If enabled in the editor, the bot logs its training data and loss values.

Logging helps you inspect whether the network is:  
- producing stable outputs
- getting closer to targets
- learning too slowly or too noisily

---

**Part 9: Episode Reset**

```csharp
    void ResetEpisode()
    {
        timer = 0f;
        totalEpisodes++;
    }
```

This resets the episode timer and increments the episode count.

This does not reset the neural network itself. It only resets the timing counter.

---

**Part 10: Saving on Application Quit**

```csharp
    void OnApplicationQuit()
    {
#if UNITY_EDITOR
        if (saveModel)
        {
            string path = "Assets/Resources/ML/Models/NN/" + modelFileName + ".json";
            NN.Save(path);
            Logger.Info($"Saved NN to {path}");
        }
#endif
    }
```

When the application closes, the model is saved if saving is enabled.

Without saving, all training progress from the session would be lost.

---

**Part 11: Logging Training Data to CSV**

```csharp
    private void LogNNLearning(float[] inputs, float[] outputs, float[] targets, float loss)
    {
        string csvPath = "ML/Models/NN/" + csvLogFileName;
        string path = Path.Combine(Application.streamingAssetsPath, csvPath);
        bool writeHeader = !File.Exists(path);
        using (StreamWriter sw = new StreamWriter(path, true))
        {
            if (writeHeader)
            {
                sw.WriteLine("Episode,Timer,Input_PosX,Input_PosY,Input_Angle,Input_DistNorm,Output_Accelerate,Output_TurnLeft,Output_TurnRight,Output_IsDashCD,Output_IsSkillCD,Target_Accelerate,Target_TurnLeft,Target_TurnRight,Target_IsDashCD,Target_IsSkillCD,Loss");
            }
            sw.WriteLine($"{totalEpisodes},{timer:F2},{inputs[0]:F4},{inputs[1]:F4},{inputs[2]:F4},{inputs[3]:F4},{outputs[0]:F4},{outputs[1]:F4},{outputs[2]:F4},{outputs[3]:F4},{outputs[4]:F4},{targets[0]:F4},{targets[1]:F4},{targets[2]:F4},{targets[3]:F4},{targets[4]:F4},{loss:F6}");
        }
    }
```

This writes learning data to a CSV file.

What gets logged?  
- episode number
- timer
- input values
- network outputs
- target outputs
- loss value

CSV logs are useful for later analysis in spreadsheets or Python notebooks.

The column names `Output_IsDashCD` and `Output_IsSkillCD` are misleading.

Those columns actually store:  
- dash output
- skill output

The same issue exists for target column names. So the headers do not accurately describe the data.

---

**Part 12: Loss Calculation**

```csharp
    private float CalculateLoss(float[] outputs, float[] targets)
    {
        // MSE loss (for logging purposes)
        float loss = 0f;
        int len = Math.Min(outputs.Length, targets.Length);
        for (int i = 0; i < len; i++)
        {
            float diff = outputs[i] - targets[i];
            loss += diff * diff;
        }
        return loss / len;
    }
```

This computes mean squared error, or MSE.

**Formula**

$$
\text{MSE} = \frac{1}{N} \sum_{i=1}^{N}(output_i - target_i)^2
$$

MSE is a common way to measure how far predictions are from targets.

A lower loss usually means the network outputs are getting closer to the desired outputs.

---

**NeuralNetwork Class Tutorial**

Now we move to the second class in the file.

**Part 13: Neural Network Fields**

```csharp
public class NeuralNetwork
{
    #region NN Properties
    private float[,] weights1; // Input to hidden
    private float[] bias1;
    private float[,] weights2; // Hidden to output
    private float[] bias2;

    private int inputSize;
    private int hiddenSize;
    private int outputSize;

    [Serializable]
    private class NetworkData
    {
        public int inputSize, hiddenSize, outputSize;
        public float[] w1, w2, b1, b2;
    }
    #endregion
```

This block stores the neural network parameters.

Meaning of each field: 

- `weights1`
  Connection weights from input layer to hidden layer.

- `bias1`
  Bias values for hidden neurons.

- `weights2`
  Connection weights from hidden layer to output layer.

- `bias2`
  Bias values for output neurons.

- `inputSize`, `hiddenSize`, `outputSize`
  Store the layer sizes.

- `NetworkData`
  A serializable helper class used when saving and loading the model.

Visualization:

```text
Input layer ---- weights1 ----> Hidden layer ---- weights2 ----> Output layer
                  + bias1                         + bias2
```

Weights are the learned numbers inside the network. Training mostly means adjusting these values.

---

**Part 14: Constructor**

```csharp
    public NeuralNetwork(int inputSize, int hiddenSize, int outputSize)
    {
        this.inputSize = inputSize;
        this.hiddenSize = hiddenSize;
        this.outputSize = outputSize;

        weights1 = new float[inputSize, hiddenSize];
        bias1 = new float[hiddenSize];
        weights2 = new float[hiddenSize, outputSize];
        bias2 = new float[outputSize];

        Randomize(weights1);
        Randomize(weights2);
    }
```

This creates a new neural network with the given layer sizes.

Step-by-step: 
1. Save the layer sizes.
2. Allocate arrays for weights and biases.
3. Randomize the weights.

If all neurons started with exactly the same weights, they would learn the same thing. Random initialization helps neurons specialize.

---

**Part 15: Randomizing Weights**

```csharp
    private void Randomize(float[,] weights)
    {
        System.Random rand = new System.Random();

        for (int i = 0; i < weights.GetLength(0); i++)
            for (int j = 0; j < weights.GetLength(1); j++)
                weights[i, j] = (float)(rand.NextDouble() * 2 - 1);
    }
```

This fills a weight matrix with random values from `-1` to `1`.

This gives the network a random starting point before training begins.

---

**Part 16: Activation and Forward Computation**

```csharp
    private float[] Activate(float[] input)
    {
        float[] hidden = new float[hiddenSize];
        for (int i = 0; i < hiddenSize; i++)
        {
            hidden[i] = bias1[i];
            for (int j = 0; j < inputSize; j++)
                hidden[i] += input[j] * weights1[j, i];
            hidden[i] = MathF.Tanh(hidden[i]);
        }

        float[] output = new float[outputSize];
        for (int i = 0; i < outputSize; i++)
        {
            output[i] = bias2[i];
            for (int j = 0; j < hiddenSize; j++)
                output[i] += hidden[j] * weights2[j, i];
            output[i] = MathF.Tanh(output[i]);
        }

        return output;
    }
```

This performs the forward pass.

Each hidden neuron computes:

$$
h_i = \tanh\left(b_i + \sum_j x_j w_{ji}\right)
$$

Each output neuron computes:

$$
o_i = \tanh\left(b_i + \sum_j h_j w_{ji}\right)
$$

`MathF.Tanh` squashes values into the range `-1` to `1`.

Visualization: 

```text
Input values
   |
   +-- multiply by weights1
   +-- add bias1
   +-- tanh
   |
   v
Hidden values
   |
   +-- multiply by weights2
   +-- add bias2
   +-- tanh
   |
   v
Output values
```

---

**Part 17: Forward Wrapper**

```csharp
    public float[] Forward(float[] input) => Activate(input);
```

This is a small wrapper method that exposes the forward pass to the bot code.

It provides a clean public method name: `Forward`.

---

**Part 18: Training With Backpropagation**

```csharp
    public void Train(float[] input, float[] target, float learningRate = 0.01f)
    {
        // Forward pass
        float[] hidden = new float[hiddenSize];
        for (int i = 0; i < hiddenSize; i++)
        {
            hidden[i] = bias1[i];
            for (int j = 0; j < inputSize; j++)
                hidden[i] += input[j] * weights1[j, i];
            hidden[i] = MathF.Tanh(hidden[i]);
        }

        float[] output = new float[outputSize];
        for (int i = 0; i < outputSize; i++)
        {
            output[i] = bias2[i];
            for (int j = 0; j < hiddenSize; j++)
                output[i] += hidden[j] * weights2[j, i];
            output[i] = MathF.Tanh(output[i]);
        }

        // Backpropagation
        float[] dOutput = new float[outputSize];
        for (int i = 0; i < outputSize; i++)
            dOutput[i] = (output[i] - target[i]) * (1 - output[i] * output[i]); // derivative of tanh

        float[] dHidden = new float[hiddenSize];
        for (int i = 0; i < hiddenSize; i++)
        {
            float error = 0f;
            for (int j = 0; j < outputSize; j++)
                error += dOutput[j] * weights2[i, j];
            dHidden[i] = error * (1 - hidden[i] * hidden[i]);
        }

        // Update weights
        for (int i = 0; i < hiddenSize; i++)
        {
            for (int j = 0; j < outputSize; j++)
                weights2[i, j] -= learningRate * dOutput[j] * hidden[i];
        }

        for (int i = 0; i < outputSize; i++)
            bias2[i] -= learningRate * dOutput[i];

        for (int i = 0; i < inputSize; i++)
        {
            for (int j = 0; j < hiddenSize; j++)
                weights1[i, j] -= learningRate * dHidden[j] * input[i];
        }

        for (int i = 0; i < hiddenSize; i++)
            bias1[i] -= learningRate * dHidden[i];
    }
```

This method trains the network on one example.

**Training stages**

**1. Forward pass**

Compute hidden activations and output activations.

**2. Output error gradient**

Compute how wrong each output neuron is.

```text
prediction - target
```

Then multiply by the derivative of `tanh`.

**3. Hidden error gradient**

Move the error backward from output layer to hidden layer.

**4. Weight update**

Adjust weights and biases using:

$$
newWeight = oldWeight - learningRate \times gradient
$$

Visualization: 

```text
Forward pass
   |
   v
Compute output error
   |
   v
Backpropagate to hidden layer
   |
   v
Update weights and biases
```

> [!NOTE]  
> Backpropagation is the standard method used to train many neural networks. It tells each weight how much it contributed to the final error.

---

**Part 19: Saving the Model**

```csharp
    public void Save(string path)
    {
        NetworkData d = new NetworkData
        {
            inputSize = inputSize,
            hiddenSize = hiddenSize,
            outputSize = outputSize,
            w1 = Flatten(weights1),
            w2 = Flatten(weights2),
            b1 = (float[])bias1.Clone(),
            b2 = (float[])bias2.Clone()
        };
        string json = JsonUtility.ToJson(d, true);
        File.WriteAllText(path, json);
    }
```

This converts the network data into JSON and writes it to disk.

Multi-dimensional arrays are often inconvenient to serialize directly, so the matrices are converted into one-dimensional arrays first.

---

**Part 20: Loading the Model**

```csharp
    public static NeuralNetwork Load(string path)
    {
        TextAsset model = Resources.Load<TextAsset>(path);
        if (model == null)
            throw new FileNotFoundException(path);

        NetworkData d = JsonUtility.FromJson<NetworkData>(model.text);
        NeuralNetwork nn = new NeuralNetwork(d.inputSize, d.hiddenSize, d.outputSize);

        nn.Unflatten(d.w1, nn.weights1);
        nn.Unflatten(d.w2, nn.weights2);
        nn.bias1 = (float[])d.b1.Clone();
        nn.bias2 = (float[])d.b2.Clone();
        return nn;
    }
```

This loads a saved model from Unity resources.

Step-by-step:  
1. Load the JSON text asset.
2. Throw an error if the file is missing.
3. Deserialize into `NetworkData`.
4. Create a new neural network with the correct sizes.
5. Restore weights and biases.

Loading lets the bot keep what it learned from previous runs.

---

**Part 21: Flattening and Unflattening**

```csharp
    private float[] Flatten(float[,] m)
    {
        int rows = m.GetLength(0), cols = m.GetLength(1);
        float[] flat = new float[rows * cols];
        for (int i = 0; i < rows; i++)
            for (int j = 0; j < cols; j++)
                flat[i * cols + j] = m[i, j];
        return flat;
    }

    private void Unflatten(float[] flat, float[,] m)
    {
        int rows = m.GetLength(0), cols = m.GetLength(1);
        for (int i = 0; i < rows; i++)
            for (int j = 0; j < cols; j++)
                m[i, j] = flat[i * cols + j];
    }
```

These methods convert between matrix form and flat array form.

Simpler idea: 

```text
2D matrix <-> 1D list
```

The purpose is to rebuild the matrix row by row after loading the saved flat arrays.

End-to-End Flow: 

Here is the whole behavior in one view.

```text
Match starts
   |
   +-- OnBotInit
   |     |
   |     +-- load model or create new network
   |
   +-- OnBotUpdate repeats
         |
         +-- collect inputs
         +-- run neural network
         +-- convert outputs to actions
         +-- enqueue actions
         +-- submit actions
         +-- build target outputs
         +-- train neural network
         +-- optionally log data
         +-- reset episode timer when needed
   |
   +-- battle ends or app quits
         |
         +-- optionally save model
```

## Short Summary

`AIBot_NN.cs` builds a neural-network-driven sumobot that:

- reads arena and robot state
- predicts action values
- performs turns, acceleration, dash, and skill use
- trains itself every update using rule-generated targets
- can save and load its model as JSON
- can log learning progress to CSV

This is a compact example of a hybrid AI system: part neural network, part hand-written game logic.

Even though the bot acts in a game, the training style here is closer to supervised learning because the target outputs are created directly by rules. 

--- 

# Outline
### Neural Network Bot
### Classification Bot
### DQN Bot
### PPO Bot
### LLM Bot
### SLM Bot

---

<details>

# Core Concepts

You don't really have to worry if you are having difficult time to understand these concepts now. You will understand gradually once you start reading the template tutorials. 

## The Bot Base Class

Every bot inherits from `Bot` and overrides:

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    // Initialize your bot (called once)
}

public override void OnBotUpdate()
{
    // Main AI logic (called every frame)
}

public override void OnBotCollision(BounceEvent bounceEvent)
{
    // Handle collisions
}

public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    // Handle game state changes
}
...
```

## The SumoAPI

Your interface to the game:

```csharp
// Your bot
api.MyRobot.Position             // Track your robot position
api.MyRobot.Velocity             // Get your robot velocity
api.MyRobot.Rotation             // Get your robot rotation
api.MyRobot.IsDashOnCooldown     // Get whether your robot dash is cooling down
api.MyRobot.Skill                // Get the state of the robot skill

// Enemy bot
api.EnemyRobot.Position
api.EnemyRobot.Velocity

// Arena
api.BattleInfo.ArenaPosition     // Get the info of the battle arena position
api.BattleInfo.ArenaRadius        

// Utilities
api.Angle()                     // Angle to enemy
api.DistanceNormalized()        // Distance to enemy (0-1)
api.Distance(targetPos, oriPos) // Custom distance
```
Some use cases:
Get angle to enemy
```csharp
float angle = api.Angle();
```

Check if facing enemy
```csharp
bool facing = Mathf.Abs(api.Angle()) < 20f;
```

Get distance to enemy
```csharp
float dist = Vector2.Distance(api.MyRobot.Position, api.EnemyRobot.Position);
```

Check cooldowns
```csharp
bool canDash = !api.MyRobot.IsDashOnCooldown;
bool canSkill = !api.MyRobot.Skill.IsSkillOnCooldown;
```

Avoid arena edge
```csharp
float distFromCenter = Vector2.Distance(api.MyRobot.Position, api.BattleInfo.ArenaPosition);
bool nearEdge = distFromCenter > api.BattleInfo.ArenaRadius * 0.9f;
```

## Actions

Queue actions with `Enqueue()` and execute with `Submit()`:

```csharp
// Movement
Enqueue(new AccelerateAction(InputType.Script));
Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, duration));

// Abilities
Enqueue(new DashAction(InputType.Script));
Enqueue(new SkillAction(InputType.Script));

// Execute all queued actions
Submit();
```

## Logging 
Log Everything
```csharp
Logger.Info($"Distance: {api.DistanceNormalized():F2}");
Logger.Info($"Angle: {api.Angle():F2}");
Logger.Info($"State: {currentState}");
```

Visualize Decisions
```csharp
Logger.Info($"[Decision] {action.Type} because {reason}");
```

Track Performance
```csharp
private int wins = 0;
private int losses = 0;

public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    if (state == BattleState.Battle_End)
    {
        if (winner == mySide) wins++;
        else losses++;
        Logger.Info($"Record: {wins}W - {losses}L");
    }
}
```
--- 

---
---

# Other references  
## AI Overview  
* [Machine Learning Summary](https://www.youtube.com/watch?v=Fa_V9fP2tpU) 
* [Generative AI Overview](https://www.youtube.com/watch?v=2IK3DFHRFfw)
* [Gen AI with LLM](https://www.deeplearning.ai/courses/generative-ai-with-llms/) 

## Introductory Course 
* [AI for Everyone](https://www.deeplearning.ai/courses/ai-for-everyone/)
* [Gen AI for Everyone](https://www.deeplearning.ai/courses/generative-ai-for-everyone/)
* [AI powered Game](https://www.deeplearning.ai/short-courses/building-an-ai-powered-game/)
* [ML for Games](https://huggingface.co/learn/ml-games-course/unit0/introduction)
* [Deep RL in Games](https://huggingface.co/learn/deep-rl-course/unit0/introduction)
* [Agent Course](https://huggingface.co/learn/agents-course/unit0/introduction)
* [Unity ML](https://www.youtube.com/watch?v=zPFU30tbyKs&list=PLzDRvYVwl53vehwiN_odYJkPBzcqFw110)

## Specialization 
* [ML](https://www.deeplearning.ai/courses/machine-learning-specialization/)
* [GAN](https://www.deeplearning.ai/courses/generative-adversarial-networks-gans-specialization/) 
* [DL](https://www.deeplearning.ai/courses/deep-learning-specialization/)


## Cloud
* [How to Use Cloudflare Tunnel to Expose Multiple Local Services](https://tech.aufomm.com/how-to-use-cloudflare-tunnel-to-expose-multiple-local-services/)

</details>
