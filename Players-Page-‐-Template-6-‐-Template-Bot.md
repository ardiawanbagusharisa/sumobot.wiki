# AIBot_EA_GA

This doc is an explanation of `AIBot_EA_GA.cs`.

## Overview

### Algorithm & Approach

**AIBot_EA_GA** is an advanced bot architecture that uses **Genetic Algorithms (GA)** to evolve action selection strategies through simulated fitness evaluation. Instead of hand-crafted rules or pre-defined decision logic, the GA bot **learns** which actions to prioritize by simulating outcomes and breeding high-fitness solutions. The bot maintains a population of candidate solutions (genomes), evaluates their fitness, and evolves them through selection, crossover, and mutation.

#### Core Algorithm: Genetic Algorithm Evolution Loop

The genetic algorithm operates as a continuous refinement process each frame:

```
Frame N: GENETIC ALGORITHM EXECUTION
  │
  Phase 1: POPULATION INITIALIZATION
  ├─ Generate population (40 genomes)
  └─ Each genome = weight vector for 9 possible actions
     [w0, w1, w2, w3, w4, w5, w6, w7, w8]
     └─ Weights initially random [0, 1]
  
  Phase 2: FITNESS EVALUATION (7 generations)
  │
  ├─ Generation 1:
  │  ├─ For each genome:
  │  │  ├─ Get top N actions by weight (e.g., top 2)
  │  │  ├─ Simulate each action: api.Simulate({action})
  │  │  ├─ Calculate fitness = angle_score + distance_score + bonuses
  │  │  └─ Store fitness in genome
  │  └─ Sort by fitness (descending)
  │
  ├─ Generation 2-7:
  │  ├─ SELECTION: Keep top 50% (20 genomes)
  │  ├─ REPRODUCTION:
  │  │  ├─ Elite cloning: top 20 copied as-is
  │  │  ├─ Crossover: pair top 20, breed 20 offspring
  │  │  │  └─ Each offspring: randomly inherit each weight from parent A or B
  │  │  └─ Mutation: modify offspring weights by ±MutationRate
  │  └─ Evaluate new population
  
  Phase 3: BEST SOLUTION EXTRACTION
  └─ population[0] = genome with highest fitness
     │
     └─ GetBestAction(topN=2):
        └─ Select top 2 weights from genome
        └─ Return corresponding actions
  
  Phase 4: EXECUTION
  └─ Queue actions, Submit()
```

#### Core Concept

Genetic Algorithms enable **black-box optimization** for complex action-selection problems:

1. **Representation**: Genome = weight vector (one weight per action)
2. **Evaluation**: Simulate actions, calculate fitness based on advantage gained
3. **Selection**: Preferentially breed high-fitness individuals
4. **Variation**: Mutation and crossover introduce diversity and exploration
5. **Iteration**: Evolve for N generations each frame

**Population-Based Search**:

$$
Fitness(g) =
\sum_{actions}
(angle_{component} + distance_{component} + bonus)
$$

where:
- angle_component = cosine of predicted angle to enemy (-1 to 1, normalized)
- distance_component = 1 - normalized distance to enemy (closer = higher)
- bonus = +2 if action is dash or skill and executable, 0 otherwise

**Key Advantage**: The GA discovers **non-obvious action combinations** through simulation. A weight configuration that seems suboptimal in humans' intuition might score high in actual game dynamics (e.g., "turn 0.1s then accelerate" might beat "turn 0.3s").

#### Related Classes & Systems

| Class/System | Purpose |
|---|---|
| `AIBot_EA_GA` | Main bot class: initializes, runs GA each frame, executes best solution |
| `AIBot_EA_GA_Config` | Configuration: population size, generation count, mutation rate, action count |
| `AIBot_GA_Genome` | Single candidate solution: weight vector, fitness score, genetic operations (clone, mutate, crossover) |
| `Fitness Function` | Evaluates genome quality: combines angle alignment, distance proximity, action availability |
| `Population` | Candidate solutions being evolved: 40 genomes per generation |
| `Simulation (api.Simulate)` | Predicts bot position/rotation after executing one action |
| `Genetic Operators` | Clone (elitism), Crossover (sexual recombination), Mutate (random perturbation) |
| `Selection Mechanism` | Top-50% survival (truncation selection) |
| `9 Possible Actions` | TurnLeft(0.1s), TurnLeft(0.3s), TurnRight(0.1s), TurnRight(0.3s), Accelerate(0.1/0.2/0.3), Dash, Skill |

---

## Code Explanations

### Class: AIBot_EA_GA_Config

```csharp
[System.Serializable]
public class AIBot_EA_GA_Config
{
    public int PopulationSize = 40;
    public int GenerationCount = 7;
    public float MutationRate = 0.5f;
    public int ActionsPerInterval = 2;
    public string Name = "Bot_GA";
    public SkillType DefaultSkillType = SkillType.Boost;
}
```

**Purpose**: Encapsulates all GA hyperparameters for easy tuning.

**Parameters**:

- **`PopulationSize`** (default 40): Number of genomes per generation
  - Larger = more diversity, slower evolution per frame
  - Smaller = faster computation, risk of premature convergence
  - Sweet spot: 20-100 for real-time gameplay

- **`GenerationCount`** (default 7): Number of evolution cycles per frame
  - More generations = better convergence, higher CPU cost
  - 7 generations ≈ 280-560 evaluations per frame (40 initial + 40×6 + overhead)
  - Risk: May timeout if set too high

- **`MutationRate`** (default 0.5): Maximum weight perturbation per mutation
  - Range added to each weight: ±0.5
  - Controls exploration vs. exploitation (higher = more exploration)
  - After 10 mutations: weight could change by ~5.0 units (cumulative)

- **`ActionsPerInterval`** (default 2): Number of top-weighted actions to execute
  - 1 = only highest weight action
  - 2 = top 2 actions combined
  - Higher = more simultaneous actions, potentially contradictory

- **`Name`** and **`DefaultSkillType`**: Bot identification and skill default

---

### Class Declaration & Properties

```csharp
public class AIBot_EA_GA : Bot
{
    public AIBot_EA_GA_Config config = new();

    public override string ID => config.Name;
    public override SkillType DefaultSkillType => config.DefaultSkillType;

    public static List<ISumoAction> PossibleActions = new() {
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

    private List<AIBot_GA_Genome> population = new();
    private AIBot_GA_Genome brain;
    private SumoAPI api;
```

**Explanation:**

- **`config`**: Configuration object (population size, mutation rate, etc.)
- **`ID` and `DefaultSkillType`**: Delegated to config fields
- **`PossibleActions`** (static): Fixed set of 9 actions
  - 2 turn left durations: 0.1s (quick), 0.3s (sustained)
  - 2 turn right durations: matching left
  - 3 accelerate strengths: 0.1f, 0.2f, 0.3f
  - 1 dash: no parameters
  - 1 skill: no parameters
  - Total: 9 actions = genome weight vector size

- **`population`**: Current generation genomes (40 by default)
- **`brain`**: Best genome from most recent evolution
- **`api`**: Cached SumoAPI reference

---

### Method: OnBotInit

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;
}
```

**Purpose**: Cache the SumoAPI reference for evaluation and simulation.

**Note**: Unlike other bots, GA initialization is **deferred to first OnBotUpdate()**, not OnBotInit. This allows the bot to access game state immediately during evolution.

---

### Method: OnBotUpdate (Main Execution)

```csharp
public override void OnBotUpdate()
{
    brain = Run();
    List<ISumoAction> actions = brain.GetBestAction(config.ActionsPerInterval);
    actions.ForEach(action => Enqueue(action));

    Submit();
}
```

**Purpose**: Execute one complete GA evolution cycle and queue the best solution.

**Flow**:

1. **`brain = Run()`**: Execute full GA pipeline (population init → 7 generations → return best)
2. **`brain.GetBestAction(2)`**: Extract top 2 weighted actions from best genome
3. **`Enqueue(action)`**: Queue each action for frame execution
4. **`Submit()`**: Submit all queued actions

**⚠️ Performance Warning**: This runs the **entire GA (40 genomes × 7 generations = 280 fitness evaluations) EVERY FRAME**. At 60 FPS, that's **16,800 evaluations per second**, which can be computationally expensive. See Improvements section for optimization strategies.

---

### Method: Run (Main Genetic Algorithm)

```csharp
public AIBot_GA_Genome Run()
{
    // Phase 1: Initialize population
    for (int i = 0; i < config.PopulationSize; i++)
    {
        population.Add(new AIBot_GA_Genome());
    }

    // Phase 2: Evolve for N generations
    for (int gen = 0; gen < config.GenerationCount; gen++)
    {
        // Evaluate all genomes in current population
        foreach (var genome in population)
        {
            Evaluate(genome);
        }

        // Sort by fitness (best first)
        population.Sort((a, b) => b.fitness.CompareTo(a.fitness));

        List<AIBot_GA_Genome> nextGen = new();

        // Selection + Reproduction (only if not last generation)
        for (int i = 0; i < config.PopulationSize / 2; i++)
        {
            // Elite: copy top 50% directly
            nextGen.Add(population[i].Clone());

            // Offspring: crossover top 50% + mutation
            var child = AIBot_GA_Genome.Crossover(
                population[i],
                population[Random.Range(0, config.PopulationSize / 2)]);

            child.Mutate(config.MutationRate);
            nextGen.Add(child);
        }

        population = nextGen;
    }

    // Phase 3: Return best solution
    return population[0];
}
```

**Purpose**: Execute the complete genetic algorithm pipeline.

**Step-by-Step Execution**:

```
Iteration 1 (Generation 0):
├─ Create 40 random genomes
├─ Evaluate all 40
├─ Sort by fitness
└─ Build next gen: keep top 20, breed 20 children from crossover

Iteration 2-7 (Generations 1-6):
├─ Evaluate all 40 (20 elite + 20 new)
├─ Sort by fitness
├─ Keep top 20 (new elite)
├─ Breed 20 children from top 20
└─ Repeat

Final (after Generation 6):
└─ Return population[0] (highest fitness)
```

**Key Design Pattern**: **Elitism** + **Crossover** + **Mutation**
- Elitism: top 50% (20 genomes) guaranteed to survive
- Crossover: randomly pair top 50% to create 20 offspring
- Mutation: add random noise to each offspring weight

**Time Complexity**: O(P × G × E) where:
- P = population size (40)
- G = generation count (7)
- E = evaluation cost (simulation + fitness)

Total evaluations per frame: 40 + (40×6) = 280

---

### Method: Evaluate (Fitness Calculation)

```csharp
public float Evaluate(AIBot_GA_Genome genome)
{
    float fitness = 0f;

    List<ISumoAction> actions = genome.GetBestAction(config.ActionsPerInterval);
    foreach (var action in actions)
    {
        // Simulate action to predict outcome
        (Vector2, float) simResult = api.Simulate(new() { action });
        Vector2 aiPos = simResult.Item1;
        float aiDir = simResult.Item2;

        // HARD CONSTRAINT: Don't fall off arena
        if (api.Distance(api.BattleInfo.ArenaPosition, aiPos).magnitude > api.BattleInfo.ArenaRadius)
            return -999f;

        // BONUS: Special action rewards
        if (action is DashAction)
        {
            if (api.CanExecute(action))
                fitness += 2;
        }

        if (action is SkillAction)
        {
            if (api.CanExecute(action))
                fitness += 2;
        }

        // MAIN SCORING: Angle + Distance
        float angleScore = api.Angle(oriPos: aiPos, oriRot: aiDir, normalized: true);
        float distScore = 1 - api.DistanceNormalized(oriPos: aiPos);

        fitness += angleScore + distScore;
    }
    
    genome.fitness = fitness;
    return fitness;
}
```

**Purpose**: Evaluate genome quality by simulating actions and measuring advantage.

**Fitness Components**:

1. **Arena Boundary Check (Hard Constraint)**:
   ```csharp
   if (api.Distance(api.BattleInfo.ArenaPosition, aiPos).magnitude > api.BattleInfo.ArenaRadius)
       return -999f;
   ```
   - If simulated position is **outside arena**, fitness = -999 (immediate disqualification)
   - This prevents GA from discovering edge-pushing strategies that fall off

2. **Action Bonuses**:
   ```csharp
   if (action is DashAction && api.CanExecute(action))
       fitness += 2;
   ```
   - **Dash**: +2 if off cooldown (encourages offensive use)
   - **Skill**: +2 if off cooldown (encourages tactical use)
   - Promotes actions that are currently available

3. **Alignment Score**:
   ```csharp
   float angleScore = api.Angle(oriPos: aiPos, oriRot: aiDir, normalized: true);
   ```
   - Cosine of angle to enemy (-1 to 1)
   - 1.0 = facing enemy perfectly (good)
   - -1.0 = facing away (bad)
   - Rewards rotation alignment

4. **Distance Score**:
   ```csharp
   float distScore = 1 - api.DistanceNormalized(oriPos: aiPos);
   ```
   - Normalized distance (0-1)
   - 1.0 = touching enemy (close, aggressive)
   - 0.0 = far from enemy (distant, passive)
   - Rewards approaching enemy

**Final Score** (per action, summed across top N actions):

$$
fitness =
\sum_{actions}
\left(
angle_{score} + distance_{score} + bonuses
\right)
$$

**Example Calculation**:
```
Genome with actions: [DashAction, TurnLeft(0.3s)]

DashAction:
  ├─ Simulated position: (0.5, 0.5)
  ├─ Arena check: OK (within bounds)
  ├─ Dash bonus: +2 (off cooldown)
  ├─ Angle score: 0.8 (mostly facing enemy)
  ├─ Distance score: 0.6 (getting closer)
  └─ Subtotal: 0.8 + 0.6 + 2.0 = 3.4

TurnLeft(0.3s):
  ├─ Simulated position: (0.4, 0.5)
  ├─ Arena check: OK
  ├─ Action bonus: 0 (no special bonus)
  ├─ Angle score: 0.5 (turned left, less aligned)
  ├─ Distance score: 0.65 (still advancing)
  └─ Subtotal: 0.5 + 0.65 = 1.15

Total Fitness: 3.4 + 1.15 = 4.55
```

---

### Class: AIBot_GA_Genome

```csharp
[System.Serializable]
public class AIBot_GA_Genome
{
    public float[] weights = new float[AIBot_EA_GA.PossibleActions.Count];
    public float fitness;

    public AIBot_GA_Genome Clone()
    {
        AIBot_GA_Genome clone = new()
        {
            weights = (float[])weights.Clone()
        };
        return clone;
    }

    public void Mutate(float rate)
    {
        for (int i = 0; i < weights.Length; i++)
        {
            weights[i] += Random.Range(-rate, rate);
        }
    }

    public static AIBot_GA_Genome Crossover(AIBot_GA_Genome a, AIBot_GA_Genome b)
    {
        var child = new AIBot_GA_Genome();
        for (int i = 0; i < child.weights.Length; i++)
        {
            child.weights[i] = Random.value < 0.5f ? a.weights[i] : b.weights[i];
        }
        return child;
    }

    public List<ISumoAction> GetBestAction(int amount = 1)
    {
        List<ISumoAction> actions = new() { };
        float bestValue = float.MinValue;

        for (int i = 0; i < weights.Length; i++)
        {
            if (weights[i] > bestValue)
            {
                bestValue = weights[i];
                actions.Add(AIBot_EA_GA.PossibleActions[i]);
            }
        }

        return actions.TakeLast(amount).ToList();
    }
}
```

**Purpose**: Represents a single candidate solution (phenotype = action weights).

**Genome Structure**:

```csharp
public float[] weights = new float[9];
```
- **9 values** (one per possible action)
- Each value = "preference strength" for that action
- Typical range: [-inf, +inf] (unbounded, but practical: -10 to +10)

**Genetic Operators**:

#### Clone (Elitism)
```csharp
public AIBot_GA_Genome Clone()
{
    return new() { weights = (float[])weights.Clone() };
}
```
- Creates exact copy of genome
- Used for elite preservation (top 50% pass unchanged)
- Ensures best solutions not lost to random mutations

#### Mutate (Random Perturbation)
```csharp
public void Mutate(float rate)
{
    for (int i = 0; i < weights.Length; i++)
    {
        weights[i] += Random.Range(-rate, rate);
    }
}
```
- Adds random noise to each weight: ±rate
- Default rate = 0.5 → each weight shifts by [-0.5, +0.5]
- Enables **exploration**: discovers new regions of solution space
- Too high = chaos (don't converge)
- Too low = stagnation (stuck in local optima)

#### Crossover (Sexual Recombination)
```csharp
public static AIBot_GA_Genome Crossover(AIBot_GA_Genome a, AIBot_GA_Genome b)
{
    var child = new AIBot_GA_Genome();
    for (int i = 0; i < child.weights.Length; i++)
    {
        child.weights[i] = Random.value < 0.5f ? a.weights[i] : b.weights[i];
    }
    return child;
}
```
- Creates offspring inheriting **uniform crossover**
- For each weight: 50% chance from parent A, 50% from parent B
- Enables **exploitation**: combines best traits from fit parents
- Alternative: single-point crossover (left/right split) less common for this use case

**Action Selection**:

```csharp
public List<ISumoAction> GetBestAction(int amount = 1)
{
    List<ISumoAction> actions = new() { };
    float bestValue = float.MinValue;

    for (int i = 0; i < weights.Length; i++)
    {
        if (weights[i] > bestValue)
        {
            bestValue = weights[i];
            actions.Add(AIBot_EA_GA.PossibleActions[i]);
        }
    }

    return actions.TakeLast(amount).ToList();
}
```

⚠️ **Bug/Inefficiency**: This implementation has a logical issue. It loops through all weights but continuously overwrites `actions` whenever a higher weight is found, then takes `TakeLast(amount)`. This doesn't correctly select **top N weights**.

**Correct Implementation Should Be**:
```csharp
public List<ISumoAction> GetBestAction(int amount = 1)
{
    return Enumerable.Range(0, weights.Length)
        .OrderByDescending(i => weights[i])
        .Take(amount)
        .Select(i => AIBot_EA_GA.PossibleActions[i])
        .ToList();
}
```

Current behavior: returns actions corresponding to weights that are highest (but only the last N encountered, not strictly top N).

---

### Genetic Operations Visualization

#### Crossover Example: Uniform Recombination

Two fit parents produce offspring inheriting traits from both:

```
Parent A (fitness=3.8):
Weights: [0.9, -0.2,  1.5,  0.3,  2.1, -0.5,  1.2,  0.8,  1.1]
         └─────────────────── TurnLeft/Right, Accelerate ──────┘
Actions: Turn(0.1), Turn(0.3), Accelerate(0.1), Accelerate(0.3), Dash, Skill

Parent B (fitness=3.5):
Weights: [0.4,  1.2,  0.6,  2.0,  0.8,  1.3,  0.9,  1.5,  2.0]
         └─────────────────── TurnLeft/Right, Accelerate ──────┘

Crossover Decision (50/50 per weight):
Index:    0    1    2    3    4    5    6    7    8
Coin:    [A]  [B]  [A]  [B]  [A]  [B]  [A]  [B]  [A]

Child (fitness=unknown, to be evaluated):
Weights: [0.9, 1.2,  1.5,  2.0,  2.1,  1.3,  1.2,  1.5,  1.1]
         └────────────── Inherited from Parent A or B ──────────┘

Interpretation:
• Index 0 (TurnLeft 0.1):    0.9 from Parent A (moderate preference)
• Index 1 (TurnLeft 0.3):    1.2 from Parent B (moderate preference)
• Index 4 (Accelerate 0.1):  2.1 from Parent A (strong preference) ← Good trait
• Index 5 (Accelerate 0.2):  1.3 from Parent B (moderate preference)
• Index 8 (Skill):           1.1 from Parent A (moderate preference)

Result: Child inherits "strong acceleration" from Parent A, combined with
        "strong right-turn" (index 3) from Parent B, creating a hybrid strategy.
```

#### Mutation Example: Random Perturbation

Mutation rate 0.5 means ±0.5 random change per weight:

```
Child Before Mutation:
Weights: [0.9, 1.2, 1.5, 2.0, 2.1, 1.3, 1.2, 1.5, 1.1]

Mutation (MutationRate=0.5):
Index 0: 0.9 + Random(-0.5, 0.5) = 0.9 + (-0.3) = 0.6  (decreased)
Index 1: 1.2 + Random(-0.5, 0.5) = 1.2 + 0.4   = 1.6  (increased)
Index 2: 1.5 + Random(-0.5, 0.5) = 1.5 + 0.1   = 1.6  (slight increase)
Index 3: 2.0 + Random(-0.5, 0.5) = 2.0 + (-0.2) = 1.8  (decreased)
Index 4: 2.1 + Random(-0.5, 0.5) = 2.1 + 0.3   = 2.4  (increased) ← Now stronger
Index 5: 1.3 + Random(-0.5, 0.5) = 1.3 + (-0.5) = 0.8  (weakened)
Index 6: 1.2 + Random(-0.5, 0.5) = 1.2 + 0.0   = 1.2  (no change)
Index 7: 1.5 + Random(-0.5, 0.5) = 1.5 + 0.2   = 1.7  (increased)
Index 8: 1.1 + Random(-0.5, 0.5) = 1.1 + (-0.4) = 0.7  (weakened)

Child After Mutation:
Weights: [0.6, 1.6, 1.6, 1.8, 2.4, 0.8, 1.2, 1.7, 0.7]
         └────────────── Some increased, some decreased ───────┘

Effect:
✓ Exploration: Child differs from both parents (some weights changed +0.5, -0.5)
✓ Exploitation: Strong traits (index 4) reinforced (increased 2.1→2.4)
✓ Weak traits weakened (index 5,8: 1.3→0.8, 1.1→0.7)
```

#### Fitness Convergence Over Generations

Typical GA convergence pattern (single run - cleaner view):

```
Best Genome Fitness (Elite Preservation)
2.0  ┤
     │                              ●
1.8  ┤                          ●
     │                      ●
1.6  ┤                  ●
     │              ●
1.4  ┤          ●
     │      ●
1.2  ┤  ●
     │
1.0  ├─────────────────────────────────
     └─────────────────────────────────
       0    1    2    3    4    5    6   Gen

Key: Best fitness only increases (never decreases due to elitism)
     Steady improvement: Gen0→1.0, Gen1→1.2, Gen2→1.4, ..., Gen6→1.9
     Plateau after Gen5 (local optimum reached, mutation can't improve)
```

```
Average Population Fitness (How well population performs on average)
1.8  ┤
     │                          ▪▪▪
1.6  ┤                      ▪▪▪
     │                  ▪▪▪▪
1.4  ┤              ▪▪▪▪
     │          ▪▪▪
1.2  ┤      ▪▪▪
     │  ▪▪▪
1.0  ├─────────────────────────────────
     │
0.8  ┤
     └─────────────────────────────────
       0    1    2    3    4    5    6   Gen

Key: Average fitness lags behind best (weaker solutions exist in population)
     Gen0: Average ~0.6 (random)
     Gen3: Average ~1.1 (improving through selection)
     Gen6: Average ~1.6 (converges toward best at ~1.9)
     Gap between best and average shrinks as population converges
```

```
Combined View: Best vs. Average Convergence
Fitness
2.0  ┤                          ╔════════
     │                      ╱╱╱╱┃BEST   (always rising/flat)
1.8  ┤                  ╱╱╱╱  ┃
     │              ╱╱╱╱      ┃
1.6  ┤          ╱╱╱╱      ┌───╫────────
     │      ╱╱╱╱      ┌───┘   ┃CONVERGENCE
1.4  ┤  ╱╱╱╱      ┌───┘       ┃
     │         ┌───┘           ┃
1.2  └─────────┘ AVERAGE (below best until late game)
     │
1.0  ├─────────────────────────────────
     │  Gap shrinks
0.8  │
     └─────────────────────────────────
       0    1    2    3    4    5    6   Gen

Interpretation:
• Gen 0-2: Large gap (best genome much better than average population)
           Selection pressure working: top 50% much fitter than bottom 50%
• Gen 3-5: Gap narrows (population converging toward best solution)
           Offspring inherit good genes from parents via crossover  
• Gen 6:   Gap nearly closed (population reached local optimum)
           Further mutation unlikely to improve; convergence risk
```

#### Multi-Frame Fitness Evolution (with persistent brain)

If GA runs every 30 frames with persistent brain reuse:

```
Fitness over Battle Duration (60 FPS, evolution every 0.5 sec)

Fitness Score
4.0  ┤
     │
3.5  ┤      ┌─ Gen1  ┌─ Gen2  ┌─ Gen3
     │     ╱│╲      ╱│╲      ╱│╲      ╱│╲
3.0  ├    ╱ │ ╲    ╱ │ ╲    ╱ │ ╲    ╱ │ ╲__
     │   ╱  │  ╲  ╱  │  ╲  ╱  │  ╲  ╱  │
2.5  ├  ╱   │   ╲╱   │   ╲╱   │   ╲╱   │
     │ ╱    │        │        │        │
2.0  ├╱─────┼────────┼────────┼────────┼─────
     │      │        │        │        │
1.5  ┤      ├────────┤        ├────────┤
     │      │30fr    │30fr    │30fr    │
1.0  ┤  ┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬
     │  │││││││││(light mutation, reuse)
0.5  ┤  ┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴┴
     └─────────────────────────────────────
       0  30  60  90  120 150 180 210 240
       Time (frames at 60 FPS)

Frame Groups:
[Frames 0-29]:     Gen 1 evolution (best reaches 1.5)
[Frames 30-59]:    Light mutation only (1.5 ± 0.1)
                   Occasional dips (enemy state changed)
[Frames 60-89]:    Gen 2 re-evolution (best reaches 2.8) ← Adapted to enemy
[Frames 90-119]:   Light mutation (2.8 ± 0.2)
[Frames 120-149]:  Gen 3 re-evolution (best reaches 3.2)
...and so on

Key Observations:
✓ Each evolution spike: +0.8 to +1.3 fitness improvement
✓ Between evolutions: fitness stable (mutation very light)
✓ Over time: baseline rises (learned better overall strategy)
✗ Dips at mutation boundaries: trying new things, average deteriorates
✗ Enemy adaptation: enemy strategy changes → fitness dips (Gen 2 starts lower than Gen 1 ends)
```

#### Population Diversity vs. Convergence Trade-off

Population health illustrated across generations:

```
Weight Distribution (single action: Accelerate 0.1f):

Generation 0 (Random Initialization):
Range: [-1.5, 2.5] (wide, all over the place)
Distribution:
-1.5 ┤ ██
-0.5 ┤ ████
 0.5 ┤ ██████
 1.5 ┤ ███████
 2.5 ┤ ██
Population: Diverse but unfocused (many poor solutions)

Generation 3 (Early Convergence):
Range: [0.5, 2.0] (converging toward good region)
Distribution:
 0.5 ┤ ██
 1.0 ┤ ████████
 1.5 ┤ ████████████    ← Most genomes cluster here
 2.0 ┤ ███
Population: Diversity declining (better solutions dominating)

Generation 6 (Late Convergence):
Range: [1.8, 2.1] (narrow, nearly converged)
Distribution:
 1.8 ┤ █
 1.9 ┤ ███
 2.0 ┤ ████████████████ ← Nearly all genomes at 2.0
 2.1 ┤ ██
Population: Low diversity (risk of stagnation, unlikely to improve further)

Trade-offs:
Gen 0: High exploration, low fitness (average 0.5)
Gen 3: Balanced exploration/exploitation, rising fitness (average 1.5)
Gen 6: Low exploration, high fitness but stuck (average 2.0, best also 2.0)
       
If mutation rate too low: reaches Gen 6 fast (convergence)
If mutation rate too high: stays like Gen 0 (never converges to best)
```

---

### Method: OnBotCollision & OnBattleStateChanged

```csharp
public override void OnBotCollision(BounceEvent bounceEvent)
{
    ClearCommands();
}

public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
}
```

**Purpose**: Lifecycle callbacks (collision handling, battle state transitions).

**Current**: Collisions clear commands (minimal handling). No persistent learning between battles.

---

## Improvement

### Potential Improvements

#### Improvement 1: Persistent Evolution Across Frames (Genetic Memory)

**Current Issue**: GA resets population every frame. Discovers solutions in 7 generations (280 evals), but discards best genome at frame boundary. No long-term learning or memory of past strategies.

**Solution**:
```csharp
public class PersistentGA_Bot : AIBot_EA_GA
{
    private AIBot_GA_Genome persistentBrain;
    private int frameCount = 0;
    private const int CHECKPOINT_INTERVAL = 30;  // Every 0.5 seconds at 60 FPS

    public override void OnBotUpdate()
    {
        // Reuse brain from last frame, apply small mutations for exploration
        if (frameCount == 0)
            persistentBrain = Run();
        else
            persistentBrain.Mutate(config.MutationRate * 0.1f);  // Light mutation

        // Every 30 frames, re-run evolution to refresh best solution
        if (frameCount % CHECKPOINT_INTERVAL == 0)
            persistentBrain = Run();

        List<ISumoAction> actions = persistentBrain.GetBestAction(config.ActionsPerInterval);
        actions.ForEach(action => Enqueue(action));

        Submit();
        frameCount++;
    }
}
```

**Benefits**:
- Reuses proven strategy from previous frame (coherence)
- Occasionally re-evolves to adapt to new game state
- Reduces computation: only ~10% full evolution at checkpoint frames
- Creates strategic memory and adaptation

---

#### Improvement 2: Parallel Population Evaluation using Thread Pool

**Current Issue**: Sequentially evaluates 40 genomes per generation. Each evaluation involves simulation (expensive). With 7 generations, 280 serial evals = slow frame time.

**Solution**:
```csharp
using System.Threading.Tasks;

public AIBot_GA_Genome Run_Parallel()
{
    for (int i = 0; i < config.PopulationSize; i++)
    {
        population.Add(new AIBot_GA_Genome());
    }

    for (int gen = 0; gen < config.GenerationCount; gen++)
    {
        // Parallel evaluation
        Parallel.ForEach(population, genome =>
        {
            Evaluate(genome);  // Thread-safe: each genome = independent evaluation
        });

        population.Sort((a, b) => b.fitness.CompareTo(a.fitness));

        List<AIBot_GA_Genome> nextGen = new();
        for (int i = 0; i < config.PopulationSize / 2; i++)
        {
            nextGen.Add(population[i].Clone());
            var child = AIBot_GA_Genome.Crossover(
                population[i],
                population[Random.Range(0, config.PopulationSize / 2)]);
            child.Mutate(config.MutationRate);
            nextGen.Add(child);
        }

        population = nextGen;
    }

    return population[0];
}
```

**Benefits**:
- 4-8x speedup on multi-core CPUs (4-8 parallel evals vs. serial)
- Frame time reduced from 16ms to 2-4ms (example)
- Evaluate is thread-safe (each genome independent, no shared state)
- Better CPU utilization

---

#### Improvement 3: Action Normalization & Weight Constraints

**Current Issue**: Weights unbounded (can be -1000 to +1000). Large weights dominate arbitrarily. No feedback mechanism to keep weights within useful range.

**Solution**:
```csharp
public class ConstrainedGA_Genome : AIBot_GA_Genome
{
    private const float WEIGHT_MIN = -2.0f;
    private const float WEIGHT_MAX = 2.0f;

    public void Mutate(float rate)
    {
        for (int i = 0; i < weights.Length; i++)
        {
            weights[i] += Random.Range(-rate, rate);
            // Clamp to meaningful range
            weights[i] = Mathf.Clamp(weights[i], WEIGHT_MIN, WEIGHT_MAX);
        }
    }

    public List<ISumoAction> GetBestAction(int amount = 1)
    {
        // Normalize weights so selection is based on relative ranking, not absolute value
        float sum = weights.Sum(w => Mathf.Max(0, w));
        if (sum == 0) sum = 1;  // Avoid division by zero

        List<(int index, float normalized)> normalized = Enumerable.Range(0, weights.Length)
            .Select(i => (i, Mathf.Max(0, weights[i]) / sum))
            .OrderByDescending(x => x.normalized)
            .ToList();

        return normalized
            .Take(amount)
            .Select(x => AIBot_EA_GA.PossibleActions[x.index])
            .ToList();
    }
}
```

**Benefits**:
- Weights stay in [-2, +2] range (interpretable)
- Normalization ensures relative weight strength matters, not absolute
- Prevents single dominating weight from obscuring others
- Faster convergence (smaller search space)

---

### Do's & Don'ts

#### Do's

> [!NOTE]
> **1. Always validate simulation results against hard constraints**  
> Fitness function must include checks for invalid outcomes (falling off arena, impossible action sequences). Without validation, GA evolves toward broken strategies.
>
> ```csharp
> // BAD: No validation
> float Evaluate(AIBot_GA_Genome genome) {
>     var actions = genome.GetBestAction(config.ActionsPerInterval);
>     foreach (var action in actions) {
>         var (pos, rot) = api.Simulate(new() { action });
>         // ... calculate fitness ...
>     }
> }
> // GA might discover actions that push bot off arena
> 
> // GOOD: Hard constraints + soft fitness
> float Evaluate(AIBot_GA_Genome genome) {
>     var actions = genome.GetBestAction(config.ActionsPerInterval);
>     foreach (var action in actions) {
>         var (pos, rot) = api.Simulate(new() { action });
>         
>         // HARD: Don't allow falling
>         if (Distance(ArenaCenter, pos) > ArenaRadius)
>             return -999f;  // Immediate disqualification
>         
>         // SOFT: Reward good outcomes
>         fitness += angleScore + distScore;
>     }
>     return fitness;
> }
> ```
> 
> **2. Pre-define action pool carefully to avoid bloat and redundancy**  
> Too many actions = huge genome size = slow evolution. Choose actions that meaningfully differ in outcome.
>
> ```csharp
> // BAD: Too many turn durations
> PossibleActions = {
>     TurnLeft(0.05f), TurnLeft(0.1f), TurnLeft(0.15f), TurnLeft(0.2f), ...
>     TurnRight(0.05f), TurnRight(0.1f), ...
>     // Total 40+ actions (40+ genome weights)
> }
> // Genome huge, evolution slow, minor differences in duration not meaningful
> 
> // GOOD: Sparse meaningful action set
> PossibleActions = {
>     TurnLeft(0.1f), TurnLeft(0.3f),    // Quick vs. sustained left
>     TurnRight(0.1f), TurnRight(0.3f),  // Quick vs. sustained right
>     Accelerate(0.1f), Accelerate(0.3f), // Light vs. heavy acceleration
>     DashAction, SkillAction            // Special abilities
> }
> // 9 genome weights, fast evolution, clear action differentiation
> ```
> 
> **3. Use fitness component decomposition to guide evolution toward balanced strategies**  
> Single combined fitness can hide conflicting objectives. Break into components so GA balances them explicitly.
>
> ```csharp
> // BAD: Monolithic fitness
> fitness = angleScore + distScore + bonuses;
> // GA might overfit to one component (e.g., maximize distance, ignore angle)
> 
> // GOOD: Weighted components
> float angleFit = angleScore;      // 0-1
> float distFit = distScore;        // 0-1
> float bonusFit = actionBonuses;   // 0-4
> float constrained = EnsureNotFalling();  // -999 or 1.0
> 
> fitness = (angleFit * 1.0f) + (distFit * 1.0f) + (bonusFit * 0.5f);
> // Angle and distance equally weighted (both important)
> // Bonuses weighted lower (secondary incentive)
> // Hard constraint always enforced
> ```

#### Don'ts

> [!CAUTION]
> **1. Don't run full GA evolution every single frame in production**  
> 280+ evaluations per frame = 16,800 evals/sec at 60 FPS. This is computationally expensive and unnecessary. Solutions don't change drastically frame-to-frame.
>
> ```csharp
> // BAD: Full evolution every frame (slow)
> public override void OnBotUpdate() {
>     brain = Run();  // 40 genomes × 7 gen × simulation = heavy
>     Enqueue(brain.GetBestAction());
>     Submit();
> }
> 
> // GOOD: Evolve every Nth frame, reuse between evolution frames
> private int frameCounter = 0;
> private AIBot_GA_Genome brain;
> 
> public override void OnBotUpdate() {
>     if (frameCounter % 30 == 0)  // Evolve every 0.5 sec at 60 FPS
>         brain = Run();
>     else
>         brain.Mutate(0.1f);  // Light exploration between evolutions
>     
>     Enqueue(brain.GetBestAction());
>     Submit();
>     frameCounter++;
> }
> ```
> 
> **2. Don't use unbounded fitness components without normalization**  
> Unbounded scores (angle -1 to +1, distance 0-1, bonuses +2 each) can create wildly different fitness scales. One dominant component drowns out others.
>
> ```csharp
> // BAD: Wildly different scales
> fitness = angleScore (-1 to 1)
>         + distScore (0 to 1)
>         + skillBonus (+2 if yes)
>         + dashBonus (+2 if yes);
> // Range: -1 to 6 (skill/dash dominate if triggered)
> 
> // GOOD: Normalized components
> fitness = (angleScore + 1) / 2         // Normalize [-1,1] to [0,1]
>         + distScore                    // Already [0,1]
>         + (skillBonus ? 0.5f : 0)      // Rescale bonus to [0, 0.5]
>         + (dashBonus ? 0.5f : 0);      // Total: [0, 3]
> // All ranges visible, no dominance
> ```
> 
> **3. Don't forget mutation rate must decay or be adaptive (avoid premature convergence)**  
> Fixed high mutation rate means GA never converges. Fixed low mutation rate = premature convergence to local optimum. Solution: reduce mutation as fitness improves.
>
> ```csharp
> // BAD: Fixed mutation rate
> child.Mutate(config.MutationRate);  // Always 0.5
> // Early: good for exploration
> // Late: prevents reaching optima (neighbors always perturbed)
> 
> // GOOD: Adaptive mutation decay
> float adaptiveMutationRate = config.MutationRate * (1.0f - (gen / GenerationCount));
> // Gen 0: 0.5 (full exploration)
> // Gen 3: 0.25 (moderate)
> // Gen 6: 0.167 (light refinement)
> child.Mutate(adaptiveMutationRate);
> 
> // OR: Mutation based on fitness improvement
> float fitnessGap = (bestFitness - averageFitness) / bestFitness;
> float adaptiveMutationRate = config.MutationRate * (1.0f - fitnessGap);
> // If population converging: reduce mutation
> // If population diverse: maintain mutation
> ```

---

## Summary

**AIBot_EA_GA** demonstrates **genetic algorithm optimization** using:

- ✅ Population-based search (40 candidate genomes evolving)
- ✅ Fitness evaluation via simulation (predict action outcomes)
- ✅ Selection pressure (top 50% survival)
- ✅ Genetic operators (clone, crossover, mutate)
- ✅ Black-box optimization (no hand-crafted rules)
- ✅ Multi-objective fitness (angle + distance + bonuses)

**Strengths**:
- Discovers non-obvious action combinations through simulation
- Adapts to game state changes (re-evaluates each frame)
- Flexible action pool (easy to add new actions)
- No domain knowledge required (learned from scratch)
- Graceful handling of conflicting objectives

**Limitations**:
- Computationally expensive (280+ evals per frame)
- Slow convergence (7 generations might not be enough)
- Memory-less (forgets best strategies between frames)
- No temporal reasoning (evaluates actions independently)
- Large action pools = exponentially slower evolution