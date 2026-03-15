# AIBot_BT

> [!NOTE]  
> This doc is an explanation of `AIBot_BT.cs`.  

## Overview

### Algorithm & Approach

**AIBot_BT** (Behavior Tree) is a hierarchical bot architecture that organizes decision-making as a tree of composable nodes. Rather than explicit state transitions or reactive rules, the behavior tree uses **selector and sequence compositors** to elegantly express priority-based behaviors: "Try attacking, if that fails try approaching, if that fails search."

#### Core Algorithm: Priority-Based Hierarchical Selector

The behavior tree operates on a simple but powerful principle: **delegate traversal with early termination**:

```
                ┌─────────────────┐
                │ Selector (root) │
                │   TryNext()     │
                └────────┬────────┘
                         │
         ┌───────────────┼───────────────┬────────────┐
         │               │               │            │
┌────────▼────────┐  ┌───▼────────┐  ┌───▼─────┐  ┌───▼───┐
│ Sequence #1     │  │ Sequence#2 │  │ Search  │  │ Idle  │
│  (Attack Path)  │  │(Approach P)│  │ Action  │  │Action │
└────────┬────────┘  └──────┬─────┘  └────┬────┘  └───┬───┘
         │                  │             │           │
┌────────▼──────────┐  ┌────▼───────┐     │           │
│ enemy in atkrange?│  │ enemy in   │     │           │
│                   │  │  aprrange? │     │           │
│ (dist<2.5m        │  │ (dist<5m   │     │           │
│  angle<15°)       │  │  angle<20°)│     │           │
└────────┬──────────┘  └───┬────────┘     │           │
         │                 │              │           │
┌────────▼────────┐  ┌─────▼──────┐       │           │
│ Action          │  │ Action     │       │           │
│ Attack()        │  │Approach()  │       │           │
│ Dash + Skill    │  │Turn + Move │       │           │
│ + Accelerate    │  │+ Accelerate│       │           │
└─────┬───────────┘  └─────┬──────┘       │           │
      │                    │              │           │
   SUCCESS              SUCCESS        [Always   [Fallback]
[Return STOP]        [Return STOP]     Success]
                                                 
```

**Tree Execution Flow**:

1. **Selector** tries children in order (top to bottom)
2. If child returns **Success** → Selector stops and returns (behavior executed)
3. If child returns **Failure** → Try next sibling
4. Each **Sequence** must pass its Condition AND Action
5. First matching behavior wins; others are skipped

**Example Traces**:

| Enemy State | Evaluation Path | Result |
|---|---|---|
| Distance 2m, Angle 10° | Seq#1 Condition→true → Attack() | **ATTACK** (Dash+Skill+Accel) |
| Distance 4m, Angle 18° | Seq#1 Condition→false → Seq#2 Condition→true → Approach() | **APPROACH** (Turn+Accel) |
| Distance 7m, Angle 50° | Seq#1 false → Seq#2 false → Search() | **SEARCH** (Scan+Accel) |

#### Core Concept

The behavior tree uses **hierarchical composition** with these principles:

1. **Selectors**: Try child nodes in order until one succeeds (OR logic)
2. **Sequences**: Execute children in order; all must succeed to continue (AND logic)
3. **Conditions**: Guard gates that determine if an action should execute
4. **Early Termination**: Stop executing once a branch succeeds
5. **Declarative Structure**: Tree layout clearly expresses priority and behavior goals

**Decision Formula**:

$$\text{Behavior} = \text{SelectFirst}(\text{Conditions}, \text{Actions})$$

The tree evaluates branches top-to-bottom, executing the highest-priority valid behavior.

#### Related Classes & Systems

| Class/System | Purpose |
|---|---|
| **BTNode** | Abstract base class for all behavior tree nodes |
| **Selector** | Composite node: tries children until one succeeds (OR) |
| **Sequence** | Composite node: executes all children, stops on failure (AND) |
| **ConditionNode** | Leaf node: evaluates boolean condition, returns Success/Failure |
| **ActionNode** | Leaf node: executes action, returns Success/Failure/Running |
| **BTNode.State** | Enum: Success, Failure, Running (status codes) |
| **SumoAPI** | State queries, distance/angle calculations |
| **SumoBotAPI** | Robot state wrapper (velocity, cooldowns, position) |
| **DashAction/SkillAction/AccelerateAction** | Action implementations executed by leaf nodes |

---

## Code Explanations

### Class Declaration & Override Properties

```csharp
public class AIBot_BT : Bot
{
    #region Runtime Properties
    public override string ID => "Bot_BT";
    public override SkillType DefaultSkillType => SkillType.Boost;
    #endregion
```

**Explanation:**

- **`ID` property**: Returns hardcoded `"Bot_BT"` for unique identification
- **`DefaultSkillType`**: Uses `SkillType.Boost` for speed multiplication during attacks
- Standard Sumobot interface conformance

---

### Behavior Tree Parameters

```csharp
#region Behavior Tree Parameters
[Header("BT Parameters")]
public float approachAngle = 20f;
public float attackAngle = 15f;
public float dashSkillAngle = 10f;
public float approachDistance = 5.0f;
public float attackDistance = 2.5f;
public float minTurnDuration = 0.1f;
public float minAccelerationRatio = 0.9f;
#endregion
```

**Purpose**: Define thresholds used by condition nodes

| Parameter | Default | Purpose |
|---|---|---|
| `approachAngle` | 20° | Alignment for Approach range check |
| `attackAngle` | 15° | Alignment for Attack range check |
| `dashSkillAngle` | 10° | Alignment requirement for Dash/Skill usage |
| `approachDistance` | 5.0m | Distance threshold for Approach condition |
| `attackDistance` | 2.5m | Distance threshold for Attack condition |
| `minTurnDuration` | 0.1s | Minimum rotation time (smoother movement) |
| `minAccelerationRatio` | 0.9 | Accelerate if velocity < 0.9 × max speed |

These parameters are directly used by condition nodes to gate behavior execution.

---

### Runtime Properties

```csharp
#region Runtime Properties
private SumoAPI api;
public BTNode root;
#endregion
```

**Explanation:**

- **`api`**: Cached SumoAPI instance for all condition/action nodes
- **`root`**: The root node of the behavior tree, initialized in `OnBotInit()`
- Note: `root` is public to allow runtime tree inspection/modification (useful for debugging)

---

### Method: OnBotInit (Tree Construction)

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;

    root = new Selector(
        new Sequence(
            new ConditionNode(IsEnemyInAttackRange),
            new ActionNode(Attack)
        ),
        new Sequence(
            new ConditionNode(IsEnemyInApproachRange),
            new ActionNode(Approach)
        ),
        new ActionNode(Search),
        new ActionNode(Idle)
    );
}
```

**Purpose**: Initialize the behavior tree structure at battle start.

**Tree Structure Breakdown**:

**Root: Selector** — Try children in order until one succeeds

1. **First branch: Sequence (Attack)**
   ```
   IF IsEnemyInAttackRange() == true
     THEN Execute Attack()
   ```
   - Condition checks if enemy is close and aligned enough
   - If true, execute attack combo and return Success
   - Selector stops here (no further branches executed)

2. **Second branch: Sequence (Approach)**
   ```
   IF IsEnemyInApproachRange() == true
     THEN Execute Approach()
   ```
   - Only evaluated if attack condition failed
   - Drives bot toward enemy

3. **Third branch: Action (Search)**
   ```
   ALWAYS Execute Search()
   ```
   - Only reached if both approach and attack failed
   - Always succeeds, so selector terminates here

4. **Fourth branch: Action (Idle)**
   ```
   ALWAYS Execute Idle()
   ```
   - Fallback (rarely reached since Search always succeeds)

**Tree Execution Example**:
```
Frame 1: Enemy at distance 6m, angle 30°
  → Try Attack: IsEnemyInAttackRange() = false (too far)
  → Try Approach: IsEnemyInApproachRange() = true ✓
  → Execute Approach action
  → Selector returns Success, stop

Frame 2: Enemy at distance 2m, angle 10°
  → Try Attack: IsEnemyInAttackRange() = true ✓
  → Execute Attack action
  → Selector returns Success, stop
```

**Key Insight**: The tree automatically prioritizes **Attack** over **Approach** over **Search**. No explicit state machine needed—behavior emerges from structure.

---

### Method: OnBotUpdate (Tree Tick)

```csharp
public override void OnBotUpdate()
{
    ClearCommands();
    root.Tick();
    Submit();
}
```

**Purpose**: Execute one tick of the behavior tree each frame.

**Explanation:**

- **`ClearCommands()`**: Fresh action queue each frame
- **`root.Tick()`**: Traverse tree from root, executing appropriate behavior
  - Evaluates conditions top-to-bottom
  - Executes first-matching action
  - Returns state (Success/Failure/Running)
- **`Submit()`**: Submit all queued actions to game system

**Flow**:
```
For each frame:
  1. Clear old actions
  2. Traverse tree (root.Tick())
     ├─ Check attack condition
     ├─ If fail, check approach condition
     ├─ If fail, execute search
     └─ Queue appropriate actions
  3. Submit actions to game
```

This is **extremely elegant**—a single tree traversal handles all behavior logic.

---

### Method: OnBotCollision

```csharp
public override void OnBotCollision(BounceEvent param)
{
    // Could integrate a temporary BT override for collision reaction
}
```

**Purpose**: Handle collision events (currently empty).

**Note**: The comment suggests potential for integration (e.g., interrupt current tree to execute evasive action temporarily). Currently unused, making this bot vulnerable to being trapped in loops during collision sequences.

---

### Method: OnBattleStateChanged

```csharp
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    // Optional resets or emergency logic
}
```

**Purpose**: Sync with battle lifecycle (currently empty).

**Potential Use**: Could reset tree state, rebuild tree for new battle, or trigger special logic on battle end.

---

### Condition Nodes (Decision Points)

#### IsEnemyVisible()

```csharp
private bool IsEnemyVisible()
{
    float angle = Mathf.Abs(api.Angle());
    float dist = Vector3.Distance(api.MyRobot.Position, api.EnemyRobot.Position);
    return angle < 90f && dist < 10f;
}
```

**Purpose**: Check if enemy is within general detection range (unused in current tree).

**Logic**: Enemy is visible if within 90° viewing angle AND within 10m distance.

**Note**: Defined but not integrated into the tree—could be used as a guard for more complex behaviors.

---

#### IsEnemyInApproachRange()

```csharp
private bool IsEnemyInApproachRange()
{
    float angle = Mathf.Abs(api.Angle());
    float dist = Vector3.Distance(api.MyRobot.Position, api.EnemyRobot.Position);
    return angle < approachAngle && dist < approachDistance;
}
```

**Purpose**: Gate the Approach behavior.

**Condition**: 
$$\text{CanApproach} = (|\text{angle}| < 20°) \land (\text{distance} < 5.0\text{m})$$

**Meaning**: Enemy is reasonably close and somewhat aligned, but not close enough for aggressive attack.

---

#### IsEnemyInAttackRange()

```csharp
private bool IsEnemyInAttackRange()
{
    float angle = Mathf.Abs(api.Angle());
    float dist = Vector3.Distance(api.MyRobot.Position, api.EnemyRobot.Distance);
    return angle < attackAngle && dist < attackDistance;
}
```

**Purpose**: Gate the Attack behavior (burst combo execution).

**Condition**: 
$$\text{CanAttack} = (|\text{angle}| < 15°) \land (\text{distance} < 2.5\text{m})$$

**Meaning**: Enemy is very close AND well-aligned for reliable hit.

**Note**: This is the strictest condition—will only trigger when optimal conditions exist.

---

### Action Nodes (Behavior Implementations)

#### Search()

```csharp
private BTNode.State Search()
{
    float angle = api.Angle();
    float turnAmount = Mathf.Clamp(Mathf.Abs(angle), 5f, 30f);
    float duration = Mathf.Max(turnAmount / api.MyRobot.RotateSpeed, minTurnDuration);

    ActionType turn = angle >= 0 ? ActionType.TurnLeft : ActionType.TurnRight;
    Enqueue(new TurnAction(InputType.Script, turn, duration));

    if (api.MyRobot.LinearVelocity.magnitude < api.MyRobot.MoveSpeed * minAccelerationRatio)
        Enqueue(new AccelerateAction(InputType.Script));

    return BTNode.State.Success;
}
```

**Purpose**: Exploration behavior when no target is in approach range.

**Execution Steps**:

1. **Calculate turn amount**:
   ```csharp
   turnAmount = Clamp(|angle|, 5°, 30°)
   ```
   - Clamp angle between 5° and 30° (prevents tiny corrections, caps large turns)
   - Ensures smooth scanning motion

2. **Calculate turn duration**:
   ```csharp
   duration = Max(turnAmount / RotateSpeed, minTurnDuration)
   ```
   - Proportional to angle but enforces minimum duration
   - Example: 20° angle with 180°/s rotate speed = 0.11s

3. **Queue turn action** (direction determined by angle sign)

4. **Queue acceleration** if not at max speed

**Return Value**: Always returns `Success`

> [!NOTE]
> Returning `Success` is crucial—it tells the selector "I handled this, stop trying other branches."

---

#### Approach()

```csharp
private BTNode.State Approach()
{
    float angle = api.Angle();
    float distance = Vector3.Distance(api.EnemyRobot.Position, api.MyRobot.Position);

    if (Mathf.Abs(angle) > 3f)
    {
        float dur = Mathf.Max(Mathf.Abs(angle) / api.MyRobot.RotateSpeed, minTurnDuration);
        ActionType turn = angle > 0 ? ActionType.TurnLeft : ActionType.TurnRight;
        Enqueue(new TurnAction(InputType.Script, turn, dur));
    }

    if (api.MyRobot.LinearVelocity.magnitude < api.MyRobot.MoveSpeed * minAccelerationRatio)
        Enqueue(new AccelerateAction(InputType.Script));

    return BTNode.State.Success;
}
```

**Purpose**: Move toward enemy while maintaining rough alignment.

**Execution Steps**:

1. **Precise alignment**: Only turn if misaligned > 3°
   - Avoids micro-corrections that cause jitter
   - Uses proportional rotation duration

2. **Continuous acceleration**: Always accelerate to close distance

3. **Always succeeds**: Returns `Success` to stop selector traversal

**Difference from Search()**:
- Search uses loose 5-30° turn bounds (exploration)
- Approach uses precise 3° threshold with proportional duration (dedicated engagement)

---

#### Attack()

```csharp
private BTNode.State Attack()
{
    float angle = Mathf.Abs(api.Angle());

    if (!api.MyRobot.IsDashOnCooldown && angle < dashSkillAngle)
        Enqueue(new DashAction(InputType.Script));

    if (!api.MyRobot.Skill.IsSkillOnCooldown && angle < dashSkillAngle)
        Enqueue(new SkillAction(InputType.Script));

    if (api.MyRobot.LinearVelocity.magnitude < api.MyRobot.MoveSpeed * minAccelerationRatio)
        Enqueue(new AccelerateAction(InputType.Script));

    return BTNode.State.Success;
}
```

**Purpose**: Execute burst offensive combo when enemy is optimal range.

**Execution Steps**:

1. **Dash if available & well-aligned**: 
   - Conditions: `!IsDashOnCooldown AND |angle| < 10°`
   - High-speed burst damage

2. **Skill if available & well-aligned**:
   - Conditions: `!IsSkillOnCooldown AND |angle| < 10°`
   - Speed multiplier (Boost) for following accelerations

3. **Always accelerate**: Maintain pressure

**Action Sequence** (conceptually):
```
Frame t: Dash queued
Frame t+1: Skill/Boost queued
Frame t+2+: Accelerate (boosted)
```

**Return Value**: Always `Success` (highest-priority behavior executed)

---

#### Idle()

```csharp
private BTNode.State Idle()
{
    return BTNode.State.Success; // do nothing for now
}
```

**Purpose**: No-op fallback action.

**Usage**: Executed if all other branches somehow fail (rare edge case). Returns immediate success.

---

### Behavior Tree Core Classes

#### BTNode (Abstract Base)

```csharp
public abstract class BTNode
{
    public enum State { Success, Failure, Running }
    public abstract State Tick();
}
```

**Purpose**: Base class for all tree nodes.

**State enum**:
- **`Success`**: Action completed successfully / Condition true / Sequence completed
- **`Failure`**: Action failed / Condition false / Sequence incomplete
- **`Running`**: Action in progress (not used in this implementation)

**`Tick()` method**: Execute node logic, return status.

---

#### Selector (Composite)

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
                return result;
        }
        return State.Failure;
    }
}
```

**Purpose**: Priority selector—execute children until one succeeds.

**Semantics** (OR logic):
$$\text{Selector} = \bigvee_{i} \text{Child}_i$$

**Execution**:
```
For each child (in order):
  1. Tick child
  2. If result ≠ Failure, return that result (STOP)
  3. Otherwise, continue to next child
4. If all failed, return Failure
```

**Example** (from root):
```
Tick Sequence(Condition: Attack, Action: Attack)
  → Result: Success → Return Success to Selector (STOP)
  → Never evaluates Sequence(Condition: Approach, ...)
```

---

#### Sequence (Composite)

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
                return result;
        }
        return State.Success;
    }
}
```

**Purpose**: Mandatory sequence—all children must succeed.

**Semantics** (AND logic):
$$\text{Sequence} = \bigwedge_{i} \text{Child}_i$$

**Execution**:
```
For each child (in order):
  1. Tick child
  2. If result ≠ Success, return that result (STOP)
  3. Otherwise, continue to next child
4. If all succeeded, return Success
```

**Example** (Attack sequence):
```
Tick ConditionNode(IsEnemyInAttackRange)
  → If true (Success): Tick ActionNode(Attack)
  → If false (Failure): Return Failure to Selector (try next branch)
```

---

#### ConditionNode (Leaf)

```csharp
public class ConditionNode : BTNode
{
    private Func<bool> condition;
    public ConditionNode(Func<bool> condition) => this.condition = condition;
    public override State Tick() => condition() ? State.Success : State.Failure;
}
```

**Purpose**: Gate node—evaluates boolean condition.

**Behavior**:
- Calls delegate function
- Returns `Success` if true
- Returns `Failure` if false

**Usage in sequence**:
```
Sequence(
    new ConditionNode(IsEnemyInAttackRange),  // Must succeed
    new ActionNode(Attack)                     // Only if condition true
)
```

---

#### ActionNode (Leaf)

```csharp
public class ActionNode : BTNode
{
    private Func<State> action;
    public ActionNode(Func<State> action) => this.action = action;
    public override State Tick() => action();
}
```

**Purpose**: Execute action and return its status.

**Behavior**:
- Calls delegate function
- Function returns the node's state
- Typically returns `Success` (action completed)

**Usage**:
```
new ActionNode(Attack)  // Executes Attack(), returns its state
```

---

## Improvement

### Potential Improvements

#### Improvement 1: Add Collision Response Behavior

**Current Issue**: `OnBotCollision()` is empty, leaving the bot vulnerable to being pinned after collision.

**Solution**:
```csharp
private BTNode root;
private BTNode dodgeTree;
private float collisionCooldown = 0f;
private const float COLLISION_DURATION = 0.3f;

public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;

    // Normal behavior tree
    root = new Selector(
        new Sequence(
            new ConditionNode(IsEnemyInAttackRange),
            new ActionNode(Attack)
        ),
        new Sequence(
            new ConditionNode(IsEnemyInApproachRange),
            new ActionNode(Approach)
        ),
        new ActionNode(Search),
        new ActionNode(Idle)
    );

    // Dodge behavior tree (temporary override)
    dodgeTree = new Sequence(
        new ActionNode(Dodge)
    );
}

public override void OnBotUpdate()
{
    ClearCommands();
    
    // Use dodge tree if recently hit
    if (collisionCooldown > 0)
    {
        collisionCooldown -= Time.deltaTime;
        dodgeTree.Tick();
    }
    else
    {
        root.Tick();
    }
    
    Submit();
}

public override void OnBotCollision(BounceEvent param)
{
    if (param.Actor != api.MyRobot.Side)
    {
        collisionCooldown = COLLISION_DURATION;
        ClearCommands();
    }
}

private BTNode.State Dodge()
{
    Vector2 directionToEnemy = (api.EnemyRobot.Position - api.MyRobot.Position).normalized;
    Vector2 dodgeDirection = new Vector2(-directionToEnemy.y, directionToEnemy.x);
    
    float angleToDodge = Vector2.SignedAngle(Vector2.up, dodgeDirection);
    float duration = Mathf.Abs(angleToDodge) / api.MyRobot.RotateSpeed;
    
    ActionType turn = angleToDodge > 0 ? ActionType.TurnLeft : ActionType.TurnRight;
    Enqueue(new TurnAction(InputType.Script, turn, Mathf.Max(duration, minTurnDuration)));
    
    if (api.MyRobot.LinearVelocity.magnitude < api.MyRobot.MoveSpeed * minAccelerationRatio)
        Enqueue(new AccelerateAction(InputType.Script));
    
    return BTNode.State.Success;
}
```

**Benefits**:
- Responds immediately to collisions
- Escapes pin attempts with perpendicular evasion
- Returns to normal behavior after recovery period
- Simple interrupt mechanism (collision timer)

---

#### Improvement 2: Dynamic Tree Rebuilding Based on State

**Current Issue**: Static tree structure ignores battle state (Preparing vs. Ongoing).

**Solution**:
```csharp
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    if (state == BattleState.Battle_Ongoing)
    {
        // Rebuild aggressive tree during battle
        root = new Selector(
            new Sequence(
                new ConditionNode(IsEnemyInAttackRange),
                new ActionNode(Attack)
            ),
            new Sequence(
                new ConditionNode(IsEnemyInApproachRange),
                new ActionNode(Approach)
            ),
            new ActionNode(Search),
            new ActionNode(Idle)
        );
    }
    else if (state == BattleState.Preparing)
    {
        // Defensive tree during preparation (if needed)
        root = new ActionNode(Idle);
    }
    else if (state == BattleState.Battle_End)
    {
        // Stop all actions on battle end
        root = new ActionNode(Idle);
    }
}
```

**Benefits**:
- Different behavior trees for different battle phases
- Can have defensive vs. aggressive variants
- Configurable per battle state
- Enables complex multi-tree strategies

---

#### Improvement 3: Add Decorators for Cooldown-Aware Actions

**Current Issue**: Attack attempts even when skills are unavailable (wastes evaluations).

**Solution**:
```csharp
public class DecoratorNode : BTNode
{
    protected BTNode child;
    public DecoratorNode(BTNode child) => this.child = child;
    public override State Tick() => child.Tick();
}

public class NotDecorator : DecoratorNode
{
    private Func<bool> guard;
    public NotDecorator(Func<bool> guard, BTNode child) : base(child)
    {
        this.guard = guard;
    }

    public override State Tick()
    {
        return guard() ? State.Failure : child.Tick();
    }
}

// In OnBotInit:
root = new Selector(
    new Sequence(
        new ConditionNode(IsEnemyInAttackRange),
        new NotDecorator(
            () => api.MyRobot.IsDashOnCooldown && api.MyRobot.Skill.IsSkillOnCooldown,
            new ActionNode(Attack)
        )
    ),
    new Sequence(
        new ConditionNode(IsEnemyInApproachRange),
        new ActionNode(Approach)
    ),
    new ActionNode(Search),
    new ActionNode(Idle)
);
```

**Benefits**:
- Prevents attacking when all skills on cooldown
- Reusable decorator pattern for common conditions
- Cleaner tree structure with guards
- More efficient condition evaluation

---

### Do's & Don'ts

#### Do's

> [!NOTE]
> **1. Always return Success from action nodes that complete**
>
> Returning `Success` tells the selector "I handled this, stop." Returning `Failure` causes unexpected fallthrough to lower-priority branches.
>
> ```csharp
> private BTNode.State Attack()
> {
>     // ... execute attack actions ...
>     return BTNode.State.Success;  // REQUIRED: Stop selector
> }
> ```

> [!NOTE]
> **2. Use Conditions to guard Actions in Sequences**
>
> Always structure as `Sequence(Condition, Action)`. The condition returns Failure to cause sequence failure, short-circuiting the action.
>
> ```csharp
> // GOOD: Condition guards action
> new Sequence(
>     new ConditionNode(IsEnemyInAttackRange),
>     new ActionNode(Attack)
> )
> 
> // BAD: Action always executes regardless of condition
> new Sequence(
>     new ConditionNode(IsEnemyInAttackRange),
>     new ActionNode(AlwaysAttack)  // No check inside
> )
> ```

> [!NOTE]
> **3. Order Selector children by priority (most restrictive first)**
>
> Highest-priority behaviors should be attempted first. Attack (2500m range) before Approach (5m range) before Search.
>
> ```csharp
> root = new Selector(
>     Sequence(IsEnemyInAttackRange, Attack),      // Most restrictive
>     Sequence(IsEnemyInApproachRange, Approach),  // Medium
>     ActionNode(Search),                          // Least restrictive
>     ActionNode(Idle)                             // Fallback
> )
> ```

---

#### Don'ts

> [!NOTE]
> **1. Don't return different states from action nodes inconsistently**
>
> Some actions return `Success`, some `Failure`, some `Running`. Use consistent patterns to avoid confusing selector behavior.
>
> ```csharp
> // BAD: Inconsistent returns
> private BTNode.State Approach()
> {
>     if (someBadCondition) return BTNode.State.Failure;  // Fallback?
>     else return BTNode.State.Success;
> }
> 
> // GOOD: Always return Success (let selector handle fallback via condition)
> private BTNode.State Approach()
> {
>     // ... execute approach ...
>     return BTNode.State.Success;
> }
> ```

> [!NOTE]
> **2. Don't nest Selectors within Selectors without clear purpose**
>
> Deep selector nesting creates confusing priority chains. Keep trees shallow (2-3 levels max) for readability.
>
> ```csharp
> // BAD: Hard to follow priority
> new Selector(
>     new Selector(attackTree, approachTree),
>     new Selector(searchTree, idleTree)
> )
> 
> // GOOD: Flat structure, clear priority
> new Selector(
>     attackSequence,
>     approachSequence,
>     search,
>     idle
> )
> ```

> [!NOTE]
> **3. Don't forget that Sequences are AND logic (all must succeed)**
>
> If any child in a sequence fails, the whole sequence fails and selector moves to next branch. This can cause unexpected fallthrough.
>
> ```csharp
> // BAD: Action might fail mysteriously if condition logic is complex
> new Sequence(
>     new ConditionNode(Is Enemy Far),
>     new ActionNode(Attack)  // Executed even though enemy is far!
> )
> 
> // GOOD: Clear positive logic
> new Sequence(
>     new ConditionNode(IsEnemyInAttackRange),
>     new ActionNode(Attack)
> )
> ```

---

## Summary

**AIBot_BT** demonstrates a **declarative hierarchical architecture** using:  
- ✅ Behavior tree compositors (Selector, Sequence)
- ✅ Condition guarding (gate actions with boolean checks)
- ✅ Priority-based behavior selection (early termination)
- ✅ Elegant action queueing within tree leaves
- ✅ Support for future tree expansion (decorators, reusable subtrees)

**Strengths**:
- Highly readable—tree structure visually expresses behavior logic
- Modular—easy to add subtrees, reorder priorities, insert conditions
- Maintainable—each node type has single responsibility
- Compositional—reusable condition/action libraries

**Limitations**:
- No built-in collision response (currently empty handler)
- Static tree structure (doesn't adapt during battle)
- Limited to Success/Failure states (no Running for long-duration actions)
- Requires manual decorator implementation for complex guards