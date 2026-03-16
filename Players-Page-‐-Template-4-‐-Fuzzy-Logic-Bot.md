# AIBot_RuleBased_Fuzzy

> [!NOTE] 
> This doc is an explanation of `AIBot_RuleBased_Fuzzy.cs`.

## Overview

### Algorithm & Approach

**AIBot_RuleBased_Fuzzy** is an advanced bot architecture that uses **Sugeno Fuzzy Inference** to make nuanced decisions based on imprecise, real-valued inputs. Instead of hard thresholds or discrete states, the fuzzy bot interprets continuous sensor values (distance, angle, position) as fuzzy sets (near/far, front/back) and applies weighted rules to generate prioritized actions.

#### Core Algorithm: Sugeno Fuzzy Inference System

The fuzzy system operates in three phases:

```
Phase 1: FUZZIFICATION (CrispInput → FuzzyInput)
  │
  Input: distance_from_enemy = 0.45 (normalized 0-1)
  │
  Membership evaluation:
  ├─ far (center=0.0, spread=0.3):   μ = max(0, 1 - |0.45-0.0|/0.3) = 0.0
  ├─ medium (center=0.6, spread=0.25): μ = max(0, 1 - |0.45-0.6|/0.25) = 0.4
  └─ close (center=1.0, spread=0.6):  μ = max(0, 1 - |0.45-1.0|/0.6) = 0.08
  
  Output: {far: 0.0, medium: 0.4, close: 0.08}
  

Phase 2: RULE INFERENCE (FuzzyInput + Rules → WeightedOutputs)
  │
  Rule 1: IF distance_from_enemy=medium AND enemy_side=front THEN Accelerate (z=2.5)
  Rule 2: IF distance_from_enemy=close AND enemy_side=front THEN Dash (z=5.0)
  
  For each rule:
    strength = ∏ membership values of conditions
              = 0.4 × 0.8 = 0.32  [rule 1]
              = 0.08 × 0.9 = 0.072 [rule 2]
  

Phase 3: DEFUZZIFICATION (WeightedOutputs → SelectTopActions)
  │
  Weighted output score = (strength × z) / strength_sum
  
  Sorted actions by score:
  1. Accelerate (0.32 × 2.5 = 0.8)
  2. Dash (0.072 × 5.0 = 0.36)
  3. TurnLeft (lower scores...)
  
  Select top N actions (default topActions=2)
  Output: [Accelerate, Dash]
```

#### Core Concept

Fuzzy logic enables **gradient-based decision-making**:

1. **Fuzzification**: Map crisp inputs to fuzzy membership values (0-1 degree of membership)
2. **Rule Application**: Each rule evaluates conditions using AND (minimum) logic
3. **Aggregation**: Combine multiple rules using weighted averaging
4. **Action Selection**: Choose top-scoring actions based on rule activations

**Decision Formula** (Sugeno Method):

$$\text{Output Score} = \frac{\sum_{i} w_i \cdot z_i}{\sum_{i} w_i}$$

where $w_i$ is the rule strength (product of condition memberships) and $z_i$ is the crisp output value.

**Key Advantage**: No hard transitions between behaviors. Distance 2.4m (barely outside attack range) smoothly activates both Approach and Attack rather than abruptly switching.

#### Related Classes & Systems

| Class/System | Purpose |
|---|---|
| **FuzzySugeno** | Main inference engine: Fuzzify → Apply Rules → Defuzzify |
| **FuzzyTriangleSet** | Fuzzy membership function set (named categories: "far", "close", etc.) |
| **FuzzyTriangleValue** | Single triangular fuzzy set with center and spread |
| **SugenoRule** | Individual rule with conditions dictionary, action, and crisp output |
| **Triangle Fuzzy Set** | Membership function: $\mu(x) = \max(0, 1 - \frac{\|x - c\|}{s})$ |
| **Crisp Output (z)** | Singleton value for Sugeno (e.g., 2.5 for "medium acceleration") |
| **5 Input Dimensions** | distanceFromEnemy, enemyPosition, enemySide, distanceFromArena, facingToOutside |

---

## Code Explanations

### Class Declaration & Properties

```csharp
class AIBot_RuleBased_Fuzzy : Bot
{
    public override string ID => Name;
    public override SkillType DefaultSkillType => SkillType;

    public string Name = "Bot_FuzzyLogic";
    public SkillType SkillType = SkillType.Boost;

    public FuzzySugeno Fuzzy = new();
    public int topActions = 2;

    private SumoAPI api;
```

**Explanation:**

- **`ID` property**: Dynamically returns the `Name` field, allowing runtime identification
- **`DefaultSkillType` property**: Returns the `SkillType` field (default Boost)
- **`Name` field**: Public string, customizable per instance
- **`SkillType` field**: Public enum, allows switching between Boost/Stone skills
- **`Fuzzy` field**: The FuzzySugeno inference engine instance
- **`topActions` field**: How many top-ranked actions to execute (default 2)
  - Higher values = more simultaneous actions queued
  - Affects responsiveness vs. focus
- **`api` field**: Cached SumoAPI reference

---

### Method: OnBotInit

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;
    Fuzzy.Rules.GenerateSugenoRule();
    Fuzzy.Membership.GenerateTriangular();
}
```

**Purpose**: Initialize the fuzzy system at battle start.

**Initialization Steps**:

1. **Cache API**: Store reference for all update frames
2. **Generate Rules**: Populate the rule database using `GenerateSugenoRule()` extension
3. **Generate Membership Functions**: Create fuzzy sets using `GenerateTriangular()` extension

**Key Insight**: Separating rule/membership generation into extensions enables:
- Easy rule tuning without modifying core class
- Runtime rule reconfiguration (swap rules mid-battle)
- Code organization and readability

---

### Method: OnBotUpdate (Fuzzy Inference Loop)

```csharp
public override void OnBotUpdate()
{
    ClearCommands();

    float distanceFromEnemy = api.DistanceNormalized();
    float enemyPosition = api.Angle() / 180;
    float enemySide = api.Angle(normalized: true);
    float distanceFromArena = api.Distance(targetPos: api.BattleInfo.ArenaPosition).magnitude / api.BattleInfo.ArenaRadius;

    var centerToMe = api.Distance(targetPos: api.MyRobot.Position, oriPos: api.BattleInfo.ArenaPosition).normalized;

    var zRot = api.MyRobot.Rotation % 360f;
    if (zRot < 0) zRot += 360f;
    Vector2 facingDir = Quaternion.Euler(0, 0, zRot) * Vector2.up;

    var facingToOutside = Vector2.Dot(facingDir, centerToMe);

    List<float> inputs = new() {
        distanceFromEnemy,
        enemyPosition,
        enemySide,
        distanceFromArena,
        facingToOutside };

    var result = Fuzzy.Run(
        inputs: inputs,
        topActionsNum: topActions);

    foreach (var act in result)
    {
        if (act is SkillAction)
        {
            if (act.Type != DefaultSkillType.ToActionType() || api.MyRobot.Skill.IsSkillOnCooldown)
            {
                continue;
            }
        }

        if (act.Type == ActionType.Dash && api.MyRobot.IsDashOnCooldown)
        {
            continue;
        }

        if (act is TurnAction && api.IsActionActive(act))
        {
            continue;
        }

        Enqueue(act);
    }

    Submit();
}
```

**Purpose**: Execute one fuzzy inference cycle per frame.

**Part 1: Input Calculation (Sensory Data)**

```csharp
float distanceFromEnemy = api.DistanceNormalized();
```
- Normalized distance (0-1 range) between bot and enemy
- 0 = touching, 1 = far apart (relative to arena size)

```csharp
float enemyPosition = api.Angle() / 180;
```
- Raw signed angle divided by 180° to normalize to ≈ [-1, 1] range
- Negative = enemy on left, Positive = enemy on right

```csharp
float enemySide = api.Angle(normalized: true);
```
- **Cosine of angle** (already normalized -1 to 1)
- 1 = facing enemy, 0 = perpendicular, -1 = facing away
- **More intuitive than raw angle** for fuzzy membership

```csharp
float distanceFromArena = api.Distance(targetPos: api.BattleInfo.ArenaPosition).magnitude / api.BattleInfo.ArenaRadius;
```
- Distance from arena center normalized by radius
- 0 = at center, 1 = at edge, >1 = outside (falling)

```csharp
var centerToMe = api.Distance(targetPos: api.MyRobot.Position, oriPos: api.BattleInfo.ArenaPosition).normalized;
var zRot = api.MyRobot.Rotation % 360f;
if (zRot < 0) zRot += 360f;
Vector2 facingDir = Quaternion.Euler(0, 0, zRot) * Vector2.up;
var facingToOutside = Vector2.Dot(facingDir, centerToMe);
```
- **Facing direction assessment** (dot product with center direction)
- 1 = facing outward (dangerous), -1 = facing inward (safe)
- Used to prioritize arena-safe behaviors

**Part 2: Fuzzy Inference**

```csharp
var result = Fuzzy.Run(inputs: inputs, topActionsNum: topActions);
```
- Passes all 5 sensor inputs to the fuzzy engine
- Returns top 2 (or topActions) best-scoring actions

**Part 3: Action Validation & Queuing**

```csharp
foreach (var act in result)
{
    if (act is SkillAction)
    {
        if (act.Type != DefaultSkillType.ToActionType() || api.MyRobot.Skill.IsSkillOnCooldown)
        {
            continue;
        }
    }

    if (act.Type == ActionType.Dash && api.MyRobot.IsDashOnCooldown)
    {
        continue;
    }

    if (act is TurnAction && api.IsActionActive(act))
    {
        continue;
    }

    Enqueue(act);
}
```

Filters actions based on availability:
- **SkillAction**: Skip if wrong type or on cooldown
- **DashAction**: Skip if on cooldown
- **TurnAction**: Skip if already turning (prevents override)

This prevents **invalid action queueing** while honoring fuzzy recommendations.

---

### Method: OnBotCollision & OnBattleStateChanged

```csharp
public override void OnBotCollision(BounceEvent bounceEvent)
{
}

public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
}
```

**Purpose**: Lifecycle callbacks (currently empty).

**Note**: Fuzzy system naturally handles collisions through input states. Rule inference automatically adjusts based on changed distances/angles post-collision (no special handler needed).

---

### FuzzySugeno Class (Inference Engine)

```csharp
public virtual List<ISumoAction> Run(List<float> inputs, int topActionsNum = 2)
{
    var fuzzificationResult = Fuzzification(inputs);
    var defuzzificationResult = Defuzzification(fuzzificationResult);
    var topActions = defuzzificationResult
        .OrderByDescending(x => x.score)
        .Take(topActionsNum)
        .Select(x => x.action);
    return topActions.ToList();
}
```

**Purpose**: Main inference pipeline.

**Three-Phase Flow**:
1. **Fuzzification**: Convert crisp inputs to fuzzy values
2. **Defuzzification**: Apply rules and aggregate outputs
3. **Selection**: Return top-N actions by score

---

#### Fuzzification Phase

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

**Purpose**: Map crisp input values to fuzzy membership degrees.

**Process**:
1. For each input (indexed by membership order)
2. Call `EvaluateMembership()` to get all fuzzy category activations
3. Return dictionary: `{variable_name: {category: activation_degree}}`

**Example Output** (for distance input = 0.5):
```
{
  "distance_from_enemy": {
    "far": 0.0,
    "medium": 0.8,
    "close": 0.33
  },
  ...
}
```

---

#### Defuzzification Phase

```csharp
public List<(ISumoAction action, float score)> Defuzzification(
    Dictionary<string, Dictionary<string, float>> inputResult)
{
    Dictionary<ISumoAction, (float sumWeightScore, float sumWeight)> actionMap = new();

    foreach (var rule in Rules)
    {
        float z = rule.GetOutputScore(inputResult, out float w);

        if (w > 0f)
        {
            if (!actionMap.TryGetValue(rule.Action, out var agg))
                agg = (0f, 0f);

            agg.sumWeightScore += w * z;
            agg.sumWeight += w;

            actionMap[rule.Action] = agg;
        }
    }

    List<(ISumoAction action, float score)> scoredActions = new();
    foreach (var (action, (wz, w)) in actionMap)
    {
        if (w > 0f)
            scoredActions.Add((action, wz / w));
    }

    return scoredActions;
}
```

**Purpose**: Apply all rules and compute weighted action scores.

**Algorithm**:

1. **For each rule**:
   - Calculate rule strength $w$ (AND of condition memberships)
   - Get crisp output $z$
   - Accumulate: $\sum w \cdot z$ and $\sum w$

2. **For each action** with rules:
   - Compute weighted average: $\text{score} = \frac{\sum w \cdot z}{\sum w}$
   - Return action-score pairs

**Mathematical Detail**:

$$\text{ActionScore} = \frac{\sum_{i \in \text{RulesForAction}} w_i \cdot z_i}{\sum_{i \in \text{RulesForAction}} w_i}$$

This is the **Sugeno Method**—easier to compute than Mamdani while maintaining linguistic expressiveness.

---

### FuzzyTriangleSet & Membership Functions

```csharp
public class FuzzyTriangleSet
{
    public string Name;
    public List<FuzzyTriangleValue> Sets;

    public Dictionary<string, float> EvaluateMembership(float input)
    {
        var result = new Dictionary<string, float>();
        foreach (var cat in Sets)
        {
            result[cat.Label] = cat.EvaluateSet(input);
        }
        return result;
    }
}

public class FuzzyTriangleValue
{
    public string Label;
    public float Center;
    public float Spread;

    public float EvaluateSet(float input)
    {
        return Mathf.Clamp01(1f - Mathf.Abs(input - Center) / Spread);
    }
}
```

**Purpose**: Represent fuzzy categories using triangular membership functions.

**Triangular Membership Function**:

$$\mu(x; c, s) = \max(0, 1 - \frac{|x - c|}{s})$$

where:
- $c$ = center (peak of triangle)
- $s$ = spread (half-width)
- Result always in [0, 1] (membership degree)

**Example**:
```
Distance input = 0.5
Membership "far" (c=0.0, s=0.3):
  μ = max(0, 1 - |0.5-0.0|/0.3)
    = max(0, 1 - 1.67)
    = 0 (not far)

Membership "medium" (c=0.6, s=0.25):
  μ = max(0, 1 - |0.5-0.6|/0.25)
    = max(0, 1 - 0.4)
    = 0.6 (somewhat medium)
```

**Geometric Visualization**:
```
μ
1.0 ┤       /\
    │      /  \
0.5 ├     /    \
    │    /      \
0.0 ├─────────────
    └─────────────
      0.35  0.6  0.85
      (spread around center)
```

---

### SugenoRule Class

```csharp
public class SugenoRule
{
    public Dictionary<string, string> Conditions = new();
    public ISumoAction Action;
    public float CrispOutput;

    public float GetOutputScore(
        Dictionary<string, Dictionary<string, float>> fuzzyInputs,
        out float strength)
    {
        strength = 1f;
        foreach (var (varName, label) in Conditions)
        {
            if (!fuzzyInputs.TryGetValue(varName, out var v) || !v.TryGetValue(label, out float membershipMiu))
            {
                strength = 0f;
                return 0f;
            }
            strength *= membershipMiu;
        }
        return CrispOutput;
    }
}
```

**Purpose**: Represent a single fuzzy rule with conditions and output.

**Components**:
- **`Conditions`**: Dictionary mapping variable names to fuzzy labels
  - Key = input dimension (e.g., "distance_from_enemy")
  - Value = fuzzy category (e.g., "medium")
- **`Action`**: Output action if rule fires
- **`CrispOutput`**: Singleton value (z in Sugeno)

**Rule Evaluation**:

$$w = \prod_{\text{cond}} \mu(\text{cond})$$

Uses **AND logic** (multiplication) to combine memberships.

**Example Rule**:
```csharp
new() {
    Conditions = new() {
        { "distance_from_enemy", "medium" },
        { "enemy_side", "front" },
    },
    Action = new AccelerateAction(InputType.Script, 0.3f),
    CrispOutput = 2.5f
}
```

If distance is "medium" with μ=0.7 AND side is "front" with μ=0.9:
- Rule strength: $w = 0.7 \times 0.9 = 0.63$
- Output contribution: $0.63 \times 2.5 = 1.575$

---

### Generated Rules (Extension Methods)

```csharp
public static void GenerateSugenoRule(this List<SugenoRule> value)
{
    value.AddRange(new List<SugenoRule>
    {
        // Arena Border Rules
        new() {
            Conditions = new() { {"distance_from_arena", "near_border"}, {"facing_to_arena", "front"} },
            Action = new TurnAction(InputType.Script, ActionType.Accelerate, 0.2f),
            CrispOutput = 0.9f
        },
        // Turn Rules (position-based)
        new() {
            Conditions = new() { {"enemy_position", "back"} },
            Action = new TurnAction(InputType.Script, ActionType.TurnLeft, 0.9f),
            CrispOutput = 1.5f  // High priority for turning when behind
        },
        // Acceleration Rules (distance-based)
        new() {
            Conditions = new() { {"distance_from_enemy", "far"}, {"enemy_side", "front"} },
            Action = new AccelerateAction(InputType.Script, 0.2f),
            CrispOutput = 3f
        },
        new() {
            Conditions = new() { {"distance_from_enemy", "close"}, {"enemy_side", "front"} },
            Action = new DashAction(InputType.Script),
            CrispOutput = 5f  // Highest priority: close + aligned = aggressive
        },
        // Skill Rules
        new() {
            Conditions = new() { {"enemy_side", "front"}, {"distance_from_enemy", "medium"} },
            Action = new SkillAction(InputType.Script, ActionType.SkillBoost),
            CrispOutput = 1f
        },
    });
}
```

**Rule Organization**:

| Category | Purpose | CrispOutput Range |
|---|---|---|
| **Arena Border** | Recovery from edge | 0.9-1.0 |
| **Turn** | Rotation alignment | 0.9-1.5 |
| **Accelerate** | Forward movement | 2.5-3.0 |
| **Dash** | Burst attack | 5.0 (highest) |
| **Skill** | Boost/Stone | 1.0 |

**Higher CrispOutput** = Higher final score (more likely to execute).

---

### Generated Membership Functions (Extension Methods)

#### Visualization: Distance Input Membership Functions

The following diagram shows how the **distance_from_enemy** input (0-1 range) maps to three overlapping fuzzy sets:

```
Membership Degree (μ)
        1.0 ├      FAR        MEDIUM        CLOSE
            │       /\          /\          /\
        0.8 ├      /  \        /  \        /  \
            │     /    \      /    \      /    \
        0.6 ├    /      \    /      \    /      \
            │   /        \  /        \  /        \
        0.4 ├  /          \/          \/          \
            │ /          /  \        / \           \
        0.2 ├/──────────/    \──────/   \───────────\
            │                                         │
        0.0 ├─────────────────────────────────────────
            └─────────────────────────────────────────
                   0.0      0.3 0.6     0.85 1.0     1.6
              Distance (Normalized)

Fuzzy Set Parameters & Ranges:
┌────────────────────────────────────────────────────────┐
│ FAR:     center=0.0,  spread=0.3  → covers [0.0, 0.3]  │
│ MEDIUM:  center=0.6,  spread=0.25 → covers [0.35, 0.85]│
│ CLOSE:   center=1.0,  spread=0.6  → covers [0.4, 1.6]  │
├────────────────────────────────────────────────────────┤
│ Key Observations:                                      │
│ • All three sets overlap in range [0.4, 0.3]           │
│ • MEDIUM has tightest spread (0.25) → peaked           │
│ • CLOSE has widest spread (0.6) → gradual decline      │
│ • At distance 0.5: MEDIUM ≈ 0.8, FAR ≈ 0.3             │
│ • Smooth transitions → no abrupt behavior changes      │
└────────────────────────────────────────────────────────┘

// spread is the half-width—the distance from center to where membership hits zero. This is why "CLOSE" has spread=0.6 (wider on each side) and "MEDIUM" has spread=0.25 (narrower, more peaked).
```

```csharp
public static void GenerateTriangular(this List<FuzzyTriangleSet> value)
{
    value.AddRange(new List<FuzzyTriangleSet>
    {
        new("distance_from_enemy", new() {
            new FuzzyTriangleValue(label: "far", center: 0f, spread: 0.3f),
            new FuzzyTriangleValue(label: "medium", center: 0.6f, spread: 0.25f),
            new FuzzyTriangleValue(label: "close", center: 1f, spread: 0.6f),
        }),
        new("enemy_position", new() {
            new FuzzyTriangleValue(label: "front", center: 0, spread: 0.25f),
            new FuzzyTriangleValue(label: "right", center: -0.5f, spread: 0.25f),
            new FuzzyTriangleValue(label: "left", center: 0.5f, spread: 0.25f),
            new FuzzyTriangleValue(label: "back", center: 1, spread: 0.25f),
            new FuzzyTriangleValue(label: "front_left", center: 0.25f, spread: 0.25f),
            new FuzzyTriangleValue(label: "front_right", center: -0.25f, spread: 0.25f),
            new FuzzyTriangleValue(label: "back_left", center: 0.75f, spread: 0.25f),
            new FuzzyTriangleValue(label: "back_right", center: -0.75f, spread: 0.25f),
        }),
        new("enemy_side", new() {
            new FuzzyTriangleValue(label: "behind", center: 0f, spread: 0.4f),
            new FuzzyTriangleValue(label: "side", center: 0.7f, spread: 0.3f),
            new FuzzyTriangleValue(label: "front", center: 1f, spread: 0.7f),
        }),
        new("distance_from_arena", new() {
            new FuzzyTriangleValue(label: "near_border", center: 0f, spread: 0.3f),
            new FuzzyTriangleValue(label: "close_border", center: 0.6f, spread: 0.2f),
            new FuzzyTriangleValue(label: "center", center: 1f, spread: 0.8f),
        }),
        new("facing_to_arena", new() {
            new FuzzyTriangleValue("front", center: -1f, spread: 1f),
            new FuzzyTriangleValue("behind", center: 1f, spread: 1f),
        }),
    });
}
```

**Membership Function Tuning**:

| Input Dimension | Categories | Spreads | Purpose |
|---|---|---|---|
| **distance_from_enemy** | 3 (far, medium, close) | 0.3-0.6 | Overlapping for gradual transitions |
| **enemy_position** | 8 (directional compass) | 0.25 | Fine-grained angle coverage |
| **enemy_side** | 3 (behind, side, front) | 0.3-0.7 | Alignment quality |
| **distance_from_arena** | 3 (near, close, center) | 0.2-0.8 | Arena safety |
| **facing_to_arena** | 2 (front, behind) | 1.0 | Wide spread for continuous coverage |

**Key Design Principle**: **Overlapping spreads** create smooth transitions between categories. Example:
```
Distance 0.5:
  far (c=0, s=0.3):    μ = 0.0 (too far from center 0)
  medium (c=0.6, s=0.25): μ = 0.6 (overlaps here)
  close (c=1, s=0.6):  μ = 0.17 (slight overlap)
```

Result: Smooth activation of both "medium" and "close" behaviors.

---

## Improvement

### Potential Improvements

#### Improvement 1: Adaptive Rule Weighting Based on Match Performance

**Current Issue**: Rules have static CrispOutput values. No learning from performance or adaptation to opponent.

**Solution**:
```csharp
public class AdaptiveFuzzySugeno : FuzzySugeno
{
    private Dictionary<ISumoAction, float> actionPerformance = new();
    private const float LEARNING_RATE = 0.1f;
    
    public void UpdateActionScore(ISumoAction action, float performanceScore)
    {
        // performanceScore: -1 (bad), 0 (neutral), +1 (good)
        if (!actionPerformance.TryGetValue(action, out float currentScore))
            currentScore = 0f;
        
        actionPerformance[action] = currentScore + LEARNING_RATE * performanceScore;
    }
    
    public override List<ISumoAction> Run(List<float> inputs, int topActionsNum = 2)
    {
        var fuzzificationResult = Fuzzification(inputs);
        var defuzzificationResult = Defuzzification(fuzzificationResult);
        
        // Boost scores based on learned performance
        var adjustedResults = defuzzificationResult
            .Select(x => {
                float bonus = actionPerformance.TryGetValue(x.action, out var perf) ? perf : 0f;
                return (x.action, score: x.score + bonus * 0.5f);
            })
            .OrderByDescending(x => x.score)
            .Take(topActionsNum)
            .Select(x => x.action);
        
        return adjustedResults.ToList();
    }
}

// In bot OnBotUpdate:
public override void OnBotCollision(BounceEvent bounceEvent)
{
    if (bounceEvent.Actor == api.MyRobot.Side)
    {
        // We hit them: reward the recent actions
        Fuzzy.UpdateActionScore(lastAction, +0.5f);
    }
    else
    {
        // We got hit: penalize
        Fuzzy.UpdateActionScore(lastAction, -0.3f);
    }
}
```

**Benefits**:
- Bot learns which actions work against current opponent
- Adaptive behavior without explicit state machines
- Graceful degradation: poor actions get lower scores naturally
- Fuzzy system naturally accumulates learnings

---

#### Improvement 2: Multi-Output Fuzzy System (Separate Inference for Rotation vs. Movement)

**Current Issue**: All 5 inputs drive all action types. Could specialize different subsystems.

**Solution**:
```csharp
public class MultiOutputFuzzySugeno
{
    public FuzzySugeno rotationSystem = new();
    public FuzzySugeno accelerationSystem = new();
    
    public List<ISumoAction> RunRotation(List<float> inputs, int topActions = 1)
    {
        return rotationSystem.Run(inputs, topActions)
            .Where(x => x is TurnAction)
            .ToList();
    }
    
    public List<ISumoAction> RunAcceleration(List<float> inputs, int topActions = 1)
    {
        return accelerationSystem.Run(inputs, topActions)
            .Where(x => x is AccelerateAction or DashAction)
            .ToList();
    }
    
    public List<ISumoAction> Run(List<float> inputs, int topActionsNum = 2)
    {
        var rotationActions = RunRotation(inputs, 1);
        var accelerationActions = RunAcceleration(inputs, topActionsNum - rotationActions.Count);
        
        return rotationActions.Concat(accelerationActions).ToList();
    }
}
```

**Benefits**:
- Decoupled inference: optimize rotation rules separately from movement
- More interpretable: easier to debug which rules affect which outputs
- Better resource allocation: allocate more rules to critical behaviors
- Parallel inference possible (different systems on different threads)

---

#### Improvement 3: Dynamic Membership Function Adjustment

**Current Issue**: Membership centers and spreads are hardcoded. Different opponents/arenas might need tuning.

**Solution**:
```csharp
public class DynamicFuzzyTriangleSet : FuzzyTriangleSet
{
    private Vector2[] originalCenters;
    private float[] originalSpreads;
    
    public void AdaptToOpponent(float opponentAggressiveness, float arenaDifficulty)
    {
        // Shift "close" distance threshold up if opponent is aggressive
        for (int i = 0; i < Sets.Count; i++)
        {
            if (Sets[i].Label == "close")
            {
                Sets[i].Center = originalCenters[i].x + opponentAggressiveness * 0.2f;
                Sets[i].Spread = originalSpreads[i] * (1f + arenaDifficulty * 0.3f);
            }
        }
    }
    
    public void ResetToDefaults()
    {
        for (int i = 0; i < Sets.Count; i++)
        {
            Sets[i].Center = originalCenters[i].x;
            Sets[i].Spread = originalSpreads[i];
        }
    }
}

// In OnBattleStateChanged:
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    if (state == BattleState.Battle_End && winner != null)
    {
        // Analyze opponent difficulty and adapt for rematch
        float opponentDifficulty = winner.Value == BattleWinner.Enemy ? 1f : -1f;
        var distMembership = Fuzzy.Membership[0] as DynamicFuzzyTriangleSet;
        distMembership?.AdaptToOpponent(opponentDifficulty, 0.5f);
    }
}
```

**Benefits**:
- Meta-learning: adapt membership functions between battles
- Better generalization: handle diverse opponents/arena sizes
- Interpretable adaptation: modify centers/spreads rather than weights
- Reversible: easy to reset to defaults

---

### Do's & Don'ts

#### Do's

> [!NOTE]
> **1. Always validate crisp outputs are in meaningful ranges**  
> Crisp outputs should be comparable (e.g., 0.9-5.0 scale). If ranges are too disparate, high-output rules will dominate regardless of membership strength.
>
> ```csharp
> // BAD: Wildly different scales
> new() { ..., CrispOutput = 0.1f },   // Too small
> new() { ..., CrispOutput = 100f },   // Too large
> 
> // GOOD: Consistent meaningful range
> new() { ..., CrispOutput = 1.0f },   // Skill/utility
> new() { ..., CrispOutput = 2.5f },   // Movement
> new() { ..., CrispOutput = 5.0f },   // Aggressive (Dash)
> ```
> 
> **2. Use overlapping fuzzy sets for smooth behavior transitions**  
> Overlapping spreads create gradual activation. Non-overlapping sets cause discontinuous behavior jumps.
>
> ```csharp
> // BAD: No overlap → abrupt transitions at boundaries
> new FuzzyTriangleValue("near", center: 0.0f, spread: 0.1f),
> new FuzzyTriangleValue("far", center: 1.0f, spread: 0.1f),
> 
> // GOOD: Overlapping spreads → smooth activation
> new FuzzyTriangleValue("near", center: 0.0f, spread: 0.4f),
> new FuzzyTriangleValue("medium", center: 0.5f, spread: 0.3f),
> new FuzzyTriangleValue("far", center: 1.0f, spread: 0.4f),
> ```
> 
> **3. Combine multiple rules for same action with different priorities**  
> Use different CrispOutput values to represent priority levels. Multiple rules for same action aggregate naturally in Sugeno.
>
> ```csharp
> // Multiple Accelerate rules with different priorities
> new() {
>     Conditions = new() { {"distance_from_enemy", "far"}, {"enemy_side", "front"} },
>     Action = new AccelerateAction(...),
>     CrispOutput = 3f  // High priority: distant aligned
> },
> new() {
>     Conditions = new() { {"distance_from_enemy", "medium"} },
>     Action = new AccelerateAction(...),
>     CrispOutput = 2.5f  // Medium priority
> }
> ```

#### Don'ts

> [!WARNING]
> **1. Don't use too many fuzzy categories per dimension**  
> More categories = more rules = exponential complexity. Limit to 3-5 per dimension. Use detailed position vs. vague distance.
>
> ```csharp
> // BAD: 8 distance categories (too many)
> {tiny, small, medium, large, huge, enormous, colossal, cosmic}
> 
> // GOOD: 3 distance categories
> {close, medium, far}
> // Use 8 categories for position (directional is more useful)
> {front, right, back, left, front_left, front_right, back_left, back_right}
> ```
>
> **2. Don't hardcode action validation without fuzzy consideration**  
> Cooldown checks skip actions after rule inference completes. This breaks the fuzzy aggregation—accumulator loses weighted score.
>
> ```csharp
> // BAD: Skip action entirely, breaking aggregation
> foreach (var act in result)
> {
>     if (api.MyRobot.IsDashOnCooldown) continue;  // Loses score!
>     Enqueue(act);
> }
> 
> // GOOD: Either predict cooldown in rules or queue with grace failure
> // Option 1: Add cooldown state as input, condition rules on it
> // Option 2: Queue action anyway; game engine handles cooldown rejection
> foreach (var act in result)
> {
>     if (act is DashAction && api.MyRobot.IsDashOnCooldown)
>         continue;  // Justified skip
>     Enqueue(act);
> }
> ```
>
> **3. Don't forget to normalize all inputs to same scale (ideally 0-1)**  
> Fuzzy sets expect consistent input ranges. Mixing 0-1 and 0-180 inputs causes membership misalignment.
>
> ```csharp
> // BAD: Inconsistent scales
> List<float> inputs = new() {
>     distanceFromEnemy,              // 0-1
>     api.Angle() / 180,              // ≈ -1 to 1
>     distanceFromArena,              // 0-1
>     api.MyRobot.Rotation            // 0-360 (WRONG SCALE!)
> };
> 
> // GOOD: All normalized
> List<float> inputs = new() {
>     api.DistanceNormalized(),           // 0-1
>     api.Angle() / 180,                  // -1 to 1
>     api.Angle(normalized: true),        // -1 to 1
>     distanceFromArena                   // 0-1
> };
> ```

--- 

## Summary

**AIBot_RuleBased_Fuzzy** demonstrates **fuzzy logic inference** using:

- ✅ Sugeno defuzzification method (weighted aggregation)
- ✅ Triangular fuzzy membership functions
- ✅ Multi-condition rule firing (AND logic)
- ✅ Continuous input-output mapping (no hard boundaries)
- ✅ 5 sensory dimensions (distance, angles, arena position)
- ✅ Graceful action selection via top-N scoring

**Strengths**:
- Smooth transitions between behaviors (no discrete jumps)
- Intuitive "linguistic" rules (front/back, near/far, soft/hard)
- Naturally handles uncertainty in sensor inputs
- Interpretable inference (easy to debug rules)
- Scales well with more rules (linear in rule count)

**Limitations**:
- Static rule set (requires manual tuning for different opponents)
- High parameter count (centers, spreads, crisp outputs)
- Potentially slow with 100+ rules (requires efficient indexing)
- No temporal reasoning (rules evaluate only current state) 