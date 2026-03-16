# AIBot_RuleBased_Utility

> [!NOTE]
> This doc is an explanation of `AIBot_RuleBased_Utility.cs`. 

## Overview

### Algorithm & Approach

**AIBot_RuleBased_Utility** is an advanced bot architecture that uses **Utility AI** to make decisions by evaluating multiple competing actions based on weighted considerations. Instead of fuzzy membership functions or discrete states, the utility bot assigns each action a score based on how well it satisfies a set of input considerations, then **selects the highest-utility actions**.

#### Core Algorithm: Utility AI Scoring System

The utility system operates in three phases:

```
Phase 1: EVALUATION (GameState → RawConsiderationValues)
  │
  Input: angle_to_enemy = 45°, distance = 0.3 (normalized)
  │
  Evaluator calculates raw values for each ConsiderationType:
  ├─ DistanceToEnemy:      1 - 0.3 = 0.7
  ├─ EnemyInFront:         cosine(45°) = 0.707
  ├─ DashIsReady:          (cooldown active) = -1
  └─ NotNearArena:         true = 0.01
  
  Output: {RawValue: 0.7, 0.707, -1, 0.01}
  

Phase 2: RESPONSE CURVE APPLICATION (RawValues → ConsiderationScores)
  │
  Each consideration has an AnimationCurve to transform raw values:
  ├─ DistanceToEnemy ResponseCurve: Linear(0,0 → 1,1)
  │   raw_value=0.7 → curve_output=0.7
  │
  ├─ EnemyInFront ResponseCurve: Custom(peak at 0.7)
  │   raw_value=0.707 → curve_output=0.95
  │
  └─ DashIsReady ResponseCurve: Linear(0,0 → 1,1)
      raw_value=-1 → clamped to 0 → curve_output=0.0
  
  Output: {ConsiderationScore: 0.7, 0.95, 0.0, 0.01}
  

Phase 3: ACTION SCORING & SELECTION (ConsiderationScores → TopActions)
  │
  For each action, multiply all consideration scores:
  ├─ Accelerate: 0.7 × 0.01 = 0.007
  ├─ Dash: 0.0 × 0.7 = 0.0 (killed by DashIsReady=0)
  ├─ TurnLeft: 0.5 × 0.6 = 0.3
  └─ Skill: 0.2 × 0.8 = 0.16
  
  Sorted by score:
  1. TurnLeft (0.3)
  2. Skill (0.16)
  3. Accelerate (0.007)
  4. Dash (0.0)
  
  Select top N actions (default topNumAction=2)
  Output: [TurnLeft, Skill]
```

#### Core Concept

Utility AI enables **flexible, multi-factorial decision-making**:

1. **Evaluation**: Query game state for 11 consideration types (distance, angle, cooldown, arena safety)
2. **Response Curves**: Apply non-linear transformations (AnimationCurve) to raw sensor values
3. **Aggregation**: Multiply consideration scores for each action (all must pass a threshold)
4. **Action Selection**: Choose top-N highest-utility actions

**Decision Formula** (Multiplicative Aggregation):

$$\text{ActionScore} = \prod_{i=1}^{n} \text{curve}_i(\text{raw}_i)$$

where $\text{raw}_i$ is the evaluator's output for consideration $i$ and $\text{curve}_i$ is the AnimationCurve response.

**Key Advantage**: Response curves provide **fine-grained control** over how raw sensor values map to decision weights. A linear curve differs dramatically from a sigmoid or exponential curve, allowing non-obvious strategy patterns (e.g., prefer acting only at specific distance ranges).

#### Related Classes & Systems

| Class/System | Purpose |
|---|---|
| **UtilityAI** | Main decision engine: Evaluates all actions, returns top-N by score |
| **UtilityAction** | Single action with list of considerations that determine its utility |
| **Consideration** | Composite evaluator: raw input value → response curve → final consideration score |
| **ConsiderationType** | Enum of 11 decision factors (distance, angle, cooldown, arena position) |
| **AnimationCurve** | Non-linear response function: maps [0,1] input to [0,1] output (customizable shape) |
| **Evaluator Function** | Callback that computes raw values for any ConsiderationType given game state |
| **Multiplicative Aggregation** | Action score = C1 × C2 × C3... (any zero kills the entire action) |

---

## Code Explanations

### Class Declaration & Properties

```csharp
public class AIBot_RuleBased_Utility : Bot
{
    public override string ID => "Bot_Utility";
    public override SkillType DefaultSkillType => SkillType.Boost;

    private SumoAPI api;

    [SerializeField]
    private UtilityAI utility;
```

**Explanation:**

- **`ID` property**: Returns hardcoded string "Bot_Utility" for identification
- **`DefaultSkillType` property**: Returns SkillType.Boost as the default ability
- **`api` field**: Cached SumoAPI reference for state queries (distance, angle, cooldown)
- **`utility` field**: The UtilityAI engine instance, marked SerializeField for inspection

---

### Method: OnBotInit

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;

    utility = new(Evaluator);
    utility.Actions.GenerateUtilityAction();
}
```

**Purpose**: Initialize the utility AI system at battle start.

**Initialization Steps**:

1. **Cache API**: Store reference for all update frames
2. **Create UtilityAI**: Instantiate with `Evaluator` callback function
3. **Generate Actions**: Populate action database using `GenerateUtilityAction()` extension

**Key Insight**: The `Evaluator` callback is passed to UtilityAI at construction, making it the **central decision mechanism**. All considerations evaluate through this single function, enabling tight coupling of:
- Game state queries (distance, angle, cooldown)
- Normalized values (0-1 scales)
- Composite logic (arena boundary checks)

---

### Method: OnBotUpdate (Utility Evaluation Loop)

```csharp
public override void OnBotUpdate()
{
    ClearCommands();

    var scoredActions = utility.Run(2);

    foreach (var (action, _, reason) in scoredActions)
    {
        if (action is TurnAction && api.IsActionActive(action))
            continue;

        action.Reason = reason;
        Enqueue(action);
    }

    Submit();
}
```

**Purpose**: Execute one utility evaluation cycle per frame.

**Part 1: Utility Scoring**

```csharp
var scoredActions = utility.Run(2);
```
- Calls `UtilityAI.Run(topNumAction=2)` to score all actions
- Returns list of: (action, score, reason_string) tuples
- Score = product of all consideration scores (multiplicative)
- Reason = concatenated consideration type names (debugging aid)

**Part 2: Action Filtering & Queueing**

```csharp
foreach (var (action, _, reason) in scoredActions)
{
    if (action is TurnAction && api.IsActionActive(action))
        continue;

    action.Reason = reason;
    Enqueue(action);
}
```

Applies minimal validation:
- **TurnAction**: Skip if already turning (prevents override)
- **Other actions**: Queue unconditionally (cooldown checks in Evaluator)

Attaches `reason` string to action (tracks which considerations led to the decision).

**Part 3: Submission**

```csharp
Submit();
```
Queues all validated actions for execution.

---

### Method: Evaluator (Central Decision Function)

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
            case ConsiderationType.EnemyInSideRight:
                {
                    float delta = Mathf.Abs(Mathf.DeltaAngle(270, angleToEnemy));
                    result += Mathf.Clamp01((90 - delta) / 90);
                    break;
                }
            // ... more cases
        }
    }
    return result / types.Count;
}
```

**Purpose**: Calculate raw unscaled values for any ConsiderationType based on game state.

**Pre-Calculation (One-time per frame)**:

```csharp
float angleToEnemy = api.Angle();
float distanceFromArena = api.Distance(targetPos: api.BattleInfo.ArenaPosition).magnitude;
bool isNearArena = distanceFromArena >= (api.BattleInfo.ArenaRadius * 0.9f);
```

Cache expensive API calls before the switch statement:
- **angleToEnemy**: Raw signed angle (-180 to 180)
- **distanceFromArena**: Absolute distance to arena center
- **isNearArena**: Boolean flag if within 90% radius

**Consideration Type Cases**:

```csharp
case ConsiderationType.DistanceFromCenter:
    result += 1 - api.DistanceNormalized(targetPos: api.BattleInfo.ArenaPosition);
    break;
```
- 1 = at arena center (safe)
- 0 = far from center (dangerous)

```csharp
case ConsiderationType.DistanceToEnemy:
    result += 1 - api.DistanceNormalized();
    break;
```
- 1 = touching enemy (close for attack)
- 0 = far from enemy

```csharp
case ConsiderationType.EnemyInSideRight:
{
    float delta = Mathf.Abs(Mathf.DeltaAngle(270, angleToEnemy));
    result += Mathf.Clamp01((90 - delta) / 90);
    break;
}
```
- Angle difference between 270° (right) and enemy angle
- Delta = 0° → result = 1.0 (enemy perfectly right)
- Delta = 90° → result = 0.0 (enemy at extremes, not right)

**Boolean Considerations**:

```csharp
case ConsiderationType.SkillIsReady:
    result += api.MyRobot.Skill.IsSkillOnCooldown ? -1 : 1;
    break;
```
- Returns -1 if on cooldown (actively discourages skill use)
- Returns +1 if available (encourages skill use)
- Clamped to [0,1] by response curve

**Averaging**:

```csharp
return result / types.Count;
```
Divides total by count of considerations:
- Multiple considerations added: averages to keep scale at ~[-1, 1]
- Final Clamp01() in Consideration converts to [0, 1]

---

### Class: UtilityAI (Inference Engine)

```csharp
public class UtilityAI
{
    public List<UtilityAction> Actions = new();
    public Func<List<ConsiderationType>, float> Evaluator;

    public UtilityAI(Func<List<ConsiderationType>, float> evaluator)
    {
        Evaluator = evaluator;
    }

    public List<(ISumoAction, float score, string Reason)> Run(int topNumAction = 2)
    {
        List<(ISumoAction action, float score, string Reason)> result = new();

        Actions.ForEach((x) =>
        {
            List<string> reasons = x.Considerations.Select((types) => 
                string.Join(", ", types.InputType.Select((type) => type.ToString()))).ToList();
            result.Add((x.Action, x.Evaluate(Evaluator), string.Join(":", reasons)));
        });

        return result.OrderByDescending(x => x.score)
            .Take(topNumAction)
            .ToList();
    }
}
```

**Purpose**: Main evaluation pipeline.

**Construction**:
- Accepts evaluator callback (passed from bot's OnBotInit)
- Stores in field for use during Run()

**Run() Method**:

1. **For each UtilityAction**:
   - Build reason string (all consideration type names concatenated)
   - Call `x.Evaluate(Evaluator)` to score the action
   - Append (action, score, reason) to result list

2. **Sort & Select**:
   - Order by score descending
   - Take top N (default 2)
   - Return as list

**Time Complexity**: O(A × C × T) where:
- A = number of actions
- C = average considerations per action
- T = average consideration types per consideration

---

### Class: UtilityAction

```csharp
[Serializable]
public class UtilityAction
{
    public ISumoAction Action;
    public List<Consideration> Considerations = new();

    public float Evaluate(Func<List<ConsiderationType>, float> evaluator)
    {
        float score = 1f;
        foreach (var c in Considerations)
        {
            float value = c.Evaluate(evaluator);
            score *= value;

            if (score == 0f) break; // Short-circuit if any is 0
        }
        return score;
    }
}
```

**Purpose**: Represents one action with its decision criteria.

**Evaluation Strategy** (Multiplicative Aggregation):

```csharp
float score = 1f;
foreach (var c in Considerations)
{
    float value = c.Evaluate(evaluator);
    score *= value;

    if (score == 0f) break;
}
```

- Start with score = 1.0
- **Multiply** by each consideration score (multiplicative aggregation)
- **Short-circuit**: if any consideration scores 0, entire action becomes 0 (veto power)

**Example**:
```
Action: TurnLeft
Considerations: [EnemyInSideLeft=0.8, NotNearArena=0.5]
Score = 1.0 × 0.8 × 0.5 = 0.4

Action: Dash
Considerations: [EnemyInFront=0.9, DashIsReady=-1(→0), NotNearArena=0.4]
Score = 1.0 × 0.9 × 0.0 × 0.4 = 0.0 (veto by DashIsReady)
```

---

### Class: Consideration

```csharp
[Serializable]
public class Consideration
{
    public List<ConsiderationType> InputType;
    public AnimationCurve ResponseCurve = AnimationCurve.Linear(0, 0, 1, 1);

    public float Evaluate(Func<List<ConsiderationType>, float> evaluator)
    {
        float rawValue = evaluator.Invoke(InputType);
        return ResponseCurve.Evaluate(Mathf.Clamp01(rawValue));
    }
}
```

**Purpose**: Composite evaluator with non-linear response shaping.

**Two-Stage Evaluation**:

1. **Get Raw Value**:
   ```csharp
   float rawValue = evaluator.Invoke(InputType);
   ```
   - Passes list of consideration types to evaluator
   - Returns averaged value (likely in [-1, 1] range)

2. **Apply Response Curve**:
   ```csharp
   return ResponseCurve.Evaluate(Mathf.Clamp01(rawValue));
   ```
   - Clamp raw value to [0, 1] range
   - Sample the AnimationCurve at that point
   - Curve shapes the response (linear, sigmoid, peaked, etc.)

**AnimationCurve Impact**:

| Curve Type | Raw Value → Output | Use Case |
|---|---|---|
| Linear(0,0→1,1) | 0.5 → 0.5 | Direct proportional response |
| Peaked curve | 0.5 → 0.9, edges → 0 | Prefer specific range (e.g., distance 0.4-0.6) |
| Exponential | 0.5 → 0.25 | Heavily favor high values |
| Sigmoid | 0.5 → 0.73 | Gentle threshold transition |

---

### Enum: ConsiderationType

```csharp
public enum ConsiderationType
{
    DistanceFromCenter,      // Distance to arena center (0-1)
    DistanceToEnemy,         // Distance to enemy (0-1)
    EnemyInSideLeft,         // Is enemy on bot's left? (0-1)
    EnemyInSideRight,        // Is enemy on bot's right? (0-1)
    EnemyInFront,            // Is enemy in front? (0-1)
    EnemyInBack,             // Is enemy behind? (0-1)
    EnemyInFrontAndClose,    // Composite: front AND close (0-1)
    DashIsReady,             // Is dash off cooldown? (±1)
    SkillIsReady,            // Is skill off cooldown? (±1)
    NearArena,               // Is bot near arena edge? (±1)
    NotNearArena,            // Is bot away from edge? (±1)
}
```

**Purpose**: Enumeration of all decision factors.

**Categories**:

| Category | Types | Purpose |
|---|---|---|
| **Distance** | DistanceFromCenter, DistanceToEnemy | Safe space & attack motivation |
| **Angle/Position** | EnemyInSideLeft/Right/Front/Back, EnemyInFrontAndClose | Favor specific angles & combos |
| **Cooldown** | DashIsReady, SkillIsReady | Resource availability (±1 scale) |
| **Arena** | NearArena, NotNearArena | Edge safety (±1 scale) |

---

### Generated Actions (Extension Method)

```csharp
public static void GenerateUtilityAction(this List<UtilityAction> actions) => 
    actions.AddRange(new List<UtilityAction>
    {
        #region Accelerating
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
        #endregion
        #region Turn
        new() {
            Action = new TurnAction(InputType.Script, ActionType.TurnLeft, 0.35f),
            Considerations = new List<Consideration>
            {
                new() {
                    InputType = new() { ConsiderationType.EnemyInSideLeft},
                    ResponseCurve = AnimationCurve.Linear(0f, 0f, 1f, 1f)
                }
            }
        },
        // ... more actions
        #endregion
    });
```

**Action Organization**:

| Group | Actions | Considerations |
|---|---|---|
| **Movement** | Accelerate, Dash | Distance to enemy, away from arena edge |
| **Rotation** | TurnLeft, TurnRight, TurnRight(back) | Enemy angle position |
| **Skill** | Skill (arena rescue), Skill (offensive) | Cooldown & positioning |

**Key Pattern**: Each action has **one Consideration object with multiple InputTypes**:
- Consideration combines all input types into one evaluation
- ResponseCurve shapes the combined score
- Multiple input types are **averaged** in Evaluator, then **curved** in Consideration

---

### Animation Curve Response Functions

The utility bot uses **AnimationCurve** (Unity's built-in spline interpolation) to transform raw consideration values into decision weights:

#### Curve Visualization

```
Standard Linear Curve: Linear(0,0 → 1,1)
        Output (Utility)
        1.0  ┤         ╱
             │        ╱
        0.5  ├       ╱
             │      ╱
        0.0  ├─────╱──────
             └──────────────
             0.0   0.5   1.0
             Input (Raw Value)

Interpreting the curve:
• Input 0.0 → Output 0.0 (raw value 0 stays 0)
• Input 0.5 → Output 0.5 (middle stays middle)
• Input 1.0 → Output 1.0 (raw value 1 stays 1)

Alternative: Peaked Curve (prefer 0.5-0.7 range)
        Output (Utility)
        1.0  ┤      ╱╲
             │     ╱  ╲
        0.5  ├    ╱    ╲
             │   ╱      ╲
        0.0  ├──╱────────╲─
             └──────────────
             0.0   0.5   1.0
             Input (Raw Value)

Purpose: Only reward actions when input is in preferred range (0.5-0.7),
penalize extremes (0.0 and 1.0). Useful for "Goldilocks" behaviors.
```

**Why Use Curves Instead of Linear Scaling?**

```csharp
// Option 1: Linear mapping (direct proportional)
considerationScore = rawValue;  // 0.3 → 0.3, 0.7 → 0.7

// Option 2: AnimationCurve (non-linear)
considerationScore = AnimationCurve.Linear(0,0,1,1).Evaluate(rawValue);
// Same as linear, but...

// Option 3: Peaked curve (prefer specific range)
considerationScore = peakedCurve.Evaluate(rawValue);
// 0.3 → 0.2 (low), 0.5 → 1.0 (high), 0.7 → 0.8 (high), 0.9 → 0.1 (low)
```

Curves enable **strategic preferences** for specific situations without modifying core logic.

---

#### Generated Utility Curves (Visual Reference)

The bot uses **AnimationCurve.Linear(0, 0, 1, 1)** for all current considerations (direct proportional). However, here are alternative curve shapes you could use for different strategic behaviors:

##### Curve 1: Movement Activation (Accelerate Action)

**Consideration: DistanceToEnemy + NotNearArena**

```
Desired Behavior: Accelerate more when enemy is far, less when already close
                  Also discourage acceleration near arena edge

Utility Curve for Distance:
        Utility
        1.0  ┤         ╱
        0.8  ├        ╱
        0.6  ├       ╱
        0.4  ├      ╱
        0.2  ├     ╱
        0.0  ├────────────
             └──────────────
             0.0  0.25  0.5  0.75  1.0
             Distance (0=touching, 1=far)

Interpretation:
• Distance 0.0 (touching):   Utility = 0.0 (don't accelerate when close)
• Distance 0.5 (mid-range):  Utility = 0.5 (moderate acceleration)
• Distance 1.0 (very far):   Utility = 1.0 (full acceleration to approach)

Aggregated Score (multiplicative with NotNearArena):
action_score = distance_utility × arena_utility
• If near arena (arena_util=0.1):  score = 0.5 × 0.1 = 0.05 (veto'd)
• If safe arena (arena_util=1.0):  score = 0.5 × 1.0 = 0.5 (proceed)
```

##### Curve 2: Dash Attack (Burst Action)

**Consideration: EnemyInFront + DashIsReady + NotNearArena**

```
Desired Behavior: Only dash when enemy is VERY close (0.8-1.0 alignment)
                  Ignore mid-range and distant angles

Utility Curve for EnemyInFront (Custom Peaked):
        Utility
        1.0  ┤            ╱╲
        0.8  ┤           ╱  ╲
        0.6  ┤          ╱    ╲
        0.4  ┤         ╱      ╲
        0.2  ┤        ╱        ╲
        0.0  ├─────────────────────
             └──────────────────────
             0.0  0.25  0.5  0.75  1.0
             Alignment (0=back, 1=front)

Interpretation:
• Alignment 0.0 (facing away):   Utility = 0.0 (never dash backward)
• Alignment 0.2 (30° off):       Utility = 0.1 (poor alignment)
• Alignment 0.5 (45° angle):     Utility = 0.3 (marginal)
• Alignment 0.75 (close to front): Utility = 0.8 (good)
• Alignment 1.0 (perfectly front): Utility = 1.0 (ideal)

Aggregated Score (all three must be favorable):
action_score = alignment_util × readiness_util × arena_util
• Aligned(0.8) × Ready(1.0) × Safe(1.0) = 0.8 → DASH (score high)
• Aligned(0.3) × Ready(1.0) × Safe(1.0) = 0.3 → weak dash (score low)
• Aligned(0.9) × Ready(0.0) × Safe(1.0) = 0.0 → NO DASH (cooldown veto)
```

##### Curve 3: Turn Left (Angle-Seeking Action)

**Consideration: EnemyInSideLeft**

```
Desired Behavior: Turn left when enemy is on the left side
                  Maximum utility when perfectly perpendicular-left (90°)

Utility Curve for EnemyInSideLeft:
        Utility
        1.0  ┤       ╱╲
        0.8  ┤      ╱  ╲
        0.6  ┤     ╱    ╲
        0.4  ┤    ╱      ╲
        0.2  ┤   ╱        ╲
        0.0  ├──────────────────
             └──────────────────
             0.0  0.25  0.5  0.75  1.0
             Angular Score (0=not left, 1=perfect left)

Interpretation:
• Score 0.0 (enemy not on left):        Utility = 0.0 (don't turn left)
• Score 0.25 (slightly left):           Utility = 0.3 (minor turn)
• Score 0.5 (45° from left):            Utility = 0.7 (good turn alignment)
• Score 0.75 (near perpendicular left): Utility = 0.9 (strong turn)
• Score 1.0 (perfect left side):        Utility = 1.0 (maximum left turn)

Single Consideration Action (no aggregation needed):
action_score = angular_utility
• Perfect left (1.0) → score = 1.0 → TURN LEFT strongly
• Slightly left (0.3) → score = 0.3 → weak turn (might get outscored by other actions)
```

##### Curve 4: Skill Defensive (Arena Safety Action)

**Consideration: SkillIsReady + NearArena**

```
Desired Behavior: Use skill to recover when near arena edge AND cooldown ready
                  Both must be favorable for action to score well

Utility Curve for SkillIsReady (Binary):
        Utility
        1.0  ┤ ─────╲
             │       ╲
        0.5  ├        ╲
             │         ╲
        0.0  ├──────────╲───
             └──────────────
             0.0  0.5  1.0
             Readiness (0=cooldown, 1=ready)

Interpretation (After Clamp01 normalization):
• Cooldown active (raw=-1 → clamped to 0): Utility = 0.0 (can't use skill)
• Ready (raw=1):                           Utility = 1.0 (skill available)
• See: Evaluator scales ±1 boolean to [0,1]

Aggregated Score:
action_score = readiness_util × arena_util
• Ready(1.0) × NearEdge(1.0) = 1.0 → USE SKILL (emergency recovery)
• Ready(1.0) × SafeCenter(0.0) = 0.0 → NO SKILL (not needed)
• Ready(0.0) × NearEdge(1.0) = 0.0 → NO SKILL (cooldown blocks)
```

##### Curve 5: Skill Offensive (Attack Action)

**Consideration: EnemyInFrontAndClose + SkillIsReady**

```
Desired Behavior: Use skill when enemy is BOTH in front AND close
                  Composite consideration already multiplies two factors

Utility Curve for EnemyInFrontAndClose (Composite):
        Utility
        1.0  ┤              ╱
        0.8  ┤             ╱
        0.6  ┤            ╱
        0.4  ┤           ╱
        0.2  ┤          ╱
        0.0  ├─────────╱──────
             └──────────────
             0.0  0.5  0.8  1.0
             Composite Score (how well both conditions met)

Interpretation (from Evaluator):
result = (angle + distance) / 2  where both are [0,1]
• Angle only: score 0.5, Distance low: (0.5 + 0.1)/2 = 0.3 (marginal)
• Angle strong: score 1.0, Distance strong: (1.0 + 1.0)/2 = 1.0 (ideal)
• Both mid-range: (0.6 + 0.5)/2 = 0.55 (moderate)

Final Aggregated Score:
action_score = composite_util × readiness_util
• Perfect(1.0) × Ready(1.0) = 1.0 → SKILL ATTACK (overkill)
• Good(0.8) × Ready(1.0) = 0.8 → SKILL ATTACK (strong choice)
• Weak(0.3) × Ready(1.0) = 0.3 → weak skill (low priority)
```

---

#### Designing Your Own Curves

To customize bot behavior, modify AnimationCurves in GenerateUtilityAction():

```csharp
// Example: Create a sigmoid-like curve (steep threshold at 0.5)
AnimationCurve sigmoidCurve = new() {
    keys = new Keyframe[] {
        new Keyframe(0.0f, 0.0f, 0, 0),      // Start at bottom-left
        new Keyframe(0.3f, 0.05f, 0, 0),     // Shallow rise
        new Keyframe(0.5f, 0.5f, 2.5f, 2.5f),  // Steep rise in middle
        new Keyframe(0.7f, 0.95f, 0, 0),     // Flatten out
        new Keyframe(1.0f, 1.0f, 0, 0)       // Reach top-right
    }
};

// Use in action:
new() {
    Action = new AccelerateAction(...),
    Considerations = new() {
        new() {
            InputType = new() { ConsiderationType.DistanceToEnemy },
            ResponseCurve = sigmoidCurve  // Custom curve
        }
    }
}
```

**Curve Design Tips**:

| Curve Shape | Behavior | Use Case |
|---|---|---|
| **Linear** (0,0)→(1,1) | Proportional | General-purpose, no preference |
| **Sigmoid** (S-curve) | Threshold-like | Sharp transition at mid-point |
| **Peaked** (climb then drop) | Goldilocks zone | Prefer specific range only |
| **Reverse sigmoid** | Inverse threshold | Prefer extremes, avoid middle |
| **Exponential** (curved up) | High-value preference | Strongly favor good states |

---

## Improvement

### Potential Improvements

#### Improvement 1: Weighted Aggregation (Additive Instead of Multiplicative)

**Current Issue**: Multiplicative aggregation treats all considerations equally. One veto-power zero kills the entire action. No way to express "this is slightly less ideal but still viable."

**Solution**:
```csharp
public class WeightedUtilityAction : UtilityAction
{
    public List<float> ConsiderationWeights = new();  // One weight per consideration
    
    public float Evaluate(Func<List<ConsiderationType>, float> evaluator)
    {
        float totalWeight = 0f;
        float weightedScore = 0f;

        for (int i = 0; i < Considerations.Count; i++)
        {
            float considValue = Considerations[i].Evaluate(evaluator);
            float weight = ConsiderationWeights[i];
            
            weightedScore += consider Value * weight;
            totalWeight += weight;
        }

        return totalWeight > 0f ? weightedScore / totalWeight : 0f;
    }
}

// In GenerateUtilityAction:
new() {
    Action = new DashAction(InputType.Script),
    Considerations = new() {
        new() { InputType = new() { EnemyInFront }, ResponseCurve = ... },
        new() { InputType = new() { DashIsReady }, ResponseCurve = ... },
        new() { InputType = new() { NotNearArena }, ResponseCurve = ... }
    },
    ConsiderationWeights = new() { 0.7f, 0.3f, 0.5f }  // EnemyInFront most important
}
```

**Benefits**:
- Prioritize important considerations (e.g., enemy alignment > cooldown status)
- Smooth degradation: one weak consideration doesn't kill the action
- Weighted average preserves [0,1] output scale
- More forgiving for learning/adaptation

---

#### Improvement 2: Decay Function Based on Recent Action (Action History)

**Current Issue**: Utility system re-evaluates from scratch each frame. No inertia or commitment to actions with high setup costs (e.g., multi-frame attacks).

**Solution**:
```csharp
public class InertiaUtilityAI : UtilityAI
{
    private ISumoAction lastAction = null;
    private float actionConsistencyBonus = 0.15f;
    
    public List<(ISumoAction, float score, string Reason)> Run(int topNumAction = 2)
    {
        List<(ISumoAction action, float score, string Reason)> result = new();

        Actions.ForEach((x) =>
        {
            float baseScore = x.Evaluate(Evaluator);
            
            // Boost score if same as last frame (inertia)
            float adjustedScore = baseScore;
            if (x.Action.Equals(lastAction))
                adjustedScore += actionConsistencyBonus;
            
            result.Add((x.Action, adjustedScore, ...));
        });

        var topActions = result
            .OrderByDescending(x => x.score)
            .Take(topNumAction)
            .ToList();
        
        if (topActions.Count > 0)
            lastAction = topActions[0].action;
        
        return topActions;
    }
}
```

**Benefits**:
- Prevents jittering between similar-score actions
- Allows multi-frame attack sequences to complete
- Reduces decision thrashing in uncertain situations
- Easy tunable parameter (actionConsistencyBonus)

---

#### Improvement 3: Context-Aware Consideration Weights (Dynamic Priorities)

**Current Issue**: Action weights are static. In late-game (low health), should prioritize defensive behaviors over aggression.

**Solution**:
```csharp
public class ContextualUtilityAction : WeightedUtilityAction
{
    public float Evaluate(
        Func<List<ConsiderationType>, float> evaluator,
        GameContext context)  // Additional parameter
    {
        // Adjust weights based on context:
        List<float> contextualWeights = new();
        
        for (int i = 0; i < Considerations.Count; i++)
        {
            float baseWeight = ConsiderationWeights[i];
            float considValue = Considerations[i].Evaluate(evaluator);
            
            // If consideration is about safety and health is low, boost weight
            if (Considerations[i].InputType.Contains(ConsiderationType.NotNearArena) && 
                context.MyHealthPercent < 0.3f)
                baseWeight *= 2.0f;  // Double the importance
            
            contextualWeights.Add(baseWeight);
        }
        
        // Weighted average with contextual weights...
        return ComputeWeightedScore(contextualWeights);
    }
}

public class GameContext
{
    public float MyHealthPercent { get; set; }
    public float EnemyHealthPercent { get; set; }
    public float TimeRemainingSeconds { get; set; }
    // ... other context
}
```

**Benefits**:
- Dynamic strategy: aggressive vs. defensive based on game state
- Smooth adaptation: weights shift gradually, not discrete state switches
- Interpretable: weights correspond to player-understandable priorities
- More human-like behavior (win/loss scenarios change approach)

---

### Do's & Don'ts

#### Do's

> [!NOTE]
> **1. Always design response curves that match your strategic intent**  
> Curves directly control how actions activate. Wrong curves make bots behave unintuitive or unreactive.
>
> ```csharp
> // BAD: Linear only (no strategic shaping)
> ResponseCurve = AnimationCurve.Linear(0f, 0f, 1f, 1f);  // Everything proportional
> // Bot accelerates equally from distance 0.1 to 0.9
> 
> // GOOD: Peaked curve (prefer mid-range)
> ResponseCurve = AnimationCurve.EaseInOut(0f, 0f, 1f, 1f);  // Smooth S-curve
> // Or manually set keyframes for custom behavior:
> AnimationCurve curve = new();
> curve.AddKey(new Keyframe(0.0f, 0.0f, 0, 0));     // No action at close distance
> curve.AddKey(new Keyframe(0.5f, 1.0f, 0, 0));     // Max at 0.5 range
> curve.AddKey(new Keyframe(1.0f, 0.2f, 0, 0));     // Low at far distance
> ResponseCurve = curve;
> ```
> 
> **2. Use multiple considerations per action to guard against edge cases**  
> Single-consideration actions are brittle. Multiple considerations provide **veto logic** and **redundancy**.
>
> ```csharp
> // BAD: Dash only checks distance
> new() {
>     Action = new DashAction(...),
>     Considerations = new() {
>         new() { InputType = new() { ConsiderationType.DistanceToEnemy } }
>     }
> }
> // Bot dashes even when on arena edge or cooldown active
> 
> // GOOD: Multiple guarding considerations
> new() {
>     Action = new DashAction(...),
>     Considerations = new() {
>         new() { 
>             InputType = new() { 
>                 ConsiderationType.EnemyInFront,     // Must be aligned
>                 ConsiderationType.DashIsReady,      // Must be available
>                 ConsiderationType.NotNearArena      // Must be safe from edge
>             },
>             ResponseCurve = AnimationCurve.Linear(0f, 0f, 1f, 1f)
>         }
>     }
> }
> // Action only scores high when all three conditions pass
> ```
> 
> **3. Pre-calculate expensive evaluations to avoid redundant API calls**  
> The Evaluator runs for every consideration type requested. Cache repeated values outside the switch.
>
> ```csharp
> // BAD: Recalculate same value multiple times
> foreach (var type in types) {
>     switch (type) {
>         case ConsiderationType.EnemyInSideLeft:
>             float angleToEnemy = api.Angle();  // Called repeatedly
>             // ...
>         case ConsiderationType.EnemyInSideRight:
>             float angleToEnemy = api.Angle();  // Called again!
>     }
> }
> 
> // GOOD: Cache once, reuse
> float angleToEnemy = api.Angle();
> bool isNearArena = distanceFromArena >= (api.BattleInfo.ArenaRadius * 0.9f);
> foreach (var type in types) {
>     switch (type) {
>         case ConsiderationType.EnemyInSideLeft:
>             float delta = Mathf.Abs(Mathf.DeltaAngle(90, angleToEnemy));
>             // Use cached value
>         case ConsiderationType.EnemyInSideRight:
>             float delta = Mathf.Abs(Mathf.DeltaAngle(270, angleToEnemy));
>             // Reuse cached value
>     }
> }
> ```

#### Don'ts

> [!CAUTION]
> **1. Don't mix consideration types with drastically different scales**  
> Evaluator averages all types. If one returns ±1 (boolean) and another returns 0-1 (continuous), averaging dilutes both.
>
> ```csharp
> // BAD: Mixing scales
> case ConsiderationType.DashIsReady:
>     result += api.MyRobot.IsDashOnCooldown ? -1 : 1;  // ±1 scale
>     break;
> case ConsiderationType.DistanceToEnemy:
>     result += 1 - api.DistanceNormalized();  // 0-1 scale
>     break;
> // Average could be 0.0 (cancellation) even when both are favorable
> 
> // GOOD: Normalize both to same scale
> case ConsiderationType.DashIsReady:
>     result += api.MyRobot.IsDashOnCooldown ? 0.0f : 1.0f;  // 0-1 scale
>     break;
> case ConsiderationType.DistanceToEnemy:
>     result += 1 - api.DistanceNormalized();  // 0-1 scale
>     break;
> // Now averaging produces meaningful midpoint
> ```
> 
> **2. Don't rely on multiplicative aggregation for critical veto logic**  
> Zero-scaling (one consideration kills the action) is too harsh. Use weighted aggregation or explicit guards when action MUST NOT execute.
>
> ```csharp
> // BAD: Relies on multiplication to veto
> new() {
>     Action = new SkillAction(...),
>     Considerations = new() {
>         new() { 
>             InputType = new() { ConsiderationType.SkillIsReady },  // Returns -1 or 1
>             ResponseCurve = AnimationCurve.Linear(0, 0, 1, 1)     // Clamps to 0-1
>         }
>     }
> }
> // If -1 → clamped to 0.0 → score becomes 0.0 (veto)
> // But if logic changes, veto might not work
> 
> // GOOD: Explicit validation in OnBotUpdate
> if (act is SkillAction) {
>     if (api.MyRobot.Skill.IsSkillOnCooldown)
>         continue;  // Explicit guard, clearer intent
> }
> Enqueue(act);
> ```
>
> **3. Don't forget to handle negative consideration values from Evaluator**  
> Evaluator can return negative values (±1 for booleans). Clamp01 converts negatives to 0, killing the consideration. If negatives are intentional, handle explicitly.
>
> ```csharp
> // BAD: Assumes all evaluator outputs are 0-1
> public float Evaluate(Func<List<ConsiderationType>, float> evaluator) {
>     float rawValue = evaluator.Invoke(InputType);  // Could be -1 to 1
>     return ResponseCurve.Evaluate(Mathf.Clamp01(rawValue));  // Clamps -1→0
> }
> // Negative values become 0, perfect scores become partial
> 
> // GOOD: Scale and clamp purposefully
> public float Evaluate(Func<List<ConsiderationType>, float> evaluator) {
>     float rawValue = evaluator.Invoke(InputType);
>     // Scale [-1, 1] → [0, 1] before clamping
>     float scaledValue = (rawValue + 1f) / 2f;  // -1→0, 0→0.5, 1→1
>     return ResponseCurve.Evaluate(Mathf.Clamp01(scaledValue));
> }
> ```

---

## Summary

**AIBot_RuleBased_Utility** demonstrates **utility-based decision-making** using:

- ✅ Multi-consideration evaluation (11 decision factors)
- ✅ AnimationCurve response shaping (non-linear strategic preferences)
- ✅ Multiplicative aggregation (all-or-nothing per consideration)
- ✅ Flexible action framework (easy to add new actions and considerations)
- ✅ Debug-friendly reason strings (trace which considerations drove decisions)

**Strengths**:
- Expressive: curves allow sophisticated behavior shaping (not just thresholds)
- Flexible: add new considerations/actions without recompiling core logic
- Interpretable: response curves visually show decision preferences
- Efficient: O(A × C) evaluation, no expensive inference like fuzzy systems
- Modular: Evaluator callback decouples consideration logic from UtilityAI engine

**Limitations**:
- Multiplicative veto: one zero kills the entire action (harsh for marginal gains)
- No learning: static curves, no adaptation to opponent or performance
- Scale sensitivity: mixing ±1 and 0-1 values requires careful normalization
- No temporal reasoning: evaluates only current frame, no history/inertia 