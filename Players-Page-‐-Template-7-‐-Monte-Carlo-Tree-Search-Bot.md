# AIBot_EA_MCTS

> [!NOTE] 
> This doc is an explanation of `AIBot_EA_MCTS`.

## Overview

### Algorithm & Approach

**AIBot_EA_MCTS** is an advanced bot architecture that uses **Monte Carlo Tree Search (MCTS)** to discover optimal action sequences through recursive simulation and statistical learning. Instead of evaluating all possible futures (infeasible) or hand-crafted heuristics, MCTS intelligently samples promising action sequences, building an incremental game tree and balancing **exploration** (trying new action combinations) with **exploitation** (refining high-reward sequences).

#### Core Algorithm: Monte Carlo Tree Search Pipeline

The MCTS algorithm operates as an iterative tree-building process each decision frame:

```
Frame N: MONTE CARLO TREE SEARCH EXECUTION
  │
  Phase 1: TREE INITIALIZATION (once per reset interval)
  ├─ Create root node with all 8 possible actions
  ├─ Initialize child nodes for each action (one action per child)
  └─ If previous good/bad actions known:
     ├─ Set goodAction child: visits=1, reward=+1 (bias toward success)
     └─ Set badAction child: visits=1, reward=-1 (bias away from failure)
  
  Phase 2: ITERATIVE SEARCH (100 iterations per frame)
  │
  For i = 1 to 100:
  │
  ├─ Step 1: SELECTION (traverse tree via UCB formula)
  │  ├─ Start at root
  │  ├─ For each node, calculate UCB score:
  │  │   UCB = (totalReward / visits) + C × √(ln(parent.visits) / visits)
  │  │   ├─ Exploitation term: (totalReward / visits)
  │  │   └─ Exploration term: C × √(ln(parent.visits) / visits)
  │  ├─ Select child with highest UCB
  │  └─ Recursively descend until reaching leaf node
  │
  ├─ Step 2: EXPANSION (create new node for unexplored action sequence)
  │  ├─ From selected leaf, find all unexplored actions
  │  ├─ Randomly pick one unexplored action
  │  ├─ Create new child node: ID = "parent_ID:new_action"
  │  └─ Add new node to tree
  │
  ├─ Step 3: SIMULATION (evaluate node quality via rollout)
  │  ├─ For each action in node's sequence:
  │  │  ├─ Simulate: api.Simulate({action})
  │  │  ├─ Get predicted position/rotation
  │  │  ├─ Calculate scores:
  │  │  │  ├─ angleScore: alignment to enemy [−1, 1]
  │  │  │  ├─ distScore: 1 − normalized_distance [0, 1]
  │  │  │  └─ bonusOrPenalty: skill/dash/turn heuristics [−100, +10]
  │  │  └─ Accumulate total reward
  │  └─ Return (normalized_angle, normalized_dist, normalized_bonus)
  │
  └─ Step 4: BACKPROPAGATION (propagate results up tree)
     ├─ Increment visits++ on expanded node
     ├─ Add reward to node's totalReward
     ├─ Recursively backpropagate to parent
     └─ Root now contains aggregate statistics
  
  Phase 3: ACTION SELECTION (best child extraction)
  └─ root.GetBestChild():
     ├─ Recursively find highest exploitation score
     │  exploitation = totalReward / visits
     ├─ Descend tree to deepest best-reward node
     └─ Return action sequence (all actions from root to selected node)
  
  Phase 4: EXECUTION
  └─ Enqueue best action sequence, Submit()
```

#### Core Concept

Monte Carlo Tree Search enables **smart lookahead** through efficient tree sampling:

1. **Selection**: Navigate tree via UCB formula (balance exploitation/exploration)
2. **Expansion**: Try new action combinations incrementally
3. **Simulation**: Use fast rollout to estimate node quality
4. **Backpropagation**: Propagate results up tree for learning
5. **Iteration**: Repeat 100 times per frame to grow tree incrementally

**UCB Formula** (Upper Confidence Bound):

$$\text{UCB}_i = \frac{Q_i}{N_i} + C \sqrt{\frac{\ln(N_{\text{parent}})}{N_i}}$$

where:
- $Q_i$ = total reward accumulated at node $i$
- $N_i$ = visit count at node $i$
- $C$ = exploration constant (1.41, tunable)
- $N_{\text{parent}}$ = visit count at parent node

**Key Advantage**: MCTS discovers **deep action sequences** (multiple steps ahead) by intelligently focusing computation on promising branches. Unlike GA (random sampling) or utility (heuristic scoring), MCTS builds a **learned tree** that grows smarter with each iteration.

#### Related Classes & Systems

| Class/System | Purpose |
|---|---|
| `AIBot_EA_MCTS` | Main bot class: initializes, runs MCTS loop each frame, executes best sequence |
| `AI_MCTS_Config` | Configuration: iteration count, UCB constant, reset interval, score threshold |
| `EA_MCTS_Node` | Tree node: action sequence, visit count, reward, children, selection/expansion/simulation |
| `Tree Structure` | Incrementally built game tree (root → children → grandchildren...) |
| `Selection (UCB)` | Chooses which child to explore based on exploitation/exploration balance |
| `Expansion` | Creates new child for unexplored action at selected node |
| `Simulation (Rollout)` | Evaluates node via fast forward simulation + heuristic scoring |
| `Backpropagation` | Updates visit counts and rewards up the tree |
| `8 Possible Actions` | TurnLeft(0.1/0.3), TurnRight(0.1/0.3), Accelerate(0.1/0.3), Dash, Skill |

---

## Code Explanations

### Class: AI_MCTS_Config

```csharp
[Serializable]
public class AI_MCTS_Config
{
    public int ResetIterationAt = 2;
    public float Iterations = 100;
    public float UCBConstant = 1.41f;
    public float ScoreLimit = -300;
    public string Name = "Bot_MCTS";
    public SkillType DefaultSkillType = SkillType.Boost;
}
```

**Purpose**: Encapsulates all MCTS hyperparameters.

**Parameters**:

- **`ResetIterationAt`** (default 2): Reset tree every N frames
  - Lower = more frequent resets, adapts faster to new game state
  - Higher = preserve tree longer, accumulate more statistics
  - Sweet spot: 1-5 frames (reset every 16-83ms at 60 FPS)

- **`Iterations`** (default 100): Number of MCTS iterations per frame
  - More iterations = deeper tree, better decisions, higher CPU cost
  - 100 iterations = ~100 new nodes/simulations per decision
  - Practical range: 50-500 depending on simulation cost

- **`UCBConstant`** (default 1.41): Exploration parameter in UCB formula
  - Higher = more exploration (try diverse branches)
  - Lower = more exploitation (refine best-known sequences)
  - 1.41 ≈ √2 (common heuristic, theoretically optimal)

- **`ScoreLimit`** (default -300): Minimum acceptable cumulative reward
  - If best child's totalReward < ScoreLimit, reinit tree
  - Safety mechanism: detects when tree is stuck in poor region
  - -300 is very conservative (almost never triggers unless tree is bad)

- **`Name`** and **`DefaultSkillType`**: Bot identification and skill default

---

### Class Declaration & Properties

```csharp
public class AIBot_EA_MCTS : Bot
{
    public AI_MCTS_Config config = new();
    public override string ID => config.Name;
    public override SkillType DefaultSkillType => config.DefaultSkillType;

    private EA_MCTS_Node root;
    private List<ISumoAction> lastActionsFromEnemy;
    private List<ISumoAction> lastActionsToEnemy;
    public Dictionary<string, EA_MCTS_Node> AllNodes = new();
    public static List<ISumoAction> PossibleActions = new() {
        new TurnAction(InputType.Script, ActionType.TurnLeft, 0.1f),
        new TurnAction(InputType.Script, ActionType.TurnRight, 0.1f),
        new TurnAction(InputType.Script, ActionType.TurnLeft, 0.3f),
        new TurnAction(InputType.Script, ActionType.TurnRight, 0.3f),
        new AccelerateAction(InputType.Script, 0.1f),
        new AccelerateAction(InputType.Script, 0.3f),
        new DashAction(InputType.Script),
        new SkillAction(InputType.Script),
    };
    private BattleState currState;
    private PlayerSide side;
    private int elapsedInterval = 0;
```

**Explanation:**

- **`root`**: Root node of current MCTS tree (holds all 8 action children)
- **`lastActionsFromEnemy`**: Actions enemy took previously (used to initialize bias: penalize with -1)
- **`lastActionsToEnemy`**: Actions that worked well previously (used to initialize bias: reward with +1)
- **`AllNodes`**: Dictionary mapping "ParentID:ActionName" → node (fast lookup during expansion)
- **`PossibleActions`** (static): Fixed set of 8 actions (smaller than GA's 9; no Skill distinction)
- **`currState`**: Current battle state (used to detect boundary conditions, reset on countdown)
- **`elapsedInterval`**: Frame counter for scheduling tree resets

---

### Method: OnBotInit

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;
    InitNode();
}
```

**Purpose**: Cache API and initialize empty MCTS tree.

**Note**: Unlike GA, MCTS initialization is lightweight (just create root + 8 children). Tree grows during iterations.

---

### Method: OnBotUpdate (Main Execution)

```csharp
public override void OnBotUpdate()
{
    elapsedInterval += 1;

    if (elapsedInterval >= config.ResetIterationAt)
    {
        elapsedInterval = 0;
        InitNode();
    }
    Decide();

    Submit();
}
```

**Purpose**: Manage tree lifecycle and execute MCTS decision loop.

**Flow**:

1. **Increment frame counter**: Track time since last tree reset
2. **Reset if needed**: Every N frames, discard old tree and build new one
3. **Run MCTS**: Execute 100 iterations of selection/expansion/simulation/backprop
4. **Execute best sequence**: Queue actions and submit

**Rationale**: Tree reset interval allows MCTS to adapt to changing game state while preserving learned statistics for ~2-5 frames.

---

### Method: Decide (Main MCTS Loop)

```csharp
EA_MCTS_Node Decide()
{
    // Run MCTS iterations
    for (int i = 0; i < config.Iterations; i++)
    {
        EA_MCTS_Node selected = root.Select(config);
        var expanded = selected.Expand(AllNodes);
        if (expanded != null)
        {
            var result = expanded.Simulate(api, config);
            expanded.Backpropagate(result);
        }
    }

    // Extract best action sequence
    EA_MCTS_Node bestChild = root.GetBestChild();
    if (bestChild == null)
        return null;

    // Safety check: if tree converged to bad solution, reinit
    if (bestChild.totalReward <= config.ScoreLimit)
    {
        Logger.Info($"[AIBot_EA_MCTS] LowestScoreToReInit reached {bestChild.totalReward}");
        InitNode();
        return null;
    }

    lastActionsToEnemy = bestChild.actions;

    foreach (var act in bestChild.actions)
    {
        Enqueue(act);
    }
    return bestChild;
}
```

**Purpose**: Execute complete MCTS pipeline and select best action.

**Step-by-Step**:

1. **MCTS Loop** (100 iterations):
   - **Select**: Choose node via UCB (exploitation/exploration balance)
   - **Expand**: Create new child for unexplored action
   - **Simulate**: Evaluate new node via fast rollout
   - **Backprop**: Update node and ancestors with rewards

2. **Best Child Selection**:
   - Call `root.GetBestChild()` to recursively find deepest best-reward node
   - This descends the tree to find the best discovered action sequence

3. **Safety Check**:
   - If best node's totalReward < -300, tree is stuck → reinit
   - Prevents persisting with clearly bad strategies

4. **Execution**:
   - Queue all actions in best sequence
   - Store sequence as goodAction for next tree (for bias initialization)

---

### Method: OnBattleStateChanged & OnBotCollision

```csharp
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    currState = state;

    if (currState == BattleState.Battle_Countdown)
    {
        lastActionsFromEnemy = null;
        lastActionsToEnemy = null;
        InitNode();
    }
}

public override void OnBotCollision(BounceEvent bounceEvent)
{
    if (side == bounceEvent.Actor)
        lastActionsFromEnemy = null;
    else
        lastActionsToEnemy = null;
    ClearCommands();
    InitNode();
}
```

**Purpose**: Lifecycle management and tree reset on state changes.

**Behavior**:
- **Battle starts**: Clear history, init fresh tree
- **Collision occurs**: If collision was bot's own action, mark those actions as bad (nullify); if enemy's action, similarly penalize
- Clear commands and reinit tree to avoid stale action sequences

---

### Class: EA_MCTS_Node (Tree Node)

```csharp
public class EA_MCTS_Node
{
    public string ID;
    public EA_MCTS_Node parent;
    public List<EA_MCTS_Node> children = new();
    public int visits = 0;
    public float totalReward = 0f;
    public List<ISumoAction> actions = new();
    public List<ISumoAction> badAction;
    public List<ISumoAction> goodAction;
    public PlayerSide Side;

    public EA_MCTS_Node(EA_MCTS_Node parent, List<ISumoAction> actions, 
        List<ISumoAction> goodAction = null, List<ISumoAction> badAction = null)
    {
        this.parent = parent;
        this.actions = actions;
        this.badAction = badAction;
        this.goodAction = goodAction;
    }
```

**Purpose**: Represents a node in the MCTS tree.

**Node Structure**:
- **`ID`**: Unique identifier ("Root" or "ParentID:ActionName")
- **`parent`**: Reference to parent node (for backpropagation)
- **`children`**: List of child nodes (one per unexplored action)
- **`visits`**: How many times this node was selected/simulated
- **`totalReward`**: Accumulated reward from all simulations
- **`actions`**: Sequence of actions from root to this node
  - Root has all 8 actions, child has [action_1], grandchild has [action_1, action_2], etc.

**Node Purpose Evolution**:
- Root: Holds all 8 possible first actions as children
- Children of root: Represent single-action branches
- Grandchildren: Represent two-action sequences
- And so on recursively

---

#### Method: Init (Initialize Root's Children)

```csharp
public void Init(Dictionary<string, EA_MCTS_Node> AllNodes)
{
    children.Clear();
    totalReward = 0f;
    visits = 0;
    
    foreach (var action in actions)
    {
        EA_MCTS_Node newNode = new(this, new List<ISumoAction>() { action });
        newNode.ID = action.FullName;
        
        // Bias toward good actions from previous frame
        if (goodAction != null && goodAction.Count > 0)
        {
            newNode.totalReward = 1;
            newNode.visits = 1;
        }
        
        // Bias away from bad actions (enemy's attack)
        if (badAction != null && badAction.Count > 0)
        {
            newNode.totalReward = -1;
            newNode.visits = 1;
        }
        
        children.Add(newNode);
        AllNodes.Add(action.FullName, newNode);
    }
}
```

**Purpose**: Create initial 8 child nodes for root, with optional bias from previous frame.

**Bias Initialization**:
- If `goodAction` exists: child matching that action gets +1 reward, +1 visit
  - UCB formula will favor this action (higher exploitation score)
- If `badAction` exists: child matching that action gets -1 reward, +1 visit
  - UCB formula will avoid this action (lower exploitation score)

This is **meta-learning**: the tree "remembers" strategies that worked/failed last frame.

---

#### Method: Select (UCB-Based Traversal)

```csharp
public EA_MCTS_Node Select(AI_MCTS_Config config)
{
    if (children.Count == 0) return this;
    float C = config.UCBConstant;

    return children.OrderByDescending(child =>
    {
        if (child.visits == 0) return double.MaxValue;
        float exploitation = child.totalReward / child.visits;
        double exploration = C * Math.Sqrt(Math.Log(visits + 1) / child.visits);
        return exploitation + exploration;
    }).FirstOrDefault();
}
```

**Purpose**: Select best child via UCB formula (balance exploitation and exploration).

**UCB Calculation**:

$$\text{UCB} = \frac{\text{totalReward}}{\text{visits}} + C \sqrt{\frac{\ln(\text{parent.visits} + 1)}{\text{visits}}}$$

- **First term** (exploitation): Average reward per visit (higher = better)
- **Second term** (exploration): Uncertainty bonus (lower visits = higher bonus)
- **C constant** (1.41): Controls exploration intensity

**Example**:
```
Child A: totalReward=10, visits=5, parent.visits=10
  Exploitation = 10/5 = 2.0
  Exploration = 1.41 * sqrt(ln(11) / 5) = 1.41 * sqrt(2.398/5) ≈ 1.41 * 0.69 ≈ 0.97
  UCB = 2.0 + 0.97 = 2.97

Child B: totalReward=5, visits=1, parent.visits=10
  Exploitation = 5/1 = 5.0
  Exploration = 1.41 * sqrt(ln(11) / 1) = 1.41 * sqrt(2.398) ≈ 1.41 * 1.55 ≈ 2.19
  UCB = 5.0 + 2.19 = 7.19  ← Selected (high exploration bonus for unvisited)

Child C: totalReward=0, visits=0
  UCB = double.MaxValue (unvisited nodes always tried first)
```

**Note**: This is a **recursive selection** - if selected node has children, call Select() recursively to traverse deeper into tree.

---

#### Method: Expand (Add New Node)

```csharp
public EA_MCTS_Node Expand(Dictionary<string, EA_MCTS_Node> AllNodes)
{
    var unexploredActs = AIBot_EA_MCTS.PossibleActions.Where(x =>
    {
        var newActNames = $"{ID}:{x.FullName}";
        if (!AllNodes.ContainsKey(newActNames))
        {
            return true;
        }
        return false;
    }).ToList();

    if (unexploredActs.Count() == 0)
        return null;

    System.Random random = new();
    var randomAction = unexploredActs[random.Next(unexploredActs.Count())];
    string newActNames = $"{ID}:{randomAction.FullName}";

    var newActs = new List<ISumoAction>(actions) { randomAction };

    EA_MCTS_Node newNode = new(this, newActs)
    {
        ID = newActNames
    };
    children.Add(newNode);
    AllNodes.Add(newActNames, newNode);
    return newNode;
}
```

**Purpose**: Create a new child node for an unexplored action.

**Process**:

1. **Find unexplored actions**: Check which of 8 possible actions aren't children yet
   - Lookup format: "ParentID:ActionName" in AllNodes dictionary
2. **Random selection**: Pick one unexplored action at random
3. **Create node**:
   - ID = "ParentID:ActionName" (e.g., "Root:TurnLeft0.1" or "Root:AccelPlanButton0.1:Dash")
   - actions = parent's actions + new action (builds sequence)
4. **Add to tree**: Insert into children list and global AllNodes dictionary

**Key Insight**: Actions accumulate incrementally. A grandchild might have `[Accelerate, Dash]`, great-grandchild might have `[Accelerate, Dash, TurnLeft]`, etc.

---

#### Method: Simulate (Rollout & Evaluation)

```csharp
public (float, float, float) Simulate(SumoAPI api, AI_MCTS_Config config)
{
    float bonusOrPenalty = 0;
    float angleScore = 0;
    float distScore = 0;

    foreach (var action in actions)
    {
        Vector2 predPos;
        float predRot;
        (predPos, predRot) = api.Simulate(new() { action });

        float preAngleScore = api.Angle(oriPos: predPos, oriRot: predRot, normalized: true);
        float preDistScore = 1 - api.DistanceNormalized(oriPos: predPos);

        angleScore += preAngleScore;
        distScore += preDistScore;

        // Skill bonus rewards if available
        if (action.Type == ActionType.SkillStone || action.Type == ActionType.SkillBoost)
        {
            if (api.CanExecute(action))
                bonusOrPenalty += 10f;
            else
                bonusOrPenalty -= 0.1f;
        }
        
        // Dash bonus
        else if (action.Type == ActionType.Dash)
        {
            if (!api.CanExecute(action))
                bonusOrPenalty -= 0.1f;
        }

        // Turn penalty if worse alignment
        if (action is TurnAction)
        {
            if (api.Angle(normalized: true) > preAngleScore)
                bonusOrPenalty -= 5f;  // Turn made alignment worse
        }
        
        // Accelerate bonus if well-aligned
        if (action is AccelerateAction)
        {
            if (preAngleScore > 0.85f)
                bonusOrPenalty += 3f;
        }
        
        // Dash bonus if perfect alignment
        else if (action is DashAction && !api.MyRobot.IsDashOnCooldown)
        {
            if (preAngleScore > 0.95f)
                bonusOrPenalty += 5f;
        }

        // Arena boundary safety
        Vector2 distanceFromArena = api.Distance(targetPos: api.BattleInfo.ArenaPosition, oriPos: predPos);
        if (distanceFromArena.magnitude >= api.BattleInfo.ArenaRadius)
        {
            bonusOrPenalty -= 100f;  // Falling off is catastrophic
        }
    }

    // Normalize scores (average across action sequence)
    float normAngleScore = angleScore / actions.Count();
    float normDistScore = distScore / actions.Count();
    float normBonusOrPenalty = bonusOrPenalty / actions.Count();

    return (normAngleScore, normDistScore, normBonusOrPenalty);
}
```

**Purpose**: Evaluate node quality by simulating action sequence and scoring result.

**Simulation Process**:

1. **For each action in sequence**:
   - Simulate final state: `api.Simulate({action})`
   - Get predicted position/rotation
   - Calculate scores:
     - angleScore: Alignment to enemy (cosine, [-1, 1])
     - distScore: Proximity (1 - normalized distance, [0, 1])
     - bonusOrPenalty: Heuristic incentives

2. **Heuristic Bonuses/Penalties**:
   - **Skill**: +10 if available, -0.1 if cooldown
   - **Dash**: -0.1 if cooldown, +5 if angle > 0.95
   - **Turn**: -5 if alignment worsens
   - **Accelerate**: +3 if angle > 0.85
   - **Arena boundary**: -100 if falls off (catastrophic)

3. **Normalization**: Average across action sequence length

**Scoring Philosophy**: Reward sequences that align well, approach enemy, and avoid catastrophic errors. Skill/dash bonuses encourage using special abilities responsibly.

---

#### Method: Backpropagate (Reward Propagation)

```csharp
public void Backpropagate((float, float, float) reward)
{
    visits++;
    totalReward += reward.Item1 + reward.Item2 + reward.Item3;
    angleScore += reward.Item1;
    distScore += reward.Item2;
    bonusOrPenalty += reward.Item3;
    parent?.Backpropagate(reward);
}
```

**Purpose**: Propagate simulation results up the tree, updating statistics.

**Process**:

1. **Update current node**:
   - Increment visits counter
   - Add reward components to totals

2. **Recursive propagation**: Call `parent.Backpropagate()` to update ancestor nodes

**Effect**: After 100 iterations, root and all explored lineages accumulate statistics aggregating hundreds of simulations.

---

#### Method: GetBestChild (Tree Traversal to Best Sequence)

```csharp
public EA_MCTS_Node GetBestChild(List<EA_MCTS_Node> nodes = null)
{
    if (children.Count == 0) return null;

    var highest = children.OrderByDescending(child =>
    {
        double exploitation = child.totalReward / (child.visits + double.Epsilon);
        return exploitation;
    }).FirstOrDefault();

    if (nodes == null)
    {
        nodes = new() { highest };
    }
    else
    {
        nodes.Add(highest);
    }

    // Recursively descend to deepest best child
    if (highest.children.Count == 0)
    {
        return nodes.OrderByDescending(child =>
        {
            double exploitation = child.totalReward / (child.visits + double.Epsilon);
            return exploitation;
        }).FirstOrDefault();
    }
    
    return highest.GetBestChild(nodes);
}
```

**Purpose**: Find the best discovered action sequence by descending the tree.

**Process**:

1. **At each level**: Find child with highest average reward (exploitation only, no exploration)
   - `exploitation = totalReward / visits`

2. **Recursively descend**: If best child has children, recurse to next level

3. **Terminal node**: When reaching a leaf (no children), return that deepest best node

4. **Return action sequence**: The selected node's `actions` field contains the full sequence (e.g., `[Accelerate, Dash]`)

---

## Tree Structure Visualization

### 1. Initial Tree (Frame 0, After Init)

```
Root (id="Root", visits=0, reward=0)
├─ TurnLeft0.1   (visits=0, reward=0)
├─ TurnRight0.1  (visits=0, reward=0)
├─ TurnLeft0.3   (visits=0, reward=0)
├─ TurnRight0.3  (visits=0, reward=0)
├─ Accelerate0.1 (visits=1★, reward=+1★)  ← goodAction bias
├─ Accelerate0.3 (visits=0, reward=0)
├─ Dash          (visits=1★, reward=-1★)  ← badAction bias
└─ Skill         (visits=0, reward=0)

★ = Biased from previous frame (if goodAction/badAction known)
```

**Interpretation**:
- All 8 actions initialized as direct children of root
- If Accelerate0.1 worked last frame, it starts with +1 visits and +1 reward
- If Dash failed last frame, it starts with +1 visits and -1 reward
- Other actions unvisited (visits=0)

---

### 4. Mature Tree After 100 Iterations (Complete Growth Example)

**After running full 100-iteration loop, tree reaches maturity**:

```
Root (visits=100, reward=42.7, avg=0.427)
│
├─ TurnLeft0.1 (v=2, r=-0.2, avg=-0.10)
│  └─ [no children explored - low UCB]
│
├─ TurnRight0.1 (v=4, r=1.1, avg=0.275)
│  ├─ TurnRight0.1:Skill (v=2, r=0.8)
│  └─ TurnRight0.1:Dash (v=1, r=0.3)
│
├─ TurnLeft0.3 (v=1, r=-0.5, avg=-0.50)
│  └─ [limited exploration - bad initial signal]
│
├─ TurnRight0.3 (v=3, r=0.4, avg=0.133)
│  └─ TurnRight0.3:Accelerate0.1 (v=1, r=0.2)
│
├─★ Accelerate0.1 (v=35, r=28.5, avg=0.814) ◄─ BEST FIRST ACTION
│  ├─ Accelerate0.1:TurnLeft0.1 (v=5, r=1.2, avg=0.24)
│  ├─ Accelerate0.1:TurnRight0.1 (v=8, r=4.3, avg=0.538)
│  │  ├─ Accelerate0.1:TurnRight0.1:Dash (v=3, r=2.1, avg=0.70)
│  │  │  └─▲ Accelerate0.1:TurnRight0.1:Dash:Skill (v=1, r=0.8)
│  │  └─ Accelerate0.1:TurnRight0.1:Accelerate0.3 (v=2, r=1.2, avg=0.60)
│  ├─★ Accelerate0.1:Dash (v=12, r=10.5, avg=0.875) ◄─ PROMISING
│  │  ├─ Accelerate0.1:Dash:Skill (v=4, r=3.2, avg=0.80)
│  │  │  └─ Accelerate0.1:Dash:Skill:TurnRight0.1 (v=1, r=0.5)
│  │  └─ Accelerate0.1:Dash:TurnRight0.3 (v=3, r=2.1, avg=0.70)
│  └─ Accelerate0.1:Accelerate0.3 (v=10, r=8.7, avg=0.87)
│     └─ Accelerate0.1:Accelerate0.3:Skill (v=3, r=2.5, avg=0.833)
│
├─ Accelerate0.3 (v=18, r=14.2, avg=0.789)
│  ├─ Accelerate0.3:Dash (v=8, r=6.5, avg=0.813)
│  │  └─ Accelerate0.3:Dash:Skill (v=2, r=1.6)
│  └─ Accelerate0.3:TurnRight0.1 (v=6, r=4.3, avg=0.717)
│     └─ Accelerate0.3:TurnRight0.1:Dash (v=2, r=1.5)
│
├─ Dash (v=25, r=-5.0, avg=-0.20) ◄─ BIASED NEGATIVE
│  ├─ Dash:TurnLeft0.1 (v=7, r=-1.2, avg=-0.171)
│  └─ Dash:Accelerate0.1 (v=9, r=2.1, avg=0.233) ◄─ Recovery sequence
│     ├─ Dash:Accelerate0.1:TurnRight0.1 (v=3, r=0.9)
│     └─ Dash:Accelerate0.1:Skill (v=2, r=0.8)
│
└─ Skill (v=12, r=3.8, avg=0.317)
   ├─ Skill:TurnRight0.1 (v=4, r=1.2, avg=0.30)
   ├─ Skill:Accelerate0.1 (v=5, r=2.1, avg=0.42)
   └─ Skill:Dash (v=2, r=0.5, avg=0.25)

Legend:
★ = Best path selected by GetBestChild()
▲ = Deepest expansion point
v = visits, r = totalReward, avg = exploitation score
```

**Key observations from mature tree**:

| Metric | Observations |
|---|---|
| **Best action** | Accelerate0.1 (35 visits, 0.814 avg) |
| **Best sequence** | Accelerate0.1 → Dash (0.875 avg) |
| **Deepest sequence** | Accelerate0.1:TurnRight0.1:Dash:Skill (4 actions) |
| **Worst action** | TurnLeft0.3 (only 1 visit, -0.5 avg) |
| **Recovery pattern** | Dash:Accelerate0.1 shows tree learning (Dash bad but Accel recovers it) |
| **Visit distribution** | Accelerate0.1: 35%, Accelerate0.3: 18%, Dash: 25%, Others: 22% |

---

### 5. Action Selection Walkthrough (GetBestChild Descent)

**User executes OnBotUpdate() → Decide() → Desceend tree to find best action sequence**:

#### Selection Traversal

```
PHASE: Action Selection (GetBestChild recursion)

Starting at Root:
──────────────────────────────────────────────
Root.GetBestChild() called:
  Children sorted by avg_reward:
  1. Accelerate0.1: 28.5/35 = 0.814 ✓ BEST
  2. Accelerate0.3: 14.2/18 = 0.789
  3. Skill:         3.8/12 = 0.317
  4. Dash:         -5.0/25 = -0.200
  5. [others]
  
  Selected: Accelerate0.1 (0.814 > all others)
  Recurse...

At Accelerate0.1 node:
──────────────────────────────────────────────
Accelerate0.1.GetBestChild() called:
  Children sorted by avg_reward:
  1. Dash:         10.5/12 = 0.875 ✓ BEST
  2. Accelerate0.3: 8.7/10 = 0.870
  3. TurnRight0.1:  4.3/8  = 0.538
  4. TurnLeft0.1:   1.2/5  = 0.240
  
  Selected: Dash (0.875 > 0.870 > others)
  Recurse...

At Accelerate0.1:Dash node:
──────────────────────────────────────────────
Dash.GetBestChild() called:
  Children sorted by avg_reward:
  1. Skill:        3.2/4 = 0.80 ✓ BEST
  2. TurnRight0.3: 2.1/3 = 0.70
  
  Selected: Skill (0.80 > 0.70)
  Recurse...

At Accelerate0.1:Dash:Skill node:
──────────────────────────────────────────────
Skill.GetBestChild() called:
  Children: Skill:TurnRight0.1 (only child)
  Selected: TurnRight0.1
  Recurse...

At Accelerate0.1:Dash:Skill:TurnRight0.1 node:
──────────────────────────────────────────────
TurnRight0.1.GetBestChild() called:
  children.Count == 0 → return self (terminal node)
  
FINAL SELECTED NODE: Accelerate0.1:Dash:Skill:TurnRight0.1
```

#### Result

```
Best discovered action sequence:
┌────────────────────────────────────────┐
│ ACTION 1: Accelerate0.1 (0.814 avg)   │
│ ACTION 2: Dash         (0.875 avg)    │
│ ACTION 3: Skill        (0.80 avg)     │
│ ACTION 4: TurnRight0.1 (0.50 avg)     │
└────────────────────────────────────────┘

Confidence: High (Accelerate0.1 visited 35 times, Dash visited 12 times within it)
Execution: bot.Enqueue(Accelerate0.1), bot.Enqueue(Dash), bot.Enqueue(Skill), bot.Enqueue(TurnRight0.1)
           bot.Submit()
```

---

### 6. Comparative Tree Scenarios

#### Scenario A: Offensive Opponent (Aggressive Damage)

```
Tree optimizes for Dash/Skill defensive actions:

Root (visits=100)
├─ Accelerate0.1 (v=12, r=8.2) ← Less prioritized
├─★ Dash (v=45, r=39.2, avg=0.87) ◄─ SURVIVAL-FIRST
│  ├─ Dash:Skill (v=20, r=18.1, avg=0.905)
│  │  ├─ Dash:Skill:Dash... (chained defense)
│  │  └─...
│  └─ Dash:AccelerateSafe (v=20, r=16.5)
│
└─ Skill (v=43, r=38.9, avg=0.904)
   ├─ Skill:Dash (v=30, r=27.5)
   └─ Skill:Accelerate0.1 (v=13, r=8.2)

Pattern: Tree learns defensive sequences (Dash→Skill→Dash)
Good sequence: [Dash, Skill, Dash] for damage avoidance
```

#### Scenario B: Passive Opponent (Low Activity)

```
Tree optimizes for Accelerate/Approach:

Root (visits=100)
├─★ Accelerate0.1 (v=55, r=48.7, avg=0.886) ◄─ AGGRESSION-FIRST
│  ├─ Accelerate0.1:Accelerate0.3 (v=30, r=26.1)
│  ├─ Accelerate0.1:Dash (v=15, r=12.3)
│  └─ Accelerate0.1:TurnRight (v=10, r=8.1)
│
├─ Accelerate0.3 (v=30, r=25.2)
├─ Dash (v=10, r=2.1) ← Less prioritized
└─ Skill (v=5, r=−1.2) ← Avoided (wasted cooldown)

Pattern: Tree learns offensive sequences (Accel→Accel→Dash→Hit)
Good sequence: [Accelerate0.1, Accelerate0.3, Dash] for approach
```

#### Scenario C: Balanced Opponent (Adapts to MCTS)

```
Tree multi-paths with high visit diversity:

Root (visits=100)
├─ Accelerate0.1 (v=25, r=20.8, avg=0.832)
│  ├─ Accelerate0.1:Dash (v=15, r=12.1) ← Frequent
│  └─ Accelerate0.1:Turn (v=10, r=8.7)
│
├─ Dash (v=25, r=19.4, avg=0.776)
│  ├─ Dash:Skill (v=15, r=13.2)
│  └─ Dash:Turn (v=10, r=6.2)
│
├─ Skill (v=25, r=19.8, avg=0.792)
│  ├─ Skill:Dash (v=12, r=9.8)
│  └─ Skill:Accel (v=13, r=10.0)
│
└─ Turn (v=25, r=−6.2, avg=−0.248)
   └─ [minimal exploration - bad]

Pattern: More balanced visit distribution (no single dominating path)
Indicates: Opponent adapts, so multiple strategies equally viable
```

---



**Goal**: Show exactly what happens in ONE iteration of the MCTS loop.

#### Step 1: Selection (Navigate via UCB)

**Current tree state**:
```
Root (visits=0, reward=0)
├─ TurnLeft0.1   │ UCB = 0/1      + 1.41*√(ln(1)/1) =  0 + 1.41*1.0 = 1.41
├─ Accelerate0.1 │ UCB = 1/1      + 1.41*√(ln(1)/1) =  1 + 1.41*0    = 1.00
│  (visits=1)    │  (avg_reward=1.0)
├─ Dash          │ UCB = -1/1     + 1.41*√(ln(1)/1) = -1 + 1.41*0    = -1.00
│  (visits=1)    │  (avg_reward=-1.0)
└─ Skill         │ UCB = 0/∞  + 1.41*√(ln(1)/0) = UNDEFINED (unvisited)
   (visits=0)    │  → Treat as double.MaxValue (highest priority!)
```

**Selection process**:
```
1. Start at Root
2. Evaluate all children's UCB scores (see above)
3. Select child with HIGHEST UCB:
   → Skill (unvisited, UCB = MaxValue) OR any unvisited (visits=0)
   → Priority: MaxValue > 1.41 > 1.00 > -1.00
   → Selection order: Skill > TurnLeft0.1 > TurnRight0.1 > others
   
Selected: Skill (assumes alphabetically first unvisited)
Traverse to: Root → Skill
```

**Tree after selection** (selected nodes marked ★):
```
Root (visits=0)
└─★ Skill (visits=0) ← SELECTED LEAF
```

---

#### Step 2: Expansion (Create New Child)

**Current node**: Skill (has 0 children)

**Unexplored actions from Skill**:
- All 8 possible actions can follow Skill
- Pick one randomly: Let's say **TurnRight0.1**

**Create new node**:
```csharp
newNode = new EA_MCTS_Node(
    parent: Skill,
    actions: [Skill, TurnRight0.1],
    id: "Skill:TurnRight0.1"
);
Skill.children.Add(newNode);
AllNodes["Skill:TurnRight0.1"] = newNode;
```

**Tree after expansion**:
```
Root (visits=0)
└─★ Skill (visits=0, children=1)
   └─▲ Skill:TurnRight0.1 (visits=0, rewards=0) ← EXPANDED
```

---

#### Step 3: Simulation (Evaluate via Rollout)

**Execute** `expanded.Simulate(api, config)`:

```
Action sequence: [Skill, TurnRight0.1]

For action "Skill":
  └─ api.Simulate({Skill})
     ├─ Predicted position: (2.5, 3.2)
     ├─ Predicted rotation: 45°
     ├─ angleScore = api.Angle(predPos, predRot) = 0.8 (good alignment)
     ├─ distScore = 1 - api.DistanceNormalized(predPos) = 0.6 (medium distance)
     ├─ bonusOrPenalty:
     │  ├─ Skill is available? YES → +10
     │  ├─ Not falling off arena? YES → 0
     │  └─ Total: +10
     └─ Running totals: angleScore=0.8, distScore=0.6, bonus=+10

For action "TurnRight0.1":
  └─ api.Simulate({TurnRight0.1})
     ├─ Predicted position: (2.6, 3.1)
     ├─ Predicted rotation: 44°
     ├─ angleScore = 0.75 (slightly worse after turn)
     ├─ distScore = 0.55
     ├─ bonusOrPenalty:
     │  ├─ Turn made alignment worse (0.75 < 0.8)? YES → -5
     │  ├─ Not falling off? YES → 0
     │  └─ Total: -5
     └─ Running totals: angleScore=1.55, distScore=1.15, bonus=+5

Normalize by sequence length (2 actions):
  ├─ normAngleScore   = 1.55 / 2 = 0.775
  ├─ normDistScore    = 1.15 / 2 = 0.575
  └─ normBonusOrPenalty = 5 / 2 = 2.5

Return (0.775, 0.575, 2.5)
Total simulated reward = 0.775 + 0.575 + 2.5 = 3.85
```

---

#### Step 4: Backpropagation (Propagate Up Tree)

**Execute** `expanded.Backpropagate((0.775, 0.575, 2.5))`:

```csharp
// Update expanded node
expanded.visits++          // 0 → 1
expanded.totalReward += 3.85  // 0 → 3.85
// Skill:TurnRight0.1 now: visits=1, reward=3.85, avg=3.85

// Recurse to parent
Skill.Backpropagate((0.775, 0.575, 2.5))
├─ Skill.visits++          // 0 → 1
├─ Skill.totalReward += 3.85   // 0 → 3.85
// Skill now: visits=1, reward=3.85, avg=3.85

// Recurse to grandparent
Root.Backpropagate((0.775, 0.575, 2.5))
├─ Root.visits++          // 0 → 1
├─ Root.totalReward += 3.85   // 0 → 3.85
// Root now: visits=1, reward=3.85
```

**Tree after backpropagation**:
```
Root (visits=1, reward=3.85) ◄─ Updated
├─ TurnLeft0.1   (visits=0, reward=0)
├─ TurnRight0.1  (visits=0, reward=0)
├─ TurnLeft0.3   (visits=0, reward=0)
├─ TurnRight0.3  (visits=0, reward=0)
├─ Accelerate0.1 (visits=1, reward=+1)
├─ Accelerate0.3 (visits=0, reward=0)
├─ Dash          (visits=1, reward=-1)
└─ Skill (visits=1, reward=3.85) ◄─ Updated
   └─ Skill:TurnRight0.1 (visits=1, reward=3.85) ◄─ Updated
```

**After 1 iteration**: Root now has aggregate statistics from all descendants. Skill is explored and discovered to be good (avg=3.85).

---

### 3. Multi-Iteration Growth Sequence (Frame 0, Iterations 1-10)

**Showing tree evolution as iterations progress**:

```
ITERATION 1: Select Skill (unvisited) → Expand Skill:TurnRight0.1 → Sim → Backprop
  Root (v=1, r=3.85)
  └─ Skill (v=1, r=3.85)
     └─ Skill:TurnRight0.1 (v=1, r=3.85)

ITERATION 2: Select TurnRight0.1 (unvisited) → Expand → Sim Reward=1.2 → Backprop
  Root (v=2, r=5.05)
  ├─ TurnRight0.1 (v=1, r=1.2)
  │  └─ TurnRight0.1:Dash (v=1, r=1.2)
  ├─ Accelerate0.1 (v=1, r=1.0)
  └─ Skill (v=1, r=3.85)
     └─ Skill:TurnRight0.1 (v=1, r=3.85)

ITERATION 3: Select TurnLeft0.1 (unvisited) → Expand → Sim Reward=-0.5 → Backprop
  Root (v=3, r=4.55)
  ├─ TurnLeft0.1 (v=1, r=-0.5)
  │  └─ TurnLeft0.1:Skill (v=1, r=-0.5)
  ├─ TurnRight0.1 (v=1, r=1.2)
  │  └─ TurnRight0.1:Dash (v=1, r=1.2)
  ├─ Accelerate0.1 (v=1, r=1.0)
  └─ Skill (v=1, r=3.85)
     └─ Skill:TurnRight0.1 (v=1, r=3.85)

ITERATION 4: Select Accelerate0.1 (existing, high UCB from +1 bias) → Expand
             → Expand Accelerate0.1:Dash → Sim Reward=2.1 → Backprop
  Root (v=4, r=6.65)
  ├─ Accelerate0.1 (v=2, r=3.1)   ◄─ Revisited (visits increased)
  │  └─ Accelerate0.1:Dash (v=1, r=2.1)
  ├─ TurnLeft0.1 (v=1, r=-0.5)
  ├─ TurnRight0.1 (v=1, r=1.2)
  └─ Skill (v=1, r=3.85)

ITERATION 5: Select Skill (highest UCB despite only 1 visit: high reward) → already exists
             → Choose unvisited child: Skill:Accelerate0.1 → Expand → Sim
  Root (v=5, r=8.75)
  ├─ Accelerate0.1 (v=2, r=3.1)
  │  └─ Accelerate0.1:Dash (v=1, r=2.1)
  ├─ TurnLeft0.1 (v=1, r=-0.5)
  ├─ TurnRight0.1 (v=1, r=1.2)
  └─ Skill (v=2, r=5.9)   ◄─ Revisited
     ├─ Skill:TurnRight0.1 (v=1, r=3.85)
     └─ Skill:Accelerate0.1 (v=1, r=2.0)  ◄─ Expanded

...continues through iterations 6-10...
```

**Pattern observations**:
- Unvisited nodes (visits=0) always have highest UCB → tried first
- Skill (reward=3.85 at v=1) gets revisited early: UCB = 3.85 + 1.41*√(ln(n)/1) is high
- Accelerate0.1 (biased +1) revisited after Skill explored (visits=2 by iteration 4)
- TurnLeft0.1 (reward=-0.5) avoided after first visit (low exploitation score)
- Tree gradually deepens as actions accumulate

---

## Visualizations

### Tree Structure - Growth Evolution

**Frame 1, Iteration 1 (Initialization):**
```
                            ROOT
                      visits=0, reward=0

      ┌─────┬──────┬──────┬─────┬─────┬─────┬──────┬──────┐
      TL   TR     A      A*    Dash  Skill  ...    ...
             0.1   0.3

[*] = goodAction from previous frame (bias +1 reward, +1 visit)
All 8 children fully expanded from root
```

**Frame 1, Iteration 5-50 (Early Phase):**
```
                          ROOT (v=50, r=45.2)
      
      ┌────────────────────────────────────────┐
      TL      TR      A       A*      Dash     Skill
    v=5      v=8    v=12    v=15     v=7      v=3
                      │
                  BEST PROMISE
                   └─ [Accel0.1:Dash]
                      v=5, r=12.1
                      ├─ TurnLeft (v=2)
                      ├─ TurnRight (v=2) ✓ best child
                      ├─ Accel0.3 (v=1)
                      └─ Skill (v=0)
                         │
                      [Accel0.1:Dash:Skill]
                      v=1, r=6.2
```

**Frame 1, Iteration 70-100 (Mature Phase):**
```
                          ROOT (v=100)
      
      ┌──────┬──────┬────────┬──────┬──────┐
      TL    TR      A optimal Dash  Skill
    v=12   v=18    v=45     v=12   v=13
                      ├─ Multiple deep branches
                      ├─ [A:Dash] (v=20)
                      ├─ [A:Skill] (v=15)
                      ├─ [A:Turn*] (v=10)
                      └─ [A:A] (v=5) Rare recombination
                         ├─ [A:A:Dash] (v=2)
                         └─ [A:A:Turn] (v=2)

Deepest tree: 3-5 action sequences
Total nodes: ~100-200
```

### MCTS Lifecycle Diagram

```
╔═════════════════════════════════════════════════════════════════════╗
║                   MCTS COMPLETE DECISION CYCLE                      ║
╚═════════════════════════════════════════════════════════════════════╝

                       INITIALIZATION
                   Create Root with 8 children
                   Apply bias (good/bad actions)
                            │
                            ▼
                  ┌─────────────────────┐
                  │   ITERATION LOOP    │
                  │  (100 iterations)   │
                  ├─────────────────────┤
                  │ 1. SELECT via UCB   │
                  │ 2. EXPAND new node  │
                  │ 3. SIMULATE rollout │
                  │ 4. BACKPROP stats   │
                  └──────────┬──────────┘
                             │
                        repeat 100x
                             │
                             ▼
                   BEST ACTION EXTRACTION
                  Traverse to deepest best child
                  (max exploitation score)
                             │
                             ▼
                   EXECUTE & SUBMIT
                  Enqueue action sequence
                             │
                             ▼
                   RESET INTERVAL?
                     ├─ YES → Reinit tree
                     └─ NO → Keep growing
```

### Single Iteration Walkthrough

```
╔════════════════════════════════════════════════════════════════════╗
║          ITERATION #42 OF 100 - COMPLETE WALKTHROUGH               ║
╚════════════════════════════════════════════════════════════════════╝

┌─ STEP 1: SELECT (UCB Traversal)
│  
│  At ROOT (v=26, r=58.3):
│  Available children:
│  ├─ TurnLeft:    v=3, r=1.2   → UCB = 0.40 + 1.8 = 2.20
│  ├─ TurnRight:   v=4, r=2.1   → UCB = 0.53 + 1.6 = 2.13
│  ├─ Accel0.1:    v=5, r=8.2   → UCB = 1.64 + 1.4 = 3.04 ◄ BEST
│  ├─ Accel0.3:    v=8, r=12.6  → UCB = 1.58 + 0.9 = 2.48
│  ├─ Dash:        v=2, r=2.0   → UCB = 1.00 + 2.3 = 3.30
│  └─ Skill:       v=1, r=1.0   → UCB = 1.00 + 3.2 = 4.20 ◄ Unvisited!
│  
│  Win: Accel0.1 (empirically best, but low exploration bonus)
│  Descend to Accel0.1 child
│
│  At ACCEL0.1 (v=5, r=8.2):
│  Available children:
│  ├─ Accel0.1:      v=0 → UCB = +∞ ◄ PRIORITIZED
│  ├─ Accel0.3:      v=1, r=2.2   → UCB = 4.25
│  ├─ Dash:          v=0 → UCB = +∞
│  ├─ TurnLeft(0.1): v=1, r=0.5   → UCB = 2.55
│  └─ ...
│  
│  Win: An unvisited action (let's say Dash)
│  Descend to Accel0.1:Dash (new node, now a leaf)
│
└─► Result: Leaf node = "Accel0.1:Dash"

┌─ STEP 2: EXPAND
│  At leaf Accel0.1:Dash:
│  Unexplored actions: [TurnLeft, TurnRight, Accel0.1, Accel0.3, Skill, ...]
│  Random pick: TurnRight(0.1)
│  
│  Create new node:
│  ├─ ID: "Accel0.1:Dash:TurnRight0.1"
│  ├─ Parent: Accel0.1:Dash
│  ├─ Actions: [Accelerate0.1, Dash, TurnRight0.1]
│  ├─ visits: 0
│  └─ totalReward: 0
│
└─► Result: New node created, ready for simulation

┌─ STEP 3: SIMULATE (Rollout)
│  
│  Simulate action sequence: [Accel0.1, Dash, TurnRight0.1]
│  
│  Iteration 1: Accel0.1
│  ├─ Predicted position: (15.2, 8.3)
│  ├─ Predicted rotation: 45°
│  ├─ Angle score: 0.72
│  ├─ Distance score: 0.45
│  └─ Bonus: (accel well-aligned) +2.0
│
│  Iteration 2: Dash
│  ├─ Predicted position: (18.5, 10.1)
│  ├─ Predicted rotation: 45°
│  ├─ Angle score: 0.71
│  ├─ Distance score: 0.52
│  └─ Bonus: (dash available, perfect align) +3.5
│
│  Iteration 3: TurnRight0.1
│  ├─ Predicted position: (18.5, 10.1)
│  ├─ Predicted rotation: 50°
│  ├─ Angle score: 0.65
│  ├─ Distance score: 0.52
│  └─ Bonus: (turn worsened alignment) -1.0
│
│  Normalized scores:
│  ├─ angleScore: (0.72 + 0.71 + 0.65) / 3 = 0.69
│  ├─ distScore:  (0.45 + 0.52 + 0.52) / 3 = 0.50
│  ├─ bonus:      (2.0 + 3.5 - 1.0) / 3 = 1.50
│
│  totalReward ≈ 0.69 + 0.50 + 1.50 = 2.69
│
└─► Result: Reward = 2.69 for this sequence

┌─ STEP 4: BACKPROPAGATION
│
│  Update "Accel0.1:Dash:TurnRight0.1":
│  ├─ visits: 0 → 1
│  └─ totalReward: 0 + 2.69 = 2.69
│
│  Update parent "Accel0.1:Dash":
│  ├─ visits: (was some value) → +1
│  └─ totalReward: (prev) + 2.69
│
│  Update parent "Accel0.1":
│  ├─ visits: 5 → 6
│  └─ totalReward: 8.2 + 2.69 = 10.89
│
│  Update ROOT:
│  ├─ visits: 26 → 27
│  └─ totalReward: 58.3 + 2.69 = 60.99
│
△ Tree statistics now reflect this simulation result!

└─► Iteration #42 Complete ✓ (Repeat for #43-#100)
```

### Node Anatomy

```
┌──────────────────────────────────────────────────────────┐
│  NODE: "Accel0.1:Dash"                                   │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ID                    "Accel0.1:Dash"                   │
│                        (ParentID:ActionFullName)         │
│                                                          │
│  Parent                [Ref to "Accel0.1" node]          │
│                                                          │
│  Children              [List of 8 potential spots]       │
│                        ├─ One per possible action        │
│                        └─ Only filled if expanded        │
│                                                          │
│  Actions               [Accelerate0.1, Dash]             │
│                        (Sequence so far: 2 steps)        │
│                                                          │
│  Visits                8                                 │
│  (How many times       (Selected via UCB 8 times)        │
│   was this node                                          │
│   sampled?)                                              │
│                                                          │
│  TotalReward           18.7                              │
│  (Sum of all           (Accumulated across 8 sims)       │
│   simulation rewards)                                    │
│                                                          │
│  Exploitation Score    18.7 / 8 = 2.34                   │
│  (Avg reward)          (Used for greedy extraction)      │
│                                                          │
│  Exploration Bonus     1.41 * √(ln(12)/8) ≈ 0.76         │
│  (Uncertainty bonus)   (Incentivizes trying unvisited)   │
│                                                          │
│  UCB Score             2.34 + 0.76 = 3.10                │
│                        (Selection priority metric)       │
│                                                          │
│  BadAction[]           null                              │
│  GoodAction[]          null                              │
│  (Biases from          (Only on root's direct children)  │
│   previous frame)                                        │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Tree Growth Stages Throughout 100 Iterations

#### Stage 1: Initialization (Iteration 0 - Frame Start)

```
                            ROOT (v=0, r=0)
             
             ┌──┬──┬──┬──┬──┬──┬──┬──┐
        Turn Turn Acc  Acc Dash Dash Skill ...
        Left Right 0.1 0.3      Cooldown
        (v=0) (v=0) (v=1) (v=0) (v=1) (v=0) (v=0)
               ★bias  ★bias -bias

```

**Key Stats**:
- Total nodes: **8** (1 root + 7 direct children)
- Tree depth: **1**
- Total visits: **0-2** (depending on biases)
- Structure: **Flat star topology** (all children of root)

**What's happening**:
- Tree completely empty at frame start
- All 8 possible first actions initialized as root's children
- Bias applied: if `AccelForward` worked last frame, it gets +1 visit & +1 reward
- If `Dash` failed last frame, it gets +1 visit & -1 reward
- **Goal**: Get first actions tried and scored

---

#### Stage 2: Early Exploration (Iterations 1-20)

```
                            ROOT (v=20, r=35.2)
             
             ┌────────┬──────┬──────┬───────┬───────────────┐
        Turn     Acc      Acc     Dash    Skill    (unused)
        Right    0.1★     0.3     ●       ◇         
     (v=2,r=0.5) (v=8)   (v=3)  (v=3)  (v=1)
                 │        │       │       │
            ┌────┴────┐   │       │       └─ Skill:Turn
            │ ┌───────┴─┐ │       │          (v=1)
          Dash Turn    Acc Dash   │
          (v=3) (v=1)  (v=1)(v=1) │
                 ▲                └─ Dash:Accel0.1 (promising)
              improved               (v=1, r=2.1)

```

**Key Stats**:
- Total nodes: **~20-25**
- Tree depth: **2 (mostly), rare depth 3**
- Best first action: **Accelerate0.1** (v=8, 40% of visits)
- Worst action: **TurnLeft** (v=0, avoided entirely)
- Distribution: **Imbalanced** (some actions visited 8x, others 0x)

**What's happening**:
- MCTS tries different first actions (UCB drives exploration)
- Some actions immediately look bad (Turn actions score low) → less explored
- Accelerate0.1 shows promise → gets revisited (v=8 visits)
- For promising actions, one child is explored (e.g., Accel0.1→Dash)
- Poor actions culled naturally (low UCB, low reward)

**Tree "priority"**: 
```
Most visited: Accel0.1 (40%)
             └→ Dash (best sequence emerges)
Next:        Dash, Skill (explored as primaries)
Least:       Turn actions (avoided early)
```

---

#### Stage 3: Balanced Growth (Iterations 20-70)

```
                            ROOT (v=70, r=58.1)
             
             ┌────────┬──────┬──────┬───────┬───────┐
        Turn     Acc      Acc     Dash    Skill    Turn
        Right    0.1★◄────────     ●       ◇       Left  
     (v=5,r=3.2) (v=30)   (v=8)  (v=12)  (v=8)   (v=1)
                 │        │       │       │
              ┌──┼─┬──┐   ├─┐    ┌┴──┐   ├─┐
             Dash Accel Turn  Turn Acc Dash Skill
             (v=10,     (v=3) (v=2) (v=5) (v=2) (v=1)
             r=8.7★)    │
                        ├─ Dash (v=2, depth=2)
                        └─ Turn (v=1, depth=2)
                           │
                          Skill (v=1, depth=3)

```

**Key Stats**:
- Total nodes: **~50-80**
- Tree depth: **3 (common), 4 (rare)**
- Best sequence emerging: **Accel0.1→Dash** (v=10, r=8.7, avg=0.87)
- Clear hierarchy: 
  - Top tier: Accel0.1 (30 visits)
  - Mid tier: Dash, Skill (8-12 visits)
  - Low tier: Turn actions (1-5 visits)
- Distribution: **Peak at Accel0.1, tail elsewhere**

**What's happening**:
- Promising branches deepened (Accel0.1→Dash now 10 visits deep)
- MCTS learning: "Accelerate forward, then Dash approach = good strategy"
- Unpromising actions stagnate (Turn actions stuck at 1-5 visits)
- Good/bad actions separating: best avg rewards >0.8, worst <0
- **Exploitation growing**: most iterations now repeat proven sequences

**Tree "shape"**:
```
         ROOT (wide base)
          │
    ┌─────┼──────┐
   ★★     ★      ◆      (★ = good, ◆ = okay, ○ = bad)
   Acc0.1  Acc0.3 Dash   Skill
    │       │      │      │
    ├─ B1   │      │      └─ (shallow)
    ├─ B2   │      │
    └─ B3★★ │      └─ (explored more)
      │     │
      C1    C2
       │     │
       D1   (end)
```

---

#### Stage 4: Mature Tree (Iterations 70-100)

```
                            ROOT (v=100, r=85.3)
             
             ┌────────┬──────┬──────┬───────┬──────┐
        Turn     Acc     Acc     Dash    Skill   (culled)
        Right    0.1★★   0.3     ●★      ◇
     (v=8,r=2.1) (v=45)  (v=15) (v=20)  (v=12)
                 │        │       │       │
              ┌──┼─┬──┐   ├─┬─┐  ┌┴──┬──┐└─┐
             Dash Accel Turn  T  Accel Dash Skill Accel
             (v=20, (v=12) (v=5) (v=3) (v=8) (v=4) ... (v=1)
             r=17.8 avg=0.9★)
                │      │
             ┌──┼─┬─┐  ├──┐
            Skill T D  Accel Dash
            (v=6) (v=3)(v=2) (v=1)
                      │
                     Skill
                    (v=1, depth=4)

```

**Key Stats**:
- Total nodes: **~100-150**
- Tree depth: **4-5 (common), 6 (rare)**
- Best sequence: **Accel0.1→Dash→Skill** (v=~12 total, avg >0.85)
- Visit distribution:
  - Accel0.1: **45%** (45 visits) ← dominates
  - Dash: **20%** (20 visits as primary)
  - Accel0.3: **15%** (15 visits)
  - Skill, others: **20%** (split)
- Distribution: **Heavily skewed to main branch**

**What's happening**:
- **Exploitation phase**: most iterations exploit known-good Accel0.1→Dash
- **Greedy path sharpened**: Accel0.1 → Dash → Skill → Action = best discovered
- Deep nodes (depth 4-5) rare but present: MCTS planning ahead
- Poor actions rarely explored: TurnLeft essentially abandoned
- Tree reaching maturity: diminishing returns on new nodes

**Tree "shape" (mature)**:
```
         │ROOT│ (wide at top)
        1 star (Accel0.1 = superhighway)
         │
        ╱└╲ (broad branch)
       ╱   ╲
      │ secondary paths
      │ (Accel0.3, Dash)
      │
     ╱╲
    ╱  ╲ (thin tail branches)
   │    │ (poorly explored)
   

Interpretation:
- Main highway: Accel0.1 → Dash → Skill (well-paved, frequent traffic)
- Secondary roads: Accel0.3, Turn actions (infrequent)
- Dead ends: TurnLeft, low-reward sequences (avoided)
```

---

#### Visual Progression Table

| Metric | Stage 1 | Stage 2 | Stage 3 | Stage 4 |
|--------|---------|---------|---------|---------|
| **Total Nodes** | ~8 | ~20-25 | ~50-80 | ~100-150 |
| **Tree Depth** | 1 | 2 | 3 | 4-5 |
| **Best Action Visits** | 1-2 | 8 | 30 | 45+ |
| **Most Visited % of Total** | 12% | 40% | 43% | 45% |
| **Avg Reward Best Path** | +1.0 | +0.8 | +0.85 | +0.9 |
| **Phase Type** | Setup | Exploration | Growth | Exploitation |
| **Primary Goal** | Initialize | Try actions | Build depth | Refine best |
| **Tree Shape** | Star (flat) | Imbalanced | Mixed | Heavily skewed |

---

#### What Gets Better at Each Stage?

1. **Stage 1→2**: MCTS discovers which **first actions** score well
   - Good actions: +visits, +rewards
   - Bad actions: ignored or penalized
   
2. **Stage 2→3**: MCTS discovers which **2-3 action sequences** work
   - Sequences like [Accel0.1, Dash] emerge as top strategies
   - Depth grows as MCTS looks ahead
   
3. **Stage 3→4**: MCTS refines the **best sequence** and creates variants
   - Main sequence deeply explored
   - Variations tested, best ones kept
   - Less promising branches abandoned

4. **Stage 4+ (if no reset)**: MCTS reaches **diminishing returns**
   - Most new nodes add little value
   - Exploiting known-good paths becomes optimal
   - This is why we periodically reset (every ~3-5 frames)

### Memory & Performance Profile

```
┌──────────────────────────────────────────────────────┐
│          RESOURCE UTILIZATION PER DECISION           │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Nodes Created              50-200 per frame         │
│  Memory per Node            ~48 bytes                │
│  Total Tree Memory          2.4-9.6 KB               │
│                             (Negligible)             │
│                                                      │
│  Iterations per Frame       100                      │
│  Time per Iteration         ~0.3-0.5ms               │
│  Total Search Time          30-50ms/frame            │
│  (Feasible on modern CPU)                            │
│                                                      │
│  Tree Depth                 Typically 3-5            │
│  (rare >7 before reset)                              │
│                                                      │
│  Dictionary Lookups         O(1) via AllNodes dict   │
│  Selection Traversal        O(d) where d=depth       │
│  Expansion Cost             O(8) worst case          │
│  Simulation Cost            O(seq_length * 50μs)     │
│                                                      │
│  Overall Complexity         O(iterations × depth)    │
│                             = O(100 × 5) = O(500)    │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### UCB Formula Behavior

```
UCB = Exploitation + Exploration
    = (totalReward / visits) + C × √(ln(parent.visits) / visits)

┌──────────────────────────────────────────────────────────┐
│ SCENARIO: Comparing 3 Children at ROOT (parent.visits=50)|
├──────────────────────────────────────────────────────────┤
│                                                          │
│  CHILD A: visits=10, reward=15.0                         │
│   └─ Exploitation = 15.0/10 = 1.50                       │
│   └─ Exploration  = 1.41×√(ln(50)/10) = 1.41×√0.39 = 0.88|
│   └─ UCB = 1.50 + 0.88 = 2.38 ◄ Balanced                 │
│                                                          │
│  CHILD B: visits=2, reward=5.0                           │
│   └─ Exploitation = 5.0/2 = 2.50                         │
│   └─ Exploration  = 1.41×√(ln(50)/2) = 1.41×√1.95 = 1.97 |
│   └─ UCB = 2.50 + 1.97 = 4.47 ◄ High uncertainty         │
│                                                          │
│  CHILD C: visits=1, reward=0.5                           │
│   └─ Exploitation = 0.5/1 = 0.50                         │
│   └─ Exploration  = 1.41×√(ln(50)/1) = 1.41×√3.91 = 2.79 |
│   └─ UCB = 0.50 + 2.79 = 3.29 ◄ Very uncertain!          │
│                                                          │
│  WINNER: CHILD B (highest UCB → explored next)           │
│  ────────────────────────────────────────────────────    │
│  Intuition: Even though B has lower avg reward,          │
│  its low visit count makes it more valuable to explore   │
│  (might be underestimated)                               │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---
## Improvement

### Potential Improvements

#### Improvement 1: Limit Tree Depth (Prevent Explosion)

**Current Issue**: Tree grows unbounded. After many iterations, tree becomes huge (exponential branching). Each expansion adds a new node, consuming memory and slowing selection/expansion phases.

**Solution**:
```csharp
public class DepthLimitedMCTS : AIBot_EA_MCTS
{
    private const int MAX_DEPTH = 4;  // Limit action sequences to 4 actions max
    
    public override EA_MCTS_Node Expand(Dictionary<string, EA_MCTS_Node> AllNodes)
    {
        // Count depth by counting ':' in ID
        int depth = ID.Split(':').Length - 1;
        if (depth >= MAX_DEPTH)
            return null;  // Don't expand beyond max depth
        
        // Original expansion logic...
        return base.Expand(AllNodes);
    }
}
```

**Benefits**:
- Bounded memory usage (max nodes = 8 × 8^4 = ~32k)
- Faster selection (tree height = MAX_DEPTH)
- Prevents deep "analysis paralysis" (4-5 actions ahead often enough)
- Still explores diverse sequences within depth limit

---

#### Improvement 2: Adaptive Reset Interval (Tree Persistence Based on Confidence)

**Current Issue**: Tree reset every N frames is rigid. If tree is converging well, keeping it longer would be better. If tree is stagnant, resetting sooner would help adapt.

**Solution**:
```csharp
public class AdaptiveReset_MCTS : AIBot_EA_MCTS
{
    private int framesSinceLastReset = 0;
    private float lastBestReward = float.MinValue;
    
    public override void OnBotUpdate()
    {
        framesSinceLastReset++;
        
        // Dynamic reset interval: if best reward improving, keep tree
        float currentBestReward = root?.totalReward ?? 0;
        bool improvingFitness = currentBestReward > lastBestReward;
        
        int adaptiveResetInterval = improvesFitness ? 5 : 2;  // Keep longer if improving
        
        if (framesSinceLastReset >= adaptiveResetInterval)
        {
            framesSinceLastReset = 0;
            lastBestReward = float.MinValue;
            InitNode();
        }
        
        lastBestReward = Mathf.Max(lastBestReward, currentBestReward);
        
        Decide();
        Submit();
    }
}
```

**Benefits**:
- Tree kept longer when converging (less disruption)
- Tree reset sooner when stagnant (adapt to new game state)
- Self-tuning: no manual reset interval needed
- Sensitivity to fitness trajectory

---

#### Improvement 3: Progressive Widening (Gradual Action Exploration)

**Current Issue**: All 8 actions available for expansion from any node. This causes excessive branching early on. Would be better to try easy actions first, hard actions later.

**Solution**:
```csharp
public class ProgressiveWidening_MCTS : AIBot_EA_MCTS
{
    private int iterationCount = 0;
    
    public override EA_MCTS_Node Expand(Dictionary<string, EA_MCTS_Node> AllNodes)
    {
        // Limit available actions for expansion based on iteration count
        var availableActions = AIBot_EA_MCTS.PossibleActions
            .Where((action, index) =>
            {
                int actionDifficulty = EstimateActionDifficulty(action);
                return actionDifficulty <= iterationCount / 20;  // Gradually unlock harder actions
            })
            .ToList();
        
        var unexploredActs = availableActions.Where(x =>
        {
            var newActNames = $"{ID}:{x.FullName}";
            return !AllNodes.ContainsKey(newActNames);
        }).ToList();
        
        if (unexploredActs.Count == 0)
            return null;
        
        // ...rest of expansion
    }
    
    private int EstimateActionDifficulty(ISumoAction action)
    {
        if (action is TurnAction) return 0;          // Easy, foundational
        if (action is AccelerateAction) return 1;    // Medium
        if (action is DashAction) return 2;          // Hard, risky
        if (action is SkillAction) return 3;         // Hardest, situational
        return 0;
    }
}
```

**Benefits**:
- Early iterations focus on basic turn/accel (simple patterns)
- Later iterations unlock dash/skill (complex combos)
- Reduces branching factor early (faster convergence)
- Discovers safe strategies first, risky ones later

---

### Do's & Don'ts

#### Do's

> [!NOTE]
> **1. Always validate simulated positions against arena boundaries**  
> Simulation can predict falling off arena. Penalize heavily (−100) so MCTS avoids edge strategies. This is critical for correctness.
>
> ```csharp
> // BAD: No boundary check
> float Simulate(action) {
>     var (pos, rot) = api.Simulate(action);
>     float score = angleScore + distScore;
>     return score;
> }
> // MCTS discovers "push to edge then hope" strategies (fails in real game)
> 
> // GOOD: Hard constraint
> float Simulate(action) {
>     var (pos, rot) = api.Simulate(action);
>     if (Distance(ArenaCenter, pos) > ArenaRadius) {
>         bonusOrPenalty -= 100;  // Catastrophic
>     }
>     float score = angleScore + distScore + bonusOrPenalty;
>     return score;
> }
> ```
> 
> **2. Use biasing (goodAction/badAction initialization) to incorporate previous-frame learning**  
> MCTS starts with no history each reset. But you know which actions worked last frame. Bias toward those.
>
> ```csharp
> // BAD: Full reset, no learning
> InitNode() {
>     root = new EA_MCTS_Node(...);
>     // All 8 children: visits=0, reward=0
> }
> // MCTS has to re-discover good actions every reset (slow learning)
> 
> // GOOD: Bootstrap with recent history
> InitNode() {
>     root = new EA_MCTS_Node(...,
>         goodAction: lastActionsToEnemy,   // If Dash worked, bias it +1
>         badAction: lastActionsFromEnemy); // If enemy hit with Dash, bias -1
>     // Selected children now have visits=1, reward=±1
>     // MCTS converges faster (builds on prior knowledge)
> }
> ```
>
> **3. Balance UCB constant: higher exploration for dynamic opponents, lower for stable**  
> UCB constant C controls exploration/exploitation trade-off. Tune based on game dynamics.
>
> ```csharp
> // C = 0.5 (low exploration)
> // UCB = avg_reward + 0.5 * sqrt(ln(visits) / child_visits)
> // Favors exploitation: quickly locks to best-known action
> // Good for: slow-changing enemies, quick decisions needed
> 
> // C = 1.41 (balanced, default)
> // UCB = avg_reward + 1.41 * sqrt(ln(visits) / child_visits)
> // Balanced exploitation/exploration
> // Good for: general-purpose, adapting opponents
> 
> // C = 3.0 (high exploration)
> // UCB = avg_reward + 3.0 * sqrt(ln(visits) / child_visits)
> // Heavily explores new actions
> // Good for: dynamic, unpredictable opponents, longer horizon
> ```

#### Don'ts

> [!CAUTION]
> **1. Don't reset tree on every frame (kills learning accumulation)**  
> Tree reset takes time (reinit 8 children). Resetting every frame wastes time and discards learned statistics.
>
> ```csharp
> // BAD: Reset every frame
> public override void OnBotUpdate() {
>     InitNode();  // Discard all statistics!
>     Decide();
>     Submit();
> }
> // Each frame starts from scratch: MCTS never accumulates knowledge
> 
> // GOOD: Reset strategically
> if (frameCounter % 5 == 0)  // Every ~83ms at 60 FPS
>     InitNode();
> else
>     Decide();  // Reuse tree from last frame
> // Tree grows smarter over multiple frames
> ```
>
> **2. Don't expand unlimited depth (tree memory explosion)**  
> Each expansion adds nodes. 100 iterations × 8 actions × 8 actions × ... = 8^n nodes. Unbounded = out of memory.
>
> ```csharp
> // BAD: Unlimited expansion
> function Expand(node) {
>     // Try any action, any depth
>     newNode = new Node(node, action);
>     // After many resets, millions of nodes
> }
> 
> // GOOD: Depth limit
> function Expand(node) {
>     int depth = CountColonsInID(node.ID);
>     if (depth >= 4) return null;  // Don't expand beyond depth 4
>     // Max nodes: 8 × 8 × 8 × 8 = 4096 per reset (manageable)
> }
> ```
>
> **3. Don't ignore cold-start problem (unvisited nodes)**  
> Unvisited children have visits=0, causing division-by-zero in UCB. Always use epsilon or default to MaxValue.
>
> ```csharp
> // BAD: Division by zero
> exploitation = child.totalReward / child.visits;  // If visits=0, crash!
> 
> // GOOD: Epsilon or special case
> exploitation = child.visits == 0 ? 
>     double.MaxValue :   // Unvisited always explored first
>     child.totalReward / child.visits;
> 
> // OR: Epsilon smoothing
> exploitation = child.totalReward / (child.visits + 0.00001);
> // Unvisited (visits=0): score = 0 / 0.00001 = 0 (neutral)
> // Visited once (visits=1): score unaffected
> ```

---

## Summary

**AIBot_EA_MCTS** demonstrates **Monte Carlo Tree Search** using:

- ✅ Incremental tree construction (grows with each iteration)
- ✅ UCB-based selection (balance exploitation/exploration)
- ✅ Stochastic expansion (try unexplored actions randomly)
- ✅ Fast simulation-based evaluation (rollout scoring)
- ✅ Backpropagation learning (aggregate statistics up tree)
- ✅ Action sequence planning (multi-action lookahead)

**Strengths**:
- Discovers deep action sequences (think N steps ahead)
- Converges statistically optimally (proven MCTS guarantees)
- Adapts via biasing from previous frames
- Efficient sampling (100 iterations enough for good decisions)
- Explainable tree structure (can inspect best branch)

**Limitations**:
- Memory scaling (tree grows exponentially with depth)
- Simulation cost (100 rollouts = 100×action_count simulations)
- Requires good heuristic scoring (rollout quality matters hugely)
- Cold-start with limited tree (early frames may be suboptimal)
- Tree reset intervals rigid (manual tuning needed) 