# AIBot_Template

> [!NOTE] 
> This doc is an explanation of `AIBot_Template.cs`. 

## Overview

### Algorithm & Approach

**AIBot_Template** is a foundational reactive AI bot designed to demonstrate the basic structure and capabilities of the Sumobot framework. 
It serves as a learning template that combines simple heuristics with the available API.

#### Core Algorithm: Reactive-Distance-Angle Heuristic

The template uses a **reactive decision system** based on robot orientation and distance:

```
┌─────────────────────────────────────────────────┐
│         Battle State Change Detected            │
└──────────────────────┬──────────────────────────┘
                       │
                   ┌───▼────┐
                   │ OnInit │
                   │ (Setup)│
                   └───┬────┘
                       │
        ┌──────────────┴──────────────┐
        │                             │
   ┌────▼─────────┐           ┌───────▼─────────┐
   │ OnBotUpdate  │           │ OnBotCollision  │
   │ (Main Loop)  │           │ (React to Hit)  │
   └────┬─────────┘           └─────────────────┘
        │
        ├─ Check facing angle (cosine)
        │    if angle_score > 0.9
        │       └─ Enqueue AccelerateAction
        │
        ├─ Calculate utility scores:
        │    ├─ Distance normalized
        │    ├─ Angle to enemy
        │    ├─ Distance from arena center
        │    └─ Facing direction assessments
        │
        └─ Log metrics & event history
```

#### Core Concept

The template bot operates on a **simple reactive principle**:

1. **Sense**: Gather current game state (position, rotation, distance, angle)
2. **Calculate**: Compute utility scores using normalized metrics
3. **Act**: Queue actions based on heuristics (e.g., accelerate when facing enemy)
4. **Communicate**: Log debug information for analysis

The key insight is **angle normalization**: Instead of working with raw angles (-180° to +180°), the template uses the **cosine of the angle** (normalized range: -1 to 1) to represent how well-aligned the robot is with the target. A score of 0.9 means the robot is approximately 26° from facing the enemy directly.

$$\text{FacingScore} = \cos(\text{signed angle between robot facing and target})$$

#### Related Systems

| Method/Class/System | Purpose |
|---|---|
| **SumoAPI** | High-level API providing access to robot state, battle info, and utility calculations |
| **SumoBotAPI** | Wrapper for individual robot state (position, rotation, speed, skills) |
| **BattleInfoAPI** | Access to battle-level info (arena center, arena radius) |
| **LogAPI** | Event history queries (last actions, collisions) |
| **SumoController** | Underlying bot control system managing actions and state |
| **AccelerateAction** | Movement action that increases the bot's forward velocity |
| **InputType** | Enum distinguishing between Player, Script, and other input sources |
| **BattleState** | Enum tracking battle phases (Preparing, Ongoing, End, etc.) |
| **BounceEvent** | Event data containing collision information (actor, impact) |

---

## Code Explanations

### Class Declaration & Properties

```csharp
public class AIBot_Template : Bot
{
    public override string ID => "Bot_Template";
    public override SkillType DefaultSkillType => SkillType.Boost;

    private SumoAPI api;
```

**Explanation:**

- **`AIBot_Template : Bot`**: Inherits from the abstract `Bot` base class, conforming to the Sumobot framework's interface. All bots must implement abstract methods from this class.

- **`ID` property**: Returns the unique identifier `"Bot_Template"`. This ID is used internally by the framework to distinguish bots and is displayed in logs and UI. Each bot must have a unique, consistent ID.

- **`DefaultSkillType` property**: Indicates the bot's primary skill type. Here it's set to `SkillType.Boost`, which multiplies movement and dash speed by a factor (typically 1.5x-2x). Other options might include `SkillType.Stone` (freeze movement), `SkillType.Shield`, etc.

- **`api` field**: A private instance of `SumoAPI` that provides the main interface to the game world. This is initialized in `OnBotInit()` and used throughout all other methods. It acts as the "eyes and ears" of the bot.

---

### Method: OnBattleStateChanged

```csharp
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
}
```

**Purpose**: Called whenever the battle transitions between states (e.g., Preparing → Ongoing → End).

**Explanation:**

- **`state` parameter**: The current battle state. Possible values include:
  - `BattleState.Preparing`: Bot setup phase, battle not started
  - `BattleState.Countdown`: Final countdown before battle begins
  - `BattleState.Ongoing`: Battle is active
  - `BattleState.End`: Battle completed

- **`winner` parameter**: Nullable reference to the battle winner. Only populated when `state == BattleState.End`. Useful for learning algorithms that need to know the outcome.

**Current Implementation**: Empty. The template doesn't react to state changes, but in practice, you might:
- Initialize or reset internal state variables
- Adjust strategy based on game phase
- Record training data when battle ends
- Clear internal buffers when battle starts

---

### Method: OnBotCollision

```csharp
public override void OnBotCollision(BounceEvent bounceEvent)
{
    PlayerSide hitter = bounceEvent.Actor;

    if (hitter == api.MyRobot.Side)
        Logger.Info($"My AI sent hit to enemy!");
    else
        Logger.Info($"My AI got hit!");
}
```

**Purpose**: Triggered every time this bot collides with the enemy robot.

**Explanation:**

- **`BounceEvent bounceEvent`**: Contains collision data including:
  - `Actor`: Which robot caused the collision (my robot or enemy robot)
  - `Impact`: The magnitude/severity of the collision
  - Timestamp and other metadata

- **`bounceEvent.Actor`**: `PlayerSide` enum indicating who initiated the collision. Values are typically `PlayerSide.Player` (your bot) or `PlayerSide.Enemy`.

- **Logic Flow**:
  ```
  ┌─ Collision detected
  │
  ├─ Extract who caused it (Actor)
  │
  ├─ If MyRobot.Side == Actor
  │  └─ Log "sent hit to enemy" (offensive)
  │
  └─ Else
     └─ Log "got hit" (defensive)
  ```

**Current Implementation**: Only logs collision events. In a real AI, you might:
- Increment hit counter for statistics
- Adjust strategy based on recent collisions
- Trigger defensive or aggressive behaviors
- Record collision patterns for analysis

---

### Method: OnBotInit

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;
}
```

**Purpose**: Called exactly once when the bot is first initialized at the start of a battle.

**Explanation:**

- **`SumoAPI botAPI` parameter**: The game provides the initialized API instance. The bot must store it for use in all other methods.

- **One-time Setup**: This is where you should:
  - Initialize internal state variables (e.g., strategy counters, tracking variables)
  - Pre-compute constants (e.g., arena size, skill modifiers)
  - Set up any logging or debugging infrastructure
  - Perform expensive calculations that shouldn't happen every frame

**Current Implementation**: Simply caches the API reference. For a more complex bot, you might initialize:
```csharp
private Dictionary<string, int> eventCounts = new();
private float previousDistance = 0f;
private int updateCount = 0;
```

---

### Method: OnBotUpdate (Main Decision Logic)

```csharp
public override void OnBotUpdate()
{
    // If the robot is facing the enemy 90%, queue accelerate
    if (api.Angle(normalized: true) > 0.9)
    {
        Enqueue(new AccelerateAction(InputType.Script));
    }

    // Example metric calculations
    float distanceScore = api.DistanceNormalized();
    float angleScore = api.Angle(normalized: true);
    float angleToEnemy = api.Angle();
    float angleToArena = api.Angle(targetPos: api.BattleInfo.ArenaPosition);
    float distanceFromArena = api.Distance(targetPos: api.BattleInfo.ArenaPosition).magnitude / api.BattleInfo.ArenaRadius;
    var faceTowardArena = FacingFormula(targetPos: api.BattleInfo.ArenaPosition);
    var faceTowardEnemy = FacingFormula(targetPos: api.EnemyRobot.Position);

    Logger.Info($"[{api.MyRobot.Side}] Template.OnBotUpdate:\nDistance Score: {distanceScore}\nAngle Score: {angleScore}\n AngleToEnemy: {angleToEnemy}\n Distance From Arena: {distanceFromArena}\n Face Toward Arena: {faceTowardArena}\n Face Toward Enemy: {faceTowardEnemy}");

    var previousEvent = api.Log.GetLastEvents();

    var list = previousEvent.Select((x) =>
    {
        var log = x.RobotLog;
        if (log is ActionLog action)
        {
            return $"Last action: {action.Action.Name} at {x.StartedAt}";
        }
        if (log is CollisionLog collision)
        {
            return $"Last collision {collision.Impact} at {x.StartedAt}";
        }
        return "Undefined type";
    });

    Logger.Info($"Last Actions {previousEvent.Count}: {string.Join("\n", list)}");

    // To activate the queued actions
    // Submit();
}
```

**Purpose**: Called every battle tick (default ~100ms). This is the main decision loop where the bot decides what actions to take.

**Detailed Explanation:**

#### Part 1: Simple Facing-Based Decision

```csharp
if (api.Angle(normalized: true) > 0.9)
{
    Enqueue(new AccelerateAction(InputType.Script));
}
```

**What it does**: 
- Calculates normalized angle (cosine) between robot's facing direction and enemy position
- If the value exceeds 0.9, the robot is roughly aligned with the enemy (within ~26°)
- Queues an acceleration action to move forward

**Mathematical Background**:
$$\cos(\theta) = 0.9 \implies \theta \approx \pm 25.8°$$

A threshold of 0.9 means the bot only accelerates when well-aligned with its target.

**Formula used** (`api.Angle(normalized: true)`):
$$\text{normalized angle} = \cos(\text{SignedAngle}(\text{facing direction}, \text{to-target vector}))$$

---

#### Part 2: Metric Collection (Telemetry/Debug)

The next section calculates various metrics for logging and analysis:

```csharp
float distanceScore = api.DistanceNormalized();
```
- **Normalized distance** between bot and enemy
- Range: 0 (in contact) to ~1 (far apart)
- Formula: $\frac{\text{distance}}{\text{2} \times \text{arena radius}}$

```csharp
float angleScore = api.Angle(normalized: true);
```
- **Normalized facing angle** toward enemy
- Range: -1 to 1 (cosine range)
- -1: facing directly away, 0: perpendicular, 1: facing directly toward

```csharp
float angleToEnemy = api.Angle();
```
- **Raw signed angle** toward enemy in degrees
- Range: -180° to 180°
- Negative: enemy is to the left, positive: to the right

```csharp
float angleToArena = api.Angle(targetPos: api.BattleInfo.ArenaPosition);
```
- **Raw signed angle toward arena center**
- Used to detect if bot is being pushed toward arena edge
- Helps identify ring-out risk

```csharp
float distanceFromArena = api.Distance(targetPos: api.BattleInfo.ArenaPosition).magnitude / api.BattleInfo.ArenaRadius;
```
- **Distance from bot to arena center, normalized by arena radius**
- Values > 1.0 mean the bot is outside the arena (falling!)
- Used for boundary/safety detection

```csharp
var faceTowardArena = FacingFormula(targetPos: api.BattleInfo.ArenaPosition);
var faceTowardEnemy = FacingFormula(targetPos: api.EnemyRobot.Position);
```
- **Custom facing calculations** toward both arena center and enemy
- Uses the `FacingFormula()` method (explained below)

---

#### Part 3: Event Logging

```csharp
var previousEvent = api.Log.GetLastEvents();

var list = previousEvent.Select((x) =>
{
    var log = x.RobotLog;
    if (log is ActionLog action)
    {
        return $"Last action: {action.Action.Name} at {x.StartedAt}";
    }
    if (log is CollisionLog collision)
    {
        return $"Last collision {collision.Impact} at {x.StartedAt}";
    }
    return "Undefined type";
});

Logger.Info($"Last Actions {previousEvent.Count}: {string.Join("\n", list)}");
```

**What it does**:
1. **`api.Log.GetLastEvents()`**: Retrieves recent logged events (actions, collisions)
2. **LINQ `.Select()`**: Transforms each event into a readable string:
   - If it's an `ActionLog`: Extract action name and timestamp
   - If it's a `CollisionLog`: Extract impact severity and timestamp
   - Otherwise: Output "Undefined type"
3. **Final Log**: Outputs all events joined by newlines

**Flow Diagram**:
```
┌─ Get last events from log
│
├─ For each event:
│  ├─ If ActionLog → "Last action: [name] at [time]"
│  ├─ If CollisionLog → "Last collision [impact] at [time]"
│  └─ Else → "Undefined type"
│
└─ Join and log all strings
```

This provides a complete event history for debugging.

---

#### Part 4: Action Submission

```csharp
// To activate the queued actions
// Submit();
```

**Important Note**: The `Submit()` call is **commented out**!

- **`Enqueue()`** adds actions to the bot's local queue
- **`Submit()`** transfers all queued actions to the game's execution system
- Without `Submit()`, the accelerate action queued earlier **is never executed**

This is intentional in the template—it demonstrates the pattern without actually playing. To enable the bot:

```csharp
Submit();  // Uncomment this line
```

---

### Method: FacingFormula (Utility Helper)

```csharp
float FacingFormula(
    Vector2? oriPos = null,
    float? oriRot = null,
    Vector2? targetPos = null)
{
    var dist = api.Distance(targetPos: oriPos ?? api.MyRobot.Position, oriPos: targetPos ?? api.BattleInfo.ArenaPosition).normalized;
    var zRot = oriRot ?? api.MyRobot.Rotation % 360f;
    if (zRot < 0) zRot += 360f;
    Vector2 facingDir = Quaternion.Euler(0, 0, zRot) * Vector2.up;
    return Vector2.Dot(facingDir, dist);
}
```

**Purpose**: Generalized facing calculation with default parameters pointing toward arena center.

**Parameter Analysis**:

| Parameter | Default | Purpose |
|---|---|---|
| `oriPos` | `MyRobot.Position` | Origin position (bot's current location) |
| `oriRot` | `MyRobot.Rotation` | Robot's current rotation in degrees |
| `targetPos` | `BattleInfo.ArenaPosition` | Target to face toward (arena center by default) |

**Step-by-Step Execution**:

```csharp
var dist = api.Distance(targetPos: oriPos ?? api.MyRobot.Position, oriPos: targetPos ?? api.BattleInfo.ArenaPosition).normalized;
```

Wait, there's a **parameter swap**: `targetPos` and `oriPos` are reversed in the call!
- It calculates: `BattleInfo.ArenaPosition - targetPos` (usually reversed intention)
- Then normalizes to unit vector
- This is likely a bug or unconventional naming

```csharp
var zRot = oriRot ?? api.MyRobot.Rotation % 360f;
if (zRot < 0) zRot += 360f;
```
- Gets robot's rotation angle
- Normalizes to 0-360° range

```csharp
Vector2 facingDir = Quaternion.Euler(0, 0, zRot) * Vector2.up;
```
- Creates a rotation quaternion from angle `zRot`
- Applies it to `Vector2.up` (0, 1) to get the actual facing direction vector
- Result: unit vector pointing where the robot faces

```csharp
return Vector2.Dot(facingDir, dist);
```
- **Dot product** between facing direction and target direction
- Returns value from -1 to 1:
  - **1**: facing directly toward target
  - **0**: perpendicular
  - **-1**: facing directly away
  
**Mathematical Formula**:
$$\text{FacingScore} = \mathbf{\hat{facing}} \cdot \mathbf{\hat{direction}} = \cos(\theta)$$

where $\theta$ is the angle between facing direction and target direction.

---

### Do's & Don'ts

#### **Do's**
 
> [!NOTE]
> 1. Always call Submit() at the end of OnBotUpdate()  
> The `Enqueue()` method queues actions locally, but `Submit()` transfers them to the game system. Without it, your bot won't act at all.  
> 
> ```csharp
> Enqueue(new AccelerateAction(InputType.Script));
> Submit();  // REQUIRED
> ```
>  
> 2. Use normalized metrics for comparison thresholds  
> Normalized values (distance score, angle score) have predictable ranges (-1 to 1, or 0 to 1) making them easier to calibrate. Avoid comparing raw angles/distances directly.
>
> ```csharp
> // GOOD: normalized angle 0.9 is intuitive (nearly facing enemy)
> if (api.Angle(normalized: true) > 0.9) { ... }
>
> // BAD: raw angle 25 is less clear without context
> if (api.Angle() < 25) { ... }
> ```  
>  
> **3. Check skill/action availability before queuing**
> Use `api.CanExecute(action)` to verify an action is available (not on cooldown, enough resources, etc.) before queuing it.
>
> ```csharp
> var skillAction = new SkillAction(ActionType.SkillBoost, InputType.Script);
> if (api.CanExecute(skillAction))
> {
>     Enqueue(skillAction);
> }
> ```

#### **Don'ts**

> [!WARNING]
> 1. Don't make expensive calculations inside OnBotUpdate() without caching  
> `OnBotUpdate()` is called ~10 times per second. Heavy computation (pathfinding, neural network inference) should be cached or moved to `OnBotInit()` or async handlers.
>
> ```csharp
> // BAD: Recalculating every frame
> public override void OnBotUpdate()
> {
>     var path = AStar.FindPath(MyPos, EnemyPos);  // Expensive!
> }
> 
> // GOOD: Cache and reuse
> private List<Vector2> cachedPath;
> public override void OnBotUpdate()
> {
>     if (ShouldRecalculate()) { cachedPath = AStar.FindPath(...); }
> }
> ```
>
> 2. Don't rely on immediate collision feedback for reactive decisions  
> `OnBotCollision()` is called after collision occurs. If you need to predict collisions, use `Simulate()` method instead of reacting post-collision.
>
> ```csharp
> // BAD: Reacting after already hit
> public override void OnBotCollision(BounceEvent bounceEvent)
> {
>     if (bounceEvent.Actor == api.MyRobot.Side) {...}
> }
>
> // GOOD: Predict and avoid
> public override void OnBotUpdate()
> {
>     var (predictedPos, _) = api.Simulate(plannedActions);
>     if (IsDangerous(predictedPos)) {
>         ClearCommands();
>         // New defensive action
>     }
> }
> ```
> 
> 3. Don't ignore edge cases: rotation wrapping and normalized distance  
> Rotation angles wrap at 360° and can be negative. Normalized distance depends on arena size. Always normalize first.
>
> ```csharp
> // BAD: Assuming rotation is always 0-360
> if (rotation > 270) { ... }  // Fails for negative rotations
>
> // GOOD: Explicit normalization
> float normalizedRot = rotation % 360;
> if (normalizedRot < 0) normalizedRot += 360;
> if (normalizedRot > 270) { ... }
> ```

---

## Summary

**AIBot_Template** serves as a minimal but complete implementation of a Sumo bot. It demonstrates:

- ✅ Core framework integration (inheriting from `Bot`)
- ✅ API usage (`SumoAPI` for state queries)
- ✅ Decision-making pattern (heuristic-based)
- ✅ Action queueing and submission
- ✅ Event handling (collisions, state changes)
- ✅ Logging and debugging

**Next Steps**:
1. Uncomment `Submit()` to make the bot active
2. Implement the empty `OnBattleStateChanged()` method
3. Add more complex decision logic using state machines
4. Integrate skill usage strategies
5. Add collision-based defensive behaviors 