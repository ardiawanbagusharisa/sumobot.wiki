# AIBot_FSM

> [!NOTE] 
> This doc is an explanation of `AIBot_FSM.cs`.

## Overview

### Algorithm & Approach

**AIBot_FSM** (Finite State Machine) is a sophisticated bot architecture that organizes behavior into distinct, interconnected states. Instead of reactive single-tick decisions, the FSM bot maintains internal state across updates, allowing for complex multi-step behaviors, smooth transitions, and context-aware decision-making.

#### Core Algorithm: Hierarchical State Machine

The FSM uses six behavioral states with explicit transition rules:

```
Idle (Battle End)
  ↓
Searching (no target / lost target)
  ↓ (angle < 20° AND distance < 5m)
Approaching (closing distance)
  ↓ (distance < 2.5m AND angle < 15°)
Attacking (burst combo)
  ↓ (distance > 5m OR angle > 20°)
  └─→ Approaching

--- 

Collision Detection:
  ↓
  ├─ If currently Attacking → stay Attacking
  │
  └─ Else → Dodging (0.2s evasion)
       ↓ (after 0.2s)
       Recovering (stabilize, return to center)
       ↓ (after 0.1s or movement stable)
       Searching

---

Lost Target / Out of Bounds:
  (from any state) → Searching (if angle > 45° or distance > arena)
```


```
                          ┌─────────┐
                          │  START  │
                          └────┬────┘
                               ▼
                      ╔════════════════╗
                      ║     IDLE       ║  (Pre-battle / End state)
                      ║  (Waiting...)  ║
                      ╚════════┬═══════╝
                               │ Battle begins
                               ▼
        ┌──────────────────────┴─────────────────────┐
        |            PRIMARY STATE LOOP              |
        |  ╔═════════════════════════════════════╗   |
        |  ║   SEARCHING                         ║   |
        |  ║   ─────────                         ║   |
        |  ║   └─ No target locked               ║   |
        |  ║   └─ Scanning arena                 ║   |
        |  ║   └─ Lost enemy contact             ║   |
        |  ╚═════════╤══════════════════════╤════╝   |
        |     CONDITION MET:             TIMEOUT:    |
        |     - angle < 20° AND       distance>arena |
        |     - distance < 5m               │        |
        |            │                      │        |
        |            ▼                      │        |
        |   ╔═════════════════════════╗     │        |
        |   ║   APPROACHING           ║     │        |
        |   ║   ───────────           ║     │        |
        |   ║   └─ Moving toward      ║     │        |
        |   ║   └─ Closing distance   ║     │        |
        |   ║   └─ Aiming attack      ║     │        |
        |   ╚═════════╤═══════════════╝     │        |
        |             │                     │        |
        |     CONDITION MET:                │        |
        |     - distance < 2.5m AND         │        |
        |     - angle < 15°                 │        |
        |            │                      │        |
        |            ▼                      │        |
        |   ╔═════════════════════════╗     │        |
        |   ║   ATTACKING             ║     │        |
        |   ║   ────────              ║     │        |
        |   ║   └─ Executing combo    ║     │        |
        |   ║   └─ Using skills       ║     │        |
        |   ║   └─ Burst damage       ║     │        |
        |   ╚═════╤═════════╤═════════╝     │        |
        |         │         │               │        |
        |     DONE:       LOST:             │        |
        |   dist>5m    target lost OR       │        |
        |   angle>20°   out of bounds       │        |
        |         │            │            |        |
        |         └─────┬──────┘            |        |
        |               └────────┬──────────┘        |
        |                        ▼                   |
        |              ╭──────────────────╮          |
        |              │  Back to SEARCH  │          |
        |              ╰──────────────────╯          |
        └────────────────────────────────────────────┘
                                 
        ┌────────────────────┴───────────────────────┐
        │     COLLISION DETECTION (From Any State)   │
        │  ╔═══════════════════════════════╗         │
        │  ║   COLLISION?                  ║         │
        │  ║   ─────────                   ║         │
        │  ║   └─ Physics impact detected  ║         │
        │  ╚══════════════╤════════════════╝         │
        │         Currently ATTACKING?               │
        │            ┌────┴──────────┐               |
        │         YES│               │NO             │
        │            │               │(Need to evade)| 
        │            │      ╔════════════════╗       │
        │            │      ║   DODGING      ║       │
        │            │      ║   ──────────   ║       │
        │            │      ║   └─ Evasion   ║       │
        │            │      ║   └─ 0.2s      ║       │
        │            │      ║   └─ Dash      ║       │
        │            │      ╚════════╤═══════╝       │ 
        │            │               │ After 0.2s    │
        │            │               ▼               │
        │            │        ╔════════════════╗     │
        │            │        ║   RECOVERING   ║     │
        │            │        ║   ──────────   ║     │
        │            │        ║   └─ Stabilize ║     │
        │            │        ║   └─ Return    ║     │
        │            │        ║   └─ 0.1s      ║     │
        │            │        ╚────────┬───────╝     │
        │            │           After stabilize     │
        │            └────────┬────────┘             │
        │                     ▼                      │
        │            ╭───────────────────╮           │
        │            | Back to SEARCHING |           │
        │            ╰───────────────────╯           │
        └────────────────────────────────────────────┘
```

#### Core Concept

FSM operates on **behavioral segmentation** with these principles:

1. **State Isolation**: Each state has independent decision logic (`HandleSearching()`, `HandleApproaching()`, etc.)
2. **Explicit Transitions**: Move between states only when thresholds are met
3. **Timer-Based Duration**: `stateTimer` tracks how long in current state
4. **Smooth Escalation**: Searching → Approaching → Attacking (progressive engagement)
5. **Defensive Recovery**: Dodging → Recovering (deescalation after threat)

The architecture elegantly handles this **decision hierarchy**:

$$\text{Behavior} = f(\text{CurrentState}, \text{Enemy Distance}, \text{Alignment Angle}, \text{Action Cooldowns})$$

Each state function computes appropriate actions without interference from other states.

#### Related Systems

| Method/Class/System | Purpose |
|---|---|
| `BotState enum` | Six behavioral states: Searching, Approaching, Attacking, Dodging, Recovering, Idle |
| `SumoAPI` | Provides state queries, distance/angle calculations, arena info |
| `SumoBotAPI` | Robot state wrapper (velocity, position, rotation, skill cooldowns) |
| `DashAction` | Burst movement with cooldown management |
| `SkillAction` | Skill execution (Boost/Stone) with cooldown checks |
| `AccelerateAction` | Continuous forward movement |
| `TurnAction` | Rotational movement with duration-based execution |
| `BounceEvent` | Collision metadata (which bot hit) |
| `BattleState` | Battle phase tracking (Ongoing, End, etc.) |

---

## Code Explanations

### Class Declaration & Enums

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

public class AlBot_FSM : Bot
{
    #region Runtime Properties
    public override string ID => "Bot_FSM";
    public override SkillType DefaultSkillType => SkillType.Boost;
    #endregion
```

**Explanation:**

- **`BotState` enum**: Defines six mutually-exclusive behavioral modes:
  - **`Searching`**: No clear enemy target, scan arena
  - **`Approaching`**: Enemy detected, closing distance
  - **`Attacking`**: Enemy in range, execute burst combo
  - **`Dodging`**: Defensive evasion after collision
  - **`Recovering`**: Stabilize movement post-dodge before resuming
  - **`Idle`**: Battle ended, no action

- **`ID` property**: Returns hardcoded `"Bot_FSM"` for identification

- **`DefaultSkillType`**: Uses `SkillType.Boost` for speed multiplication during attacks

---

### State Transition Thresholds

```csharp
#region State Transition Thresholds Properties
[Header("State Transition Thresholds")]
public float approachAngle = 20f;
public float attackAngle = 15f;
public float searchAngle = 45f;
public float approachDistance = 5.0f;
public float attackDistance = 2.5f;
public float searchRatio = 0.7f;
#endregion
```

**Purpose**: Define when to transition between Searching → Approaching → Attacking

**Parameter Breakdown**:

| Parameter | Default | Purpose |
|---|---|---|
| `approachAngle` | 20° | Alignment threshold to enter Approaching state |
| `attackAngle` | 15° | Tighter alignment needed to enter Attacking state |
| `searchAngle` | 45° | Divergence threshold to exit Approaching (return to Searching) |
| `approachDistance` | 5.0m | Distance threshold to enter Approaching state |
| `attackDistance` | 2.5m | Close-range threshold to enter Attacking state |
| `searchRatio` | 0.7 | Position ratio from arena center (0.7 × radius) before urgent acceleration |

**State Transition Logic**:
```
Searching → Approaching if:
  • angle < approachAngle (20°) AND
  • distance < approachDistance (5.0m)

Approaching → Attacking if:
  • distance < attackDistance (2.5m) AND
  • angle < attackAngle (15°)

Attacking/Approaching → Searching if:
  • angle > searchAngle (45°) OR
  • distance > arena bounds
```

---

### Behaviour Thresholds Properties

```csharp
#region Behaviour Thresholds Properties
[Header("Action & Behavior Modifiers")]
public float focusAngle = 3f;
public float dashSkillAngle = 10f;
public float searchTurnAngle = 15f;
public float minTurnDuration = 0.1f;
public float dodgeDuration = 0.2f;
public float recoveryDuration = 0.1f;
public float minAccelerationRatio = 0.9f;        
public float stableLinearVelocity = 1.0f;
public float stableAngularVelocity = 10.0f;
public float edgeAvoidDistance = 1f;
#endregion
```

**Purpose**: Fine-tune action execution within each state

| Parameter | Default | Purpose |
|---|---|---|
| `focusAngle` | 3° | Only turn if angle exceeds this (reduces micro-corrections) |
| `dashSkillAngle` | 10° | Alignment requirement to use Dash/Skill (very strict) |
| `searchTurnAngle` | 15° | Max rotation per turn during Searching (prevents jerky movement) |
| `minTurnDuration` | 0.1s | Minimum rotation time (smoother than instant) |
| `dodgeDuration` | 0.2s | How long to stay in Dodging state |
| `recoveryDuration` | 0.1s | How long to stabilize in Recovering state |
| `minAccelerationRatio` | 0.9 | Accelerate if velocity < 0.9 × max speed |
| `stableLinearVelocity` | 1.0 m/s | Linear velocity threshold for stable movement |
| `stableAngularVelocity` | 10.0°/s | Rotational velocity threshold for stable state |
| `edgeAvoidDistance` | 1.0m | Buffer zone from arena edge to trigger escape |

---

### Runtime Properties

```csharp
#region Runtime Properties
private SumoAPI api;
private PlayerSide mySide;
private BotState currentState = BotState.Searching;
private float stateTimer = 0f;
#endregion
```

**Explanation:**

- **`api`**: Cached API reference for all state handlers
- **`mySide`**: Identifies whether this is Player or Enemy side (used in collision handling)
- **`currentState`**: Current FSM state, initialized to `Searching`
- **`stateTimer`**: Accumulates time in current state (used for duration-based transitions like Dodging)

---

### Method: OnBotInit

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;
    currentState = BotState.Searching;
    stateTimer = 0f;
}
```

**Purpose**: Initialize the FSM at battle start.

**Explanation:**

- Caches the API reference
- Starts in `Searching` state (no prior knowledge of enemy)
- Resets state timer to 0

This ensures the bot begins in a neutral, exploratory state rather than making assumptions.

---

### Method: OnBotUpdate (State Machine Loop)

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

**Purpose**: Main update loop that dispatches to appropriate state handler.

**Explanation:**

- **`ClearCommands()`**: Resets action queue each frame (fresh decision each tick)

- **State caching**: `myRobot` and `enemyRobot` are extracted once for all handlers to use

- **`stateTimer += Time.deltaTime`**: Accumulates time in current state
  - Used by `HandleDodging()` and `HandleRecovering()` to determine when to exit
  - Allows duration-based behaviors (e.g., dodge for exactly 0.2 seconds)

- **`switch()` statement**: Dispatches to appropriate handler based on `currentState`

- **`Submit()`**: Submits accumulated actions after all decisions

- **Logging**: Outputs current state for debugging

**Flow Diagram**:
```
Update called
    ↓
Clear old actions
    ↓
Cache robot states
    ↓
Increment state timer
    ↓
Switch on currentState
    ├─ Searching → HandleSearching()
    ├─ Approaching → HandleApproaching()
    ├─ Attacking → HandleAttacking()
    ├─ Dodging → HandleDodging()
    ├─ Recovering → HandleRecovering()
    └─ Idle → HandleIdle()
    ↓
Submit new actions
    ↓
Log state
```

---

### Method: OnBotCollision

```csharp
public override void OnBotCollision(BounceEvent param)
{
    if (param.Actor != mySide)
    {
        ClearCommands();
        BotState newState = currentState == BotState.Attacking ? BotState.Attacking : BotState.Dodging;
        TransitionToState(newState);
    }
}
```

**Purpose**: Handle collision events intelligently.

**Explanation:**

- **Collision check**: `if (param.Actor != mySide)` — only react if **enemy hit us**
  - If we hit them, no defensive response needed

- **Smart state selection**:
  - If already `Attacking`: **Stay attacking** (capitalize on momentum)
  - Otherwise: **Switch to Dodging** (defensive evasion)

- **Action reset**: `ClearCommands()` flushes any in-progress actions

**Logic Flow**:
```
Collision detected
    ↓
Check if enemy was actor
    ├─ Yes: We got hit
    │   ├─ If already attacking: Stay aggressive (Attacking)
    │   └─ Else: Dodge defensively (Dodging)
    │
    └─ No: We hit them (no action needed)
```

This creates interesting asymmetry: aggressive bots sustain attacks, while defensive bots regroup.

---

### Method: OnBattleStateChanged

```csharp
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    if (state == BattleState.Battle_Ongoing)
        TransitionToState(BotState.Searching);
    else if (state == BattleState.Battle_End)
    {
        TransitionToState(BotState.Idle);
        ClearCommands();
    }
}
```

**Purpose**: Synchronize FSM state with battle lifecycle.

**Explanation:**

- **Battle start** (`Battle_Ongoing`): Reset to `Searching` (unknown opponent position)
- **Battle end** (`Battle_End`): Transition to `Idle` and clear actions
- **Unused battle states**: `Battle_Preparing`, `Battle_Countdown` don't trigger transitions

---

### Method: TransitionToState (State Machine Core)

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

**Purpose**: Safe state transition with cleanup.

**Explanation:**

- **Guard clause**: If already in target state, do nothing (prevents re-initialization)

- **Logging**: Tracks all state changes for debugging

- **State update**: Set new state

- **Timer reset**: `stateTimer = 0f` allows duration-based logic in new state
  - Example: Dodging state checks `if (stateTimer >= dodgeDuration)`

- **Command cleanup**: Clear any queued actions from previous state

**Critical Insight**: Timer reset enables **clean state entry**. A handler can depend on `stateTimer` starting from 0 in its state.

---

### Method: HandleSearching

```csharp
private void HandleSearching(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    float angleToEnemy = api.Angle();
    float distanceToEnemy = Vector3.Distance(enemyRobot.Position, myRobot.Position);

    if (Mathf.Abs(angleToEnemy) < approachAngle && distanceToEnemy < approachDistance)
    {
        TransitionToState(BotState.Approaching);
        return;
    }

    if (myRobot.LinearVelocity.magnitude < myRobot.MoveSpeed * minAccelerationRatio)
    {
        if (Vector3.Distance(myRobot.Position, api.BattleInfo.ArenaPosition) > api.BattleInfo.ArenaRadius * searchRatio || distanceToEnemy > approachDistance)
            Enqueue(new AccelerateAction(InputType.Script));
    }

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

**Purpose**: Exploration mode—seek and approach enemy.

**Part 1: Transition Condition**

```csharp
if (Mathf.Abs(angleToEnemy) < approachAngle && distanceToEnemy < approachDistance)
{
    TransitionToState(BotState.Approaching);
    return;
}
```

When enemy is reasonably aligned AND close enough, advance to `Approaching`.

**Part 2: Conditional Acceleration**

```csharp
if (myRobot.LinearVelocity.magnitude < myRobot.MoveSpeed * minAccelerationRatio)
{
    if (Vector3.Distance(myRobot.Position, api.BattleInfo.ArenaPosition) > api.BattleInfo.ArenaRadius * searchRatio || distanceToEnemy > approachDistance)
        Enqueue(new AccelerateAction(InputType.Script));
}
```

**Logic**:
- Only accelerate if current velocity < 90% of max speed (prevent overspeed)
- Accelerate if:
  - Currently far from arena center (> 70% × radius), OR
  - Enemy is still distant (> `approachDistance`)

This prevents the bot from overshooting the arena edge when enemy is nearby.

**Part 3: Controlled Rotation**

```csharp
if (Mathf.Abs(angleToEnemy) > focusAngle)
{
    float turnAmount = Mathf.Min(Mathf.Abs(angleToEnemy), searchTurnAngle);
    turnAmount = Mathf.Max(turnAmount, minTurnDuration * myRobot.RotateSpeed);

    if (angleToEnemy > 0)
        Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, turnAmount));
    else
        Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, turnAmount));
}
```

Only turn if misaligned > 3°:

- **`turnAmount = Mathf.Min(..., searchTurnAngle)`**: Cap rotation per frame at 15°
- **`turnAmount = Mathf.Max(..., minTurnDuration × RotateSpeed)`**: Enforce minimum rotation duration

This creates **smooth, bounded turning** rather than jerky micro-corrections.

---

### Method: HandleApproaching

```csharp
private void HandleApproaching(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    float angleToEnemy = api.Angle();
    float distanceToEnemy = Vector3.Distance(enemyRobot.Position, myRobot.Position);

    if (distanceToEnemy < attackDistance && Mathf.Abs(angleToEnemy) < attackAngle)
    {
        TransitionToState(BotState.Attacking);
        return;
    }
    else if (Mathf.Abs(angleToEnemy) > searchAngle)
    {
        TransitionToState(BotState.Searching);
        return;
    }
    else if (distanceToEnemy > api.BattleInfo.ArenaRadius + 1f)
    {
        TransitionToState(BotState.Searching);
        return;
    }

    if (Mathf.Abs(angleToEnemy) > focusAngle)
    {
        float angleInDur = Mathf.Abs(angleToEnemy) / myRobot.RotateSpeed;
        angleInDur = Mathf.Max(angleInDur, minTurnDuration);

        if (angleToEnemy > 0)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, angleInDur));
        else
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, angleInDur));
    }

    if (myRobot.LinearVelocity.magnitude < myRobot.MoveSpeed * minAccelerationRatio)
        Enqueue(new AccelerateAction(InputType.Script));
}
```

**Purpose**: Close distance to enemy while maintaining alignment.

**Part 1: Multi-Branch Transitions**

```csharp
// Perfect conditions: advance to attack
if (distanceToEnemy < attackDistance && Mathf.Abs(angleToEnemy) < attackAngle)
{
    TransitionToState(BotState.Attacking);
    return;
}
// Lost target: return to search
else if (Mathf.Abs(angleToEnemy) > searchAngle)
{
    TransitionToState(BotState.Searching);
    return;
}
// Target fled beyond arena: return to search
else if (distanceToEnemy > api.BattleInfo.ArenaRadius + 1f)
{
    TransitionToState(BotState.Searching);
    return;
}
```

Demonstrates **defensive exit conditions**: abort approach if target deviates too much or escapes.

**Part 2: Proportional Rotation**

```csharp
float angleInDur = Mathf.Abs(angleToEnemy) / myRobot.RotateSpeed;
angleInDur = Mathf.Max(angleInDur, minTurnDuration);
```

Calculates turn duration to align perfectly before attacking.

**Part 3: Continuous Acceleration**

Maintain momentum toward target (unless velocity already near max).

---

### Method: HandleAttacking

```csharp
private void HandleAttacking(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    float angleToEnemy = api.Angle();
    float distanceToEnemy = Vector3.Distance(enemyRobot.Position, myRobot.Position);

    if (distanceToEnemy > approachDistance || Mathf.Abs(angleToEnemy) > approachAngle)
    {
        TransitionToState(BotState.Approaching);
        return;
    }

    if (Mathf.Abs(angleToEnemy) > focusAngle)
    {
        float angleInDur = Mathf.Abs(angleToEnemy) / myRobot.RotateSpeed;
        angleInDur = Mathf.Max(angleInDur, minTurnDuration);

        if (angleToEnemy > 0)
        {
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, angleInDur));
        }
        else
        {
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, angleInDur));
        }
    }

    if (!myRobot.IsDashOnCooldown && Mathf.Abs(angleToEnemy) < dashSkillAngle)
    {
        Enqueue(new DashAction(InputType.Script));
    }

    if (!myRobot.Skill.IsSkillOnCooldown && Mathf.Abs(angleToEnemy) < dashSkillAngle)
    {
        Enqueue(new SkillAction(InputType.Script));
    }

    if (myRobot.LinearVelocity.magnitude < myRobot.MoveSpeed * minAccelerationRatio)
    {
        Enqueue(new AccelerateAction(InputType.Script));
    }
}
```

**Purpose**: Execute offensive combo when enemy is close and aligned.

**Part 1: Retreat Condition**

```csharp
if (distanceToEnemy > approachDistance || Mathf.Abs(angleToEnemy) > approachAngle)
{
    TransitionToState(BotState.Approaching);
    return;
}
```

Fall back to approaching if enemy breaks contact or misaligns significantly.

**Part 2: Fine Alignment**

Similar proportional rotation as `HandleApproaching()`.

**Part 3: Burst Combo**

```csharp
if (!myRobot.IsDashOnCooldown && Mathf.Abs(angleToEnemy) < dashSkillAngle)
{
    Enqueue(new DashAction(InputType.Script));
}

if (!myRobot.Skill.IsSkillOnCooldown && Mathf.Abs(angleToEnemy) < dashSkillAngle)
{
    Enqueue(new SkillAction(InputType.Script));
}
```

Strictest alignment requirement (`dashSkillAngle = 10°`):
1. Dash only if available AND well-aligned
2. Skill only if available AND well-aligned
3. Both can queue the same frame

**Action Sequence**:
```
Frame 1: Dash (if available)
Frame 2: Skill/Boost (if available)
Frame 3+: Accelerate (sustained push)
```

**Part 4: Perpetual Acceleration**

Always accelerate during attacking to maintain pressure.

---

### Method: HandleDodging

```csharp
private void HandleDodging(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    Vector2 directionToEnemy = (enemyRobot.Position - myRobot.Position).normalized;
    Vector2 dodgeDirection = new Vector2(-directionToEnemy.y, directionToEnemy.x); 
    Vector2 arenaCenter = api.BattleInfo.ArenaPosition;

    if (Vector2.Distance(myRobot.Position, arenaCenter) > api.BattleInfo.ArenaRadius - edgeAvoidDistance)
        dodgeDirection = (arenaCenter - myRobot.Position).normalized;
    else
    {
        // Randomize dodge direction slightly
        float randomAngle = Random.Range(-Mathf.PI / 4, Mathf.PI / 4);
        dodgeDirection = Quaternion.Euler(0, 0, randomAngle) * dodgeDirection;
    }

    float dodgeTurnDuration = Random.Range(dodgeDuration / 2f, dodgeDuration * 2f);
    Enqueue(new TurnAction(InputType.Script, dodgeDirection.x > 0 ? ActionType.TurnLeft : ActionType.TurnRight, dodgeTurnDuration));

    if (myRobot.LinearVelocity.magnitude < myRobot.MoveSpeed * minAccelerationRatio)
        Enqueue(new AccelerateAction(InputType.Script));

    if (stateTimer >= dodgeDuration)
        TransitionToState(BotState.Recovering);
}
```

**Purpose**: Evasive maneuver after being hit.

**Part 1: Perpendicular Dodge**

```csharp
Vector2 directionToEnemy = (enemyRobot.Position - myRobot.Position).normalized;
Vector2 dodgeDirection = new Vector2(-directionToEnemy.y, directionToEnemy.x);
```

Rotates enemy direction vector by 90°, creating perpendicular escape:

$$\text{perpendicular}(x, y) = (-y, x)$$

**Geometric Insight**:
```
Enemy at (1, 0) → Dodge direction: (0, 1) (perpendicular)
Enemy at (0, 1) → Dodge direction: (-1, 0) (perpendicular)
```

**Part 2: Edge Safety Override**

```csharp
if (Vector2.Distance(myRobot.Position, arenaCenter) > api.BattleInfo.ArenaRadius - edgeAvoidDistance)
    dodgeDirection = (arenaCenter - myRobot.Position).normalized;
```

If near arena edge, prioritize center-ward movement over perpendicular dodge.

**Part 3: Randomized Dodge**

```csharp
float randomAngle = Random.Range(-Mathf.PI / 4, Mathf.PI / 4);
dodgeDirection = Quaternion.Euler(0, 0, randomAngle) * dodgeDirection;
```

Add ±45° randomization to perpendicular dodge, preventing predictable patterns.

**Part 4: Duration-Based Exit**

```csharp
if (stateTimer >= dodgeDuration)
    TransitionToState(BotState.Recovering);
```

Stay in Dodging for exactly `dodgeDuration` (0.2s) before stabilizing.

---

### Method: HandleRecovering

```csharp
private void HandleRecovering(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    if (stateTimer >= recoveryDuration || (myRobot.LinearVelocity.magnitude < stableLinearVelocity && Mathf.Abs(myRobot.AngularVelocity) < stableAngularVelocity))
        TransitionToState(BotState.Searching);

    if (myRobot.LinearVelocity.magnitude < myRobot.MoveSpeed * minAccelerationRatio)
    {
        Vector2 directionToCenter = (api.BattleInfo.ArenaPosition - myRobot.Position).normalized;
        Vector2 forward = Quaternion.Euler(0, 0, myRobot.Rotation) * Vector2.up;
        float angleToCenter = Vector2.SignedAngle(forward, directionToCenter);
        
        if (angleToCenter < 0)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, Mathf.Max(minTurnDuration, Mathf.Abs(angleToCenter) / myRobot.RotateSpeed)));
        else if (angleToCenter > 0)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, Mathf.Max(minTurnDuration, Mathf.Abs(angleToCenter) / myRobot.RotateSpeed)));
        
        float distance = Vector2.Distance(myRobot.Position, api.BattleInfo.ArenaPosition);
        if (distance < api.BattleInfo.ArenaRadius - edgeAvoidDistance)
            Enqueue(new AccelerateAction(InputType.Script));
    }
}
```

**Purpose**: Stabilize movement and return to safe position after dodging.

**Part 1: Exit Conditions (Dual Criteria)**

```csharp
if (stateTimer >= recoveryDuration || (myRobot.LinearVelocity.magnitude < stableLinearVelocity && Mathf.Abs(myRobot.AngularVelocity) < stableAngularVelocity))
    TransitionToState(BotState.Searching);
```

Exit when **either**:
- Timer expires (0.1s), OR
- Movement is naturally stable (velocity slow, rotation controlled)

This allows early exit if stable quickly, or forces wait if chaotic.

**Part 2: Return to Arena Center**

```csharp
Vector2 directionToCenter = (api.BattleInfo.ArenaPosition - myRobot.Position).normalized;
Vector2 forward = Quaternion.Euler(0, 0, myRobot.Rotation) * Vector2.up;
float angleToCenter = Vector2.SignedAngle(forward, directionToCenter);
```

Calculates signed angle toward arena center (same method used in Approaching).

**Part 3: Conditional Movement**

Only move if velocity is below 90% of max speed, and only:
- Turn to face arena center
- Accelerate if closer to center than the safe buffer zone

This prevents overshooting away from arena.

---

### Method: HandleIdle

```csharp
private void HandleIdle(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    if (api.BattleInfo.CurrentState == BattleState.Battle_Ongoing)
        TransitionToState(BotState.Searching);
}
```

**Purpose**: Placeholder for battle-end state.

**Behavior**: If battle unexpectedly resumes (rare edge case), return to Searching.

---

## Improvement

### Potential Improvements

#### Improvement 1: Velocity Prediction in Approaching State

**Current Issue**: Bot approaches based only on current distance, not enemy velocity. Fast-moving enemies can escape while bot still approaches.

**Solution**:
```csharp
private void HandleApproaching(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    float angleToEnemy = api.Angle();
    float distanceToEnemy = Vector3.Distance(enemyRobot.Position, myRobot.Position);
    
    // Predict enemy position in next 0.5 seconds
    Vector2 predictedEnemyPos = enemyRobot.Position + (enemyRobot.LinearVelocity * 0.5f);
    Vector2 myPos = myRobot.Position;
    float predictedDistance = Vector2.Distance(myPos, predictedEnemyPos);
    
    Logger.Info($"Current Distance: {distanceToEnemy:F2}, Predicted Distance: {predictedDistance:F2}");
    
    // Use predicted distance for decisions
    if (distanceToEnemy < attackDistance && Mathf.Abs(angleToEnemy) < attackAngle)
    {
        TransitionToState(BotState.Attacking);
        return;
    }
    else if (Mathf.Abs(angleToEnemy) > searchAngle || predictedDistance > approachDistance * 1.5f)
    {
        TransitionToState(BotState.Searching);
        return;
    }
    else if (distanceToEnemy > api.BattleInfo.ArenaRadius + 1f)
    {
        TransitionToState(BotState.Searching);
        return;
    }

    // Rest of method same...
}
```

**Benefits**:
- Detects if enemy is escaping before they get far away
- Predicts interception points for faster engagement
- More responsive to enemy mobility changes
- Scales with enemy velocity (catches fast bots, relaxes on slow bots)

---

#### Improvement 2: State History for Better Decisions

**Current Issue**: FSM resets state memory on every transition. No context about previous aggression level.

**Solution**:
```csharp
private BotState previousState = BotState.Searching;
private int consecutiveAttackFailures = 0;
private const int MAX_ATTACK_FAILURES = 3;

public override void OnBotUpdate()
{
    ClearCommands();
    SumoBotAPI myRobot = api.MyRobot;
    SumoBotAPI enemyRobot = api.EnemyRobot;
    stateTimer += Time.deltaTime; 

    // Track previous state for history
    if (previousState != currentState)
    {
        previousState = currentState;
        if (currentState != BotState.Attacking)
            consecutiveAttackFailures = 0;  // Reset on non-attack
    }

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
    Logger.Info($"Current State: {currentState} | Attack Failures: {consecutiveAttackFailures}");
}

private void HandleAttacking(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    float angleToEnemy = api.Angle();
    float distanceToEnemy = Vector3.Distance(enemyRobot.Position, myRobot.Position);

    if (distanceToEnemy > approachDistance || Mathf.Abs(angleToEnemy) > approachAngle)
    {
        consecutiveAttackFailures++;
        if (consecutiveAttackFailures > MAX_ATTACK_FAILURES)
        {
            // Give up attacking this target, return to searching
            TransitionToState(BotState.Searching);
            consecutiveAttackFailures = 0;
            return;
        }
        TransitionToState(BotState.Approaching);
        return;
    }
    
    // Reset counter on successful attack
    consecutiveAttackFailures = 0;

    // Rest of method same...
}
```

**Benefits**:
- Gives up on unresponsive targets (improves efficiency)
- Adapts strategy based on recent history
- Prevents infinite approach loops
- Enables learning-like behavior

---

#### Improvement 3: Dynamic Threshold Adjustment Based on Cooldowns

**Current Issue**: Bot uses same aggressive thresholds regardless of skill availability, wasting CDs.

**Solution**:
```csharp
private float GetDynamicAttackAngle(SumoBotAPI myRobot)
{
    // More aggressive angle if skills available
    bool dashReady = !myRobot.IsDashOnCooldown;
    bool skillReady = !myRobot.Skill.IsSkillOnCooldown;
    
    if (dashReady && skillReady)
        return attackAngle;  // Both ready: very aggressive (15°)
    else if (dashReady || skillReady)
        return attackAngle + 5f;  // One ready: slightly aggressive (20°)
    else
        return attackAngle + 10f;  // Both on cooldown: conservative (25°)
}

private float GetDynamicApproachDistance(SumoBotAPI myRobot)
{
    bool dashReady = !myRobot.IsDashOnCooldown;
    
    if (dashReady)
        return approachDistance;  // Normal distance (5.0m)
    else
        return approachDistance * 0.7f;  // Closer required if dash unavailable (3.5m)
}

private void HandleApproaching(SumoBotAPI myRobot, SumoBotAPI enemyRobot)
{
    float angleToEnemy = api.Angle();
    float distanceToEnemy = Vector3.Distance(enemyRobot.Position, myRobot.Position);
    
    float dynamicAttackAngle = GetDynamicAttackAngle(myRobot);
    float dynamicApproachDistance = GetDynamicApproachDistance(myRobot);

    if (distanceToEnemy < attackDistance && Mathf.Abs(angleToEnemy) < dynamicAttackAngle)
    {
        TransitionToState(BotState.Attacking);
        return;
    }
    // Rest of method...
}
```

**Benefits**:
- Automatically adjusts aggression based on cooldown state
- Prevents attacking when skills are unavailable
- Better resource management
- Reactive without hard-coding skill timings

---

### Do's & Don'ts

#### Do's

> [!NOTE]
> **1. Always reset stateTimer when transitioning states**  
> Duration-based behaviors (Dodging, Recovering) depend on timer starting from 0 in new state.
>
> ```csharp
> private void TransitionToState(BotState newState)
> {
>     if (currentState == newState) return;
>     currentState = newState;
>     stateTimer = 0f;  // CRITICAL: Reset for duration logic
>     ClearCommands();
> }
> ```
> 
> **2. Use separate angle thresholds for different decision phases**  
> `focusAngle` (3°) for minor corrections, `dashSkillAngle` (10°) for burst actions. This creates graduated precision.
>
> ```csharp
> // Only micro-correct if > 3° off
> if (Mathf.Abs(angleToEnemy) > focusAngle)
> {
>     // Rotate...
> }
> 
> // Only use expensive skills if very well-aligned < 10°
> if (!myRobot.IsDashOnCooldown && Mathf.Abs(angleToEnemy) < dashSkillAngle)
> {
>     Enqueue(new DashAction(...));
> }
> ```
> 
> **3. Gate transitions with multiple conditions (AND/OR logic)**  
> Single-condition transitions fail to capture game complexity. Combine distance + angle + velocity for robust FSM.
>
> ```csharp
> // GOOD: Multiple conditions
> if (distanceToEnemy < attackDistance && Mathf.Abs(angleToEnemy) < attackAngle)
> {
>     TransitionToState(BotState.Attacking);
> }
> 
> // BAD: Single condition vulnerable to noise
> if (distanceToEnemy < attackDistance)
> {
>     TransitionToState(BotState.Attacking);
> }
> ```

---

#### Don'ts

> [!CAUTION]
> **1. Don't forget to clear commands at the start of OnBotUpdate()**  
> Failing to clear allows previous frame's actions to persist, causing duplicate or stale actions.
>
> ```csharp
> // BAD: Actions accumulate across frames
> public override void OnBotUpdate()
> {
>     // No ClearCommands()
>     Enqueue(new AccelerateAction(...));
>     Submit();
> }
> 
> // GOOD: Fresh decision each frame
> public override void OnBotUpdate()
> {
>     ClearCommands();  // Clean slate
>     // ... decisions ...
>     Submit();
> }
> ```
> 
> **2. Don't create circular state transitions without guards**  
>
> If Attacking → Approaching → Attacking oscillates infinitely, the bot thrashes without producing useful behavior.
>
> ```csharp
> // BAD: Oscillation risk
> // In HandleApproaching:
> if (distanceToEnemy < attackDistance)
>     TransitionToState(BotState.Attacking);
> 
> // In HandleAttacking:
> if (distanceToEnemy > attackDistance)
>     TransitionToState(BotState.Approaching);
> 
> // GOOD: Add hysteresis / debouncing
> if (distanceToEnemy > attackDistance * 1.2f)  // Bigger margin
>     TransitionToState(BotState.Approaching);
> ```
> 
> **3. Don't mix per-frame and per-state timers without clarity**  
> Be explicit about which behavior uses which timer to avoid timing bugs.
>
> ```csharp
> // CONFUSING: Unclear what each timer tracks
> if (Time.time > someTime) { ... }
> if (stateTimer > someOtherTime) { ... }
> 
> // CLEAR: Document timer purpose
> // stateTimer = duration in current state
> // updateCounter = frames elapsed this update
> float updateCounter = 0;
> if (stateTimer >= dodgeDuration) { ... }  // State-based
> ```

---

## Summary

**AIBot_FSM** demonstrates a sophisticated **behavioral architecture** using:

- ✅ Six distinct behavioral states with explicit transitions
- ✅ Graduated precision (focusAngle < attackAngle < searchAngle)
- ✅ Multi-condition gates preventing false transitions
- ✅ Timer-based state duration for smooth behavior sequencing
- ✅ Defensive recovery after collisions
- ✅ Arena boundary protection
- ✅ Cooldown-aware action gating
- ✅ Context-dependent decision-making per state

**Strengths**:
- Highly maintainable (each state is a separate method)
- Easily debuggable (clear state logging)
- Extensible (add states without changing existing logic)
- Realistic (mimics multi-step strategies humans use)

**Limitations**:
- Higher computational cost than reactive bots (more conditions)
- Transition thresholds must be carefully tuned (6 angle/distance parameters)
- No learning between battles (pure rule-based)