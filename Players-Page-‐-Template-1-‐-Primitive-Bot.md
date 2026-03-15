# AIBot_Primitive

> [!NOTE]
> This doc is an explanation of `AIBot_Primitive.cs`.

## Overview

### Algorithm & Approach

**AIBot_Primitive** is a practical rule-based bot that demonstrates a complete, responsive AI strategy. It implements an offensive framework combining angle-based turning, proximity-based skill usage, and coordinated action sequencing.

#### Core Algorithm: Angle-Distance-Action Hierarchy

The primitive bot operates on a **sequential decision pipeline** prioritizing angle alignment before executing offensive actions:

```
┌──────────────────────────────────────────────────┐
│      Battle State Change & Initialization        │
└──────────────────┬───────────────────────────────┘
                   │
              ┌────▼────┐
              │ OnInit  │
              │Cache API│
              └────┬────┘
                   │
        ┌──────────┴──────────┐
        │                     │
   ┌────▼─────────┐      ┌────▼───────────────┐
   │ OnBotUpdate  │      │ OnBotCollision     │
   │ (Main Loop)  │      │ Clear & Reset      │
   └────┬─────────┘      └────────────────────┘
        │
        ├─ Calculate angle to enemy
        │
        ├─ Angle < 20° (facing enemy)?
        │  ├─ Check distance < 2.5m
        │  ├─ Dash if available & close
        │  ├─ Use skill if available
        │  └─ Accelerate
        │
        ├─ Angle >= 20° (misaligned)
        │  ├─ Turn left (if angle > 0)
        │  └─ Turn right (if angle < 0)
        │
        ├─ Always accelerate
        │
        └─ Submit all queued actions
```

#### Core Concept

The primitive bot follows an **offense-first philosophy** with three key principles:

1. **Angle-First Decision**: Only execute offensive actions when aligned with enemy (< 20° angle)
2. **Distance-Gated Skills**: Burst damage (dash + skill) only when close enough to guarantee hit
3. **Continuous Movement**: Always accelerate when submitting actions to maintain momentum

The 20° angle threshold is critical—it represents the point where the bot has sufficient alignment to reliably hit the enemy.

$$\text{Alignment Quality} = \begin{cases} 
\text{High (execute burst)} & \text{if } |\text{angle}| < 20° \\
\text{Low (reposition)} & \text{if } |\text{angle}| \geq 20°
\end{cases}$$

#### Related Systems

| Method/Class/System | Purpose |
|---|---|
| `SumoAPI` | High-level API for state queries, distance/angle calculations, and action simulation |
| `SumoBotAPI` | Individual robot state wrapper (position, rotation, speed, skill, cooldown info) |
| `DashAction` | High-speed burst movement action with cooldown |
| `SkillAction` | Skill system actions (Boost multiplier, Stone freeze, etc.) with cooldowns |
| `AccelerateAction` | Continuous forward movement action |
| `TurnAction` | Rotational movement with duration argument for timed turns |
| `BounceEvent` | Collision event data (actor, impact) |
| `PlayerSide` | Enum distinguishing bot sides (Player/Enemy) |
| `ActionType` | Enum categorizing action types (TurnLeft, TurnRight, SkillBoost, etc.) |

---

## Code Explanations

### Class Declaration & Properties

```csharp
public class AIBot_Primitive : Bot
{
    public override string ID => Name;

    public override SkillType DefaultSkillType => SkillType.Boost;

    public string Name = "Bot_Primitive";
    private const float actionInterval = 0.4f;
    private SumoAPI api;
    private BattleState currState;
```

**Explanation:**

- **`AIBot_Primitive : Bot`**: Inherits from abstract base class, implementing the Sumobot framework interface.

- **`ID` property**: Dynamically returns the `Name` field instead of a hardcoded string. This allows runtime identification changes (useful for debugging or multi-instance bots).
  
- **`DefaultSkillType` property**: Set to `SkillType.Boost`, providing 1.5-2x speed multiplier—critical for burst offensive plays.

- **`Name` field**: Public string defaulting to `"Bot_Primitive"`. Can be customized per instance for identifying multiple bots.

- **`actionInterval` constant**: Set to 0.4 seconds. **Currently unused** in the implementation but intended for action timing/throttling (e.g., limiting decision frequency to every 0.4s). 

> [!NOTE]
> The `actionInterval` field suggests planned rate-limiting that isn't yet implemented. Could be used to prevent excessive action spam.

- **`api` field**: Caches the `SumoAPI` instance for all operations.

- **`currState` field**: Tracks the current battle state (Preparing, Ongoing, End). Updated in `OnBattleStateChanged()` but never used for decisions.

---

### Method: OnPlayerBounce (Internal Collision Handler)

```csharp
void OnPlayerBounce(PlayerSide side)
{
    ClearCommands();
}
```

**Purpose**: Internal helper called when a collision is detected.

**Explanation:**

- **`PlayerSide side` parameter**: Identifies which bot caused the collision (my bot or enemy).
- **`ClearCommands()`**: Flushes the action queue immediately, resetting all pending actions.

**Critical Behavior**: When hit, the bot **abandons its current plan** and starts fresh next update cycle. This prevents:
- Executing post-collision actions that are now invalid
- Stacking actions during the bounce animation
- Following through with a plan when knocked off-course

**Flow**:
```
Collision detected
    ↓
OnPlayerBounce called
    ↓
ClearCommands() empties queue
    ↓
Next OnBotUpdate() starts fresh
```

---

### Method: OnBotInit

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;
    Logger.Info($"api {api.BattleInfo.ArenaPosition}");
}
```

**Purpose**: One-time initialization when bot enters battle.

**Explanation:**

- **`api = botAPI`**: Caches the API instance for use throughout all methods.

- **`Logger.Info(...)`**: Logs the arena center position for debugging. Helps verify that game state is properly initialized.

**Typical Output**: 
```
api (0.0, 0.0)
```
(assuming arena center is at world origin)

---

### Method: OnBotUpdate (Main Decision Loop)

```csharp
public override void OnBotUpdate()
{
    float angleToEnemy = api.Angle();
    Logger.Info($"Angle To Enemy {angleToEnemy}");
    Logger.Info($"Angle To Enemy Norm {api.Angle(normalized: true)}");
    SumoBotAPI myState = api.MyRobot;
    float angleInDur = Mathf.Abs(angleToEnemy) / myState.RotateSpeed;
```

**Part 1: Angle Calculation & Duration Estimation**

- **`angleToEnemy`**: Raw signed angle in degrees (-180° to 180°)
  - Positive: enemy on right side
  - Negative: enemy on left side
  - 0°: facing directly at enemy

- **Log statements**: Outputs both raw and normalized angles for debugging

- **`myState = api.MyRobot`**: Caches robot state for property access (shorter code)

- **`angleInDur = Mathf.Abs(angleToEnemy) / myState.RotateSpeed`**: 
  
  **Key Insight**: Calculates the **duration needed to rotate to face enemy**.
  
  $$\text{RotationDuration} = \frac{|\text{angleToEnemy}|}{\text{RotateSpeed}}$$
  
  Example: If angle is 40° and rotate speed is 180°/sec:
  $$\text{Duration} = \frac{40}{180} \approx 0.22 \text{ seconds}$$

---

```csharp
    // When angle is quite enough facing the enemy, run dash, skill, accelerate action
    if (Mathf.Abs(angleToEnemy) < 20)
    {
        float distance = Vector2.Distance(api.EnemyRobot.Position, api.MyRobot.Position);

        if (!api.MyRobot.IsDashOnCooldown && distance < 2.5f)
            Enqueue(new DashAction(InputType.Script));

        if (!api.MyRobot.Skill.IsSkillOnCooldown)
            Enqueue(new SkillAction(InputType.Script));
    }
```

**Part 2: Offense Branch (Angle < 20°)**

**Decision Tree**:
```
If |angle| < 20°:
  ├─ Bot is well-aligned with enemy
  │
  ├─ Calculate precise distance
  │
  ├─ If NOT on cooldown AND distance < 2.5m
  │  └─ Enqueue Dash
  │     (High-speed burst movement)
  │
  └─ If skill NOT on cooldown
     └─ Enqueue Skill (Boost)
        (Speed multiplier for follow-up)
```

**Key Thresholds**:
- **20° angle**: Loose alignment requirement—bot doesn't need perfect aim
- **2.5m distance**: Close enough for dash to reliably hit

**Cooldown Checks**:
- `IsDashOnCooldown`: Prevents spam-dashing
- `IsSkillOnCooldown`: Prevents repeated boost usage

**Action Sequencing**:
1. Dash first (fastest burst)
2. Skill second (multiplies subsequent acceleration)
3. Accelerate (added later in code)

**Why this sequence works**:
```
┌─ Dash (fast movement)
│   └─ Impacts enemy with high force
│
├─ Skill/Boost (speed multiplier)
│   └─ Makes next acceleration faster
│
└─ Accelerate (sustained push)
    └─ Capitalizes on boost multiplier
```

---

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

**Part 3: Repositioning Branch (Angle >= 20°)**

**Logic**:
- If `angleToEnemy > 0`: Enemy is on right → turn left to face them
- If `angleToEnemy < 0`: Enemy is on left → turn right to face them

**TurnAction Parameters**:
- `InputType.Script`: This is a bot-generated action
- `ActionType.TurnLeft` or `TurnRight`: Direction
- `angleInDur`: Duration calculated earlier (how long to rotate)

**Geometric Insight**:
```
If angle = +40° (enemy on right):
  Turn left (negative rotation)
  └─ Reduces +40° toward 0°

If angle = -40° (enemy on left):
  Turn right (positive rotation)
  └─ Reduces -40° toward 0°
```

This is a **proportional control system**—the rotation duration scales with the angle error.

---

```csharp
    Enqueue(new AccelerateAction(InputType.Script));

    Submit();
}
```

**Part 4: Always Accelerate & Submit**

- **Perpetual acceleration**: Every update, queue an accelerate action. This maintains constant forward momentum regardless of state.

- **`Submit()`**: Transfer all queued actions to the game system for execution.

**Action Queue Example**:
```
Scenario 1: Well-aligned (angle < 20°)
Queue:
  1. DashAction (if available & close)
  2. SkillAction (if available)
  3. AccelerateAction
→ Submit() → All execute in order

Scenario 2: Misaligned (angle >= 20°)
Queue:
  1. TurnAction (with duration)
  2. AccelerateAction
→ Submit() → Bot turns while accelerating
```

---

### Method: OnBotCollision

```csharp
public override void OnBotCollision(BounceEvent bounceEvent)
{
    OnPlayerBounce(bounceEvent.Actor);
}
```

**Purpose**: Called whenever a collision occurs.

**Explanation:**

- **`BounceEvent bounceEvent`**: Contains collision metadata (which robot hit, impact force)

- **Delegates to `OnPlayerBounce()`**: Calls the internal helper, passing the collision actor

- **Effect**: Clears all queued actions immediately after impact (via `OnPlayerBounce()` → `ClearCommands()`)

**Timeline**:
```
Time T:   Collision occurs
          ↓
          OnBotCollision() called
          ↓
          ClearCommands() executes
          ↓
Time T+1: Next OnBotUpdate() starts with empty queue
```

---

### Method: OnBattleStateChanged

```csharp
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    currState = state;
    Logger.Info($"winner {winner}");
}
```

**Purpose**: Called when battle transitions between phases.

**Explanation:**

- **`state` parameter**: Current battle phase (Preparing, Countdown, Ongoing, End)

- **`currState = state`**: Caches the state, but **never used** for decisions (potential future extension)

- **`Logger.Info(...)`**: Logs the winner when battle ends (null if not ended yet)

**Unused Potential**: The `currState` variable could gate actions based on battle phase:
```csharp
// Possible improvement:
if (currState == BattleState.Countdown)
{
    // Prepare position
}
else if (currState == BattleState.Ongoing)
{
    // Execute strategy
}
```

---

## Improvement

Here are some potential improvement you can do to alter the existing script. 

#### Improvement 1: Implement actionInterval Rate-Limiting

**Current Issue**: The `actionInterval` field is declared but never used, leading to potential action spam.

**Solution**:
```csharp
private const float actionInterval = 0.4f;
private float lastActionTime = 0f;

public override void OnBotUpdate()
{
    // Rate-limit: only decide every 0.4 seconds
    if (Time.time - lastActionTime < actionInterval)
    {
        // Repeat last decision
        Submit();
        return;
    }

    lastActionTime = Time.time;

    float angleToEnemy = api.Angle();
    Logger.Info($"Angle To Enemy {angleToEnemy}");
    
    SumoBotAPI myState = api.MyRobot;
    float angleInDur = Mathf.Abs(angleToEnemy) / myState.RotateSpeed;

    if (Mathf.Abs(angleToEnemy) < 20)
    {
        float distance = Vector2.Distance(api.EnemyRobot.Position, api.MyRobot.Position);

        if (!api.MyRobot.IsDashOnCooldown && distance < 2.5f)
            Enqueue(new DashAction(InputType.Script));

        if (!api.MyRobot.Skill.IsSkillOnCooldown)
            Enqueue(new SkillAction(InputType.Script));
    }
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

    Enqueue(new AccelerateAction(InputType.Script));
    Submit();
}
```

**Benefits**:
- Reduces computational overhead (fewer angle calculations)
- Prevents reactive thrashing / fast oscillation
- Allows actions time to complete before reassessing
- More realistic decision-making (like human reaction time)

---

#### Improvement 2: Add Defensive Arena Avoidance

**Current Issue**: Bot has no ring-out protection—can be pushed off-arena.

**Solution**:
```csharp
public override void OnBotUpdate()
{
    float angleToEnemy = api.Angle();
    float distanceFromArena = api.Distance(targetPos: api.BattleInfo.ArenaPosition).magnitude / api.BattleInfo.ArenaRadius;
    
    SumoBotAPI myState = api.MyRobot;
    float angleInDur = Mathf.Abs(angleToEnemy) / myState.RotateSpeed;

    // DEFENSIVE: If near arena edge, prioritize recovery
    if (distanceFromArena > 0.85f)
    {
        float angleToArena = api.Angle(targetPos: api.BattleInfo.ArenaPosition);
        Logger.Info($"DANGER: Too close to edge! Distance from center: {distanceFromArena}");
        
        // Turn toward arena center
        if (angleToArena > 0)
        {
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, Mathf.Abs(angleToArena) / myState.RotateSpeed));
        }
        else
        {
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, Mathf.Abs(angleToArena) / myState.RotateSpeed));
        }
        
        Enqueue(new AccelerateAction(InputType.Script));
        Submit();
        return;  // Skip normal offensive logic
    }

    // OFFENSIVE: Normal behavior when safe
    if (Mathf.Abs(angleToEnemy) < 20)
    {
        float distance = Vector2.Distance(api.EnemyRobot.Position, api.MyRobot.Position);

        if (!api.MyRobot.IsDashOnCooldown && distance < 2.5f)
            Enqueue(new DashAction(InputType.Script));

        if (!api.MyRobot.Skill.IsSkillOnCooldown)
            Enqueue(new SkillAction(InputType.Script));
    }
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

    Enqueue(new AccelerateAction(InputType.Script));
    Submit();
}
```

**Benefits**:
- Prevents ring-out losses
- Prioritizes survival over aggression
- Uses same angle-based turning logic for consistency
- Provides safe-zone detection

---

#### Improvement 3: Adaptive Angle Threshold Based on Distance

**Current Issue**: Fixed 20° threshold is suboptimal—very close enemies are safer to hit at wider angles.

**Solution**:
```csharp
public override void OnBotUpdate()
{
    float angleToEnemy = api.Angle();
    float distance = Vector2.Distance(api.EnemyRobot.Position, api.MyRobot.Position);
    float angleThreshold = CalculateAdaptiveAngleThreshold(distance);
    
    Logger.Info($"Distance: {distance}, Dynamic Angle Threshold: {angleThreshold}");
    
    SumoBotAPI myState = api.MyRobot;
    float angleInDur = Mathf.Abs(angleToEnemy) / myState.RotateSpeed;

    // Use adaptive threshold instead of hardcoded 20°
    if (Mathf.Abs(angleToEnemy) < angleThreshold)
    {
        if (!api.MyRobot.IsDashOnCooldown && distance < 2.5f)
            Enqueue(new DashAction(InputType.Script));

        if (!api.MyRobot.Skill.IsSkillOnCooldown)
            Enqueue(new SkillAction(InputType.Script));
    }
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

    Enqueue(new AccelerateAction(InputType.Script));
    Submit();
}

private float CalculateAdaptiveAngleThreshold(float distance)
{
    // Close range: wide angle tolerance (enemy hard to miss)
    // Far range: narrow angle tolerance (need precision)
    
    if (distance < 1.5f)
        return 45f;  // Very close: can shoot at ±45°
    else if (distance < 3f)
        return 30f;  // Medium: ±30°
    else
        return 15f;  // Far: need precision ±15°
}
```

**Mathematical Intuition**:
$$\text{Angle Threshold} = \begin{cases}
45° & \text{if distance} < 1.5\text{m (point-blank)} \\
30° & \text{if distance} < 3\text{m (medium)} \\
15° & \text{otherwise (far)}
\end{cases}$$

**Benefits**:
- More forgiving when enemies are close
- Enforces precision at range
- Mirrors real-world targeting systems
- Increases hit probability at all ranges

---

### Do's & Don'ts

#### Do's

> [!NOTE]
> **1. Always clear commands on collision events**  
> When your bot gets hit, its current plan is often invalid. Clear immediately to start fresh next update.  
>
> ```csharp
> public override void OnBotCollision(BounceEvent bounceEvent)
> {
>     ClearCommands();  // Reset state after impact
> }
> ```
> 
> **2. Calculate turn duration proportionally to angle error**  
> Use `Duration = |Angle| / RotateSpeed` to ensure rotations complete naturally and scale with magnitude.  
>
> ```csharp
> float angleInDur = Mathf.Abs(angleToEnemy) / myState.RotateSpeed;
> Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, angleInDur));
> // Rotation finishes when angle is corrected
> ```
>
> **3. Gate burst actions (Dash/Skill) by both cooldown AND distance**  
> Burst actions are most effective at close range. Verify both availability and tactical positioning.
>
> ```csharp
> if (!api.MyRobot.IsDashOnCooldown && distance < 2.5f)
> {
>     Enqueue(new DashAction(InputType.Script));
> }
> ```

#### Don'ts

> [!CAUTION]
> **1. Don't maintain perpendicular turns while moving forward**  
> Turning while always accelerating creates a curved path. If you want to turn first, stop acceleration during the rotation.
>
> ```csharp
> // BAD: Will curve instead of clean turn
> if (angleToEnemy > 20)
> {
>     Enqueue(new TurnAction(...));
>     Enqueue(new AccelerateAction(...));  // Curves!
> }
> 
> // GOOD: Conditional acceleration
> if (angleToEnemy < 20) 
> {
>     Enqueue(new AccelerateAction(...));
> }
> else
> {
>     Enqueue(new TurnAction(...));
>     // Accelerate only when aligned
> }
> ```
> 
> **2. Don't hardcode magical numbers without documentation**  
> The 20° threshold and 2.5m distance are critical parameters. Document or parameterize them.
>
> ```csharp
> // BAD: Magic numbers
> if (Mathf.Abs(angleToEnemy) < 20) { ... }
> if (distance < 2.5f) { ... }
> 
> // GOOD: Named constants
> private const float ANGLE_ALIGNMENT_THRESHOLD = 20f;
> private const float DASH_EFFECTIVE_RANGE = 2.5f;
> 
> if (Mathf.Abs(angleToEnemy) < ANGLE_ALIGNMENT_THRESHOLD) { ... }
> if (distance < DASH_EFFECTIVE_RANGE) { ... }
> ```
>
> **3. Don't ignore cooldown checks before expensive actions**  
> Dash and Skill have cooldowns. Queueing them on cooldown wastes action budget and CPU.  
> 
> ```csharp
> // BAD: Ignores cooldown
> if (distance < 2.5f)
> {
>     Enqueue(new DashAction(InputType.Script));  // May fail!
> }
> 
> // GOOD: Checks first
> if (!api.MyRobot.IsDashOnCooldown && distance < 2.5f)
> {
>     Enqueue(new DashAction(InputType.Script));  // Always succeeds
> }
> ```

---

## Summary

**AIBot_Primitive** is a complete, functional bot demonstrating:

- ✅ Angle-based targeting and alignment
- ✅ Distance-gated burst actions (Dash + Skill)
- ✅ Proportional turn duration calculation
- ✅ Collision-driven action reset
- ✅ Continuous acceleration for momentum
- ✅ Practical cooldown management

**Strengths**:
- Simple reactive system (easy to understand and debug)
- Immediate execution without complex state tracking
- Effective baseline strategy (angle + distance heuristics)

**Limitations**:
- No defensive ring-out protection
- Fixed angle threshold regardless of distance
- Rate-limiting logic declared but unused
- Battle state tracking unused