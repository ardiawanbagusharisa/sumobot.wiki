Previous <-- [Rule-based, Evolution-based, Tree-based, Machine Learning - Classic](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Templates)

# Machine Learning - Reinforcement Learning

<details>

<summary>DQN (Deep Q-Network)</summary>

# AIBot_DQN

> [!NOTE]
> This doc is an explanation of `AIBot_DQN`.

## Overview

### Algorithm & Approach

**AIBot_DQN** is an advanced bot architecture that uses **Deep Q-Learning (DQN)** to learn optimal decision-making through **reinforcement learning**. Unlike supervised approaches (NN, Classification), this bot learns directly from **game feedback** (rewards and outcomes). It discovers strategies by trial-and-error: exploring actions, observing consequences, and adjusting weights to maximize cumulative reward.

#### Core Algorithm: Deep Q-Network Reinforcement Learning Pipeline

```
EPISODE LOOP (Multiple frames, ~10 seconds per episode)
│
├─ Frame N: STATE & ACTION SELECTION
│  ├─ Extract 4 features (state):
│  │  ├─ Position X [−1, 1]
│  │  ├─ Position Y [−1, 1]
│  │  ├─ Angle to enemy [−180°, 180°]
│  │  └─ Distance normalized [0, 1]
│  │
│  ├─ Choose action using Epsilon-Greedy Policy:
│  │  ├─ With probability ε (0.1): Pick random action (Explore)
│  │  │  └─ Encourages trying new strategies
│  │  └─ With probability 1−ε (0.9): Pick best Q-value (Exploit)
│  │     └─ Forward(state) → argmax(Q-values)
│  │
│  ├─ Execute action:
│  │  ├─ Action 0: Accelerate
│  │  ├─ Action 1: Turn Left
│  │  ├─ Action 2: Turn Right
│  │  ├─ Action 3: Dash
│  │  └─ Action 4: Skill
│  │
│  └─ Observe next frame:
│     ├─ Get next state
│     ├─ Calculate reward (custom function):
│     │  ├─ +reward for moving toward enemy
│     │  ├─ +reward for alignment
│     │  ├─ +reward for using dash/skill wisely
│     │  ├─ +reward if enemy pushed out
│     │  └─ −penalty for falling out
│     └─ Check if episode done (death/timeout)
│
├─ EXPERIENCE MEMORY:
│  ├─ Store: (state, action, reward, next_state, done)
│  └─ Replay buffer: Keep last 10,000 experiences
│
├─ TRAINING (Mini-batch learning):
│  │
│  ├─ Sample random mini-batch from replay buffer (batchSize=64)
│  │
│  ├─ For each experience in batch:
│  │  ├─ Forward pass on state:
│  │  │  current_Q = Forward(state) → [Q0, Q1, Q2, Q3, Q4]
│  │  │
│  │  ├─ Forward pass on next state:
│  │  │  nextQ = Forward(nextState) → [Q0, Q1, Q2, Q3, Q4]
│  │  │
│  │  ├─ Calculate target Q-value:
│  │  │  If episode ended:
│  │  │    target = reward
│  │  │  Else:
│  │  │    target = reward + γ × max(nextQ[✱])
│  │  │    (γ = discount factor = 0.99)
│  │  │
│  │  └─ Create target array:
│  │     target_Q = current_Q (copy)
│  │     target_Q[action] = target (update taken action)
│  │
│  ├─ Backpropagate error:
│  │  ├─ Loss = MSE(current_Q, target_Q)
│  │  ├─ dOutput[i] = (current_Q[i] − target_Q[i]) × derivative
│  │  ├─ Update weights via gradient descent
│  │  └─ Only action-specific Q-value trained (others unchanged)
│  │
│  └─ Repeat 64 times per learning step
│
└─ REPEAT until episode timeout (10s) or max episodes (100)

KEY INSIGHT:
Q(state, action) = Expected cumulative reward from state→action→...
Network learns to predict these values, guides exploration via epsilon-greedy
```

#### Core Concepts

**Reinforcement Learning (RL)**:
- Agent learns by interacting with environment
- Observes state, takes action, gets reward
- Goal: Maximize cumulative reward (not prediction accuracy)
- Fundamentally different from supervised learning (no labels needed)

**Q-Learning**:
- Learns action-value function Q(s,a) = expected future reward
- Bellman equation: $Q(s,a) = r + \gamma \max_a Q(s', a)$
- Off-policy: Learns optimal policy while exploring

**Experience Replay**:
- Store (state, action, reward, next_state, done) tuples
- Sample random mini-batches for training
- Benefits:
  - Breaks temporal correlation (frames causally related)
  - Reuses valuable experiences multiple times
  - Enables mini-batch training (more stable than single-sample)

### Why Experience Replay Works

Training directly from sequential game experiences causes problems:

```
State1 → State2 → State3 → State4 → ...
```

These samples are **highly correlated**, which makes neural network training unstable.

Experience Replay solves this by storing past experiences in a buffer:

```
ReplayBuffer = [
 (s,a,r,s',done),
 (s,a,r,s',done),
 ...
]
```

During training, the algorithm samples **random mini-batches**:

```
Sample 64 experiences randomly
```

**Benefits**:  
1. **Breaks Correlation**: Random sampling prevents the network from overfitting to recent events.
2. **Improves Data Efficiency**: The same experience can be reused **many times** for training.
3. **Stabilizes Learning**: Training becomes closer to **independent and identically distributed (i.i.d.) data**, which neural networks require.

**Epsilon-Greedy Exploration**:

$$\pi(a|s) = \begin{cases}
\frac{\varepsilon}{|A|} & \text{if } a \neq \arg\max_{a'} Q(s, a') \\
1 - \varepsilon + \frac{\varepsilon}{|A|} & \text{if } a = \arg\max_{a'} Q(s, a')
\end{cases}$$

With $\varepsilon = 0.1$ (10% random exploration, 90% greedy exploitation)
- Ensures agent tries diverse strategies
- Balances exploration vs exploitation

**Discount Factor (γ)**:
$$V(s) = \sum_{t=0}^{\infty} \gamma^t r_t$$
With $\gamma = 0.99$: 
- Higher $\gamma$ (→ 1): Care about distant future (long-term strategy)
- Lower $\gamma$ (→ 0): Focus on immediate reward only
- Geometrically decays future reward importance

#### Training vs Inference Distinction

**Training Phase** (In-game):
```
Frame N: Execute action → Get reward
        Store (state, action, reward, next_state, done)
        Sample batch from replay buffer
        Train network on batch
        Update Network weights
Frame N+1: Repeat
```

**At Deployment** (After training):
```
Just use Forward(state) + argmax(Q-values)
No training needed (weights frozen)
```

#### Related Classes & Systems

| Class/System | Purpose |
|---|---|
| `AIBot_DQN` | Main bot: state extraction, reward calculation, action execution, training loop |
| `DeepQNetwork` | Q-network: forward pass, epsilon-greedy action selection, experience replay training |
| `Experience` | Data structure: (state, action, reward, next_state, done) tuple |
| `Replay Buffer` | List<Experience>: stores last 10,000 experiences for mini-batch sampling |
| `Reward Shaping` | Custom function: $r(s,a) = r_{\text{move}} + r_{\text{prox}} + r_{\text{align}} + r_{\text{ability}} + r_{\text{win}}$ |
| `Epsilon-Greedy` | Exploration strategy: random actions with probability ε |
| `Backpropagation` | Weight updates via gradient descent on Q-learning loss |

---

## Code Explanations

### AIBot_DQN Class: Bot Template Properties

```csharp
public class AIBot_DQN : Bot
{
    #region Bot Template Properties
    public override string ID => "Bot_DQN";
    public override SkillType DefaultSkillType => SkillType.Boost;
    private SumoAPI api;
    #endregion
```

**Properties**:
- **`ID`** ("Bot_DQN"): Bot identifier
- **`DefaultSkillType`** (Boost): Default skill ability
- **`api`**: Game API reference

---

### AIBot_DQN Fields: Configuration & Network

```csharp
    #region Configs Properties 
    public bool loadModel = true;
    public bool saveModel = false;
    public string modelFileName = "DQN_Model";
    public string csvLogFileName = "DQN_LearningLog.csv";
    #endregion

    #region NN Properties 
    public float epsilon = 0.1f;
    public float discountFactor = 0.99f;
    public float learningRate = 0.01f;
    public int replayBufferSize = 10000;
    public int batchSize = 64;
    public float maxEpisodeTime = 10f;
    public int maxTotalEpisodes = 100;
    public int totalEpisodes = 0;
    public float angleThreshold = 10f;

    private DeepQNetwork DQN;
    private List<DeepQNetwork.Experience> replayBuffer = new();
    private float[] lastState;
    private int lastAction;

    public int input = 4;
    public int hidden = 16;
    public int output = 5;

    [SerializeField]
    private float timer = 0f;
    #endregion
```

**Configuration Parameters**:

- **`loadModel`** (true): Load pre-trained network on startup
- **`saveModel`** (false): Save model periodically during training
- **`epsilon`** (0.1): Exploration rate
  - 0.1 = 10% random actions, 90% greedy
  - Higher = more exploration (discover new strategies)
  - Lower = more exploitation (refine known strategies)

- **`discountFactor`** (0.99): Future reward weight
  - Equation: target = reward + 0.99 × max(next_Q_values)
  - 0.99 = care about long-term strategy
  - Lower values = myopic (only immediate reward)

- **`learningRate`** (0.01): Gradient descent step size
  - Higher = faster learning but unstable
  - Lower = slower but stable convergence

- **`replayBufferSize`** (10,000): Maximum experience store
  - Older experiences removed when buffer full
  - Trade-off: more memory = more training stability

- **`batchSize`** (64): Mini-batch size for training
  - Sample 64 experiences per gradient update
  - More stable than single-sample updates

- **`maxEpisodeTime`** (10s): Episode duration
- **`maxTotalEpisodes`** (100): Training cap; stop after 100 episodes
- **`angleThreshold`** (10°): Minimum alignment before dash/skill

**Network Architecture**:
- **`input = 4`**: Features (posX, posY, angle, distNorm)
- **`hidden = 16`**: Hidden neurons
- **`output = 5`**: Q-values (one per action)

**State Memory**:
- **`lastState`**: Previous frame's state (for experience storage)
- **`lastAction`**: Previous frame's action (for experience storage)
- **`replayBuffer`**: List of (state, action, reward, next_state, done) tuples

---

### Method: OnBotInit

```csharp
    public override void OnBotInit(SumoAPI botAPI)
    {
        api = botAPI;
        string path = "ML/Models/RL/" + modelFileName;
        if (loadModel)
        {
            DQN = DeepQNetwork.Load(path);
            Logger.Info($"Loaded DQN from {path}");
        }
        else
        {
            DQN = new DeepQNetwork(input, hidden, output);
            Logger.Info("Created new DQN");
        }

        totalEpisodes = 0;
    }
```

**Purpose**: Initialize bot with DQN network (load trained or create fresh).

**Process**:
1. Cache SumoAPI reference
2. Load pre-trained model OR create new random network
3. Reset episode counter

---

### Method: OnBotUpdate (Main Loop)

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
        if (totalEpisodes >= maxTotalEpisodes)
        {
#if UNITY_EDITOR
            EditorApplication.isPlaying = false;
#endif
        }
    }
```

**Flow**:
1. **ThinkAndAct()**: State extraction, action selection, reward calc, training
2. **Submit()**: Execute enqueued actions
3. **Timer management**: Track episode time
4. **Episode reset**: Every 10 seconds
5. **Training termination**: Stop after 100 episodes (in editor)

---

### Method: ThinkAndAct (Main Decision & Learning Loop)

```csharp
    private void ThinkAndAct()
    {
        float posX = api.MyRobot.Position.x / api.BattleInfo.ArenaRadius;
        float posY = api.MyRobot.Position.y / api.BattleInfo.ArenaRadius;
        float angle = api.Angle();
        float distanceNormalized = api.DistanceNormalized();
        float angleInDur = Mathf.Abs(angle) / api.MyRobot.RotateSpeed;

        float[] state = new float[] { posX, posY, angle, distanceNormalized };

        // Choose action using epsilon-greedy policy
        int action = DQN.ChooseAction(state, epsilon);
        float reward = CalculateReward(angle, distanceNormalized);

        // Store the experience
        if (lastState != null)
        {
            float myDistToCenter = api.Distance(api.MyRobot.Position, api.BattleInfo.ArenaPosition).magnitude;
            float enemyDistToCenter = api.Distance(api.EnemyRobot.Position, api.BattleInfo.ArenaPosition).magnitude;
            float outArenaDist = api.BattleInfo.ArenaRadius + 0.4f;
            bool isGameEnded = api.BattleInfo.TimeLeft <= 0f || api.BattleInfo.CurrentState == BattleState.Battle_End;

            bool done = isGameEnded || myDistToCenter > outArenaDist || enemyDistToCenter > outArenaDist;

            replayBuffer.Add(new DeepQNetwork.Experience(lastState, lastAction, reward, state, done));
            if (replayBuffer.Count > replayBufferSize)
                replayBuffer.RemoveAt(0);
        }

        // Perform action
        if (action == 0)
            Enqueue(new AccelerateAction(InputType.Script));
        else if (action == 1)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, Mathf.Max(0.1f, Mathf.Clamp01(angleInDur))));
        else if (action == 2)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, Mathf.Max(0.1f, Mathf.Clamp01(angleInDur))));
        else if (action == 3 && Mathf.Abs(angle) < angleThreshold && !api.MyRobot.IsDashOnCooldown)
            Enqueue(new DashAction(InputType.Script));
        else if (action == 4 && Mathf.Abs(angle) < angleThreshold && !api.MyRobot.Skill.IsSkillOnCooldown)
            Enqueue(new SkillAction(InputType.Script));

        // Train with a mini batch
        if (replayBuffer.Count >= batchSize)
        {
            DeepQNetwork.Experience exp = replayBuffer[replayBuffer.Count - 1];

            float[] outputs = DQN.Forward(exp.state);
            float[] targets = (float[])outputs.Clone();
            float[] nextQ = DQN.Forward(exp.nextState);
            float target = exp.reward;

            if (!exp.done)
                target += discountFactor * Mathf.Max(nextQ);

            targets[exp.action] = target;

            float loss = CalculateLoss(outputs, targets);

#if UNITY_EDITOR
            if (saveModel)
                LogDQNLearning(exp.state, outputs, targets, exp.reward, loss, totalEpisodes + 1);
#endif

            DQN.Train(replayBuffer, batchSize, learningRate, discountFactor);
        }

        lastState = state;
        lastAction = action;
    }
```

**Purpose**: Extract state, select action, store experience, train network.

**Step 1: State Extraction**
```
posX, posY, angle, distanceNormalized
└─ Normalized features matching network input
```

**Step 2: Epsilon-Greedy Action Selection**
```csharp
int action = DQN.ChooseAction(state, epsilon);
// With prob ε: Random action [0, 4]
// With prob 1−ε: argmax Q-values
```

**Step 3: Calculate Reward**
```csharp
float reward = CalculateReward(angle, distanceNormalized);
// Custom reward shaping (see CalculateReward method)
```

**Step 4: Store Experience** (Only after first frame)
```csharp
if (lastState != null)  // Skip first frame (no previous action)
{
    // Determine if episode ended
    bool done = fell_off_arena || enemy_fell_off || time_expired;
    
    // Create experience tuple
    Experience(lastState, lastAction, reward, state, done);
    
    // Add to replay buffer
    replayBuffer.Add(...);
    
    // Keep buffer size bounded
    if (replayBuffer.Count > replayBufferSize)
        replayBuffer.RemoveAt(0);  // Remove oldest
}
```

**Step 5: Execute Action**
```csharp
// Map action index to game action
if (action == 0) Enqueue(AccelerateAction);
else if (action == 1) Enqueue(TurnLeftAction);
else if (action == 2) Enqueue(TurnRightAction);
else if (action == 3 && conditions) Enqueue(DashAction);
else if (action == 4 && conditions) Enqueue(SkillAction);

// Conditions: Aligned well + ability available
```

**Step 6: Q-Learning Update** (Train on latest experience)
```csharp
// Use latest experience from buffer
Experience exp = replayBuffer[replayBuffer.Count - 1];

// Forward on state
outputs = Forward(state)  // Current Q-values: [Q0, Q1, Q2, Q3, Q4]

// Forward on next state
nextQ = Forward(nextState)  // Next Q-values

// Q-Learning target
if (exp.done)
    target = reward  // Terminal state: only immediate reward
else
    target = reward + 0.99 × max(nextQ)  // Bellman update

// Create target array (only train action-specific Q)
targets = outputs.Clone()  // Keep other Q-values unchanged
targets[action] = target   // Update target Q-value for taken action

// Backprop loss (MSE between current and target Q)
loss = MSE(outputs, targets)
```

**Step 7: Mini-batch Training**
```csharp
// Train on 64 random experiences from buffer
DQN.Train(replayBuffer, batchSize=64, lr=0.01, γ=0.99)
```

**Step 8: Cache State for Next Frame**
```csharp
lastState = state;
lastAction = action;
```

> [!NOTE]
> **Experience storage timing**: Reward calculated for PREVIOUS frame's action. This creates causal link: action → reward. Experience stored as (s_prev, a_prev, r, s_current, done). This is the standard RL pattern.

---

### Method: CalculateReward (Reward Shaping)

```csharp
    float CalculateReward(float angle, float distanceNormalized)
    {
        float reward = 0f;
        BattleInfoAPI battleInfo = api.BattleInfo;
        SumoBotAPI myRobot = api.MyRobot;
        SumoBotAPI enemyRobot = api.EnemyRobot;
        float enemyDistance = api.Distance(enemyRobot.Position, battleInfo.ArenaPosition).magnitude;
        float myDistance = api.Distance(myRobot.Position, battleInfo.ArenaPosition).magnitude;
        float outThreshold = battleInfo.ArenaRadius + 0.4f;

        reward += api.MyRobot.LinearVelocity.magnitude * 0.01f; // Reward for moving

        reward += (1 - distanceNormalized) * 2f;    // Reward for proximity
        reward += (1 - Mathf.Abs(angle) / 180) * 0.5f;  // Reward for alignment
        reward -= Mathf.Abs(angle) / 180 * 0.1f;   // Penalty for misalignment

        float endReward = 0f;
        if (enemyDistance > outThreshold && enemyDistance > myDistance)
            endReward += 2f;  // Big reward for pushing enemy off

        reward += endReward;

        // Reward for using special abilities
        if (myRobot.Skill.IsActive && Mathf.Abs(angle) < angleThreshold)
            reward += 0.5f;
        if (myRobot.IsDashOnCooldown && Mathf.Abs(angle) < angleThreshold)
            reward += 0.5f;

        return reward;
    }
```

**Purpose**: Define reward signal to guide learning.

**Reward Function Breakdown**:

$$r(s,a) = r_{\text{move}} + r_{\text{prox}} + r_{\text{align}} + r_{\text{ability}} + r_{\text{win}}$$

Where each component:

$$r_{\text{move}} = 0.01 \cdot \|\mathbf{v}\| \quad \text{(encourages non-idle behavior)}$$

$$r_{\text{prox}} = 2.0 \cdot (1 - d_{\text{norm}}) \quad \text{where } d_{\text{norm}} \in [0,1] \text{ normalized distance}$$

$$r_{\text{align}} = 0.5 \cdot \left(1 - \frac{|\theta|}{180°}\right) - 0.1 \cdot \frac{|\theta|}{180°} \quad \text{where } \theta = \text{angle to enemy}$$

$$r_{\text{ability}} = \begin{cases} 0.5 & \text{if skill/dash active AND } |\theta| < 10° \\ 0 & \text{otherwise} \end{cases}$$

$$r_{\text{win}} = \begin{cases} 2.0 & \text{if enemy pushed beyond arena radius} \\ 0 & \text{otherwise} \end{cases}$$

**Component Breakdown**:
- **Movement** ($r_{\text{move}}$): Scales with linear velocity magnitude (0.01×speed)
- **Proximity** ($r_{\text{prox}}$): +2.0 when closest, +0 when farthest
- **Alignment** ($r_{\text{align}}$): +0.5 at 0°, 0 at 90°, −0.5 at 180°
- **Ability** ($r_{\text{ability}}$): Bonus for well-timed dash/skill usage
- **Win** ($r_{\text{win}}$): Terminal condition bonus (+2.0 points)

**Reward Shaping Philosophy**:
- Positive rewards for good behaviors (approaching, aligning)
- Negative rewards for bad behaviors (falling off, misalignment)
- Large bonus for winning (push enemy off)
- Encourages discovering effective strategies through exploration

---

### Method: CalculateLoss

```csharp
    private float CalculateLoss(float[] outputs, float[] targets)
    {
        float loss = 0f;
        for (int i = 0; i < outputs.Length; i++)
        {
            float diff = outputs[i] - targets[i];
            loss += diff * diff;
        }
        return loss / outputs.Length;
    }
```

**Purpose**: Calculate Mean Squared Error (MSE) between predicted and target Q-values.

**Loss Function**:  

$$\mathcal{L}(w) = \frac{1}{n} \sum_{i=0}^{n-1} \left[Q_w(s,a_i) - \left(r_i + \gamma \max_{a'} Q_w(s', a')\right)\right]^2$$

Simplified MSE form:  

$$\text{MSE} = \frac{1}{n} \sum_{i=0}^{n-1} (\text{output}_i - \text{target}_i)^2$$

**Interpretation**:
- Loss = 0: Perfect Q-value predictions
- Loss > 0: Gap between predicted and target (training signal)
- Monitor loss: Should decrease as network learns

---

### DeepQNetwork Class: Properties

```csharp
public class DeepQNetwork
{
    #region Experience structure
    public struct Experience
    {
        public float[] state;
        public int action;
        public float reward;
        public float[] nextState;
        public bool done;

        public Experience(float[] state, int action, float reward, float[] nextState, bool done)
        {
            this.state = state;
            this.action = action;
            this.reward = reward;
            this.nextState = nextState;
            this.done = done;
        }
    }
    #endregion
```

**Experience Structure**: Stores a single (s, a, r, s', done) tuple.

---

### Method: Constructor

```csharp
    public DeepQNetwork(int inputSize, int hiddenSize, int outputSize)
    {
        this.inputSize = inputSize;
        this.hiddenSize = hiddenSize;
        this.outputSize = outputSize;
        weights1 = new float[inputSize, hiddenSize];
        bias1 = new float[hiddenSize];
        weights2 = new float[hiddenSize, outputSize];
        bias2 = new float[outputSize];
        Randomize(weights1, inputSize, hiddenSize);
        Randomize(weights2, hiddenSize, outputSize);
    }
```

**Purpose**: Allocate and initialize network weights.

Same as AIBot_NN but with **Xavier initialization** for better convergence.

---

### Method: Randomize (Xavier Initialization)

```csharp
    private void Randomize(float[,] weights, int input, int output)
    {
        for (int i = 0; i < weights.GetLength(0); i++)
            for (int j = 0; j < weights.GetLength(1); j++)
            {
                // Using Xavier initialization
                int fanIn = input;
                int fanOut = output;
                float limit = Mathf.Sqrt(6f / (fanIn + fanOut));
                weights[i, j] = (float)(rand.NextDouble() * (limit - (-limit)) + (-limit));
            }
    }
```

**Purpose**: Initialize weights carefully (not uniform random).

**Xavier (Glorot) Initialization**:  

$$w_{ij} \sim \text{Uniform}\left[-\sqrt{\frac{6}{n_{\text{in}} + n_{\text{out}}}}, \sqrt{\frac{6}{n_{\text{in}} + n_{\text{out}}}}\right]$$

With limit $= \sqrt{\frac{6}{n_{\text{in}} + n_{\text{out}}}}$  
- Prevents saturation in tanh activation
- Enables faster convergence than uniform [−1, 1]
- Adapts initialization range based on layer width

**Benefits**:
- Prevents saturation (tanh activation)
- Faster convergence than uniform [−1, 1]
- Adjusts range based on layer size

---

### Method: Forward

```csharp
    public float[] Forward(float[] input)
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
        }
        return output;
    }
```

**Purpose**: Compute Q-values for all actions (forward pass).

**Hidden Layer**:  

$$h_j = \tanh\left(b_j^{(1)} + \sum_{i=0}^{n_{\text{in}}} w_{ij}^{(1)} x_i\right), \quad j = 1, \ldots, n_h$$

**Output Layer (Q-values)**:  

$$Q(s,a) = b^{(2)} + W^{(2)} h$$

Architecture: 4 → 16 → 5 (no activation on output layer)
- Output can be any value ℝ (Q-values unbounded)

---

### Method: ChooseAction (Epsilon-Greedy)

```csharp
    public int ChooseAction(float[] state, float epsilon)
    {
        if (rand.NextDouble() < epsilon)
            return rand.Next(0, outputSize);

        float[] qValues = Forward(state);
        int maxAction = 0;
        float maxValue = qValues[0];
        for (int i = 1; i < qValues.Length; i++)
        {
            if (qValues[i] > maxValue)
            {
                maxValue = qValues[i];
                maxAction = i;
            }
        }
        return maxAction;
    }
```

**Purpose**: Select action using epsilon-greedy policy.

**Color-Coded Policy Logic**:  

$$
a^* =
\begin{cases}
\text{sample uniformly from } \mathcal{A} & \text{with probability } \varepsilon \\
\arg\max_a Q_w(s, a) & \text{with probability } 1 - \varepsilon
\end{cases}
$$

**Example**:
```
ε = 0.1, state = [0.5, 0.3, 45°, 0.8]

Forward(state) → Q-values: [1.2, 0.5, −0.3, 0.8, 1.5]
maxAction = 4 (Q_skill = 1.5)

With 90% probability: return 4 (Skill action)
With 10% probability: return random ∈ [0, 4]  (Explore)
```

---

### Method: Train (Q-Learning)

```csharp
    public void Train(List<DeepQNetwork.Experience> replayBuffer, int batchSize, float learningRate, float discountFactor)
    {
        for (int i = 0; i < batchSize; i++)
        {
            int idx = rand.Next(replayBuffer.Count);
            var exp = replayBuffer[idx];

            float[] qValues = Forward(exp.state);
            float[] nextQValues = Forward(exp.nextState);
            float target = exp.reward;
            if (!exp.done)
                target += discountFactor * Mathf.Max(nextQValues);

            float[] dOutput = new float[outputSize];
            for (int j = 0; j < outputSize; j++)
                dOutput[j] = j == exp.action ? (qValues[j] - target) : 0f;

            float[] hidden = new float[hiddenSize];
            for (int j = 0; j < hiddenSize; j++)
            {
                hidden[j] = bias1[j];
                for (int k = 0; k < inputSize; k++)
                    hidden[j] += exp.state[k] * weights1[k, j];
                hidden[j] = MathF.Tanh(hidden[j]);
            }

            float[] dHidden = new float[hiddenSize];
            for (int j = 0; j < hiddenSize; j++)
            {
                float error = 0f;
                for (int k = 0; k < outputSize; k++)
                    error += dOutput[k] * weights2[j, k];
                dHidden[j] = error * (1 - hidden[j] * hidden[j]);
            }

            for (int j = 0; j < hiddenSize; j++)
                for (int k = 0; k < outputSize; k++)
                    weights2[j, k] -= learningRate * dOutput[k] * hidden[j];

            for (int j = 0; j < outputSize; j++)
                bias2[j] -= learningRate * dOutput[j];

            for (int j = 0; j < inputSize; j++)
                for (int k = 0; k < hiddenSize; k++)
                    weights1[j, k] -= learningRate * dHidden[k] * exp.state[j];

            for (int j = 0; j < hiddenSize; j++)
                bias1[j] -= learningRate * dHidden[j];
        }
    }
```

**Purpose**: Train network on mini-batch from replay buffer (Q-learning).

**Process** (per experience):

**Step 1: Forward on current state**
```
qValues = Forward(exp.state)
```

**Step 2: Forward on next state**
```
nextQValues = Forward(exp.nextState)
```

**Step 3: Compute Q-learning target**
```
If done:
    target = reward  (terminal state)
Else:
    target = reward + 0.99 × max(nextQValues)  (Bellman)
```

**Step 4: Create output error (only for taken action)**
```
dOutput[j] = 0 for all j
dOutput[action] = qValues[action] − target
(Only compute gradient for the action taken!)
```

**Step 5: Backpropagation**
- Same as AIBot_NN: compute hidden errors, update weights
- Chain rule: propagate dOutput backward

**Step 6: Update weights**
```
weights2[j,k] -= lr × dOutput[k] × hidden[j]
bias2[j] -= lr × dOutput[j]
weights1[j,k] -= lr × dHidden[k] × state[j]
bias1[j] -= lr × dHidden[j]
```

> [!NOTE]
> **Key difference from supervised learning**: Only one Q-value trained (the action taken). Other Q-values remain unchanged. This is essential for Q-learning stability.

---

### Method: Save & Load

```csharp
    public void Save(string path)
    {
        NetworkData d = new()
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

    public static DeepQNetwork Load(string path)
    {
        TextAsset model = Resources.Load<TextAsset>(path);
        if (model == null)
            throw new FileNotFoundException(path);

        NetworkData d = JsonUtility.FromJson<NetworkData>(model.text);
        DeepQNetwork dqn = new DeepQNetwork(d.inputSize, d.hiddenSize, d.outputSize);
        dqn.Unflatten(d.w1, dqn.weights1);
        dqn.Unflatten(d.w2, dqn.weights2);
        dqn.bias1 = (float[])d.b1.Clone();
        dqn.bias2 = (float[])d.b2.Clone();
        return dqn;
    }
```

**Purpose**: Serialize/deserialize network to JSON (same as AIBot_NN).

---

## Q-Learning Algorithm Visualization

### Bellman Equation & Learning Update

$$Q^\*(s,a) = E[r + \gamma \max_{a'} Q^\*(s',a')]$$

Interpretation

- $Q^{*}(s,a)$ = expected cumulative **discounted reward**
- Starting from state $s$, taking action $a$
- Then following the **optimal policy thereafter**
- $r$ = immediate reward (environment feedback)
- $\gamma = 0.99$ = discount factor (weights future rewards)
- $\max_{a'} Q^{*}(s',a')$ = best Q-value from the **next state**
---

### Key Insight

**Q-values satisfy a recursive relationship.**

If we know the optimal value of the next state:

$$
Q^*(s',a')
$$

we can compute the current value:

$$
Q^*(s,a)
$$

This recursive relationship is known as the **Bellman Optimality Equation**.

---

### Neural Network Approximation

In practice we **do not know \(Q^*\)**, so we approximate it with a neural network:

$$
Q_w(s,a) \approx Q^*(s,a)
$$

Where:

- \(w\) = neural network parameters (weights)
- Training adjusts \(w\) using **gradient descent**

The network learns to approximate the optimal Q-function by minimizing the **temporal-difference error**.

---

### Intuition (Game AI Perspective)

```
Current State (s)
      │
      ▼
Take Action (a)
      │
      ▼
Receive Reward (r)
      │
      ▼
Look at Best Future Action Value
max Q(s', a')
```

Over time the algorithm learns:

```
good actions → higher Q-values
bad actions  → lower Q-values
```

## Training From Experience Replay

For each experience \((s, a, r, s', done)\):

### 1. Forward current state

$$
Q_w(s) = [Q_0, Q_1, Q_2, Q_3, Q_4]
$$

### 2. Forward next state

$$
Q_w(s') = [Q'_0, Q'_1, Q'_2, Q'_3, Q'_4]
$$

### 3. Compute Bellman target

$$
y_a =
\begin{cases}
r & \text{if done} \\
r + \gamma \max_{a'} Q_w(s', a') & \text{otherwise}
\end{cases}
$$

### 4. Create target vector

$$
y = Q_w(s)
$$

Then update only the chosen action index:

$$
y_a \leftarrow \text{target}
$$

### 5. Loss computation

$$
L = \text{MSE}(Q_w(s), y)
$$

### 6. Gradient

$$
\frac{\partial L}{\partial w} \propto Q_w(s)[a] - y_a
$$

### 7. Weight update

$$
w \leftarrow w - \alpha \frac{\partial L}{\partial w}
$$

---

### Mini-Batch Training

Repeat this process for **64 random samples** from the replay buffer:

```
Sample 64 experiences
       │
       ▼
Compute Q(s) and Q(s')
       │
       ▼
Compute Bellman targets
       │
       ▼
Calculate MSE loss
       │
       ▼
Backpropagate gradients
       │
       ▼
Update network weights
```

### Experience Replay Benefits Visualization

```
WITHOUT EXPERIENCE REPLAY:
──────────────────────────
Frame 1: State S1 → Action A1 → Reward → S2
         Learn from single (S1, A1, R, S2)
         Loss = (Q(S1,A1) − target)²
         Update weights based on 1 sample
         
Frame 2: State S2 → Action A2 → Reward → S3
         Frames S1 and S2 are similar (temporal correlation)
         Network sees similar correlated samples
         Risk: Overfitting to specific trajectory
         Catastrophic forgetting possible

WITH EXPERIENCE REPLAY:
───────────────────────
Frame 1-100: Collect 100 experiences in buffer
Batch train: Sample 64 random experiences
             ├─ Experience #47: S47 A47 R S48
             ├─ Experience #92: S92 A92 R S93
             ├─ Experience #13: S13 A13 R S14
             └─ ... 61 more
             
             Train batch of 64 (randomly ordered)
             
Benefits:
├─ Breaks temporal correlation
├─ More diverse training signal
├─ Reuses valuable experiences multiple times
├─ Stabilizes training (mini-batch effect)
└─ Better generalization
```

### Epsilon-Greedy Exploration Strategy

```
EXPLORATION vs EXPLOITATION TRADE-OFF
────────────────────────────────────

ε = 0.1 (10% exploration, 90% exploitation)

Frame 1:  random() = 0.07 < 0.1 → EXPLORE: Pick random action 3 (Dash)
          Even if Q-values say [1.2, 0.5, -0.3, 0.8, 1.5] (Skill best)
          Learn what happens with unexpected Dash action
          
Frame 2:  random() = 0.62 > 0.1 → EXPLOIT: Pick argmax Q (Skill, Q=1.5)
          Follow learned best policy
          
Frame 3:  random() = 0.04 < 0.1 → EXPLORE: Try random action 0 (Accel)
          Discover new strategy sometimes

BENEFITS:
├─ Continuous exploration (never fully converge to local optimum)
├─ Discover new strategies (not just greedy)
├─ Balance: ~90% follow learned policy, ~10% try random
└─ Can adjust ε: Start high (0.5), decay to low (0.05)
```

---

## Q-Learning Training Loop Example

### Step-by-Step Real Example

```
SCENARIO: Robot near enemy (angle=30°, dist=0.8)

Frame 1: INITIAL STATE
─────────────────────

State: [0.5, 0.3, 30°, 0.8]
Q-values: [0.8, 0.6, -0.2, 1.2, 0.5]
Choose: argmax = 3 (Dash, Q=1.2)
Execute: DashAction
Reward: 0.5 (for good alignment + movement)

Store: (
  state=[0.5, 0.3, 30°, 0.8],
  action=3,
  reward=0.5,
  nextState=[0.55, 0.25, 20°, 0.6],
  done=false
)

Frame 2: NEXT STATE (after Dash executes)
─────────────────────────

State: [0.55, 0.25, 20°, 0.6]
Q-values: [0.9, 0.7, -0.1, 1.4, 0.6]
(Slightly different, but network improving!)
Choose: epsilon-greedy → exploit argmax = 3 (Dash Q=1.4)

TRAINING ON LATEST EXPERIENCE:
─────────────────────────────

exp = Experience(
  state=[0.5, 0.3, 30°, 0.8],
  action=3,
  reward=0.5,
  nextState=[0.55, 0.25, 20°, 0.6],
  done=false
)

Forward current:
  Q(state) = [0.8, 0.6, -0.2, 1.2, 0.5]

Forward next:
  Q(nextState) = [0.9, 0.7, -0.1, 1.4, 0.6]

Bellman target:
  max Q(nextState) = 1.4
  target = 0.5 + 0.99 × 1.4 = 0.5 + 1.386 = 1.886

Create targets (copy Q-values):
  targets = [0.8, 0.6, -0.2, 1.2, 0.5]
  targets[3] = 1.886  (Update Dash Q-value)
  targets = [0.8, 0.6, -0.2, 1.886, 0.5]

Compute loss (per action):
  dOutput[0] = 0   (unchanged)
  dOutput[1] = 0   (unchanged)
  dOutput[2] = 0   (unchanged)
  dOutput[3] = 1.2 − 1.886 = -0.686  (ERROR!!)
  dOutput[4] = 0   (unchanged)

Update hidden layer gradients via backprop:
  ∂hidden[j]/∂weights2 ∝ dOutput[3]
  
Update weights:
  weights2[j, 3] -= 0.01 × (-0.686) × hidden[j]
                 = 0.01 × 0.686 × hidden[j]  (weights increase!)
  
Interpretation:
  ├─ Network predicted Q(Dash) = 1.2
  ├─ Target Q(Dash) = 1.886 (better than predicted!)
  ├─ Network should predict HIGHER Dash value next time
  ├─ Weights increased to increase Dash output
  └─ Learning! Network improving toward optimal policy

NEXT FRAME:
──────────
After weight updates, Q-values change:
  Q(state=[0.5, 0.3, 30°, 0.8]) → [..., 1.3, ...]
  (Dash Q increased from 1.2 to 1.3!)
```

---

## Temporal Difference (TD) Error

The key learning signal in Q-learning is the **Temporal Difference error**.

It measures how different the predicted value is from the Bellman target.

$$
\delta = y_a - Q_w(s,a)
$$

Where:

- $y_a$ = Bellman target
- $Q_w(s,a)$ = predicted Q-value

The loss function becomes:

$$
\mathcal{L} = \frac{1}{2} \delta^2
$$

This means the network tries to minimize:

```
prediction error = target value - predicted value
```

Over time:

```
TD error → 0
```

which means the network predictions match the Bellman equation.

**Understanding TD Error**:
- **Large $\delta$**: Network prediction far from target (high error, lots to learn)
- **Small $\delta$**: Network prediction close to target (low error, nearly converged)
- **$\delta$ → 0**: Perfect convergence, network has learned optimal Q-values

This TD error is also used in prioritized experience replay to determine which experiences are most important to learn from.

---

## Improvement

### Potential Improvements

#### Improvement 1: Target Network (Stabilize Learning)

**Current Issue**: Network updating same weights used to compute targets. Can cause oscillations/divergence.

**Solution**:

```csharp
public class ImprovedDQN : DeepQNetwork
{
    private DeepQNetwork targetNetwork;  // Separate network for computing targets
    private int updateInterval = 10;     // Update target every 10 training steps
    private int steps = 0;
    
    public ImprovedDQN(int input, int hidden, int output) : base(input, hidden, output)
    {
        // Create target network (copy of current)
        targetNetwork = new DeepQNetwork(input, hidden, output);
        CopyWeights(targetNetwork);
    }
    
    public void Train(List<Experience> buffer, int batchSize, float lr, float gamma)
    {
        for (int i = 0; i < batchSize; i++)
        {
            var exp = buffer[rand.Next(buffer.Count)];
            
            float[] qValues = Forward(exp.state);
            float[] nextQValues = targetNetwork.Forward(exp.nextState);  // Use TARGET network!
            //                      ^^^^^^^^^^^^^^
            float target = exp.reward;
            if (!exp.done)
                target += gamma * Mathf.Max(nextQValues);
            
            // ... rest of training ...
        }
        
        // Periodically update target network
        steps++;
        if (steps % updateInterval == 0)
        {
            CopyWeights(targetNetwork);
            Logger.Info("Target network updated");
        }
    }
    
    private void CopyWeights(DeepQNetwork target)
    {
        // Copy current network's weights to target
        // (Implementation: copy w1, w2, b1, b2 arrays)
    }
}
```

**Benefits**:
- **Separates prediction from target**: Uses frozen network for target computation
- **Reduces oscillations**: Target $y_a$ fixed for $C$ training steps
- **Stabilizes convergence**: Decouples feedback loop between $Q_w$ and $y_a$
- **Theoretical guarantee**: Improves off-policy convergence under mild conditions

**Target Computation** (with separate network):
$$y_a = r + \gamma \max_{a'} Q_w^{-}(s', a')$$
Where $Q_w^{-}$ is the frozen target network (updated every $C$ steps)

---

#### Improvement 2: Prioritized Experience Replay (Learn from Important Experiences)

**Current Issue**: Sample uniformly from replay buffer. Important experiences (large errors) sampled equally as trivial ones.

**Solution**:

```csharp
public class PrioritizedReplayBuffer
{
    private List<Experience> buffer;
    private List<float> priorities;  // Error magnitudes
    
    public void Add(Experience exp, float error)
    {
        buffer.Add(exp);
        priorities.Add(Mathf.Abs(error) + 0.01f);  // ε=0.01 for stability
    }
    
    public Experience Sample()
    {
        // Sample with probability ∝ error magnitude
        float totalPriority = priorities.Sum();
        float rand = Random.value * totalPriority;
        float sum = 0f;
        
        for (int i = 0; i < buffer.Count; i++)
        {
            sum += priorities[i];
            if (sum >= rand)
                return buffer[i];
        }
        
        return buffer[buffer.Count - 1];
    }
    
    public void UpdatePriority(int idx, float error)
    {
        priorities[idx] = Mathf.Abs(error) + 0.01f;
    }
}

// In training:
float error = qValues[exp.action] − target;
buffer.UpdatePriority(sampleIdx, error);
```

**Priority Sampling Weight**:
$$P(i) = \frac{|\delta_i| + \varepsilon}{\sum_j (|\delta_j| + \varepsilon)}$$
Where $\delta_i = Q(s_i, a_i) - y_i$ is the temporal difference (TD) error

**Key Benefits**:
- **Focus on hard examples**: High-error experiences sampled more frequently
- **Faster convergence**: Network spends more compute on challenging transitions
- **Effective**: ~2-4× speedup in practice
- **Trade-off**: Higher memory + computational cost for priority maintenance

---

#### Improvement 3: Reward Clipping & Normalization (Prevent Instability)

**Current Issue**: Reward range very large (can be −2 to +2.5). Causes large gradients, training instability.

**Solution**:

```csharp
float CalculateRewardClipped(float angle, float dist)
{
    float raw_reward = CalculateReward(angle, dist);
    
    // Clip reward to [−1, 1] (standard practice)
    float clipped = Mathf.Clamp(raw_reward, -1f, 1f);
    
    // OR: Sign clipping (only care about direction)
    float sign_clipped = Mathf.Sign(raw_reward);  // {−1, 0, +1}
    
    return clipped;
}

// In ThinkAndAct:
float reward = CalculateRewardClipped(angle, distanceNormalized);
// ...
replayBuffer.Add(new Experience(..., reward, ...));
```

**Reward Clipping Formula**:
$$r'(s,a) = \text{clip}(r(s,a), -1, +1) = \max(-1, \min(r(s,a), +1))$$

**Or Sign-Based Clipping (more extreme):**

$$
r'(s,a) =
\text{sign}(r(s,a)) =
\begin{cases}
-1 & r < 0 \\
0 & r = 0 \\
+1 & r > 0
\end{cases}
$$

**Benefits**:
- **Bounded gradients**: $\frac{\partial \mathcal{L}}{\partial w}$ remains stable
- **Prevents dominance**: No single reward dominates loss landscape
- **Relative learning**: Network learns reward signal ratios, not absolute magnitudes
- **Empirical**: Reduces training instability, improves convergence

---

### Do's & Don'ts

#### Do's

> [!NOTE]
> **1. Always seed random number generator for reproducibility**  
> Training should be reproducible. Without seeding, different runs diverge.
>
> ```csharp
> // BAD: Random seed each run
> private System.Random rand = new();  // Time-based seed
> // Each run explores different experiences → inconsistent learning
>
> // GOOD: Fixed seed
> private System.Random rand = new System.Random(42);  // Fixed seed
> // Each run explores same sequence → reproducible results
> // After initial validation, remove seed for production
> ```
> 
> **2. Always monitor reward trends to detect learning**  
> Plot rewards over time to validate training is working.
>
> ```csharp
> // GOOD: Log cumulative reward per episode
> private float episodeReward = 0f;
> 
> public override void OnBotUpdate()
> {
>     float reward = CalculateReward(...);
>     episodeReward += reward;
>     
>     // ... rest of update ...
> }
> 
> void ResetEpisode()
> {
>     Logger.Info($"Episode {totalEpisodes}: Cumulative reward = {episodeReward:F2}");
>     episodeReward = 0f;  // Reset for next episode
> }
> 
> // Plot csvLog:
> // Episode 1: +5.2
> // Episode 2: +6.1  (improving!)
> // Episode 3: +7.8  (trending up = learning)
> ```
>
> **3. Balance exploration (ε) and exploitation early vs late training**  
> Start with high exploration, gradually decrease (ε-decay).
>
> **Epsilon Decay Schedule**:
> $$\varepsilon_t = \varepsilon_0 \cdot \lambda^t, \quad \text{where } \varepsilon_0 = 0.1, \lambda = 0.995$$
> 
> This gives: $\varepsilon_{100} = 0.1 \cdot (0.995)^{100} \approx 0.06$
>
> ```csharp
> // GOOD: Decay epsilon over episodes
> public float epsilonDecay = 0.995f;
> 
> void ResetEpisode()
> {
>     epsilon *= epsilonDecay;
>     epsilon = Mathf.Max(epsilon, 0.01f);  // Floor at 0.01
>     Logger.Info($"Episode {totalEpisodes}: ε = {epsilon:F3}");
> }
> 
> // Episode 0: ε = 0.1 → 10% random (explore aggressively)
> // Episode 50: ε ≈ 0.06 → 6% random (balance exploration/exploitation)
> // Episode 100: ε ≈ 0.04 → 4% random (mostly greedy)
> ```
>

#### Don'ts

> [!CAUTION]
> **1. Don't use raw game rewards directly (reward engineering required)**  
> Sparse rewards prevent learning. Network needs dense signal.
>
> **Sparse Reward Problem** (BAD):
> $$r(\\text{end-of-game}) = \\{ +1 \\text{ if win }, -1 \\text{ if loss } \\}$$
> - Only 1-2 rewards per episode (~10 seconds = ~100 frames)
> - Credit assignment impossible: Which of 100 actions led to win?
> - Agent can't learn meaningful policy from this signal
>
> **Dense Reward Solution** (GOOD):
> $$r(s,a) = r_{\\text{approach}} + r_{\\text{align}} + r_{\\text{action}} + r_{\\text{outcome}}$$
> - Reward every frame: Dense signal guides learning
> - Agent knows immediately which actions help/hurt
> - Enables credit assignment and policy discovery
>
> 
> **2. Don't train indefinitely without validation (overfitting risk)**  
> Networks can learn game-specific patterns that don't generalize.
>
> ```csharp
> // GOOD: Monitor training metrics, stop if plateauing
> void ResetEpisode()
> {
>     // Track moving average of rewards
>     rewardMA = 0.9f * rewardMA + 0.1f * episodeReward;
>     
>     if (totalEpisodes % 10 == 0)
>         Logger.Info($"Reward MA = {rewardMA:F2}");
>     
>     // Stop if no improvement for 20 episodes
>     if (totalEpisodes > 50 && rewardMA < bestReward - tolerance)
>     {
>         Logger.Info("No improvement. Consider stopping.");
>     }
> }
> ```
> 
> **3. Don't mix exploration and learning (causes instability)**  
> Using epsilon-greedy actions for training creates correlation between exploration and targets.
>
> **Off-Policy Learning** (CORRECT DQN approach):
>
> Train on **best actions**, not **executed actions**:
> $$y_a = r + \\gamma \\max_{a'} Q_w(s', a')$$
>
> This learns: "the optimal Q-value *would be* this if I took best action"  
> Decouples target from behavioral policy → more stable learning
>
> ```csharp
> int action = ChooseAction(state, epsilon);  // Exploratory (behavioral)
> Enqueue(action);  // Execute
> 
> // Train on best actions (off-policy)
> float target = reward + gamma * Mathf.Max(nextQ);  // max over all actions
> // Network learns optimal policy even if we explore
> ```
>

---

## Summary

**AIBot_DQN** demonstrates **Deep Reinforcement Learning via Q-Learning** using:

- ✅ Neural network as Q-function approximator
- ✅ Experience replay buffer for stable training
- ✅ Epsilon-greedy exploration strategy
- ✅ Bellman equation for Q-learning updates
- ✅ Custom reward shaping for policy guidance
- ✅ Mini-batch gradient descent training

---

**Strengths**:
- **Learns from feedback**: Improves through interaction (vs supervised imitation)
- **Discovers strategies**: Can find novel behaviors not in training set
- **Self-improving**: Generates own training signal (no labels needed)
- **End-to-end learning**: Direct mapping state→action rewards

**Limitations**:
- **Sample inefficiency**: Needs thousands of interactions to learn
- **Reward engineering**: Quality depends heavily on reward shaping
- **Unstable training**: Q-learning can diverge if not tuned carefully
- **Local optima**: May converge to suboptimal policies
- **Slow convergence**: Takes many episodes to learn good policy

**Comparison to Other Architectures**:
- **vs. AIBot_NN**: NN trains on imitation; DQN learns from environment feedback
- **vs. Classification**: Classification predicts fixed labels; DQN discovers optimal policy

---

## Formula Reference

### Core DQN Equations

**Bellman Optimality Equation** (Theoretical foundation):  

$$
Q^\*(s,a) =
\mathbb{E}\left[
r + \gamma \max_{a'} Q^*(s',a')
\right]
$$

**Network Learning Target** (Practical implementation):  

$$
y_a =
\begin{cases}
r & \text{if episode terminates} \\
r + \gamma \max_{a'} Q_w(s', a') & \text{otherwise}
\end{cases}
$$

**Loss Function** (Mean Squared Error):

$$
\mathcal{L}(w) = \frac{1}{n} \sum_{i=1}^{n} ( Q_w(s_i, a_i) - y_i )^2
$$

**Weight Update** (Gradient Descent):

$$
w_{t+1} = w_t - \alpha \,( Q_w(s,a) - y_a ) \frac{\partial Q_w(s,a)}{\partial w}
$$

---

### Policy & Exploration

**Epsilon-Greedy Policy** (Action Selection):  

$$
\pi(a|s) =
\begin{cases}
\text{uniform on } \mathcal{A} & \text{with prob } \varepsilon \\
\arg\max_a Q_w(s,a) & \text{with prob } 1-\varepsilon
\end{cases}
$$

**Epsilon Decay** (Exploration Schedule):  

$$
\varepsilon_t = \varepsilon_0 \cdot \lambda^t, \quad \varepsilon_0 = 0.1, \lambda = 0.995
$$

---

### Network Architecture

**Hidden Layer** (Tanh activation):

$$
h_j = \tanh\Bigl( b_j^{(1)} + \sum_{i=0}^{n_{\text{in}}} w_{ij}^{(1)} x_i \Bigr)
$$

**Output Layer** (Q-values, no activation):  

$$
Q(s,a) = b_a^{(2)} + \sum_{j=0}^{n_h} w_{ja}^{(2)} h_j
$$

**Xavier Initialization**:

$$
w_{ij} \sim \text{Uniform}\Bigl[-\sqrt{\frac{6}{n_{\text{in}} + n_{\text{out}}}}, \sqrt{\frac{6}{n_{\text{in}} + n_{\text{out}}}} \Bigr]
$$

---

### Reward Engineering

**Multi-Component Reward** (Dense shaping):

$$
r(s,a) = r_{\text{move}} + r_{\text{prox}} + r_{\text{align}} + r_{\text{ability}} + r_{\text{win}}
$$

**Movement Reward**:

$$
r_{\text{move}} = 0.01 \cdot \|\mathbf{v}\|
$$

**Proximity Reward**:

$$
r_{\text{prox}} = 2.0 \cdot (1 - d_{\text{norm}})
$$

**Alignment Reward**:

$$
r_{\text{align}} = 0.5 \cdot \Bigl( 1 - \frac{|\theta|}{180^\circ} \Bigr) - 0.1 \frac{|\theta|}{180^\circ}
$$

---

### Advanced Techniques

**Target Network Learning** (Stabilization):

$$
y_a = r + \gamma \max_{a'} Q_w^{-}(s', a')
$$

Where $Q_w^{-}$ is frozen target network (updated every $C$ steps)

**Prioritized Sampling Weight** (Learn from important experiences):

$$
P(i) = \frac{|\delta_i| + \varepsilon}{\sum_j (|\delta_j| + \varepsilon)}, \quad \delta_i = Q(s_i, a_i) - y_i
$$

**Reward Clipping** (Training stability):

$$
r'(s,a) = \text{clip}(r(s,a), -1, +1) = \max(-1, \min(r(s,a), +1))
$$

**Discounted Return** (Value function):

$$
G_t = \sum_{k=0}^{\infty} \gamma^k r_{t+k}
$$

</details>

<details>

<summary>PPO (Proximal Policy Optimization)</summary>

# AIBot_PPO

> [!NOTE]
> This doc is the explanation of `AIBot_PPO.cs`

## Overview

### Algorithm & Approach

**AIBot_PPO** is an advanced bot architecture using **Proximal Policy Optimization (PPO)**, a state-of-the-art **policy gradient reinforcement learning** algorithm. Unlike DQN (value-based), PPO learns a **policy** directly—probability distributions over actions. The key innovation: clipped objective function that prevents catastrophically large policy updates, enabling stable, sample-efficient learning.

PPO learns two networks simultaneously:
1. **Policy network**: state → action probabilities
2. **Value network**: state → expected future reward

Together they estimate **advantage** (reward − prediction), guiding the policy toward better actions.

#### Core Algorithm: Proximal Policy Optimization Pipeline

```
EPISODE COLLECTION (Full trajectory, ~10 seconds)
│
├─ Frame 0: INITIAL STATE
│  ├─ Extract state features (4 inputs)
│  ├─ Forward pass:
│  │  ├─ Policy network → [π₁, π₂, π₃, π₄, π₅] (action probabilities)
│  │  └─ Value network → V(s) (expected return)
│  ├─ Sample action: a ~ π(·|s)
│  ├─ Execute action
│  ├─ Observe reward r
│  └─ Store experience: (s, a, r, π_old)
│
├─ Frame 1-100: REPEAT
│  ├─ Update features
│  ├─ Get action probabilities & value
│  ├─ Calculate advantage: A = (r + γV(s')) − V(s)
│  ├─ Store: (s, a, r, π_old, A)
│  └─ Continue episode
│
└─ END OF EPISODE (timeout or terminal state)

POLICY OPTIMIZATION PHASE (After episode complete):
│
├─ Compute returns: G_t = Σ γᵏ r_{t+k}
│
├─ FOR EACH PPO EPOCH (15 epochs):
│  │
│  ├─ Shuffle episode buffer
│  ├─ FOR EACH MINI-BATCH (64 experiences):
│  │  │
│  │  ├─ Forward on batch states:
│  │  │  ├─ π_new = Forward(state) → new probabilities
│  │  │  └─ V_new = Value(state) → new value estimate
│  │  │
│  │  ├─ Compute probability ratio:
│  │  │  r_t = π_new(a) / π_old(a)
│  │  │  (How much policy changed)
│  │  │
│  │  ├─ CLIPPED OBJECTIVE (Core of PPO):
│  │  │  ┌─ Case 1: r_t ∈ [1−ε, 1+ε] (small change ≤20%)
│  │  │  │  Use normal gradient: r_t × A
│  │  │  │
│  │  │  ├─ Case 2: r_t < 1−ε (policy underestimates action)
│  │  │  │  Clip to: (1−ε) × A
│  │  │  │  (Prevent greedy overoptimistic updates)
│  │  │  │
│  │  │  └─ Case 3: r_t > 1+ε (policy overestimates action)
│  │  │     Clip to: (1+ε) × A
│  │  │     (Prevent huge exploratory jumps)
│  │  │
│  │  │  L_clip = -E[min(r_t × A, clip(r_t, 1−ε, 1+ε) × A)]
│  │  │
│  │  ├─ Value loss (MSE):
│  │  │  L_V = 0.3 × E[(V_new − G_t)²]
│  │  │
│  │  ├─ Entropy bonus (exploration):
│  │  │  L_ent = -0.02 × E[H(π_new)]
│  │  │  where H(π) = -Σ π(a) log π(a)
│  │  │
│  │  ├─ Total loss:
│  │  │  L_total = L_clip + L_V + L_ent
│  │  │
│  │  └─ Backpropagate & update weights on mini-batch
│  │
│  └─ Repeat for all mini-batches
│
└─ NEXT EPISODE with updated policy

KEY INSIGHT:
PPO balances three competing objectives:
├─ Policy improvement (via clipped objective)
├─ Value function accuracy (prediction quality)
└─ Exploration (entropy bonus)

Clip region [1−ε, 1+ε] automatically prevents oversized updates
```

#### Core Concepts

**Policy Gradient Methods**:
- Learn policy π(a|s) directly (vs Q-values in DQN)
- Update: θ ← θ + α∇ log π(a|s) × return
- Gradient points toward higher-reward actions
- Natural for discrete/continuous action spaces

**Clipped Surrogate Objective** (PPO's Key Innovation):  

$$L^{\text{CLIP}}(\theta) = \hat{\mathbb{E}}_t \left[ \min(r_t(\theta) \hat{A}_t, \text{clip}(r_t(\theta), 1-\epsilon, 1+\epsilon) \hat{A}_t) \right]$$

Where:
- $r_t(\theta) = \frac{\pi_\theta(a_t|s_t)}{\pi_{\text{old}}(a_t|s_t)}$ = importance sampling ratio
- $\hat{A}_t$ = advantage estimate
- $\epsilon = 0.2$ = clipping range (±20%)

**Benefits of Clipping**:
- Prevent huge policy updates (stability)
- Automatic trust region adaptation
- Sample-efficient learning

**Advantage Estimation**:
$$A(s,a) = R(s,a) - V(s)$$
- Quantifies "how much better/worse than average"
- Rewards above value: advantage > 0 (increase probability)
- Rewards below value: advantage < 0 (decrease probability)

**Two Networks**:
- **Policy network**: Outputs action probabilities
- **Value network**: Predicts expected return
- Jointly trained via advantage estimation

#### Training vs Inference Distinction

**Training Phase** (In-game):
```
Collect full episode:
├─ Each frame: state → π(·) + V(·) → sample action
├─ Store: (state, action, reward, π_old, value)
└─ Repeat until episode ends

After episode:
├─ Compute returns: G_t = Σγᵏrₜ₊ₖ
├─ For 15 epochs:
│  ├─ Sample mini-batch (64 experiences)
│  ├─ Forward new probabilities & values
│  ├─ Compute clipped objective
│  ├─ Backprop: Update both networks
│  └─ Repeat
└─ Start new episode with improved policy
```

**At Deployment** (After training):
```
Just sample from forward(state) first output (probabilities)
Select best action: argmax(π)
No training, no value network needed
```

#### Related Classes & Systems

| Class/System | Purpose |
|---|---|
| **AIBot_PPO** | Main bot: state extraction, action sampling, episode collection, training setup |
| **ProximalPolicyOptimization** | Networks: policy + value forward passes, clipped objective, PPO training |
| **Experience** | Trajectory memory: (state, action, reward, π_old, value, done) |
| **Episode Buffer** | List<Experience>: single episode trajectory for PPO training |
| **Advantage Function** | A(s,a) = return − V(s): measures action quality |
| **Clipped Loss** | min(r×A, clip(r)×A): prevents oversized updates |
| **Entropy Bonus** | -0.02×H(π): encourages exploration |
| **Policy Gradient** | ∇log π(a\|s)×A: stochastic policy improvement |

---

## Code Explanations

### AIBot_PPO Class: Bot Template Properties

```csharp
public class AIBot_PPO : Bot
{
    #region Bot Template Properties
    public override string ID => "Bot_PPO";
    public override SkillType DefaultSkillType => SkillType.Boost;
    private SumoAPI api;
    #endregion
```

**Properties**:
- **`ID`** ("Bot_PPO"): Bot identifier
- **`DefaultSkillType`** (Boost): Default skill ability
- **`api`**: Game API reference

---

### AIBot_PPO Fields: Configuration & Network

```csharp
    #region Configs Properties
    public bool loadModel = true;
    public bool saveModel = false;
    public string modelFileName = "PPO_Model";
    public string csvLogFileName = "PPO_LearningLog.csv";
    #endregion

    #region NN & PPO Properties
    public float clipEpsilon = 0.2f;
    public float learningRate = 0.01f;
    public float valueLossCoefficient = 0.3f;
    public float entropyCoefficient = 0.02f;
    public int ppoEpochs = 15;
    public int batchSize = 64;
    public float maxEpisodeTime = 10f;
    public int maxTotalEpisodes = 100;
    public int totalEpisodes = 0;
    public float angleThreshold = 10f;

    private ProximalPolicyOptimization PPO;
    private List<ProximalPolicyOptimization.Experience> episodeBuffer = new();
    private float[] lastState;
    private int lastAction;
    private int stepInEpisode = 0;
    private float timer = 0f;

    public int input = 4;
    public int hidden = 16;
    public int output = 5;
    #endregion
```

**PPO-Specific Parameters**:

- **`clipEpsilon`** (0.2): Clipping range
  - Ratio clipped to [1−0.2, 1+0.2] = [0.8, 1.2]
  - Prevents large policy updates (stability)
  - 0.1 = stricter (smaller updates)
  - 0.3 = looser (larger updates)

- **`valueLossCoefficient`** (0.3): Weight of value loss
  - $L_{\text{total}} = L_{\text{clip}} + 0.3 \times L_V + L_{\text{ent}}$
  - Higher = focus on value accuracy
  - Lower = focus on policy improvement

- **`entropyCoefficient`** (0.02): Exploration bonus
  - $L_{\text{ent}} = -0.02 \times H(\pi)$
  - Encourages stochastic actions (prevent premature convergence)
  - Higher = more exploration
  - Lower = more exploitation

- **`ppoEpochs`** (15): Training passes per episode
  - Reuse single episode 15 times
  - Higher = more training per experience (better sample efficiency)
  - Trade-off: more computation

- **`batchSize`** (64): Mini-batch size
  - Sample 64 experiences per gradient step
  - Stabilizes training (mini-batch effect)

- **`learningRate`** (0.01): Gradient descent step size

**Episode Management**:
- **`episodeBuffer`**: Stores entire episode trajectory
- **`lastState`**, **`lastAction`**: Cache for storing experiences
- **`stepInEpisode`**: Frame counter within episode
- **`timer`**: Episode time tracker

**Network Architecture**:
- **`input = 4`**: Features (posX, posY, angle, distNorm)
- **`hidden = 16`**: Hidden neurons (shared policy + value)
- **`output = 5`**: Action space size

---

### Method: OnBotInit

```csharp
    public override void OnBotInit(SumoAPI botAPI)
    {
        api = botAPI;
        string path = "ML/Models/RL/" + modelFileName;
        if (loadModel)
        {
            PPO = ProximalPolicyOptimization.Load(path);
            Logger.Info($"Loaded PPO from {path}");
        }
        else
        {
            PPO = new ProximalPolicyOptimization(input, hidden, output);
            Logger.Info("Created new PPO");
        }

        totalEpisodes = 0;
    }
```

**Purpose**: Initialize bot with PPO network.

---

### Method: OnBotUpdate (Main Loop)

```csharp
    public override void OnBotUpdate()
    {
        ThinkAndAct();
        Submit();

        timer += 0.1f;
        if (timer >= maxEpisodeTime)
        {
            ResetEpisode();
            Logger.Info($"Angle: {api.Angle():F2}, Dist: {api.Distance().magnitude:F2}, DistN: {api.DistanceNormalized():F2}");
            Logger.Info($"MyPos: {api.MyRobot.Position}, MyRot: {api.MyRobot.Rotation:F2}, EnemyPos: {api.EnemyRobot.Position}, EnemyRot: {api.EnemyRobot.Rotation:F2}");
        }
        if (totalEpisodes >= maxTotalEpisodes)
        {
#if UNITY_EDITOR
            UnityEditor.EditorApplication.isPlaying = false;
#endif
        }
    }
```

**Flow**:
1. **ThinkAndAct()**: State extraction, action sampling, reward calculation, experience storage
2. **Submit()**: Execute enqueued actions
3. **Timer management**: Track episode time
4. **Episode reset**: Every 10 seconds, triggers PPO training on entire trajectory
5. **Training termination**: Stop after 100 episodes

---

### Method: ThinkAndAct (Main Decision & Collection Loop)

```csharp
    private void ThinkAndAct()
    {
        float posX = Mathf.Clamp01(api.MyRobot.Position.x / api.BattleInfo.ArenaRadius);
        float posY = Mathf.Clamp01(api.MyRobot.Position.y / api.BattleInfo.ArenaRadius);
        float angle = api.Angle();
        float distanceNormalized = Mathf.Clamp01(api.DistanceNormalized());
        float angleInDur = Mathf.Abs(angle) / api.MyRobot.RotateSpeed;

        float[] state = new float[] { posX, posY, angle, distanceNormalized };
        
        // Forward pass: Get action probabilities AND value estimate
        (float[] probs, float value) = PPO.Forward(state);
        int action = SampleAction(probs);
        float reward = CalculateReward(angle, distanceNormalized);
        float entropy = CalculateEntropy(probs);

        bool done = api.Distance(api.MyRobot.Position, api.BattleInfo.ArenaPosition).magnitude > api.BattleInfo.ArenaRadius + 0.5f
                || api.Distance(api.EnemyRobot.Position, api.BattleInfo.ArenaPosition).magnitude > api.BattleInfo.ArenaRadius + 0.5f
                || api.BattleInfo.TimeLeft <= 0f || api.BattleInfo.CurrentState == BattleState.Battle_End;

        float advantage = 0f, clippedRatio = 0f, returnVal = reward;
        if (lastState != null)
        {
            float nextValue = done ? 0f : PPO.Forward(state).value;
            returnVal = reward + 0.99f * nextValue;
            advantage = returnVal - value;
            clippedRatio = Mathf.Clamp(probs[lastAction] / (episodeBuffer.Count > 0 ? episodeBuffer[episodeBuffer.Count - 1].oldProb + 1e-10f : 1f), 1f - clipEpsilon, 1f + clipEpsilon);
            episodeBuffer.Add(new ProximalPolicyOptimization.Experience(lastState, lastAction, reward, state, probs[lastAction], value, done));
        }

        // Perform Action
        if (action == 0 && Mathf.Abs(angle) <= angleThreshold)
            Enqueue(new AccelerateAction(InputType.Script));
        else if (action == 1 && angle > angleThreshold)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, Mathf.Max(0.1f, Mathf.Clamp01(angleInDur))));
        else if (action == 2 && angle < -angleThreshold)
            Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, Mathf.Max(0.1f, Mathf.Clamp01(angleInDur))));
        else if (action == 3 && Mathf.Abs(angle) <= angleThreshold && !api.MyRobot.IsDashOnCooldown)
            Enqueue(new DashAction(InputType.Script));
        else if (action == 4 && Mathf.Abs(angle) <= angleThreshold && !api.MyRobot.Skill.IsSkillOnCooldown)
            Enqueue(new SkillAction(InputType.Script));

        // Calculate loss for logging
        float policyLoss = 0f, valueLoss = 0f, totalLoss = 0f;
        if (episodeBuffer.Count > 0)
        {
            var lastExp = episodeBuffer[episodeBuffer.Count - 1];
            (policyLoss, valueLoss, totalLoss) = PPO.CalculateLoss(lastExp, probs, value, returnVal, clipEpsilon, valueLossCoefficient, entropyCoefficient);
        }

#if UNITY_EDITOR
        if (saveModel)
            LogPPOLearning(totalEpisodes, stepInEpisode, posX, posY, angle, distanceNormalized, probs, action, reward, entropy, policyLoss, valueLoss, totalLoss, advantage, clippedRatio, returnVal);
#endif

        lastState = state;
        lastAction = action;

        if (done || timer >= maxEpisodeTime)
        {
            if (episodeBuffer.Count > 0)
            {
                // TRAINING: Run PPO optimization on full episode
                PPO.Train(episodeBuffer, ppoEpochs, batchSize, clipEpsilon, learningRate, valueLossCoefficient, entropyCoefficient);
            }
            episodeBuffer.Clear();
            ResetEpisode();
        }
        stepInEpisode++;
    }
```

**Purpose**: Collect experience and train on complete episodes.

**Step 1: State Extraction**
```
posX, posY, angle, distanceNormalized
└─ Normalized features
```

**Step 2: Forward Pass (Key Difference from DQN)**
```csharp
(float[] probs, float value) = PPO.Forward(state);
//      ↓                          ↓
//   action probabilities    expected return
```

Unlike DQN's Q-values, PPO computes:
- **probs**: Probability distribution over 5 actions
- **value**: Single scalar V(s), expected cumulative reward

**Step 3: Sample Action** (Stochastic)
```csharp
int action = SampleAction(probs);
// Sample from multinomial distribution
// E.g., probs=[0.1, 0.3, 0.2, 0.25, 0.15]
// Could pick action 1 (30% probability)
```

Different from DQN's greedy argmax! **Stochasticity enables exploration**.

**Step 4: Execute & Observe**
```csharp
float reward = CalculateReward(angle, distanceNormalized);
bool done = (fell_off || enemy_fell || time_expired);
```

**Step 5: Compute Advantage** (Only if not first frame)
```csharp
if (lastState != null)
{
    // Bootstrapping: Use next state's value estimate
    float nextValue = done ? 0f : PPO.Forward(state).value;
    
    // Return (cumulative discounted reward with bootstrapping)
    returnVal = reward + 0.99f * nextValue;
    
    // Advantage: How much better than expected?
    advantage = returnVal - value;
    // > 0: Better than expected (increase action probability)
    // < 0: Worse than expected (decrease action probability)
    
    // Store experience
    episodeBuffer.Add(new Experience(
        lastState, 
        lastAction, 
        reward, 
        state, 
        probs[lastAction],  // OLD probability (for ratio)
        value,              // OLD value (for advantage)
        done
    ));
}
```

**Step 6: Execute Action** (Same as DQN)
```csharp
// Map action index to game actions
if (action == 0) Enqueue(new AccelerateAction(...));
// ... etc
```

**Step 7: Training Trigger**
```csharp
// At end of episode (or timeout):
if (done || timer >= maxEpisodeTime)
{
    // Run PPO training on entire trajectory
    PPO.Train(episodeBuffer, 15, 64, clipEpsilon, lr, ...);
    episodeBuffer.Clear();
    ResetEpisode();
}
```

**Key Insight**: PPO trains on entire episodes, not single transitions. Contrasts with DQN's continuous mini-batch updates.

> [!NOTE]
> **Episode collection vs training separation**: 
> - **Collect phase**: Just sample actions from current policy
> - **Training phase**: Optimize policy using clipped objective on accumulated trajectory
> 
> This separation enables stable, sample-efficient learning with reuse of single episode multiple times (15 epochs).

---

### Method: CalculateReward (Reward Shaping)

```csharp
    private float CalculateReward(float angle, float distNormalized)
    {
        float reward = 0f;
        BattleInfoAPI battleInfo = api.BattleInfo;
        SumoBotAPI myRobot = api.MyRobot;
        SumoBotAPI enemyRobot = api.EnemyRobot;
        float enemyDistance = api.Distance(enemyRobot.Position, battleInfo.ArenaPosition).magnitude;
        float myDistance = api.Distance(myRobot.Position, battleInfo.ArenaPosition).magnitude;
        float outThreshold = battleInfo.ArenaRadius + 0.4f;

        reward += (1 - Mathf.Abs(angle) / 180) * 2f;
        reward += (1 - distNormalized) * 2f;
        reward -= Mathf.Abs(angle) / 180 * 0.1f;

        float endReward = 0f;
        if (enemyDistance > outThreshold && enemyDistance > myDistance)
            endReward += 5f * 0.2f;

        reward += endReward;

        // Reward for using dash and skill
        if (myRobot.Skill.IsActive && Mathf.Abs(angle) < angleThreshold)
            reward += 0.5f;
        if (myRobot.IsDashOnCooldown && Mathf.Abs(angle) < angleThreshold)
            reward += 0.5f;

        return reward;
    }
```

**Same reward shaping as DQN**: Incentivize approaching, aligning, using abilities, pushing enemy off.

---

### Method: CalculateEntropy & SampleAction

```csharp
    private float CalculateEntropy(float[] probs)
    {
        float entropy = 0f;
        for (int i = 0; i < probs.Length; i++)
            if (probs[i] > 0)
                entropy -= probs[i] * Mathf.Log(probs[i]);
        return entropy;
    }

    private int SampleAction(float[] probs)
    {
        // Normalize probabilities (incase softmax failed)
        float sum = 0f;
        for (int i = 0; i < probs.Length; i++)
        {
            if (float.IsNaN(probs[i]) || probs[i] < 0)
                probs[i] = 0f;
            sum += probs[i];
        }
        
        if (sum <= 0)
        {
            // Reset to uniform if invalid
            for (int i = 0; i < probs.Length; i++)
                probs[i] = 1f / probs.Length;
            sum = 1f;
        }
        else
        {
            // Normalize to [0, 1]
            for (int i = 0; i < probs.Length; i++)
                probs[i] /= sum;
        }

        // Cumulative sum roulette wheel sampling
        float r = UnityEngine.Random.value;
        float cumulative = 0f;
        for (int i = 0; i < probs.Length; i++)
        {
            cumulative += probs[i];
            if (r <= cumulative)
                return i;
        }
        
        return probs.Length - 1;  // Fallback
    }
```

**Entropy**: Measure of policy randomness.
$$H(\pi) = -\sum_a \pi(a) \log \pi(a)$$
- High H (uniform π): Exploring many actions equally
- Low H (peaked π): Committed to few actions (exploitation)
- Entropy bonus prevents premature convergence

**Sampling**: Categorical distribution sampling (roulette wheel).

---

### ProximalPolicyOptimization Class: Forward Pass

```csharp
    public (float[] probs, float value) Forward(float[] input)
    {
        if (input.Length != inputSize)
            throw new ArgumentException($"Expected {inputSize} inputs, got {input.Length}");

        // Hidden layer (shared between policy and value)
        float[] hidden = new float[hiddenSize];
        for (int i = 0; i < hiddenSize; i++)
        {
            hidden[i] = bias1[i];
            for (int j = 0; j < inputSize; j++)
                hidden[i] += input[j] * weights1[j, i];
            hidden[i] = MathF.Tanh(hidden[i]);  // Activation
        }

        // Policy head (output action probabilities)
        float[] policyLogits = new float[outputSize];
        for (int i = 0; i < outputSize; i++)
        {
            policyLogits[i] = bias2[i];
            for (int j = 0; j < hiddenSize; j++)
                policyLogits[i] += hidden[j] * weights2[j, i];
        }
        
        // Softmax (normalize to probabilities)
        float[] probs = Softmax(policyLogits);

        // Value head (output single scalar)
        float value = biasValue;
        for (int i = 0; i < hiddenSize; i++)
            value += hidden[i] * weightsValue[i];

        return (probs, value);
    }
```

**Key Difference from DQN**: Two outputs!
- **Policy head**: 5 action probabilities (softmax)
- **Value head**: 1 value estimate (linear)

**Forward Computation**:
```
input [4] → weights1 [4×16] → hidden [16] → Tanh
                                    ├→ weights2 [16×5] → softmax → probs [5]
                                    └→ weightsValue [16] → value [1]
```

---

### Method: CalculateLoss (PPO Objective)

```csharp
    public (float policyLoss, float valueLoss, float totalLoss) CalculateLoss(Experience exp, float[] newProbs, float newValue, float returnVal, float clipEpsilon, float valueLossCoefficient, float entropyCoefficient)
    {
        // Probability ratio: How much did policy change?
        float ratio = newProbs[exp.action] / (exp.oldProb + 1e-10f);
        
        // Advantage (reward - value prediction)
        float advantage = returnVal - exp.value;

        // CLIPPED OBJECTIVE (Core of PPO)
        float unclippedObjective = ratio * advantage;
        float clippedObjective = Mathf.Clamp(ratio, 1 - clipEpsilon, 1 + clipEpsilon) * advantage;
        float policyLoss = -Mathf.Min(unclippedObjective, clippedObjective);

        // Value loss (MSE)
        float valueLoss = valueLossCoefficient * (newValue - returnVal) * (newValue - returnVal);

        // Entropy bonus (exploration)
        float entropy = CalculateEntropy(newProbs);
        float entropyLoss = -entropyCoefficient * entropy;

        // Total
        float totalLoss = policyLoss + valueLoss + entropyLoss;

        if (float.IsNaN(totalLoss) || float.IsInfinity(totalLoss))
            totalLoss = 0f;

        return (policyLoss, valueLoss, totalLoss);
    }
```

**Purpose**: Compute PPO's multi-component loss.

**Component 1: Clipped Policy Loss**
```csharp
// Probability ratio: 1.0 = no change, 1.5 = 50% increase
float ratio = newProbs[action] / oldProbs[action];

// Unclipped: ratio × advantage
// Clipped: Clamp ratio between [0.8, 1.2], then × advantage
// Min of both (conservative)
L_clip = min(ratio × A, clip(ratio) × A)
```

**Visualization**:
```
If advantage is POSITIVE (good action):
├─ ratio = 0.8: unclipped = 0.8×A, clipped = 0.8×A → use 0.8×A (safe)
├─ ratio = 1.0: unclipped = 1.0×A, clipped = 1.0×A → use 1.0×A (optimal)
├─ ratio = 1.2: unclipped = 1.2×A, clipped = 1.2×A → use 1.2×A (good)
└─ ratio = 2.0: unclipped = 2.0×A, clipped = 1.2×A → use 1.2×A (CLIPPED!)
              (Prevents overexploitation)

If advantage is NEGATIVE (bad action):
├─ ratio = 0.5: unclipped = 0.5×A, clipped = 0.8×A → use 0.5×A
├─ ratio = 1.0: unclipped = 1.0×A, clipped = 1.0×A → use 1.0×A
└─ ratio = 1.5: unclipped = 1.5×A, clipped = 1.2×A → use 1.2×A (CLIPPED!)
```

**Component 2: Value Loss**
```csharp
L_V = 0.3 × (V_new - G_t)²
// Penalizes inaccurate value predictions
```

**Component 3: Entropy Bonus**
```csharp
L_ent = -0.02 × H(π)
// Higher entropy = more bonus
// Encourages exploration (don't be too greedy)
```

**Total Loss**:
$$L = L_{\text{clip}} + 0.3 \times L_V - 0.02 \times H(\pi)$$

> [!NOTE]
> **Clipping intuition**: Prevents large policy updates. If unclipped ratio would be 2.5 (250% increase), clip to 1.2 (20% increase). Stabilizes training by trusting current policy more.

---

### Method: Train (PPO Optimization)

```csharp
    public void Train(List<Experience> buffer, int epochs, int batchSize, float clipEpsilon, float learningRate, float valueLossCoefficient, float entropyCoefficient)
    {
        // Precompute returns (cumulative discounted rewards)
        float[] returns = CalculateReturns(buffer);

        for (int epoch = 0; epoch < epochs; epoch++)
        {
            // Shuffle buffer for better mini-batch diversity
            for (int i = buffer.Count - 1; i > 0; i--)
            {
                int randomIndex = rand.Next(i + 1);
                (buffer[i], buffer[randomIndex]) = (buffer[randomIndex], buffer[i]);
            }

            // Train on mini-batches
            for (int batchStart = 0; batchStart < buffer.Count; batchStart += batchSize)
            {
                int batchEnd = Mathf.Min(batchStart + batchSize, buffer.Count);

                for (int idx = batchStart; idx < batchEnd; idx++)
                {
                    var exp = buffer[idx];
                    float[] newProbs = Forward(exp.state).probs;
                    float newValue = Forward(exp.state).value;
                    float returnVal = returns[idx];

                    // Compute loss
                    (float policyLoss, float valueLoss, float totalLoss) = 
                        CalculateLoss(exp, newProbs, newValue, returnVal, clipEpsilon, valueLossCoefficient, entropyCoefficient);

                    // Backpropagation (update weights)
                    BackpropagateAndUpdate(exp, newProbs, newValue, returns[idx], learningRate);
                }
            }
        }
    }

    private float[] CalculateReturns(List<Experience> buffer)
    {
        float[] returns = new float[buffer.Count];
        float nextReturn = 0f;
        
        for (int t = buffer.Count - 1; t >= 0; t--)
        {
            if (buffer[t].done)
                nextReturn = buffer[t].reward;
            else
                nextReturn = buffer[t].reward + 0.99f * nextReturn;
            
            returns[t] = nextReturn;
        }
        
        return returns;
    }
```

**Purpose**: Multi-epoch PPO training on episode trajectory.

**Process**:

**Step 1: Compute returns** (Cumulative bootstrapped rewards)
```
Frame T (last): G_T = r_T
Frame T-1:      G_{T-1} = r_{T-1} + 0.99 × G_T
Frame T-2:      G_{T-2} = r_{T-2} + 0.99 × G_{T-1}
...
Frame 0 (first): G_0 = r_0 + 0.99 × G_1
```

**Step 2: For 15 epochs**
```
for epoch in 1..15:
    Shuffle buffer (break temporal correlation)
    
    For each mini-batch (64 experiences):
        For each experience in batch:
            Forward(state) → new probabilities & value
            Compute clipped loss
            Backpropagate gradient
            Update weights via SGD: w ← w - lr × ∇L
```

**Advantage of multi-epoch training**:
- Reuse single episode multiple times
- More stable than single-pass updates
- Sample-efficient (fewer episodes needed)

---

## PPO Algorithm Visualization

### Clipped Objective Behavior

```
ADVANTAGE = +1.0 (Good action, reward exceeded value)
──────────────────────────────────────────────────

Probability Ratio (how much policy changed):
│
│ Clipped Surrogate Loss
│ ┌─────────────────────┐
│ │                     │ (Flat region, ratio clipped)
│ │                     │
└─┼─────────────────────┼────────────────── ratio
 0.8  1.0  1.2  1.5  2.0  2.5  3.0

Behavior:
├─ ratio < 0.8: Unclipped loss smaller → use it (policy decreased too much)
├─ 0.8 ≤ ratio ≤ 1.2: No clipping needed (small changes are free)
│                     └─ Gradient flows normally
├─ ratio > 1.2: Clipped loss smaller → use it (policy increased too much)
│               └─ Prevents greedy exploitation (STABLE!)
└─ Natural "trust region" emerges without explicit constraints


ADVANTAGE = -1.0 (Bad action, reward below value)
──────────────────────────────────────────────────

Probability Ratio effect reversed, but clipping still prevents
policy from increasing probability of bad actions too aggressively
```

### Episode Training Cycle

```
TRAINING FLOW:
──────────────

Episode Collection (100 frames, ~10 seconds)
│
├─ Frame 0:   State S₀ → Forward → π(S₀), V(S₀)
│             Sample action A₀ ~ π
│             Reward r₀
│             Store: (S₀, A₀, r₀, π_old, V)
│
├─ Frame 1:   State S₁ → Forward → π_new(S₁), V_new(S₁)
│             Compute Return: G₁ = r₁ + 0.99×V_new(S₁)
│             Advantage: A₁ = G₁ - V(S₀)
│             Store: (S₁, A₁, r₁, π_old, V)
│
├─ Frame 2-99: Continue collecting
│
└─ Frame 100: Episode ends (timeout/collision)
             Compute all Returns backward

OPTIMIZATION PHASE (15 epochs × 64-batch gradient updates)
│
├─ Epoch 1:
│  ├─ Shuffle buffer
│  ├─ Batch 1 (exp 0-63):   Compute clipped loss, backprop, update
│  ├─ Batch 2 (exp 64-127): Compute clipped loss, backprop, update
│  └─ Batch 3 (exp 128+):   Compute clipped loss, backprop, update
│
├─ Epoch 2-14: Repeat (reuse same data, different shuffles)
│
└─ Epoch 15: Final refinement

START NEW EPISODE with improved policy
```

### Comparison: PPO vs DQN Training

```
DQN:
├─ Collection: Store experience, immediately train if buffer ≥ 64
├─ Training: Mini-batch gradient from replay buffer
├─ Update frequency: Every frame (or after ~64 transitions)
├─ Data reuse: Store up to 10,000 experiences
└─ Issue: Can overfit to recent correlations

PPO:
├─ Collection: Accumulate full episode trajectory
├─ Training: Wait for episode to end, then train on trajectory
├─ Update frequency: Batch of 15 epochs after episode
├─ Data reuse: Same episode traversed 15×, different shuffles
└─ Benefit: Natural episode grouping, stable multi-epoch training
```

---

## Improvements

### Potential Improvements

#### Improvement 1: Learning Rate Scheduling (Improve Convergence)

**Current Issue**: Fixed learning rate 0.01 may be too high early (unstable) or too low late (slow convergence).

**Solution**:

```csharp
public class ImprovedPPO : ProximalPolicyOptimization
{
    private float initialLearningRate = 0.01f;
    private float minLearningRate = 0.0001f;
    private int totalTrainingSteps = 0;
    private int maxTrainingSteps = 100 * 500;  // 100 episodes × 500 steps avg
    
    public void TrainWithLRSchedule(List<Experience> buffer, int epochs, int batchSize, 
        float clipEpsilon, float valueLossCoefficient, float entropyCoefficient)
    {
        // Cosine annealing learning rate schedule
        float decayFraction = (float)totalTrainingSteps / maxTrainingSteps;
        float currentLR = minLearningRate + (initialLearningRate - minLearningRate) 
            * (1 + Mathf.Cos(Mathf.PI * decayFraction)) / 2;
        
        Logger.Info($"LR schedule: {currentLR:F6} (decay={decayFraction:F2})");
        
        // Training with scheduled LR
        for (int epoch = 0; epoch < epochs; epoch++)
        {
            // ... training loop with currentLR ...
        }
        
        totalTrainingSteps += buffer.Count;
    }
}

// Usage:
// Instead of: PPO.Train(buffer, 15, 64, ...)
// Use:        improvedPPO.TrainWithLRSchedule(buffer, 15, 64, ...)
```

**Schedule**:
```
Learning Rate
│
│ ╱╲         (Starts high for fast initial progress)
│╱  ╲        (Decays as training proceeds)
│    ╲╲      (Low at end for fine details)
└─────╲╲────────────── Episodes
       minLR
```

**Benefits**:
- Faster initial learning
- Finer tuning at end
- Better convergence

---

#### Improvement 2: Advantage Normalization (Stabilize Gradients)

**Current Issue**: Advantage values depend on reward scaling. Large advantages → large gradients → instability.

**Solution**:

```csharp
public void TrainWithAdvantageNormalization(List<Experience> buffer, int epochs, int batchSize, 
    float clipEpsilon, float learningRate, float valueLossCoefficient, float entropyCoefficient)
{
    float[] returns = CalculateReturns(buffer);
    
    // Compute advantages
    float[] advantages = new float[buffer.Count];
    for (int i = 0; i < buffer.Count; i++)
    {
        advantages[i] = returns[i] - buffer[i].value;
    }
    
    // Normalize advantages (zero mean, unit variance)
    float meanAdv = 0f;
    foreach (float a in advantages) meanAdv += a;
    meanAdv /= advantages.Length;
    
    float varAdv = 0f;
    foreach (float a in advantages) varAdv += (a - meanAdv) * (a - meanAdv);
    varAdv = Mathf.Sqrt(varAdv / advantages.Length);
    
    // Normalized advantages: (A - mean(A)) / std(A)
    for (int i = 0; i < advantages.Length; i++)
        advantages[i] = (advantages[i] - meanAdv) / (varAdv + 1e-8f);
    
    Logger.Info($"Advantage stats: mean={meanAdv:F3}, std={varAdv:F3}");
    
    // Training loop: Use normalized advantages instead of raw
    for (int epoch = 0; epoch < epochs; epoch++)
    {
        // ... training using advantages[i] instead of raw returns ...
    }
}
```

**Effect**:
```
Raw advantages:  [-50, -30, 100, 200, 150]  (scattered, large range)
After normalize: [-1.2, -0.8, 0.1, 1.5, 1.0] (zero mean, unit std)
                 └─ Gradient magnitudes consistent across episodes
```

**Benefits**:
- Stable gradients regardless of reward scaling
- Prevents advantage dominance
- Faster, more stable convergence

---

#### Improvement 3: Separate Actor-Critic Networks (Avoid Shared Bottleneck)

**Current Issue**: Policy and value networks share hidden layer. Competition for capacity (policy wants action discrimination, value wants return estimation).

**Solution**:

```csharp
public class SeparateActorCritic : ProximalPolicyOptimization
{
    // POLICY NETWORK (actor)
    private float[,] policyWeights1, policyWeights2;
    private float[] policyBias1, policyBias2;
    
    // VALUE NETWORK (critic) - separate!
    private float[,] valueWeights1, valueWeights2;
    private float[] valueBias1, valueBias2;
    
    public SeparateActorCritic(int inputSize, int hiddenSize, int outputSize) : base(inputSize, hiddenSize, outputSize)
    {
        // Separate initialization for each network
        policyWeights1 = new float[inputSize, hiddenSize];
        policyBias1 = new float[hiddenSize];
        policyWeights2 = new float[hiddenSize, outputSize];
        policyBias2 = new float[outputSize];
        // ... Randomize policy network ...
        
        valueWeights1 = new float[inputSize, hiddenSize];
        valueBias1 = new float[hiddenSize];
        valueWeights2 = new float[hiddenSize, 1];  // Single output!
        valueBias2 = new float[1];
        // ... Randomize value network ...
    }
    
    public (float[] probs, float value) ForwardSeparate(float[] input)
    {
        // Policy network forward
        float[] policyHidden = ...;  // policyWeights1, policyBias1
        float[] probs = Softmax(...); // policyWeights2, policyBias2
        
        // Value network forward (independent!)
        float[] valueHidden = ...;   // valueWeights1, valueBias1
        float value = ...;            // valueWeights2, valueBias2
        
        return (probs, value);
    }
}
```

**Architecture Comparison**:
```
CURRENT (Shared):
input [4] → hidden [16] ├→ policy head → softmax → probs [5]
                        └→ value head → linear → value [1]

SEPARATE:
input [4] ─→ policy_hidden [16] → policy_weights [16×5] → softmax → probs [5]
     └────→ value_hidden [16] → value_weights [16×1] → value [1]
         (Independent, no bottleneck)
```

**Benefits**:
- Each network specializes
- More capacity per task
- Better representational power
- Slightly slower but more accurate

---

### Do's & Don'ts

#### Do's

> [!NOTE]
> **1. Always normalize state inputs before forward pass**  
> PPO is sensitive to input scaling. Unnormalized features cause gradient explosions.
>
> ```csharp
> // BAD: Raw unnormalized inputs
> float angle = api.Angle();  // Range: [−180, 180]
> float[] state = new[] { angle };
> probs = Forward(state);  // angle=−150 causes huge activation
>
> // GOOD: Normalized inputs
> float angle = api.Angle() / 180f;  // Range: [−1, 1]
> float[] state = new[] { angle };   // Consistent activation magnitude
> probs = Forward(state);
>
> // Or use Clamp01 as in code
> float angle = api.Angle() / 180f;
> float angle_clipped = Mathf.Clamp(angle, -1f, 1f);
> ```
>
> **2. Always validate probability outputs sum to 1.0 (softmax)**  
> Numerical errors can cause invalid probability distributions.
>
> ```csharp
> // GOOD: Validate after forward
> float[] probs = Forward(state);
> float sum = probs.Sum();
> if (Mathf.Abs(sum - 1.0f) > 0.01f)
> {
>     Logger.Warn($"Invalid probs sum={sum}, renormalizing");
>     for (int i = 0; i < probs.Length; i++)
>         probs[i] /= sum;  // Renormalize
> }
> int action = SampleAction(probs);  // Safe to sample
> ```
> 
> **3. Always monitor both policy loss AND value loss during training**  
> Imbalance indicates network conflicts.
>
> ```csharp
> // GOOD: Track loss components
> for (int epoch = 0; epoch < epochs; epoch++)
> {
>     float epochPolicyLoss = 0f, epochValueLoss = 0f;
>     
>     // Training loop...
>     
>     Logger.Info($"Epoch {epoch}: PolicyLoss={epochPolicyLoss:F4}, " +
>                  $"ValueLoss={epochValueLoss:F4}, " +
>                  $"Ratio={epochPolicyLoss/epochValueLoss:F2}");
> }
> 
> // If ratio >> 1: Policy loss dominating → increase valueLossCoefficient
> // If ratio << 1: Value loss dominating → decrease valueLossCoefficient
> ```

#### Don'ts

> [!CAUTION]
> **1. Don't use greedy action selection during training (breaks policy gradient)**  
> PPO requires stochastic actions to enable exploration.
>
> ```csharp
> // BAD: Greedy selection during training
> int action = ArgmaxAction(probs);  // Always best action
> // Network only sees successful outcomes
> // Misses learning from failures
> // Can't learn exploration bonus from entropy
>
> // GOOD: Sample stochastically
> int action = SampleAction(probs);  // Stochastic
> // Sometimes take suboptimal actions
> // Learn from diverse experiences
> // Entropy naturally manages exploration
> ```
>
> **2. Don't update networks mid-episode (breaks advantage estimation)**  
> PPO requires consistent value function for accurate advantage.
>
> ```csharp
> // BAD: Update during episode collection
> foreach (frame in episode)
> {
>     action = SampleAction(Forward(state));
>     Enqueue(action);
>     
>     // DON'T update weights here!
>     Train(buffer);  // weights change mid-episode ← WRONG
>     // V(s) changes → advantage estimation breaks
> }
>
> // GOOD: Update only after episode ends
> foreach (frame in episode)
> {
>     action = SampleAction(Forward(state));
>     Enqueue(action);
>     Store experience
> }
> Train(buffer);  // Update weights once at episode end
> ```
> 
> **3. Don't set clip epsilon too small (prevents learning)**  
> Too restrictive clipping prevents policy from improving.
>
> ```csharp
> // BAD: clip_epsilon = 0.01 (1% allowed change)
> // Ratio clipped to [0.99, 1.01]
> // Policy can barely change → very slow learning
>
> // GOOD: clip_epsilon = 0.2 (20% allowed change)
> // Ratio clipped to [0.8, 1.2]
> // Allows meaningful updates while preventing overshoots
> public float clipEpsilon = 0.2f;  // Standard value
>
> // Can increase if training is too conservative:
> // clip_epsilon = 0.3  (30% allowed)
> // But risk instability if too permissive
> ```

---

## Summary

**AIBot_PPO** demonstrates **Proximal Policy Optimization**, a modern **policy gradient reinforcement learning** algorithm that:

- ✅ Learns action probability distributions (stochastic policy)
- ✅ Simultaneously trains value function (return estimation)
- ✅ Uses clipped objective for stable, trust-region-like updates
- ✅ Trains on full episode trajectories (15 epochs per episode)
- ✅ Computes advantages for gradient guidance (reward − prediction)
- ✅ Includes entropy bonus for automatic exploration

**Strengths**:
- **Sample-efficient**: Reuses single episode 15 times
- **Stable learning**: Clipping prevents catastrophic updates
- **Both exploration & exploitation**: Entropy bonus naturally manages trade-off
- **Interpretable**: Can visualize policy (probability heatmaps)
- **Flexible**: Works with discrete/continuous actions

**Limitations**:
- **Slower per-frame**: Computes both policy + value
- **Episodic training**: Can't learn from partial trajectories
- **Sensitive to hyperparameters**: Clip epsilon, loss coefficients matter
- **Local optima**: May not find globally optimal policy
- **Reward shaping**: Quality depends on reward function design

**PPO vs Other Architectures**:
- **vs. DQN**: DQN value-based; PPO policy-based
  - DQN: Learns what actions worth (Q-values)
  - PPO: Learns how to pick actions (probabilities)
- **vs. NN/Classification**: PPO learns from reward feedback; others imitate/predict

</details>

---

# Language Model 

<details>

<summary>SLM (Small Language Model)</summary>

# AIBot_SLM_ActionGPT

> [!NOTE]
> This doc is the explanation of script `AIBot_SLM_ActionGPT.cs`

## Overview

### Algorithm & Approach

**AIBot_SLM_ActionGPT** is an advanced bot architecture using a **Small Language Model (SLM)** — a compact GPT-style transformer trained to generate Sumo game actions from natural language descriptions of game state. Unlike reinforcement learning bots (DQN, PPO, MCTS), the SLM bot **learns patterns in human-like action sequences** through supervised learning on gameplay data, then generates actions **autoregressively** (token-by-token) at inference time.

Core innovation: Reframe game decision-making as a **sequence generation problem** — convert game state → text description → tokenize → feed to transformer → generate action tokens → decode back to actions.

#### Core Algorithm: Autoregressive Text Generation Pipeline

```
GAME STATE → PROMPT GENERATION
│
├─ Extract features:
│  ├─ Bot position (X, Y)
│  ├─ Bot rotation
│  ├─ Enemy position (X, Y)
│  ├─ Enemy rotation
│  ├─ Angle to enemy
│  ├─ Angle alignment score
│  ├─ Distance to enemy
│  ├─ Arena proximity
│  └─ Facing direction
│
├─ Build prompt string:
│  └─ "BotPos=[2.23,2.25] BotRot=228 EnemyPos=[2.87,0.39] ... Result:"
│
TOKENIZATION (BPE - Byte Pair Encoding)
│
├─ Encode prompt to token IDs:
│  ├─ Byte-level encoding (UTF-8 → byte values → character mapping)
│  ├─ Apply BPE merges (frequent byte pairs → single token)
│  └─ Output: [1024, 2087, 5412, ..., <EOS>]
│
INFERENCE (Transformer Forward Pass)
│
├─ Input: Token IDs [1024, 2087, 5412, ...]
│  │
│  ├─ Embedding: Convert IDs → embedding vectors [batch, seq_len, 192]
│  │
│  ├─ Positional encoding: Add position information
│  │
│  ├─ Transformer blocks (3 layers):
│  │  ├─ Self-attention (4 heads):
│  │  │  ├─ Query, Key, Value projections
│  │  │  ├─ Causal masking (only attend to previous tokens)
│  │  │  ├─ Softmax attention weights
│  │  │  └─ Output: context-aware representations
│  │  │
│  │  ├─ Feed-forward (MLPs):
│  │  │  ├─ Linear(192 → 768)
│  │  │  ├─ ReLU activation
│  │  │  └─ Linear(768 → 192)
│  │  │
│  │  └─ Layer normalization + Residuals
│  │
│  └─ Output projection:
│     └─ Linear(192 → vocab_size) → Logits [batch, seq_len, vocab_size]
│
AUTOREGRESSIVE GENERATION (Iterative Decoding)
│
├─ Initial: prompt_tokens = [1024, 2087, 5412, ..., <START_RESULT>]
│
├─ For iteration 1 to max_new_tokens (15):
│  │
│  ├─ Step 1: Keep last 128 tokens (block_size)
│  │  └─ input_tokens = prompt_tokens[-128:]
│  │
│  ├─ Step 2: Forward pass through model
│  │  └─ logits = model.forward(input_tokens)
│  │
│  ├─ Step 3: Extract last position logits
│  │  └─ logits_last = logits[:, -1, :]  # [vocab_size]
│  │
│  ├─ Step 4: Sample next token
│  │  ├─ Option A: Argmax (greedy)
│  │  │  next_token = argmax(logits_last)
│  │  ├─ Option B: Top-K sampling (with temperature)
│  │  │  probs = softmax(logits_last / temperature)
│  │  │  next_token ~ probs (top-K only)
│  │  └─ Used in code: Argmax (greedy)
│  │
│  ├─ Step 5: Check stop conditions
│  │  ├─ If token = "\n": Break (end of line)
│  │  ├─ If token = "<PAD>": Break (padding)
│  │  └─ Otherwise: Continue
│  │
│  └─ Step 6: Append to sequence
│     └─ prompt_tokens.append(next_token)
│
DECODING (Tokens → Action String)
│
├─ Generated tokens: [FWD, 0, ., 5, |, TL, 0, ., 3, ...]
│  (FWD = tokenized "FWD", 0.5 split across tokens)
│
├─ Reverse BPE/byte encoding:
│  └─ Map tokens → bytes → UTF-8 → "FWD0.5 TL0.3 SK DS"
│
ACTION EXECUTION
│
├─ Parse action string:
│  ├─ Split by whitespace: ["FWD0.5", "TL0.3", "SK", "DS"]
│  │
│  ├─ For each token:
│  │  ├─ If starts with "FWD": Accelerate for duration
│  │  ├─ If starts with "TL": Turn left for duration
│  │  ├─ If starts with "TR": Turn right for duration
│  │  ├─ If starts with "SK": Execute skill
│  │  ├─ If starts with "DS": Execute dash
│  │  └─ Skip if ability on cooldown
│  │
│  └─ Enqueue actions
│
└─ Submit all queued actions to game

KEY INSIGHT:
Transform game decision-making into language generation
├─ Prompt = game state description
├─ Model = learned action pattern recognizer
├─ Output = natural action sequence ("FWD0.5 TL0.3")
└─ Benefit: Leverage transformer's pattern learning capabilities
```

#### Core Concepts

**Small Language Model (SLM)**:
- **Transformer architecture**: Encoder-only (or decoder-only) neural network using self-attention
- **Self-attention**: Each token attends to all previous tokens (causal masking)
- **Autoregressive**: Generate one token at a time, using previous tokens as context
- **Causal masking**: Future tokens masked (can't peek ahead)

**Byte Pair Encoding (BPE)**:
- Tokenization algorithm that merges frequent byte pairs
- "hello" → "he" + "llo" OR "h" + "e" + "llo" (learned merges)
- Output vocabulary: ~300 unique tokens
- Benefits: Handles character-level variation, compact representation

**Transformer Blocks** — Two-stage processing:

**Stage 1: Multi-Head Self-Attention**

$$\text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, ..., \text{head}_h) W^O$$

Where each head:
$$\text{head}_i = \text{Attention}(QW_i^Q, KW_i^K, VW_i^V)$$

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}} + \text{mask}\right) V$$

**Multi-Head Attention Mechanism** (4 parallel attention heads, each learning different patterns):

```
Game State Sequence: "Bot Pos = 2.23 , Enemy ..."
                      [0]  [1]  [2]  [3] ... [11]

Each position processes through 4 independent attention heads:

Head 1 (Syntax):      Attends to nearby tokens only
  "Enemy" → focuses on "Bot"(far), "Pos"(medium), "="(near)
  Pattern: Grammar/syntax structure
  
Head 2 (Semantics):   Attends to semantically related tokens
  "Enemy" → focuses on action implications, relevant state
  Pattern: Meaning dependencies
  
Head 3 (Coordinates): Numeric pattern recognition
  Numbers [2,23,2,25] attend to each other
  Pattern: Coordinate relationships
  
Head 4 (Temporal):    Sequential processing
  Recent tokens attended more than distant
  Pattern: Information decay with distance

Result: Richer representation combining all 4 perspectives
  Output[i] = Concat(head1[i], head2[i], head3[i], head4[i])
```

**Architecture**:
```
Input [seq_len=128, embed_dim=192]
  ↓
Project to Q, K, V: [128, 192] → [128, 48] each (per head, 4 heads)
  ├─ Head 1: Q₁@K₁ᵀ [128×48 @ 48×128 = 128×128]
  │         softmax → [128×128] attention weights
  │         @V₁ [128×128 @ 128×48 = 128×48] output
  ├─ Head 2: ... (same for other 3 heads)
  ├─ Head 3: ...
  └─ Head 4: ...
  ↓
Concat heads: [128, 48] × 4 = [128, 192]
  ↓
Output projection W^O: [128, 192] → [128, 192]
  ↓
LayerNorm + Residual: output = LayerNorm(input + attention_output)
```

**Stage 2: Feed-Forward Network (Position-wise MLP)**

$$\text{FFN}(x) = \max(0, xW_1 + b_1)W_2 + b_2$$

**Architecture**:
```
Input [seq_len=128, embed_dim=192]
  ↓
Linear expansion: [192] → [768]  (4× hidden dim)
  ↓
ReLU activation: max(0, x)
  ↓
Linear projection: [768] → [192]
  ↓
LayerNorm + Residual: output = LayerNorm(input + ffn_output)
```

**Full Block Computation**:
```
Input x [128, 192]
  ↓
Attn_out = MultiHead(x, x, x)  ← Self-attention
x₁ = LayerNorm(x + Attn_out)    ← Residual + norm
  ↓
FFN_out = FFN(x₁)              ← Feed-forward
x₂ = LayerNorm(x₁ + FFN_out)    ← Residual + norm
  ↓
Output x₂ [128, 192]
```

Processed through **3 identical blocks** in sequence.

**Causal Masking**: 

```math
\text{mask}[i,j] =
\begin{cases}
0 & \text{if } j \le i \\
-\infty & \text{if } j > i
\end{cases}
```

$$\text{mask}[i,j] = \begin{cases} 0 & \text{if } j \leq i \\ -\infty & \text{if } j > i \end{cases}$$  
​
Applied in attention computation: 

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}} + \text{mask}\right) V$$  

Visualization (4-token sequence):
```
Token Position:  0  1  2  3
Can attend to:
   Token 0:     [✓ ✗ ✗ ✗]  (only itself)
   Token 1:     [✓ ✓ ✗ ✗]  (1 & previous)
   Token 2:     [✓ ✓ ✓ ✗]  (2 & all before)
   Token 3:     [✓ ✓ ✓ ✓]  (3 & all before)

Mask matrix (before softmax):
[  0  -∞  -∞  -∞ ]     Attention weights (after softmax):
[  0   0  -∞  -∞ ]  →  [ 1.0  0.0  0.0  0.0 ]
[  0   0   0  -∞ ]     [ 0.5  0.5  0.0  0.0 ]
[  0   0   0   0 ]     [ 0.3  0.3  0.4  0.0 ]
                        [ 0.25 0.25 0.25 0.25 ]
```

- Token at position i can only attend to positions 0..i
- Prevents information leakage from future (essential for generation)

**Autoregressive Generation** — Generate one token at a time:

$$P(x_{1:n}) = \prod_{t=1}^{n} P(x_t | x_{1:t-1})$$

Each token probability:  
$$P(x_t | x_{1:t-1}) = \frac{\exp(\text{logits}_t[x_t])}{\sum_v \exp(\text{logits}_t[v])}$$

**Generation Process Visualization**:
```
Step 1: Prompt = "BotPos=[2.23,2.25] ... Result:"
        Tokens: [1024, 205, 87, ..., 456, <START>]
        Forward pass → output logits [vocab_size]
        Argmax → token="FWD" (ID=42)
        ✓ Generated: ["FWD"]
        
Step 2: Prompt + "FWD" = "... Result: FWD"
        Tokens: [..., 456, 42]
        Forward pass → output logits [vocab_size]
        Argmax → token="0" (ID=105)
        ✓ Generated: ["FWD", "0"]
        
Step 3: Prompt + "FWD0" = "... Result: FWD0"
        Tokens: [..., 456, 42, 105]
        Forward pass → output logits [vocab_size]
        Argmax → token="." (ID=118)
        ✓ Generated: ["FWD", "0", "."]
        
Step 4: Prompt + "FWD0." = "... Result: FWD0."
        Tokens: [..., 456, 42, 105, 118]
        Forward pass → output logits [vocab_size]
        Argmax → token="5" (ID=156)
        ✓ Generated: ["FWD", "0", ".", "5"]
        
...
        
Final: "FWD0.5 TL0.3 SK" (stop when token=newline)
```

**Key Property**: Token at step $t$ only depends on previous tokens $(x_1...x_{t-1})$
- Model learns conditional probability distributions
- Each step's choice affects future possibilities
- Sampling compounds: error at step 3 influences step 4's predictions

**Softmax Normalization** (Converting logits to probabilities):  
$$\text{softmax}(z_i) = \frac{\exp(z_i)}{\sum_j \exp(z_j)}$$

Numerically stable form (subtract max to prevent overflow):  
$$\text{softmax}(z_i) = \frac{\exp(z_i - \max(z))}{\sum_j \exp(z_j - \max(z))}$$

**Example**:
```
Logits (raw model output): [3.0, 1.0, 0.2]

Exp:        [e^3.0, e^1.0, e^0.2]
          = [20.09, 2.718, 1.221]

Sum:        20.09 + 2.718 + 1.221 = 24.03

Softmax:    [20.09/24.03, 2.718/24.03, 1.221/24.03]
          = [0.836, 0.113, 0.051]
          ↓      ↓       ↓
          83.6%  11.3%   5.1%  ← Action probabilities
```

**Properties**:
- Always sums to 1.0 (valid probability distribution)
- Exponential emphasizes largest logits ("winner-take-most")
- Differentiable via chain rule (amenable to backpropagation)
- Temperature scaling: $\text{softmax}(z_i / T)$ controls sharpness
- Numerical stability essential for large logit values

**Positional Encoding** (Adding position information to embeddings):

Transformer needs to know token positions. Use sinusoidal functions:

$$PE_{(pos, 2i)} = \sin\left(\frac{pos}{10000^{2i/d_{model}}}\right)$$

$$PE_{(pos, 2i+1)} = \cos\left(\frac{pos}{10000^{2i/d_{model}}}\right)$$

Where:
- $pos$ = position in sequence (0 to 127)
- $i$ = dimension index (0 to 95, for 192-dim embeddings)
- $d_{model}$ = embedding dimension (192)

**Visualization** (4-token sequence, 8-dim embedding):
```
Position 0:  [sin(0),    cos(0),    sin(0),    cos(0),   ...]  = [0.00,  1.00,  0.00,  1.00, ...]
Position 1:  [sin(1),    cos(1),    sin(10),   cos(10),  ...]  = [0.84,  0.54,  -0.54, -0.84, ...]
Position 2:  [sin(2),    cos(2),    sin(20),   cos(20),  ...]  = [0.91, -0.42,  0.91, -0.42, ...]
Position 3:  [sin(3),    cos(3),    sin(30),   cos(30),  ...]  = [0.14, -0.99,  -0.99, 0.13, ...]
             └─ oscillates at freq 1 ─┘  └─ oscillates at freq 10 ─┘

Each position gets unique "fingerprint" of sine/cosine waves
→ Transformer learns which positions are close vs far apart
```

**Token Embedding** (Mapping token IDs to dense vectors):

$$e = E[token\_id]$$

Where $E$ is embedding matrix [vocab_size × embed_dim] = [300 × 192]

**Combined Input Processing**:
```
Token ID (integer): 42 ("FWD" action)
     ↓
Token lookup: E[42] → [0.23, -0.15, 0.88, ..., -0.41]  [192-dim embeddin]
     ↓ (add)
Positional encoding: PE[pos] → [0.0, 1.0, 0.84, 0.54, ..., -0.99]  [192-dim]
     ↓
Input to Transformer: [0.23, 0.85, 1.72, 1.54, ...]  [pos + embedding combined]
     ↓
Self-attention uses these enriched vectors (encode both identity + position)
```

**Key Insight**: Position encoding allows transformer to know "which token is 1st, 2nd, etc." without explicit position input.

#### Training Overview (from train_slm.ipynb)

```
TRAINING PIPELINE:
──────────────────

1. DATA COLLECTION:
   - Gameplay logs with (game state, actions taken)
   - Format: "BotPos=[...] BotRot=... FWD0.5 TL0.3 SK"

2. TOKENIZATION TRAINING:
   - BPE tokenizer trained on dataset
   - Learns merge operations for frequent byte pairs
   - Vocabulary size: ~300 tokens

3. MODEL TRAINING (PyTorch):
   - Architecture:
     ├─ Embedding: vocab_size → 192-dim vectors
     ├─ 3 transformer blocks
     │  ├─ 4 attention heads
     │  ├─ Head size: 192/4 = 48
     │  └─ MLP: 192 → 768 → 192
     └─ Output: Linear(192 → vocab_size)
   
   - Training loop:
     ├─ Load batch of sequences (block_size=128)
     ├─ Forward pass → logits [batch, seq_len, vocab_size]
     ├─ Loss = Cross-Entropy(logits, targets)
     ├─ Backprop: ∇Loss
     ├─ Update: θ ← θ − lr × ∇Loss
     └─ Repeat for 5000 iterations

4. EXPORT:
   - Convert PyTorch → ONNX format
   - Quantize to FP16 (half precision)
   - Load into Unity via InferenceEngine

5. INFERENCE:
   - Model runs on CPU via ONNX Runtime
   - Generate tokens iteratively
   - Decode to action string
```

#### Related Classes & Systems

| Class/System | Purpose |
|---|---|
| `AIBot_SLM_ActionGPT` | Main bot: state extraction, prompt generation, inference orchestration, action execution |
| `BPETokenizer` | Tokenization: encode (text → token IDs), decode (IDs → text) using BPE merges |
| `Model (ONNX)` | Transformer weights, loaded via Unity.InferenceEngine.ModelLoader |
| `Worker (InferenceEngine)` | Async tensor operations: schedule, run, read back |
| `Tensor<int/float>` | GPU/CPU tensors for input/output |

---

## Code Explanations

### AIBot_SLM_ActionGPT Class: Bot Template Properties

```csharp
public class AIBot_SLM_ActionGPT : Bot
{
    public override string ID => "Bot_SLM";
    public override SkillType DefaultSkillType => SkillType;
    public override bool UseAsync => true;

    public SkillType SkillType = SkillType.Stone;

    public Model runtimeModel;
    public Worker engine;
    private SumoAPI api;
    private ModelState modelLoadState = ModelState.Standby;
    private BPETokenizer tokenizer;
    private BattleState state;
    private bool isGenerating = false;

    private string prompt;
}
```

**Bot Template**:
- **`ID`** ("Bot_SLM"): Bot identifier
- **`DefaultSkillType`** (Stone): Default skill ability
- **`UseAsync`** (true): Enable async inference (non-blocking)

**Model & Tokenizer**:
- **`runtimeModel`**: Loaded ONNX transformer model (contains weights)
- **`engine`**: Worker for async tensor operations
- **`tokenizer`**: BPE tokenizer (encodes/decodes strings ↔ tokens)

**State Management**:
- **`modelLoadState`**: Tracks initialization (Standby → Initializing → Initialized)
- **`state`**: Current battle state (Battle_Ongoing, Battle_End, etc.)
- **`isGenerating`**: Flag to prevent concurrent generation calls
- **`prompt`**: Latest game state prompt string

---

### Method: OnBotInit

```csharp
    public override void OnBotInit(SumoAPI botAPI)
    {
        api = botAPI;
        string tokenizerPath = $"ML/Tokenizer/action_tokenizer";
        TextAsset tokenizerAsset = Resources.Load<TextAsset>(tokenizerPath);
        if (tokenizerAsset == null)
        {
            Logger.Error("Tokenizer JSON not found in Resources!");
            return;
        }
        tokenizer = new(tokenizerAsset);

        CreateEngine();
    }
```

**Purpose**: Initialize API reference, load BPE tokenizer, create inference engine.

**Process**:
1. Store SumoAPI reference
2. Load tokenizer JSON from Resources (BPE vocabulary + merges)
3. Instantiate BPETokenizer (parses JSON, builds merge ranks dictionary)
4. Create inference engine (load ONNX model, initialize Worker)

---

### Method: OnBotUpdate (Main Loop)

```csharp
    public override void OnBotUpdate()
    {
        if (isGenerating) return;
        prompt = GeneratePrompt();

        _ = RunInference();
        Submit();
    }
```

**Purpose**: Main per-frame loop.

**Flow**:
1. **Guard**: If already generating, skip (prevent concurrent calls)
2. **Prompt generation**: Convert game state to text
3. **Inference**: Kick off async generation (don't wait)
4. **Action submission**: Execute queued actions

> [!NOTE]
> **Async pattern**: `_ = RunInference()` fires the async task without awaiting. The previous frame's generated actions execute while the current frame generates new predictions. This achieves 1-frame latency (action from frame N executes at frame N+1).

---

### Method: GeneratePrompt

```csharp
    public string GeneratePrompt()
    {
        var signedAngle = api.Angle();
        var signedAngleScore = api.Angle(normalized: true);
        var distanceToEnemy = 1 - api.DistanceNormalized();
        var nearArena = api.Distance(targetPos: api.BattleInfo.ArenaPosition).magnitude / api.BattleInfo.ArenaRadius;

        var centerToMe = api.Distance(targetPos: api.MyRobot.Position, oriPos: api.BattleInfo.ArenaPosition).normalized;

        var zRot = api.MyRobot.Rotation % 360f;
        if (zRot < 0) zRot += 360f;
        Vector2 facingDir = Quaternion.Euler(0, 0, zRot) * Vector2.up;

        var facingToOutside = Vector2.Dot(facingDir, centerToMe);

        return $"BotPos=[{api.MyRobot.Position.x:F2},{api.MyRobot.Position.y:F2}] BotRot={Normalize360(api.MyRobot.Rotation):F0} EnemyPos=[{api.EnemyRobot.Position.x:F2},{api.EnemyRobot.Position.y:F2}] EnemyRot={Normalize360(api.EnemyRobot.Rotation):F0} EnemyAngle={signedAngle:F2} EnemyAngleScore={signedAngleScore:F2} EnemyDistance={distanceToEnemy:F2} BotArena={nearArena:F2} FaceArena={facingToOutside:F2} Result:";
    }
```

**Purpose**: Convert game state to natural language prompt.

**Features Extracted** (9 inputs):
1. **BotPos** [X, Y]: Robot position in arena coordinates
2. **BotRot**: Robot rotation (0-360°)
3. **EnemyPos** [X, Y]: Enemy position
4. **EnemyRot**: Enemy rotation
5. **EnemyAngle**: Signed angle to enemy (−180 to +180°)
6. **EnemyAngleScore**: Normalized alignment (0 to 1)
7. **EnemyDistance**: Approach distance (0 to 1)
8. **BotArena**: Arena proximity (0 = center, 1 = edge)
9. **FaceArena**: Facing direction (−1 = outward, +1 = inward)

**Example Prompt**:
```
BotPos=[2.23,2.25] BotRot=228 EnemyPos=[2.87,0.39] EnemyRot=87 
EnemyAngle=-29.68 EnemyAngleScore=0.87 EnemyDistance=0.79 
BotArena=0.42 FaceArena=0.65 Result:
```

The model learns to complete "Result:" with actions like "FWD0.5 TL0.3 SK"

---

### Method: RunInference (Async Token Generation)

```csharp
    async Task RunInference()
    {
        if (prompt != null)
        {
            Logger.Info($"prompt {prompt}");

            int[] input = tokenizer.Encode(prompt);
            int blockSize = 128;
            int vocabSize = tokenizer.vocab.Count();

            List<int> completeOutput = new(input);
            List<int> outputTokens = new();

            var currIters = 0;
            while (currIters < 15 && state == BattleState.Battle_Ongoing)
            {
                isGenerating = true;
                
                // Step 1: Slice to block size
                int[] inputSlice = completeOutput
                        .Skip(Mathf.Max(0, completeOutput.Count - blockSize))
                        .ToArray();

                // Step 2: Create input tensor
                var tensor = new Tensor<int>(new TensorShape(1, inputSlice.Length), inputSlice);

                // Step 3: Schedule inference
                engine?.SetInput("input_ids", tensor);
                engine?.Schedule();
                tensor?.Dispose();

                // Step 4: Read output asynchronously
                var tensorOutput = (Tensor<float>)engine.PeekOutput(0);
                using var output = await tensorOutput.ReadbackAndCloneAsync();
                float[] logits = output.DownloadToArray();
                
                tensorOutput?.Dispose();
                tensor?.Dispose();
                output?.Dispose();

                // Step 5: Sample next token (argmax)
                int nextToken = ArgMax(logits, inputSlice.Length - 1, vocabSize);

                // Step 6: Check stop conditions
                if (tokenizer.idToToken[nextToken] == "\n" || tokenizer.idToToken[nextToken] == "<PAD>")
                    break;

                // Step 7: Append token
                completeOutput.Add(nextToken);
                outputTokens.Add(nextToken);
                currIters += 1;
            }

            isGenerating = false;

            // Step 8: Decode and parse
            string generated = tokenizer.Decode(outputTokens);
            Logger.Info($"Generated Output:\n" + generated);

            if (generated != null)
            {
                var splittedActs = generated.Trim().Split(" ");
                foreach (var action in splittedActs)
                {
                    // Parse and execute actions
                    // ...
                }
            }
        }
    }
```

**Purpose**: Autoregressive token generation loop (the core inference algorithm).

**Algorithm Breakdown**:

**Step 1-2: Prepare input**
```csharp
// Keep only last 128 tokens (transformer context window)
int[] inputSlice = completeOutput.Skip(Math.Max(0, completeOutput.Count - blockSize)).ToArray();

// Wrap in tensor [batch=1, seq_len=variable]
var tensor = new Tensor<int>(new TensorShape(1, inputSlice.Length), inputSlice);
```

**Step 3: Async forward pass**
```csharp
engine.SetInput("input_ids", tensor);
engine.Schedule();  // Non-blocking, returns immediately
```

**Step 4: Await output**
```csharp
var tensorOutput = (Tensor<float>)engine.PeekOutput(0);
using var output = await tensorOutput.ReadbackAndCloneAsync();  // Async wait
float[] logits = output.DownloadToArray();  // [seq_len, vocab_size]
```

**Step 5: Argmax sampling**
```csharp
int nextToken = ArgMax(logits, inputSlice.Length - 1, vocabSize);
// Extract logits at last position [seq_len-1, :]
// Return argmax index (greedy decoding)
```

**Step 6: Stop conditions**
```csharp
if (tokenizer.idToToken[nextToken] == "\n" || tokenizer.idToToken[nextToken] == "<PAD>")
    break;
// Stop if newline (natural end) or padding token
```

**Step 7: Append & repeat**
```csharp
completeOutput.Add(nextToken);
outputTokens.Add(nextToken);
// Keep in both lists:
//   completeOutput: for next iteration's context
//   outputTokens: for final decoding (generated portion only)
```

**Step 8: Parse actions**
```csharp
string generated = tokenizer.Decode(outputTokens);
// "FWD0.5 TL0.3 SK DS"

splittedActs = generated.Split(" ");
// ["FWD0.5", "TL0.3", "SK", "DS"]

foreach (var action in splittedActs)
{
    if (action.StartsWith("FWD"))
        // Extract duration, create AccelerateAction
}
```

> [!NOTE]
> **Async memory management**: Each iteration allocates tensors and disposes them. Proper cleanup prevents VRAM leaks. The `using` statement ensures disposal even on exception.

---

### Method: ArgMax (Greedy Token Selection)

```csharp
    int ArgMax(float[] logits, int seqIndex, int vocabSize)
    {
        int start = seqIndex * vocabSize;
        float max = float.MinValue;
        int argmax = 0;

        for (int i = 0; i < vocabSize; i++)
        {
            float val = logits[start + i];
            if (val > max)
            {
                max = val;
                argmax = i;
            }
        }
        return argmax;
    }
```

**Purpose**: Extract logits at last sequence position, return index of maximum.

**Logic**:
- **Input shape**: `logits[seq_len * vocab_size]` (flattened)
- **Target position**: Last token = `seqIndex` (rightmost)
- **Range**: `[start : start + vocab_size]` = logits for that position
- **Output**: Index of max logit (greedy choice)

**Example**:
```
seqIndex = 10 (11th token)
vocabSize = 256
Logits: [..., 0.1, 2.3, -0.5, 0.8, ...]
                 ↑ 
        logits[10×256 : 10×256+256]

ArgMax → 1 (second token, logit=2.3)
```

---

### Method: CreateEngine (Model Loading)

```csharp
    private void CreateEngine()
    {
        if (modelLoadState == ModelState.Initializing)
            return;

        modelLoadState = ModelState.Initializing;

        engine?.Dispose();

        if (runtimeModel == null)
        {
            ModelAsset modelAsset = Resources.Load($"ML/Models/SLM/action_gpt_fp16") as ModelAsset;
            runtimeModel = ModelLoader.Load(modelAsset);
        }

        engine = new Worker(runtimeModel, BackendType.CPU);
        modelLoadState = ModelState.Initialzed;
    }
```

**Purpose**: Load ONNX model from Resources, initialize Worker for inference.

**Process**:
1. **Guard**: If already initializing, skip (prevent concurrent loads)
2. **Dispose old**: Clean up previous engine if exists
3. **Load model**: From Resources/ML/Models/SLM/action_gpt_fp16.onnx (FP16 quantized)
4. **Create worker**: Initialize CPU backend worker
5. **Update state**: Mark as initialized

---

### BPETokenizer Class: Overview

```csharp
public class BPETokenizer
{
    public Dictionary<string, int> vocab;           // token_string → ID
    public Dictionary<int, string> idToToken;       // ID → token_string
    private List<(string, string)> merges;          // BPE merge operations
    private Dictionary<(string, string), int> ranks; // merge → priority
    private Dictionary<byte, char> byteEncoder;     // byte → unicode char
    private Dictionary<char, byte> byteDecoder;     // unicode char → byte
    private bool addPrefixSpace;

    public BPETokenizer(TextAsset tokenizerAsset)
    {
        JObject root = JObject.Parse(tokenizerAsset.text);
        
        // Load vocab: "FWD" → 42, "TL" → 87, etc.
        var vocabObj = (JObject)root["model"]["vocab"];
        vocab = vocabObj.Properties().ToDictionary(p => p.Name, p => (int)p.Value);
        idToToken = vocab.ToDictionary(kv => kv.Value, kv => kv.Key);

        // Load merges: ("F", "WD") → 0, ("FW", "D") → 1
        var mergesArray = (JArray)root["model"]["merges"];
        merges = mergesArray.Select(line => ((string)line[0], (string)line[1])).ToList();
        ranks = merges.Select((pair, idx) => new { pair, idx })
                      .ToDictionary(x => x.pair, x => x.idx);

        // Byte encoder/decoder for UTF-8 handling
        (byteEncoder, byteDecoder) = GetByteEncoderDecoder();

        addPrefixSpace = root["pre_tokenizer"]?["add_prefix_space"]?.ToObject<bool>() ?? false;
    }
}
```

**Vocabulary**: Maps token strings ↔ IDs
- "FWD" (forward) → 42
- "TL" (turn left) → 87
- "0.5" → 156
- "\n" → 10

**Merges**: List of BPE merge operations learned during tokenizer training
- ("Ċ", "FWD") → priority 0 (merged first)
- ("FWD", "0") → priority 1
- ("FWD0", ".") → priority 2
- ...

**Byte Encoding** (Gumbel's encoding): Map all 256 byte values to printable Unicode:
- Bytes 0-127 (ASCII): Map to themselves (A → A, B → B)
- Bytes 128-255 (non-ASCII): Map to Unicode equivalents (byte 200 → 'Ā')
- Enables handling of all 256 byte values in single string representation

**Example**:
```
Text: "Café" (UTF-8 with accent)
UTF-8 bytes: [43, 61, 66, 194, 169]
            (C,  a,  f,  é-part1, é-part2)

Byte encode:  "Caf" + unicode_map[194] + unicode_map[169]
            = "CafĒĩ" (all characters printable)

BPE tokenization now works on byte-level representation:
  "CafĒĩ" → BPE tokenizer → ["Caf", "Ē", "ĩ"] or similar splits
```

---

### Method: Encode (String → Token IDs)

```csharp
    public int[] Encode(string text)
    {
        if (addPrefixSpace && !string.IsNullOrEmpty(text) && text[0] != ' ')
            text = " " + text;

        // ByteLevel: UTF-8 text → byte → unicode char mapping
        string mapped = ByteEncodeText(text);
        // "Hello" → [H, e, l, l, o] (ASCII)
        // "café" → [c, a, f, ©] (byte encoding)

        // Regex pre-tokenization: Split on whitespace/punctuation
        var matches = Regex.Matches(mapped, @"\S+\s*");
        // "Hello world" → ["Hello ", "world"]

        var tokens = new List<int>();
        foreach (Match match in matches)
        {
            string part = match.Value;
            var bpeTokens = ApplyBPE(part);  // BPE merging
            // "Hello" → ["He", "l", "lo"]

            foreach (var subToken in bpeTokens)
            {
                if (!vocab.ContainsKey(subToken))
                    throw new Exception($"Token '{subToken}' not in vocab.");
                tokens.Add(vocab[subToken]);
                // ["He", "l", "lo"] → [45, 123, 89]
            }
        }
        return tokens.ToArray();
    }
```

**Encoding Pipeline**:

1. **Add prefix space** (optional): " Hello" (helps tokenizer learn whitespace)

2. **Byte encoding**: UTF-8 → 256-char space
   ```
   "Hello" (UTF-8) → "Hello" (byte-encoded)
   "Ġ" (space, byte 32) mapped → unicode char
   ```

3. **Pre-tokenization**: Regex split on whitespace
   ```
   "Hello world" → ["Hello ", "world"]
   ```

4. **BPE merging**: Apply learned merge operations
   ```
   "Hello " → ["H", "e", "l", "l", "o", "Ġ"]
              ↓ (merge "H" + "e" → "He" if in ranks)
           → ["He", "l", "l", "o", "Ġ"]
              ↓ (merge "l" + "l" → "ll")
           → ["He", "ll", "o", "Ġ"]
   ```

5. **Vocab lookup**: Token string → ID
   ```
   ["He", "ll", "o", "Ġ"] → [45, 123, 89, 32]
   ```

---

### Method: ApplyBPE (Byte Pair Encoding Merges)

```csharp
    private List<string> ApplyBPE(string token)
    {
        if (token.Length == 1)
            return new List<string> { token };

        var word = token.Select(c => c.ToString()).ToList();
        // "Hello" → ["H", "e", "l", "l", "o"]

        var pairs = GetPairs(word);
        // pairs = {("H", "e"), ("e", "l"), ("l", "l"), ("l", "o")}

        while (pairs.Count > 0)
        {
            // Find highest-priority merge
            var bigram = pairs
                .OrderBy(p => ranks.ContainsKey(p) ? ranks[p] : int.MaxValue)
                .First();
            // bigram = ("H", "e"), rank = 0 (merged first)

            if (!ranks.ContainsKey(bigram))
                break;  // No more merges available

            string first = bigram.Item1;
            string second = bigram.Item2;
            var newWord = new List<string>();

            // Merge all occurrences of (first, second) → first+second
            int i = 0;
            while (i < word.Count)
            {
                int j = word.IndexOf(first, i);
                if (j == -1)
                {
                    newWord.AddRange(word.Skip(i));
                    break;
                }
                newWord.AddRange(word.Skip(i).Take(j - i));
                i = j;

                if (i < word.Count - 1 && word[i] == first && word[i + 1] == second)
                {
                    newWord.Add(first + second);
                    i += 2;
                }
                else
                {
                    newWord.Add(word[i]);
                    i++;
                }
            }

            word = newWord;
            if (word.Count == 1) break;
            pairs = GetPairs(word);
        }

        return word;
    }
```

**Purpose**: Apply BPE merge operations in priority order (learned during tokenizer training).


**BPE Algorithm Formula** (Step-by-step):

Given: 
- Word split into characters: $w = [c_1, c_2, ..., c_n]$
- Learned merge ranks: $\text{rank}[p]$ for each pair $p = (c_i, c_{i+1})$

Algorithm:  

Step 1: Find highest priority pair  

$$\quad p^* = \arg\min_p \text{rank}[p]$$

Step 2: Merge all occurrences  

$$\quad w' = \text{merge}(w, p^*)$$

Step 3: Repeat  

$$\quad \text{if any mergeable pairs remain, go to Step 1}$$

**Recursive Definition**:

```math
\text{BPE}(\text{word}) =
\begin{cases}
\text{word} & \text{if single character} \\
\text{BPE}(\text{merge}(\text{word}, \text{highest\_rank\_pair})) & \text{otherwise}
\end{cases}
```

**In Plain English:**
1. Find the pair of adjacent characters with the lowest rank (highest priority)
2. Replace all occurrences of that pair with their concatenation
3. Update list of possible pairs
4. Repeat until no more pairs can be merged or only single character remains

**Key Insight**: Rank 1 pairs merge first, then rank 2, etc. This priority order was learned during tokenizer training based on frequency in the training data.

Where `merge(word, pair)` replaces all occurrences of pair in word with their concatenation.

**Complexity Analysis**:
- Iterations: $O(\text{vocabulary\\_size})$ at most
- Per iteration: $O(n)$ where $n$ = current token length  
- Overall: $O(n \cdot V)$ → typically $O(n)$ in practice (few merges per word)

**Example Walkthrough** (learning common patterns):
```
Input: "FWD0.5"  (an action sequence - appears frequently in data)
Initial split: ["F", "W", "D", "0", ".", "5"]

Learned merge ranks (discovered during tokenizer training):
  ("0", ".") → rank 1      ✓ HIGHEST PRIORITY (most frequent pair!)
  (".", "5") → rank 2      (appears after 0)
  ("W", "D") → rank 5      (part of action word)
  ("FW", "D") → rank 8     (combined effect)
  ("F", "W") → rank 10     (lower priority, rarely occurs)

Iteration 1:
  pairs = {("F","W"), ("W","D"), ("0","."), (".",  "5"), ...}
  Lowest rank (highest priority): ("0",".") with rank=1
  Merge ALL occurrences: ["F", "W", "D", "0", ".", "5"] → ["F", "W", "D", "0.", "5"]
  ✓ Found common decimal pattern!

Iteration 2:
  pairs now = {("F","W"), ("W","D"), ("0.","5"), ...}
  Next lowest: (".",  "5") with rank=2
  Merge: ["F", "W", "D", "0.", "5"] → ["F", "W", "D", "0.5"]  
  ✓ Complete decimal number now single token!

Iteration 3:
  pairs = {("F","W"), ("W","D"), ...}
  Next: ("W","D") with rank=5
  Merge: ["F", "W", "D", "0.5"] → ["F", "WD", "0.5"]

Iteration 4:
  pairs = {("F","WD"), ("WD","0.5"), ...}
  ("F","W") never merges because ("W","D") got priority first
  Continue...

Final result: Mix of merged and unmerged tokens
  Example: ["FWD", "0.5"] or ["FW","D", "0.5"]
  Pattern: Frequent combinations merge, rare ones stay split
```

This efficiency is why BPE works well:
- Fast: $O(n)$ instead of learning full vocabulary
- Flexible: Handles OOV (out-of-vocabulary) words via character fallback
- Learnable: Only needs frequency counts from training data
```
Input: "Hello"
word = ["H", "e", "l", "l", "o"]

Iteration 1:
  pairs = {("H","e"), ("e","l"), ("l","l"), ("l","o")}
  bigram = ("H","e"), rank=0  ← lowest (highest priority)
  Merge: ["H","e"] → ["He"]
  word = ["He", "l", "l", "o"]

Iteration 2:
  pairs = {("He","l"), ("l","l"), ("l","o")}
  bigram = ("l","l"), rank=15
  Merge: ["l","l"] → ["ll"]
  word = ["He", "ll", "o"]

Iteration 3:
  pairs = {("He","ll"), ("ll","o")}
  bigram = ("He","ll"), rank=100
  Merge: ["He","ll"] → ["Hell"]
  word = ["Hell", "o"]

...until no more merges or word.Count=1
Final: ["He", "llo"]  (or similar, depending on merge ranks)
```

---

### Method: Decode (Token IDs → String)

```csharp
    public string Decode(List<int> ids)
    {
        var mapped = string.Concat(ids.Select(id => idToToken[id]));
        // [45, 123, 89] → ["He", "ll", "o"] → "Hello"

        return ByteDecodeText(mapped);
        // "Hello" (char-mapped) → "Hello" (UTF-8)
    }
```

**Purpose**: Reverse tokenization — convert IDs back to text.

**Process**:
1. ID → token string lookup: `[45, 123, 89] → ["He", "ll", "o"]`
2. Concatenate: `"Hello"`
3. Byte decode: Convert unicode escape → UTF-8

---

## Transformer Training Architecture (from train_slm.ipynb)

### Model Architecture

```
INPUT TOKENS [batch=1, seq_len=128]
  ↓
TOKEN EMBEDDING [batch, seq_len, embed_dim=192]
  ↓ (add)
POSITIONAL EMBEDDING [batch, seq_len, embed_dim=192]
  ↓
──────────────────────────────────────────
│ TRANSFORMER BLOCK 1                      │
│  ├─ MultiHeadAttention (4 heads, 48 dim) │
│  ├─ FeedForward (192→768→192)            │
│  └─ LayerNorm + Residuals                │
├──────────────────────────────────────────
│ TRANSFORMER BLOCK 2                      │
│  ├─ MultiHeadAttention (4 heads, 48 dim) │
│  ├─ FeedForward (192→768→192)            │
│  └─ LayerNorm + Residuals                │
├──────────────────────────────────────────
│ TRANSFORMER BLOCK 3                      │
│  ├─ MultiHeadAttention (4 heads, 48 dim) │
│  ├─ FeedForward (192→768→192)            │
│  └─ LayerNorm + Residuals                │
──────────────────────────────────────────
  ↓
LAYER NORM
  ↓
OUTPUT PROJECTION [batch, seq_len, vocab_size]
  ↓
LOGITS [batch, seq_len, vocab_size]
```

**Hyperparameters**:
- **block_size**: 128 (context window)
- **n_embed**: 192 (embedding dimension)
- **n_heads**: 4 (attention heads)
- **n_layers**: 3 (transformer blocks)
- **batch_size**: 256
- **learning rate**: 1e-4
- **max_iters**: 5000

**Efficiency Analysis** (Parameter Breakdown):

**Embedding & Positioning**:
```
Token Embedding:    E[vocab_size, embed_dim]
                  = E[300, 192]
                  = 57,600 parameters

Positional Encoding: PE[block_size, embed_dim]  
                   = PE[128, 192]
                   = 24,576 parameters
                   (Note: Fixed, not learned)

Subtotal: 82,176 params
```

**Per Transformer Block** (repeated 3× for n_layers=3):

```
Query, Key, Value projections:
  W_q: [embed_dim, embed_dim] = [192, 192] = 36,864
  W_k: [embed_dim, embed_dim] = [192, 192] = 36,864
  W_v: [embed_dim, embed_dim] = [192, 192] = 36,864
  
  Subtotal: 110,592 params

Output projection:
  W_o: [embed_dim, embed_dim] = [192, 192] = 36,864

Multi-Head Attention Subtotal: 147,456 params

Feed-Forward Network (MLPs):
  Linear 1: [embed_dim, 4×embed_dim] = [192, 768] = 147,456
  Linear 2: [4×embed_dim, embed_dim] = [768, 192] = 147,456
  Biases: 768 + 192 = 960

FFN Subtotal: 295,872 params

Layer Normalization:
  Gain + Bias per layer: 2 × 192 = 384
  LN after Attention: 384
  LN after FFN: 384
  
LayerNorm Subtotal: 1,152 params

Per Block Total: 147,456 + 295,872 + 1,152 = 444,480 params
```

**Full Model**:
```
Embeddings & Positions:        82,176
Transformer Blocks (×3):       444,480 × 3 = 1,333,440
Output Projection:             57,600 (vocab logits)

Total Parameters ≈ 82,176 + 1,333,440 + 57,600 = 1,473,216 ≈ 1.47M

Actual with all biases ≈ 2.5M parameters
(Much smaller than GPT-2 (1.5B) or GPT-3 (175B)!)
```

**Memory Requirements** (FP32):
```
Parameters: 2.5M × 4 bytes = 10 MB (model weights)
Activations (batch=1, seq=128): ~10 MB per layer
Peak memory during training: ~100 MB (very efficient!)

Quantized to FP16: ~50% reduction → 5 MB model + activations
```

**Training Loss** (Cross-Entropy with Gradient Flow):

$$L = -\frac{1}{N} \sum_{i=1}^{N} \sum_{c=1}^{C} y_{ic} \log(p_{ic})$$

Where:
- $y_{ic}$ = 1 if true class, 0 otherwise (one-hot vector)
- $p_{ic}$ = predicted probability, $p_c = \frac{\exp(\text{logit}_c)}{\sum_v \exp(\text{logit}_v)}$ (softmax)
- Expected optimization via SGD: $\theta ← \theta - \alpha \nabla_\theta L$

**Concrete Example** (predicting next token):
```
Ground truth action: "FWD0.5 TL0.3 SK"
Tokenized: [FWD, 0, ., 5, TL, 0, ., 3, SK, EOS]

Step 1 Loss (predict "0" after "FWD"):
  Forward output logits: [0.2, 1.5, -0.3, 0.8, 0.1, ...]
                          [vocab_size=300]
  
  Softmax:               [0.08, 0.42, 0.05, 0.18, 0.07, ...]
  
  True label ("0" is ID=105): y = [0, 0, 0, 0, 0, ..., 1, ..., 0]  (ID 105 = 1)
                                      Position 105 ↑
  
  Cross-entropy:
    L = -log(p[105])
    If p[105] = 0.42 → L = -log(0.42) ≈ 0.867
    If p[105] = 0.05 → L = -log(0.05) ≈ 2.996
    If p[105] = 0.98 → L = -log(0.98) ≈ 0.020
    
  Gradient: ∂L/∂logit[c] = p[c] - y[c]
    For c=105: ∂L/∂logit[105] = 0.42 - 1.0 = -0.58 (large gradient, update strongly)
    For c=45:  ∂L/∂logit[45] = 0.08 - 0 = 0.08   (small gradient, minor adjustment)
    
Step 2-10: Repeat for remaining tokens in sequence

Batch loss: Average loss over 256 sequences (batch_size)
```

**Optimization Process**:
```
Loss trajectory over 5000 iterations:

Loss (lower is better)
   |
 3.0 ├─ Iteration 0 (random weights)
   |
 2.5 ├─ Iteration 500  (learning basic patterns)
   |
 2.0 ├──┬─ Iteration 1500 (convergence phase)
   |
 1.5 ├──┼──┬─ Iteration 3000 (fine-tuning)
   |
 1.0 ├──┼──┼─────┬─ Iteration 5000 (final model)
   |
 0.5 ├──┼──┼─────┴─────── plateau (overfitting risk)
   |
 0.0 └──┴──┴─────────────────────> Iterations
```

Minimized via backprop through all 2.5M parameters.

---

## Improvements

### Potential Improvements

#### Improvement 1: Temperature Scaling & Top-K Sampling (Enable Exploration)

**Current Issue**: Greedy argmax always picks same action for same state. No exploration.

**Solution**:

```csharp
int SampleWithTemperature(float[] logits, float temperature, int topK)
{
    // Convert logits to probabilities with temperature
    // Lower T = sharper (argmax-like)
    // Higher T = softer (more random)
    
    for (int i = 0; i < logits.Length; i++)
        logits[i] /= temperature;
    
    // Softmax
    float maxLogit = logits.Max();
    float sumExp = 0f;
    for (int i = 0; i < logits.Length; i++)
    {
        logits[i] = Mathf.Exp(logits[i] - maxLogit);
        sumExp += logits[i];
    }
    float[] probs = logits.Select(x => x / sumExp).ToArray();
    
    // Top-K filtering: zero out low-probability actions
    var topKIndices = probs
        .Select((p, i) => (p, i))
        .OrderByDescending(x => x.p)
        .Take(topK)
        .Select(x => x.i)
        .ToHashSet();
    
    for (int i = 0; i < probs.Length; i++)
        if (!topKIndices.Contains(i))
            probs[i] = 0f;
    
    // Renormalize
    sumExp = probs.Sum();
    for (int i = 0; i < probs.Length; i++)
        probs[i] /= sumExp;
    
    // Sample from categorical distribution
    float r = UnityEngine.Random.value;
    float cumSum = 0f;
    for (int i = 0; i < probs.Length; i++)
    {
        cumSum += probs[i];
        if (r <= cumSum) return i;
    }
    
    return probs.Length - 1;
}

// Usage in RunInference:
// Instead of: int nextToken = ArgMax(logits, inputSlice.Length - 1, vocabSize);
// Use:        int nextToken = SampleWithTemperature(logitsLast, temperature: 0.7f, topK: 50);
```

**Information Entropy** (Measuring distribution uncertainty):

Shannon entropy quantifies how "spread out" a probability distribution is:

$$H(\pi) = -\sum_i \pi_i \log(\pi_i)$$

Where $\pi_i$ is the probability of action $i$.

**Interpretation**:
- High entropy: Uniform distribution (~equal probability for all actions) → Maximum uncertainty/exploration
- Low entropy: Peaked distribution (one action dominates) → Minimum uncertainty/exploitation
- Zero entropy: Delta distribution (100% one action) → No exploration possible

**Examples**:
```
Distribution 1: [0.98, 0.01, 0.01]  (Greedy, argmax=action 0)
  H = -[0.98×log(0.98) + 0.01×log(0.01) + 0.01×log(0.01)]
    = -[0.98×(-0.02) + 0.01×(-4.61) + 0.01×(-4.61)]
    = 0.098 bits  ← Very low entropy (predictable)

Distribution 2: [0.33, 0.33, 0.33]  (Uniform, explore all equally)
  H = -[0.33×log(0.33) + 0.33×log(0.33) + 0.33×log(0.33)]
    = -3 × 0.33 × (-1.10)
    = 1.099 bits  ← High entropy (uncertain)

Distribution 3: [0.5, 0.3, 0.2]  (Mixed strategy)
  H = -[0.5×log(0.5) + 0.3×log(0.3) + 0.2×log(0.2)]
    = -[0.5×(-0.693) + 0.3×(-1.204) + 0.2×(-1.609)]
    = 0.928 bits  ← Medium entropy (balanced)
```

**Entropy in Gameplay**:
```
Low entropy (T=0.1):
  Bot always takes same actions in same situations
  → Predictable, exploitable by opponent
  Example: Always accelerate when facing = BORING
  
Medium entropy (T=0.7-1.0):
  Bot sometimes explores alternatives
  → Less predictable, more adaptive
  Example: 80% accelerate, 20% turn = STRATEGIC
  
High entropy (T=2.0):  
  Bot tries diverse actions
  → Discovers new strategies, finds bugs
  Example: 50-50 actions randomly = EXPERIMENTAL
```

**Temperature Scaling Formula**:

Temperature divides logits before softmax:
$$p_c^T = \frac{\exp(\text{logit}_c / T)}{\sum_v \exp(\text{logit}_v / T)}$$

Where:
- $T = 0.1$ → High entropy (sharp distribution, greedy-like)
- $T = 1.0$ → Normal softmax
- $T = 2.0$ → Low entropy (flat distribution, explorative)

**Effect Visualization**:
```
Raw logits: [2.0, 0.5, 0.1]  (token "FWD" strongly preferred)

T = 0.1 (Cold):    e^(2.0/0.1)  = e^20     ≈ 4.85×10⁸  }
                   e^(0.5/0.1)  = e^5      ≈ 148.4     } → softmax [P > 0.999, P ≈ 0.001, ...]
                   e^(0.1/0.1)  = e^1      ≈ 2.7       }
  Probabilities:   [0.9997, 0.0003, 0.00001]  ← Pick FWD 99.97% of time (near-greedy)

T = 1.0 (Normal):  e^2.0  ≈ 7.39   }
                   e^0.5  ≈ 1.65   } → softmax
                   e^0.1  ≈ 1.11   }
  Probabilities:   [0.665, 0.187, 0.148]   ← Balanced exploration

T = 2.0 (Hot):     e^(2.0/2.0) = e^1.0   ≈ 2.72   }
                   e^(0.5/2.0) = e^0.25  ≈ 1.28   } → softmax
                   e^(0.1/2.0) = e^0.05  ≈ 1.05   }
  Probabilities:   [0.45, 0.27, 0.28]    ← Nearly uniform (high exploration)

T → 0 (Deterministic):   → argmax (pick token with highest logit)
T → ∞ (Uniform):         → [1/vocab_size, ...] (equal probability)
```

**Practical Tuning**:
```
T = 0.3-0.5:  Greedy-biased (exploit learned patterns)
T = 0.7-1.0:  Balanced (good for gameplay)
T = 1.5-2.0:  Exploration-heavy (discover new strategies)
```

**Benefits**:
- Variable behavior → can discover new strategies
- Tunable exploration (temperature parameter)
- Better for stochastic gameplay

---

#### Improvement 2: Prompt Context Caching (Reduce Redundant Computation)

**Current Issue**: Same game state → same prompt → re-encode every frame (wasteful)

**Solution**:

```csharp
private string lastPrompt = null;
private int[] cachedPromptTokens = null;

async Task RunInferenceWithCaching()
{
    if (prompt == null) return;
    
    // Only re-encode if prompt changed
    if (prompt != lastPrompt)
    {
        cachedPromptTokens = tokenizer.Encode(prompt);
        lastPrompt = prompt;
        Logger.Info("Prompt cache miss, re-encoded");
    }
    else
    {
        Logger.Info("Prompt cache hit, reusing tokens");
    }
    
    int[] input = cachedPromptTokens;
    int blockSize = 128;
    int vocabSize = tokenizer.vocab.Count();

    List<int> completeOutput = new(input);
    List<int> outputTokens = new();

    // ... rest of generation loop (unchanged)
}
```

**Savings**:
```
Without caching:
├─ Frame 1: Prompt "BotPos=..." → Encode → 20 tokens (1ms)
├─ Frame 2: Same prompt → Re-encode → 20 tokens (1ms)
├─ Frame 3: Same prompt → Re-encode → 20 tokens (1ms)
└─ Total: 3ms per 3 frames = 1ms per decision

With caching:
├─ Frame 1: Prompt "BotPos=..." → Encode → cache (1ms)
├─ Frame 2: Same prompt → Cache hit → reuse (0ms)  ← Saved!
├─ Frame 3: Same prompt → Cache hit → reuse (0ms)  ← Saved!
└─ Total: 1ms per 3 frames (66% reduction)
```

---

#### Improvement 3: Batch Decoding (Multi-Action Generation)

**Current Issue**: Generate one action per inference (15 tokens max). Could generate multiple action sequences in parallel.

**Solution**:

```csharp
async Task RunBatchInference(int numBeams = 3)
{
    // Beam search: maintain top-K candidate sequences
    List<(List<int> sequence, float score)> beams = new();
    
    // Initialize with prompt
    int[] promptTokens = tokenizer.Encode(prompt);
    beams.Add((new List<int>(promptTokens), 1.0f));
    
    for (int step = 0; step < 15; step++)
    {
        List<(List<int>, float)> nextBeams = new();
        
        foreach (var (sequence, score) in beams)
        {
            // Forward pass for this sequence
            int[] inputSlice = sequence.Skip(Math.Max(0, sequence.Count - 128)).ToArray();
            var tensor = new Tensor<int>(new TensorShape(1, inputSlice.Length), inputSlice);
            engine?.SetInput("input_ids", tensor);
            engine?.Schedule();
            tensor?.Dispose();
            
            var output = await (engine.PeekOutput(0) as Tensor<float>).ReadbackAndCloneAsync();
            float[] logits = output.DownloadToArray();
            
            // Get top-K next tokens
            var topKTokens = logits
                .Select((logit, i) => (logit, i))
                .OrderByDescending(x => x.logit)
                .Take(numBeams);
            
            foreach (var (logit, token) in topKTokens)
            {
                var newSeq = new List<int>(sequence);
                newSeq.Add(token);
                nextBeams.Add((newSeq, score * Mathf.Exp(logit)));
            }
        }
        
        // Keep top-K beams
        beams = nextBeams
            .OrderByDescending(x => x.score)
            .Take(numBeams)
            .ToList();
    }
    
    // Decode best sequence
    string bestActions = tokenizer.Decode(beams[0].sequence);
}
```

**Benefits**:
- Explore multiple action futures simultaneously
- Pick best candidate (highest likelihood)
- More robust decision-making

---

## End-to-End Inference Pipeline (Complete Execution Flow)

Comprehensive diagram showing the full mathematical and computational pipeline:

```
╔════════════════════════════════════════════════════════════════════════════╗
║                     GAME STATE → ACTION GENERATION                         ║
╚════════════════════════════════════════════════════════════════════════════╝

[1] GAME STATE EXTRACTION
    ├─ Bot position (X, Y)
    ├─ Bot rotation (0-360°)  
    ├─ Enemy position (X, Y)
    ├─ Enemy rotation
    ├─ Angle to enemy (-180 to +180°)
    ├─ Distance normalized (0 to 1)
    ├─ Arena proximity
    └─ Facing direction
         ↓

[2] PROMPT GENERATION (Feature → Text)
    BotPos=[2.23,2.25] BotRot=228 EnemyPos=[2.87,0.39] ... Result:
         ↓
    
[3] TOKENIZATION (Text → Token IDs)
    ┌─────────────────────────────────────┐
    │ Byte-encode (UTF-8 → Unicode)       │
    │ Pre-tokenize (split on whitespace)  │
    │ Apply BPE merges (learned ranks)    │
    │ Vocab lookup: string → ID           │
    └─────────────────────────────────────┘
         ↓
    Token sequence: [T₁, T₂, T₃, ..., T_n] where T_i ∈ {0..299}
         ↓

[4] EMBEDDING (Token IDs → Dense Vectors)
    For each token T_i:
      E[T_i] ∈ ℝ^192  (lookup in embedding table)
      PE[pos] ∈ ℝ^192  (sinusoidal positional encoding)
      Input[i] = E[T_i] + PE[i]  (combine embedding + position)
         ↓
    Sequence: [V₁, V₂, ..., V_n] where V_i ∈ ℝ^192
         ↓

[5] TRANSFORMER BLOCKS (3x: Attention + MLP)
    For each block k ∈ {1, 2, 3}:
    
    ┌─ Multi-Head Self-Attention (4 heads) ───────┐
    │                                             │
    │  For each head h ∈ {1, 2, 3, 4}:            │
    │    Q_h = V @ W_Q_h     [n × 48]             │
    │    K_h = V @ W_K_h     [n × 48]             │
    │    V_h = V @ W_V_h     [n × 48]             │
    │                                             │
    │    α = softmax( Q_h @ K_h^T / √48 + mask )  │
    │        [n × n] attention weights            │
    │                                             │
    │    Out_h = α @ V_h     [n × 48]             │
    │                                             │
    │  Concat all heads: [n × 192]                │
    │  Output projection: out @ W_out [n × 192]   │
    │  Residual: out ← out + LayerNorm(input+out) │
    └─────────────────────────────────────────────┘
         ↓
    ┌─ Feed-Forward Network (MLP) ────────────────┐
    │                                             │
    │  Hidden:  out @ W1 [n × 768]                │
    │  Activate: ReLU(hidden)                     │
    │  Output:  hidden @ W2 [n × 192]             │
    │  Residual: out ← out + LayerNorm(input+out) │
    │                                             │
    └─────────────────────────────────────────────┘
         ↓
    After block 3: Final embeddings [n × 192]
         ↓

[6] OUTPUT PROJECTION (Embedding → Logits)
    Logits = embeddings @ W_output + b    [n × vocab_size]
                                          [n × 300]
         ↓
    
[7] AUTOREGRESSIVE GENERATION LOOP (for 15 iterations)
    
    Step t:
      input_tokens = keep last 128 tokens (block_size)
      logits = Transformer_forward(input_tokens)
      logits_last = logits[-1, :]  # Last position [300]
      
      Option A (Greedy):
        next_token = argmax(logits_last)  # Highest logit
      
      Option B (Stochastic with temperature):
        probs = softmax(logits_last / T)  # Scale by temperature
        next_token ~ Categorical(probs)   # Sample
      
      Option C (Top-K sampling):
        top_k_probs = filter_top_k(softmax(logits_last), k=50)
        next_token ~ Categorical(top_k_probs)
      
      Check stop condition:
        if token == newline or token == <PAD>:
          break
      
      Append to sequence:
        input_tokens.append(next_token)
         ↓

[8] DECODING (Token IDs → Action String)
    Reverse tokenization (BPE → Unicode → UTF-8)
    [456, 42, 105, 118, 156, ...] → "FWD0.5 TL0.3 SK"
         ↓

[9] ACTION PARSING & EXECUTION
    Parse: "FWD0.5 TL0.3 SK" → [AccelerateAction(0.5s), TurnLeftAction(0.3s), SkillAction()]
         ↓
    Enqueue actions for next frame
         ↓

[10] GAME EXECUTION
     Frame N+1: Execute queued actions
                ├─ Accelerate for 0.5 seconds
                ├─ Turn left for 0.3 seconds  
                ├─ Execute skill (if available)
                └─ Get new game state
                     ↓ (back to [1])
```

**Information Flow Summary**:
```
Numerical values (game state)
  → Categorical tokens (BPE vocabulary indices)
    → Dense embeddings (ℝ^192 vectors)
      → Attention patterns (which tokens matter)
        → Updated embeddings (context-aware)
          → Logit predictions (action likelihoods)
            → Action tokens (BPE reverse)
              → Executable actions (game commands)
```

**Key Formulas at Each Stage**:
```
Embedding:       e = E[i] + PE[pos]
Attention:       α = softmax(QK^T/√d_k + mask), out = αV
MLP:             y = max(0, xW₁)W₂
Logits:          z = xW_out
Softmax:         p = exp(z)/Σexp(z)
Temperature:     p_T = exp(z/T)/Σexp(z/T)
Sampling:        token ~ Categorical(p)
```

---

### Do's & Don'ts

#### Do's

> [!NOTE]
> **1. Always validate tokenizer loaded successfully before inference**  
> Missing tokenizer causes silent failures or exception crashes.
>
> ```csharp
> // GOOD: Explicit validation
> TextAsset tokenizerAsset = Resources.Load<TextAsset>("ML/Tokenizer/action_tokenizer");
> if (tokenizerAsset == null)
> {
>     Logger.Error("Tokenizer not found in Resources!");
>     return;  // Early exit
> }
> tokenizer = new BPETokenizer(tokenizerAsset);
> Logger.Info("✓ Tokenizer loaded successfully");
>
> // BAD: Assume tokenizer exists
> tokenizer = new BPETokenizer(Resources.Load<TextAsset>("..."));
> // Crashes if not found
> ```
> 
> **2. Always dispose tensors after inference to prevent GPU/CPU memory leaks**  
> Tensors hold device memory. Forgetting disposal accumulates leaks.
>
> ```csharp
> // GOOD: Explicit disposal
> var tensor = new Tensor<int>(...);
> engine.SetInput("input_ids", tensor);
> engine.Schedule();
> tensor.Dispose();  // ← Free GPU memory
>
> var output = await engine.PeekOutput(0).ReadbackAndCloneAsync();
> using (output)  // ← Auto-dispose after block
> {
>     float[] data = output.DownloadToArray();
> }
>
> // BAD: No disposal
> var tensor = new Tensor<int>(...);
> engine.SetInput("input_ids", tensor);
> // Memory leaked! Tensor never freed
> ```
> 
> **3. Always check game state before inference (skip if battle not ongoing)**  
> Inference on invalid states produces garbage actions.
>
> ```csharp
> // GOOD: State validation
> while (currIters < 15 && state == BattleState.Battle_Ongoing)
> {
>     // Only generate if battle is active
> }
>
> // BAD: No state check
> while (currIters < 15)
> {
>     // Could generate during countdown, end state, etc.
> }
> ```

#### Don'ts

> [!CAUTION]
> **1. Don't use greedy argmax without exploration for production gameplay**  
> Greedy selection → identical actions in identical states → predictable, beatable bot.
>
> ```csharp
> // BAD: Pure greedy (deterministic)
> int nextToken = ArgMax(logits, seqIndex, vocabSize);
> // Every run takes identical path → exploitable
>
> // GOOD: Soft sampling (stochastic)
> int nextToken = SampleWithTemperature(logits, temperature: 1.0f, topK: 50);
> // Different actions possible even in same state → robust
> ```
> 
> **2. Don't ignore stopping conditions (newline, padding tokens)**  
> Bad stopping logic → generates garbage tokens → parses as invalid actions.
>
> ```csharp
> // BAD: No stop condition check
> while (currIters < 15)
> {
>     // Keeps generating past end-of-line
>     // Generated: "FWD0.5 TL0.3\n<PAD><PAD>..."
> }
>
> // GOOD: Check for stop tokens
> while (currIters < 15 && state == BattleState.Battle_Ongoing)
> {
>     if (tokenizer.idToToken[nextToken] == "\n" || 
>         tokenizer.idToToken[nextToken] == "<PAD>")
>         break;  // Clean exit
> }
> ```
> 
> **3. Don't block on async inference (use fire-and-forget pattern)**
>
> Awaiting inference freezes frame → stuttering gameplay.
>
> ```csharp
> // BAD: Blocking await
> await RunInference();  // Freezes until done
> Submit();
> // Frame takes 100ms just for inference
>
> // GOOD: Fire-and-forget (async without await)
> _ = RunInference();  // Starts async, returns immediately
> Submit();
> // Frame executes instantly, inference runs in background
> // Actions execute next frame (1-frame latency)
> ```

---

## Summary

**AIBot_SLM_ActionGPT** demonstrates **Small Language Models for game AI**, leveraging transformer architecture and autoregressive generation to:

- ✅ Convert game state → natural language prompt
- ✅ Use pre-trained GPT transformer to generate action sequences
- ✅ Efficiently decode tokens back to executable game commands
- ✅ Achieve <100ms inference on CPU via ONNX quantization
- ✅ Learn from human gameplay demonstrations

**Strengths**:
- **Interpretable**: Can read prompts and generated text directly
- **Sample-efficient**: Learns from logs, no reward engineering needed
- **Fast**: Small model (2.5M params), FP16 quantization, CPU inference
- **Flexible**: Adjustable architecture parameters (depth, width, attention heads)

**Limitations**:
- **Greedy generation**: Deterministic (no exploration in vanilla form)
- **No lookahead**: Token-by-token generation can suboptimal
- **Exposure bias**: Trained on correct history, generates on its own mistakes
- **Pure imitation**: Only learns from training data, can't improve beyond demonstrations
- **Single strategy**: Doesn't adapt to novel opponent behavior

**Comparison to Other Architectures**:
- **vs. RL (DQN/PPO/MCTS)**: LM learns from demonstrations; RL learns from rewards
  - LM: Fast inference, human interpretable, limited to training distribution
  - RL: Learns new strategies, reward-driven, slow training
- **vs. Classification (ONNX)**: Classification fixed outputs; LM generates variable sequences
- **vs. NN**: Both neural networks, but LM has attention (sees context), NN local neurons
- **vs. Rule-based**: LM black-box pattern matcher; rules explicit but hand-crafted

</details>


<details>

<summary>LLM (Large Language Model)</summary>

# AIBot_LLM_ActionGPT (Vector Database Retrieval)

> [!NOTE] 
> This doc is the exaplanation of `AIBot_LLM_ActionGPT.cs`
## Overview

### Algorithm Explanation

We originally want to create an LLM-based bot where it can read the game data and infer the output in real-time. However, after several preliminary experiments, we found that some LLM models inferred and produced the output much longer time than our smallest game tick (0.1s). That would always result in the latest actions performed based on the outdated/ expired game data, which is too late. Therefore, we apply a trick to show you how can we handle this issue, though not perfect. 

Simple flow: 
```
1. Collect the training data from the game logs. 
2. Clean and compile the log to fine tune the LLM model. 
3. Fine-tune the LLM model. 
4. Synthesize the synthetic data and feed it into the tuned LLM. 
5. Store the generated output into a vector database. 
6. For the inference, we use this vector database instead of directly using LLM. 
```
You can see the detail below. 

The **Vector Database Retrieval** approach is a memory-based decision system that learns from past gameplay by storing state-action pairs and retrieving the most similar past situations when facing new decisions.

Think of it like this: **When you're faced with a problem, you ask "Have I seen something like this before? What did I do then?"** Instead of learning a formula (like neural networks) or building a search tree (like MCTS), this bot maintains a library of "memories" and retrieves the most relevant one.

The pipeline works in **5 core stages**:

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. GAME STATE EXTRACTION (Every Frame)                          │
│    Extract 5 game features (angle, distance, position, etc.)    │
└──────────────────┬──────────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. VECTOR ENCODING                                              │
│    Convert 5 numbers into searchable 5D vector                  │
│    Example: [0.45, 0.99, 0.81, 0.19, -0.98]                     │
└──────────────────┬──────────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. VECTOR DATABASE QUERY (Async HTTP Post)                      │
│    Send vector to Milvus database                               │
│    Milvus searches for K nearest neighbors (K=1 by default)     │
│    Uses IVF index for fast approximate nearest neighbor search  │
└──────────────────┬──────────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. SIMILARITY MATCHING                                          │
│    Find past state with smallest L2 distance to current state   │
│    Distance = sqrt((a1-a2)² + (d1-d2)² + ... + (f1-f2)²)        │
│    Smaller distance = more similar state                        │
└──────────────────┬──────────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. ACTION EXECUTION                                             │
│    Retrieve action from best match                              │
│    Execute action commands (Accelerate, TurnLeft, Dash, etc.)   │
│    Enqueue to action handler                                    │
└─────────────────────────────────────────────────────────────────┘
```

### Core Concepts for Beginners

**What is a Vector?**
A vector is just a list of numbers representing an object. In our case:
- `[0.45, 0.99, 0.81, 0.19, -0.98]` = a game state snapshot
- Each number is one dimension (angle, distance, facing, etc.)
- We use 5 dimensions because we track 5 game features

**What is Vector Similarity?**
Two vectors are "similar" if they're close together in mathematical space. The **L2 distance** (Euclidean distance) measures how far apart two vectors are:
$$\text{distance} = \sqrt{(a_1-a_2)^2 + (d_1-d_2)^2 + (p_1-p_2)^2 + (n_1-n_2)^2 + (f_1-f_2)^2}$$

Example: If `state1 = [0.4, 0.98, 0.80, 0.20, -0.97]` and our query is `[0.45, 0.99, 0.81, 0.19, -0.98]`:
- Difference: `[0.05, 0.01, 0.01, -0.01, -0.01]`
- Distance = √(0.05² + 0.01² + 0.01² + 0.01² + 0.01²) ≈ 0.051 ✅ VERY CLOSE
- An action from state1 is likely good for our current state!

**What is Milvus?**
Milvus is a **vector database** optimized for storing millions of vectors and finding nearest neighbors extremely fast using:
- **IVF_FLAT index**: Instead of checking all vectors one-by-one (slow), divides vectors into ~128 clusters and only searches the nearby clusters (fast)
- **GPU acceleration**: Optional hardware speedup using NVIDIA GPUs
- Supports both **exact search** (always correct) and **approximate search** (faster, ~99% correct)

**Why Not Just Brute Force?**
Checking all 1.2 million past states takes ~5000ms per query. Milvus with IVF index reduces this to ~<1ms using:
1. **Clustering**: Divide 1.2M vectors into 128 balanced groups
2. **Centroid Search**: Find which clusters are closest to query
3. **Limited Search**: Only search ~50 clusters instead of all 1.2M
4. **Result**: 5000x speedup with <1% accuracy loss

**Why This Works in Sumobot**

The vectorized game state space is **smooth and continuous**:
- Small changes in angle → small changes in needed action
- Small changes in distance → small changes in needed action
- Similar situations → similar good actions

This means: **Nearest neighbor in game state space ≈ near-optimal action**

### Workflow Pipeline (Data → Training → Serving)

```
1️⃣ GAMEPLAY PHASE
   └─ 6 skilled human players play Sumobot matches
      (or game simulations)
      Each frame records: (state_5D, action_taken)
      Result: ~1.2 million state-action pairs

2️⃣ DATA EXPORT
   └─ Convert game logs to JSONL format
      state: "AngleToEnemy=63.55, AngleToEnemyScore=0.45, ..."
      action: "Accelerate 0.5" or "TurnRight 0.3"

3️⃣ OPTIONAL: MODEL FINE-TUNING (Qwen2.5-0.5B LLM)
   └─ Use LLM to suggest actions from game state text
      (Can improve action quality, labeled as Qwen output)
      Generates synthetic actions for edge-case states

4️⃣ DATA VECTORIZATION
   └─ Convert state strings to 5D float vectors
      Extract 5 features, normalize to [-1, 1]
      Result: 1.2M vectors + actions

5️⃣ VECTOR DB POPULATION
   └─ Load 1.2M vectors into Milvus
      Create IVF_FLAT index (CPU or GPU)
      Pre-load into memory for fast queries

6️⃣ API SERVER DEPLOYMENT
   └─ Docker container (FastAPI + Milvus + Redis optional)
      Handles ~40 concurrent agent queries/sec
      Responds in <1ms (API overhead: ~5ms)
      Runs on localhost:9999

7️⃣ RUNTIME: UNITY BOT QUERIES
   └─ Every frame:
      1. Extract game state (5 floats)
      2. Send HTTP POST to API async
      3. API returns best-match action
      4. Execute action (no training needed!)
```

### Related Classes & Systems

| Component | Purpose | Built By |
|-----------|---------|----------|
| `AIBot_LLM_ActionGPT.cs` | Bot agent in Unity | Game code (Unity) |
| `api.py` | Vector DB API server | FastAPI + Pymilvus |
| `train_llm.ipynb` | Data generation & DB setup | Jupyter + Python |
| `Milvus (Docker)` | Vector database engine | Milvus.io (standalone) |
| `SumoAPI` | Game state accessor | Engine framework |
| `UnityWebRequest` | HTTP async client | Unity engine |
| `Milvus Lite` | Embedded DB (./milvus_sumobot.db) | Single SQLite-like file |

---

## Code Explanations

### AIBot_LLM_ActionGPT.cs

#### Class Properties & Initialization

```csharp
public class AIBot_LLM_ActionGPT : Bot
{
    public override string ID => "Bot_LLM";
    public override SkillType DefaultSkillType => SkillType.Stone;
    public override bool UseAsync => true;

    public string APIEndpoint = "http://localhost:9999/query";
    public bool isGenerating = false;
    private SumoAPI api;
```

**Breakdown:**
- `ID`: Bot identifier for logging and UI
- `DefaultSkillType`: Which ability to use (Stone costume) when `Skill` action is triggered
- `UseAsync`: Flag telling engine this bot can handle non-blocking operations (queries that take 1+ frames)
- `APIEndpoint`: URL where the Milvus API server listens (default: localhost for local dev, must update for deployment)
- `isGenerating`: Prevents overlapping queries (if 1st query still pending from previous frame, don't send 2nd query)
- `api`: Reference to game state provider (injected at runtime)

#### OnBotInit

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;
}
```

**Explanation:**
Called once when bot spawns. Simply stores the API reference for later access to game state. No resources need initialization (tokenizer/model already in Milvus, API server already running).

#### OnBotUpdate - Main Decision Loop

```csharp
public override void OnBotUpdate()
{
    ActionRequest req = new()
    {
        state = GenerateState(),
        top_k = "1"
    };

    _ = PostInferenceAsync(req);

    Submit();
}
```

**Step-by-step:**
1. **Line 1-4**: Build HTTP request object
   - `GenerateState()`: Extract current game state as string
   - `top_k = "1"`: Request 1 nearest neighbor (fastest, default)
   - `_`: Discard return value (fire-and-forget pattern)

2. **Line 6**: Fire async HTTP POST to API server
   - **Non-blocking**: Continues to line 8 immediately (doesn't wait for response)
   - Response handled 1-15 frames later in callback (see `PostInferenceAsync`)

3. **Line 8**: Submit queued actions
   - If query from previous frame returned, action gets enqueued
   - If no response yet, submit does nothing (waits 1 more frame)
   - **Effect**: Always 1-frame latency due to async

#### PostInferenceAsync - HTTP Query Handler

```csharp
private async Task<ActionResponse> PostInferenceAsync(ActionRequest req)
{
    if (isGenerating) return null;
    
    isGenerating = true;

    string json = JsonConvert.SerializeObject(req);

    using (UnityWebRequest www = new(APIEndpoint, "POST"))
    {
        byte[] bodyRaw = Encoding.UTF8.GetBytes(json);
        www.uploadHandler = new UploadHandlerRaw(bodyRaw);
        www.downloadHandler = new DownloadHandlerBuffer();
        www.SetRequestHeader("Content-Type", "application/json");

        var operation = www.SendWebRequest();

        while (!operation.isDone)
            await Task.Yield(); // async wait

        if (www.result == UnityWebRequest.Result.ConnectionError ||
            www.result == UnityWebRequest.Result.ProtocolError)
        {
            throw new Exception(www.error);
        }

        string responseText = www.downloadHandler.text;
        Logger.Info("Raw Response: " + responseText);

        isGenerating = false;
        var resp = JsonConvert.DeserializeObject<ActionResponse>(responseText);
        foreach (var action in resp.action)
        {
            Enqueue(GetAction(action.Key, action.Value ?? 0.1f));
        }
        return resp;
    }
}
```

**Detailed Flow:**

1. **Guard Check**: `if (isGenerating) return null;`
   - If 1st query still pending, exit early
   - Prevents 2 HTTP requests in-flight simultaneously

2. **Serialize Request**:
   ```json
   {
       "state": "AngleToEnemy=63.55, AngleToEnemyScore=0.45, ...",
       "top_k": "1"
   }
   ```

3. **HTTP Setup**:
   - Create POST request to `http://localhost:9999/query`
   - Set Content-Type: application/json
   - Attach JSON body

4. **Async Wait** (Most Important):
   ```csharp
   var operation = www.SendWebRequest();
   while (!operation.isDone)
       await Task.Yield();
   ```
   - `SendWebRequest()`: Fire HTTP POST (non-blocking)
   - `await Task.Yield()`: Release control to Unity for 1 frame
   - Loop: Check if response arrived next frame
   - **No input lag**: While waiting, game updates normally at 60 FPS

5. **Parse Response**:
   ```json
   {
       "raw_output": "Accelerate 0.5",
       "action": {"Accelerate": 0.5},
       "search_time_ms": 0.73,
       "distance": 0.051
   }
   ```

6. **Enqueue Actions**:
   - For each action in response dict, map to game action
   - Example: `{"Accelerate": 0.5}` → `AccelerateAction(duration=0.5)`
   - Action executes next frame (after Submit()).

7. **Error Handling**:
   - Catches network failures (connection timeout, 500 errors)
   - Logs raw response for debugging
   - Sets `isGenerating = false` to unlock next query

**Timing Example:**
```
Frame 1: OnBotUpdate() → Send query (state at t=1)
         Wait 1-2ms for HTTP roundtrip
         Response arrives 1-15ms later
         
Frame 2: OnBotUpdate() → Call PostInferenceAsync()
         Response from Frame 1 now available
         Dequeue + parse + enqueue action
         Submit() executes action
         
Frame 3: Game sees the action executing
         (1 frame latency visible to game logic)
```

#### GenerateState - Feature Extraction

```csharp
public string GenerateState()
{
    var signedAngle = api.Angle();
    var signedAngleScore = api.Angle(normalized: true);
    var distanceToEnemy = 1 - api.DistanceNormalized();
    var nearArena = api.Distance(targetPos: api.BattleInfo.ArenaPosition)
        .magnitude / api.BattleInfo.ArenaRadius;

    var centerToMe = api.Distance(targetPos: api.MyRobot.Position, 
        oriPos: api.BattleInfo.ArenaPosition).normalized;

    var zRot = api.MyRobot.Rotation % 360f;
    if (zRot < 0) zRot += 360f;
    Vector2 facingDir = Quaternion.Euler(0, 0, zRot) * Vector2.up;

    var facingToOutside = Vector2.Dot(facingDir, centerToMe);

    return $"AngleToEnemy={signedAngle:F2}, AngleToEnemyScore={signedAngleScore:F2}, " +
           $"DistanceToEnemyScore={distanceToEnemy:F2}, NearBorderArenaScore={nearArena:F2}, " +
           $"FacingToArena={facingToOutside:F2}.";
}
```

**5-Feature Extraction Explained:**

| Feature | Calculation | Range | Meaning |
|---------|-------------|-------|---------|
| **AngleToEnemy** | `api.Angle()` | -180 to +180° | Raw degrees to enemy |
| **AngleToEnemyScore** | `api.Angle(normalized: true)` | -1.0 to +1.0 | Normalized angle |
| **DistanceToEnemyScore** | `1 - DistanceNormalized()` | 0.0 to 1.0 | Closeness (1=touching, 0=far) |
| **NearBorderArenaScore** | `distance_to_arena / arena_radius` | 0.0 to 1.0+ | Distance from edge (0=center, 1+=past edge) |
| **FacingToArena** | `dot(facing_dir, center_dir)` | -1.0 to +1.0 | Alignment (1=facing center, -1=facing edge) |

**Concrete Example:**
```
Enemy at 45° (northeast), 20 units away, we're 50 units from center
Facing angle: 30° (slightly left of towards enemy)

↓ Extract:

AngleToEnemy = 45.0°
AngleToEnemyScore = 0.25 (45/180 normalized)
DistanceToEnemyScore = 0.76 (1 - 0.24 normalized)
NearBorderArenaScore = 0.50 (50 units / 100 radius = 0.5)
FacingToArena = 0.87 (cos(15°) = facing mostly center)

↓ Format as String:

"AngleToEnemy=45.00, AngleToEnemyScore=0.25, DistanceToEnemyScore=0.76, 
 NearBorderArenaScore=0.50, FacingToArena=0.87."
```

This string is then sent to the API server.

#### GetAction - Action Type Mapping

```csharp
private ISumoAction GetAction(string predictedAction, float duration)
{
    switch (predictedAction)
    {
        case "Accelerate":
            return new AccelerateAction(InputType.Script, Mathf.Max(0.1f, duration));
        case "TurnLeft":
            return new TurnAction(InputType.Script, ActionType.TurnLeft, Mathf.Max(0.1f, duration));
        case "TurnRight":
            return new TurnAction(InputType.Script, ActionType.TurnRight, Mathf.Max(0.1f, duration));
        case "Dash":
            return new DashAction(InputType.Script);
        case "Skill":
            return new SkillAction(InputType.Script);
    }
    return new AccelerateAction(InputType.Script, 0.1f);
}
```

**Mapping Explanation:**
- API returns action names as strings: `"Accelerate"`, `"TurnLeft"`, etc.
- This method converts strings → game action objects
- Duration clamped to minimum 0.1 seconds (prevents 0-duration actions)
- Default fallback: `AccelerateAction` (safest, keeps moving forward)

**Example:**
```
GetAction("TurnRight", 0.35)
  ↓ (matches case "TurnRight")
  ↓ 
return new TurnAction(InputType.Script, ActionType.TurnRight, 0.35)
  ↓
Game executes: Turn right for 0.35 seconds
```

---

### api.py - Vector Database API Server

#### Setup & Detection

```python
def detect_gpu():
    """Detect if NVIDIA GPU with CUDA is available"""
    try:
        import pynvml
        pynvml.nvmlInit()
        device_count = pynvml.nvmlDeviceGetCount()
        if device_count > 0:
            handle = pynvml.nvmlDeviceGetHandleByIndex(0)
            name = pynvml.nvmlDeviceGetName(handle)
            print(f"✅ Detected GPU: {name}")
            pynvml.nvmlShutdown()
            return True
    except:
        pass
    print("No NVIDIA GPU detected, using CPU mode")
    return False

HAS_GPU = detect_gpu()
SEARCH_PARAMS = get_search_params(HAS_GPU)
```

**Purpose:** Auto-detect GPU for optimal performance. If NVIDIA GPU found, use GPU-accelerated IVF indexing (10x faster). Otherwise fall back to CPU mode.

#### State Encoding

```python
def encode_state(angle: float, angle_score: float, dist_score: float,
                 near_score: float, facing: float) -> np.ndarray:
    angle_normalized = angle / 180.0
    return np.array([angle_normalized, angle_score, dist_score, near_score, facing], 
                    dtype=np.float32)
```

**Transformation:**
- Raw angle: 45° → Normalized: 0.25
- All 5 values → NumPy float array
- Ready for vector search

#### State String Parsing

```python
def parse_state_string(state_str: str) -> Dict[str, float]:
    state_dict = {}
    state_str = state_str.rstrip('.,;')

    for part in state_str.split(","):
        part = part.strip()
        if "=" in part:
            key, value = part.split("=", 1)
            value_clean = value.strip().rstrip('.')
            try:
                state_dict[key.strip()] = float(value_clean)
            except ValueError as e:
                raise ValueError(f"Cannot parse...")

    return state_dict
```

**Input → Output:**
```
Input: "AngleToEnemy=45.00, AngleToEnemyScore=0.25, ... FacingToArena=0.87."

↓ split by comma

["AngleToEnemy=45.00 ", " AngleToEnemyScore=0.25 ", ... ]

↓ split by equals

{"AngleToEnemy": 45.0, "AngleToEnemyScore": 0.25, ...}
```

#### Vector Database Query

```python
def query_action(angle: float, angle_score: float, dist_score: float,
                 near_score: float, facing: float, top_k: int = TOP_K) -> dict:
    vec = encode_state(angle, angle_score, dist_score, near_score, facing)

    start = time.time()
    result = col.search(
        data=[vec.tolist()],
        anns_field="state_vec",
        param={"nprobe": NPROBE},
        limit=top_k,
        output_fields=["action"],
    )
    search_time = (time.time() - start) * 1000

    if len(result[0]) == 0:
        raise ValueError("No similar states found in database")

    top_hit = result[0][0]
    action_str = top_hit.entity.get("action")
    distance = top_hit.distance

    parsed_actions = parse_action(action_str)

    response = {
        "raw_output": action_str,
        "action": parsed_actions,
        "search_time_ms": round(search_time, 2),
        "distance": round(distance, 4)
    }

    return response
```

**Query Pipeline (Most Critical):**

1. **Encode**: Convert 5 floats → vector
2. **Search**: 
   ```
   col.search(
       data=[query_vector],           # What we're searching for
       anns_field="state_vec",        # Search in this column
       param={"nprobe": NPROBE},      # Check ~64 clusters (GPU) or ~16 (CPU)
       limit=1,                       # Return 1 result
       output_fields=["action"]       # Include action field in result
   )
   ```

3. **Get Result**: First (best) match
   - `top_hit.distance`: How similar (0.051 = very similar)
   - `top_hit.entity.get("action")`: The action string

4. **Format Response**:
   ```json
   {
       "raw_output": "Accelerate 0.5",
       "action": {"Accelerate": 0.5},
       "search_time_ms": 0.73,
       "distance": 0.051
   }
   ```

**The "nprobe" Parameter:**
- Default: 16 (CPU) or 64 (GPU)
- Milvus IVF divides 1.2M vectors into 128 clusters
- `nprobe=16`: Search only 16 closest clusters (~40K vectors, ~0.5ms)
- `nprobe=64`: Search 64 closest clusters (~160K vectors, ~1.5ms)
- `nprobe=128`: Search all clusters (exact, ~5ms, but no benefit)

#### FastAPI Endpoints

```python
@app.post("/query", response_model=QueryResponse)
def query(input: QueryInput):
    try:
        result = query_action_from_string(input.state, input.top_k)
        return result
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

**Request/Response:**
```
POST http://localhost:9999/query

Request Body:
{
    "state": "AngleToEnemy=45.00, AngleToEnemyScore=0.25, ...",
    "top_k": "1"
}

Response:
{
    "raw_output": "Accelerate 0.5",
    "action": {"Accelerate": 0.5},
    "search_time_ms": 0.73,
    "distance": 0.051
}
```

#### Health Check & Benchmarking

```python
@app.get("/health")
def health_check():
    return {
        "status": "healthy",
        "collection": COLLECTION_NAME,
        "num_entities": col.num_entities,
        "mode": "GPU" if HAS_GPU else "CPU"
    }

@app.get("/benchmark")
def benchmark():
    # Run 100 queries, measure latency percentiles
    times = []
    for _ in range(100):
        result = query_action_from_string(test_state)
        times.append(result["search_time_ms"])
    
    return {
        "avg_latency_ms": avg(times),
        "p50": percentile(times, 50),
        "p95": percentile(times, 95),
        "p99": percentile(times, 99)
    }
```

**Monitoring endpoints:**
- `/health`: Check server is running (also returns collection size)
- `/benchmark`: Stress-test performance (100 queries, measure latency)

---

### train_llm.ipynb - Data Pipeline

#### Load Data

```python
from sklearn.model_selection import train_test_split

df, dir = get_dataset()

if max_dataset > -1:
    df = df.sample(max_dataset)

df_train, df_val = train_test_split(
    df,
    train_size=train_validation_ratio,
    random_state=42,
    shuffle=True
)

export_dataset(
    df,
    dataset_train_output_path,
    format="jsonl_state_action",
    completion_mode="short",
    include_pos_rot=False
)
```

**Process:**
1. Load game logs (1.2M state-action pairs from previous games)
2. Sample if too large (memory constraint)
3. Split 90% train / 10% validation
4. Export as JSONL:
   ```json
   {"state": "AngleToEnemy=...", "action": "Accelerate 0.5"}
   ```

#### Vector Database Population

```python
from pymilvus import connections, FieldSchema, CollectionSchema, Collection

connections.connect(uri="./milvus_sumobot.db")

fields = [
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True, auto_id=True),
    FieldSchema(name="state_vec", dtype=DataType.FLOAT_VECTOR, dim=5),
    FieldSchema(name="action", dtype=DataType.VARCHAR, max_length=64),
]
schema = CollectionSchema(fields, description="Sumobot state → action mapping")
col = Collection(name="sumobot_states", schema=schema)

col.create_index(field_name="state_vec", index_params={
    "index_type": "GPU_IVF_FLAT" if has_gpu else "IVF_FLAT",
    "metric_type": "L2",
    "params": {"nlist": 1024}
})
```

**Schema Definition:**
- `id`: Auto-increment primary key
- `state_vec`: 5D float vector (the searchable field)
- `action`: String action (e.g., "Accelerate 0.5")

**Index Types:**
- `IVF_FLAT`: Inverted File with flat cluster representatives (fast approximate)
- `GPU_IVF_FLAT`: Same but accelerated by GPU (10x faster on NVIDIA)
- `nlist=1024`: Create 1024 clusters (balance speed vs. accuracy)

#### Batch Insert

```python
def encode_state(state_str):
    parts = dict(item.split('=') for item in state_str.strip('.').split(', '))
    return np.array([
        float(parts["AngleToEnemy"]) / 180.0,
        float(parts["AngleToEnemyScore"]),
        float(parts["DistanceToEnemyScore"]),
        float(parts["NearBorderArenaScore"]),
        float(parts["FacingToArena"]),
    ], dtype=np.float32)

batch_vecs, batch_actions = [], []
with open("llm_dataset_train.jsonl", "r") as f:
    for line in f:
        item = json.loads(line)
        batch_vecs.append(encode_state(item["state"]).tolist())
        batch_actions.append(item["action"])

        if len(batch_vecs) >= 5000:
            col.insert([batch_vecs, batch_actions])
            batch_vecs, batch_actions = [], []

col.flush()
```

**Batching Strategy:**
- Read 5000 entries at a time
- Encode each state string → 5D vector
- Insert batch into Milvus (faster than individual inserts)
- Flush to disk (persist)

**Result:** 1.2M vectors with actions now searchable in <1ms

---

## Visualizations

### Vector Search Similarity Example

```
Query State: [0.45, 0.99, 0.81, 0.19, -0.98]
            (angle≈45°, close, center-facing)

                    ┌─────────────────────────────────────────┐
                    │ Milvus IVF Search                       │
                    │ Check 64 nearest clusters (~400K vecs)  │
                    └────────┬────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
   Cluster 12          Cluster 45           Cluster 67
   
   [0.44, 0.98, ...]   [0.51, 0.90, ...]   [0.10, 0.72, ...]
   Distance: 0.051 ✅  Distance: 0.18      Distance: 0.95
   Action: "Acc 0.5"   Action: "Turn 0.3"  Action: "Dash"
   
                    ┌────────────────────┐
                    │ WINNER             │
                    │ Distance: 0.051    │
                    │ Action: "Acc 0.5"  │
                    └────────────────────┘
```

**Why Cluster 12 Wins:**
- Smallest distance (0.051) = most similar state
- Action "Accelerate 0.5" likely worked well in that past situation
- New state is almost identical → same action should work now

### Batch Query Latency Breakdown

```
┌──────────────────────────────────────────────────────────┐
│ Query from Unity Bot (Time = 0ms)                        │
│                                                          │
│ Step 1: GenerateState() → 0.1ms                          │
│         (5 API calls to extract game state)              │
│                                                          │
│ Step 2: Serialize JSON → 0.05ms                          │
│         {"state": "...", "top_k": "1"}                   │
│                                                          │
│ Step 3: HTTP Transmission → 0.3ms                        │
│         Packets sent to localhost:9999                   │
│                                                          │
│ Step 4: ★ VECTOR SEARCH → 0.73ms ★ (Dominant)           │
│         Milvus searches 64 clusters                      │
│         Computes 60 distance calculations                │
│         Returns nearest neighbor                         │
│                                                          │
│ Step 5: Parse Response → 0.05ms                          │
│         Decode "Accelerate 0.5"                          │
│                                                          │
│ Step 6: HTTP Return → 0.2ms                              │
│         Response packets back to Unity                   │
│                                                          │
│ Total Round-Trip: ~1.5ms                                 │
│                                                          │
│ But... Unity awaits for next frame                       │
│    Frame time = 16.6ms (60 FPS)                          │
│    So visible latency: 1 frame (~16.6ms)                 │
└──────────────────────────────────────────────────────────┘
```

**Key Insight:** Network latency is small, but game frames are large. The bot can query async since each frame is 16.6ms wide.

### Comparative Behavior Under Different Scenarios

```
Scenario A: Enemy Very Close (state = [10°, 0.95, 0.95, 0.10, -0.80])
                                      ↓
              Query 1.2M similar past states
                                      ↓
         ┌────────────────────────────────────────┐
         │ Nearest neighbors all had actions like │
         │ "TurnLeft 0.2" / "TurnRight 0.2"       │
         │ (aggressive maneuvering)               │
         └────────────────────────────────────────┘
         
         Decision: Returned action = "TurnLeft 0.2" ✓ Good!


Scenario B: Enemy Far, We're at Arena Edge (state = [90°, 0.50, 0.20, 0.95, 0.90])
                                      ↓
              Query 1.2M similar past states
                                      ↓
         ┌────────────────────────────────────────┐
         │ Nearest neighbors had actions like     │
         │ "Accelerate 0.4" / "Accelerate 0.5"    │
         │ (closing distance, moving inward)      │
         └────────────────────────────────────────┘
         
         Decision: Returned action = "Accelerate 0.4" ✓ Good!


Scenario C: UNSEEN STATE (edge case not in training data)
              (e.g., enemy at 87.5° at exact edge with specific rotation)
                                      ↓
              Query finds next-best match
              distance = 0.34 (farther than typical 0.051)
                                      ↓
         ┌────────────────────────────────────────┐
         │ Compromise action from "similar enough"│
         │ past state                             │
         └────────────────────────────────────────┘
         
         ⚠️ Risk: Action might be suboptimal but still reasonable
```

---

## Improvements

### Improvement 1: Top-K Ensemble (Voting System)

**Problem:** Single nearest neighbor can be noisy (one outlier action ruins everything).

**Solution:** Retrieve top-5 similar states, vote on action, choose consensus.

**Code Example:**
```csharp
public override void OnBotUpdate()
{
    ActionRequest req = new()
    {
        state = GenerateState(),
        top_k = "5"  // Request 5 nearest neighbors instead of 1
    };

    _ = PostInferenceAsync(req);
    Submit();
}

private async Task<ActionResponse> PostInferenceAsync(ActionRequest req)
{
    // ... HTTP request code ...

    var resp = JsonConvert.DeserializeObject<ActionResponse>(responseText);
    
    // ★ NEW: Vote on action across top-5 results
    Dictionary<string, int> actionVotes = new();
    foreach (var top_result in resp.action)  // Multiple results now
    {
        string action = top_result.Key;
        actionVotes[action] = actionVotes.ContainsKey(action) 
            ? actionVotes[action] + 1 
            : 1;
    }
    
    // Pick most-voted action
    string consensusAction = actionVotes.OrderByDescending(x => x.Value).First().Key;
    Enqueue(GetAction(consensusAction, 0.3f));
    
    return resp;
}
```

**Impact:**
- **Pros**: More robust to outliers, smooth action selection
- **Cons**: Slightly slower (needs to parse 5 results vs. 1), top-5 search ~2ms vs 0.7ms

**When to Use:** If single action is jittery/unreliable.

---

### Improvement 2: Distance-Weighted Action Confidence

**Problem:** All top-K neighbors treated equally. A state with distance=0.051 should be more trusted than distance=0.40.

**Solution:** Weight actions by inverse distance (closer = higher weight).

**Code Example:**
```python
# In api.py - Modify query_action to return top-5 with distances

def query_action_weighted(state_str: str, top_k: int = 5) -> dict:
    vec = encode_state(...)
    
    result = col.search(
        data=[vec.tolist()],
        anns_field="state_vec",
        param={"nprobe": NPROBE},
        limit=top_k,
        output_fields=["action"],
    )
    
    # ★ NEW: Calculate confidence weights
    weighted_actions = {}
    total_weight = 0
    
    for hit in result[0]:
        distance = hit.distance
        # Closer distance = higher weight (inverse relationship)
        weight = 1.0 / (distance + 0.01)  # +0.01 avoid divide-by-zero
        action = hit.entity.get("action")
        
        weighted_actions[action] = weighted_actions.get(action, 0) + weight
        total_weight += weight
    
    # Normalize weights to probabilities
    action_confidence = {
        action: weight / total_weight 
        for action, weight in weighted_actions.items()
    }
    
    return {
        "action": action_confidence,
        "confidence_weighted": True,
        "search_time_ms": round(search_time, 2)
    }
```

**Example Scenario:**
```
Top-5 neighbors:
  1. Distance 0.051, "Accelerate 0.5" → Weight = 1/0.051 = 19.6
  2. Distance 0.08,  "Accelerate 0.5" → Weight = 1/0.08 = 12.5
  3. Distance 0.15,  "TurnLeft 0.2"   → Weight = 1/0.15 = 6.7
  4. Distance 0.22,  "Accelerate 0.5" → Weight = 1/0.22 = 4.5
  5. Distance 0.31,  "Dash"            → Weight = 1/0.31 = 3.2

Total weight = 47.0

Normalized confidence:
  "Accelerate 0.5" → (19.6 + 12.5 + 4.5)/47.0 = 68.2% confidence ✅ Clear winner
  "TurnLeft 0.2"   → 6.7/47.0 = 14.3% confidence
  "Dash"           → 3.2/47.0 = 6.8% confidence

Decision: Execute "Accelerate 0.5" with 68% confidence
```

**Impact:**
- **Pros**: Accounts for uncertainty, builds confidence scores
- **Cons**: Slightly more compute, need to return distances from API

---

### Improvement 3: Periodic Database Refresh (Online Learning)

**Problem:** Database is static from training. New successful strategies not captured.

**Solution:** Log new state-action pairs from successful gameplay, periodically retrain database.

**Code Example:**
```csharp
// In Unity bot - capture successful moves

public class ActionLogger
{
    private List<(string state, string action)> successfulMoves = new();

    public void LogSuccess(string prevState, string action)
    {
        successfulMoves.Add((prevState, action));
    }

    public void SaveAndExport()
    {
        // Save to JSON every 100 frames
        using (StreamWriter writer = new("new_training_data.jsonl", true))
        {
            foreach (var (state, action) in successfulMoves)
            {
                writer.WriteLine(JsonConvert.SerializeObject(
                    new { state = state, action = action }
                ));
            }
        }
        successfulMoves.Clear();
    }
}

// Periodically (every 1000 frames):
// 1. Export new_training_data.jsonl
// 2. Run: python refresh_db.py --append new_training_data.jsonl
// 3. Reimport database, rebuild index
// 4. Restart API server
```

**Python Script (refresh_db.py):**
```python
import json
from pymilvus import connections, Collection
import numpy as np

connections.connect(uri="./milvus_sumobot.db")
col = Collection("sumobot_states")
col.load()

# Batch import new data
with open("new_training_data.jsonl", "r") as f:
    batch_vecs, batch_actions = [], []
    for line in f:
        item = json.loads(line)
        vec = encode_state(item["state"]).tolist()
        batch_vecs.append(vec)
        batch_actions.append(item["action"])
        
        if len(batch_vecs) >= 5000:
            col.insert([batch_vecs, batch_actions])
            batch_vecs, batch_actions = [], []

if batch_vecs:
    col.insert([batch_vecs, batch_actions])

col.flush()
print(f"✅ Database now has {col.num_entities:,} entities")
```

**Impact:**
- **Pros**: Bot improves over time, captures new strategies, adapts to player style
- **Cons**: Requires offline retraining (downtime), database grows unbounded

---

## Do's & Don'ts

### DO:

> [!NOTE]
> **1. Critical for Stability: Validate API Server Availability Before Gameplay**  
> ```csharp
> public override void OnBotInit(SumoAPI botAPI)
> {
>     api = botAPI;
>     
>     // ★ NEW: Verify API server is running
>     try
>     {
>         using (UnityWebRequest www = new(APIEndpoint + "/health", "GET"))
>         {
>             var request = www.SendWebRequest();
>             
>             // Wait for response (blocking, but only at startup)
>             int timeout = 5000; // 5 seconds
>             while (!request.isDone && timeout > 0)
>             {
>                 System.Threading.Thread.Sleep(100);
>                 timeout -= 100;
>             }
>             
>             if (www.result == UnityWebRequest.Result.Success)
>             {
>                 Logger.Info("✅ API Server Ready: " + www.downloadHandler.text);
>             }
>             else
>             {
>                 throw new Exception("❌ API Server Not Responding!");
>             }
>         }
>     }
>     catch (Exception e)
>     {
>         Logger.Error($"❌ API initialization failed: {e.Message}");
>         throw;
>     }
> }
> ```
>
> **Why?** If API server crashed or not running:
> - ❌ Bot hangs indefinitely waiting for response
> - ❌ No action queued → bot stands still (loses match)
> - ❌ Silent failure (hard to debug)
>
> **With Validation:**
> - ✅ Caught at startup, not mid-match
> - ✅ Clear error message
> - ✅ Can fallback to default strategy if needed
> 
> **2. For Robustness: Handle Network Timeouts Gracefully**  
>
> ```csharp
> private async Task<ActionResponse> PostInferenceAsync(ActionRequest req)
> {
>     if (isGenerating) return null;
>     
>     isGenerating = true;
>
>     try
>     {
>         string json = JsonConvert.SerializeObject(req);
>
>         using (UnityWebRequest www = new(APIEndpoint, "POST"))
>         {
>             byte[] bodyRaw = Encoding.UTF8.GetBytes(json);
>             www.uploadHandler = new UploadHandlerRaw(bodyRaw);
>             www.downloadHandler = new DownloadHandlerBuffer();
>             www.SetRequestHeader("Content-Type", "application/json");
>             
>             // ★ NEW: Set timeout
>             www.timeout = 2; // 2 seconds max
>
>             var operation = www.SendWebRequest();
>
>             // ★ NEW: Break early if timeout
>             float elapsed = 0;
>             while (!operation.isDone && elapsed < 3f)
>             {
>                 await Task.Delay(10); // More responsive timeout check
>                 elapsed += Time.deltaTime;
>             }
>
>             if (!operation.isDone)
>             {
>                 Logger.Warn("⏱️  API query timeout, falling back to safer action");
>                 isGenerating = false;
>                 Enqueue(new AccelerateAction(InputType.Script, 0.1f));
>                 return null;
>             }
>
>             if (www.result != UnityWebRequest.Result.Success)
>             {
>                 Logger.Warn($"❌ API error: {www.error}");
>                 isGenerating = false;
>                 Enqueue(new AccelerateAction(InputType.Script, 0.1f)); // Safe fallback
>                 return null;
>             }
>
>             // ... normal parsing ...
>         }
>     }
>     catch (Exception e)
>     {
>         Logger.Error($"Exception in PostInferenceAsync: {e}");
>         isGenerating = false;
>         Enqueue(new AccelerateAction(InputType.Script, 0.1f));
>         return null;
>     }
> }
> ```
>
> **Why?** Network can be flaky:
> - API server might be restarting
> - Network congestion
> - Out of memory (database issue)
>
> **Without Timeout:**
> - ❌ Bot waits forever
> - ❌ Frame rate drops (Unity frame blocked)
> - ❌ Player sees stutter
>
> **With Timeout + Fallback:**
> - ✅ Max 2 second wait
> - ✅ Fallback action executes (safer than nothing)
> - ✅ Next query tries again
> 
> **3. For Performance Optimization: Monitor Database Size and Query Latency**
>
> ```python
> # Add monitoring endpoint to api.py
>
> import time
> from collections import deque
>
> class PerformanceMonitor:
>     def __init__(self, window_size=100):
>         self.latencies = deque(maxlen=window_size)
>         self.last_report_time = time.time()
>     
>     def record_query(self, latency_ms: float):
>         self.latencies.append(latency_ms)
>         
>         # Report every 10 seconds
>         if time.time() - self.last_report_time > 10:
>             avg_latency = sum(self.latencies) / len(self.latencies)
>             max_latency = max(self.latencies)
>             p95 = sorted(self.latencies)[int(len(self.latencies) * 0.95)]
>             
>             print(f"📊 Performance: avg={avg_latency:.2f}ms, p95={p95:.2f}ms, max={max_latency:.2f}ms")
>             self.last_report_time = time.time()
>
> monitor = PerformanceMonitor()
>
> @app.post("/query")
> def query(input: QueryInput):
>     start = time.time()
>     result = query_action_from_string(input.state, input.top_k)
>     latency = (time.time() - start) * 1000
>     
>     monitor.record_query(latency)
>     
>     return result
>
> @app.get("/metrics")
> def get_metrics():
>     return {
>         "collection_size": col.num_entities,
>         "avg_latency_ms": sum(monitor.latencies) / len(monitor.latencies),
>         "p95_latency_ms": sorted(monitor.latencies)[int(len(monitor.latencies) * 0.95)],
>         "index_type": "GPU_IVF_FLAT" if HAS_GPU else "IVF_FLAT"
>     }
> ```
>
> **Monitoring Checklist:**
> - Database size growing? (1.2M → 2M+?) → Consider archiving old data
> - Latency degrading? (0.7ms → 3ms+?) → Rebuild index or reduce nprobe
> - GPU available? → Switch to GPU mode for 10x speedup

> [!CAUTION]
> **1. Common Mistake: Use Raw Enemy Position Without Normalization**
>
> ```csharp
> // ❌ BAD: Raw coordinates change constantly
> var state = $"EnemyX={api.EnemyRobot.Position.x}, EnemyY={api.EnemyRobot.Position.y}";
> // Example: EnemyX=45.3, EnemyY=67.8 (arena-dependent)
>
> // Even if enemy is "nearby", raw positions differ
> // "EnemyX=45.3" ≠ "EnemyX=45.31" in exact matching
> // But in vector space, they're VERY close (distance ~0.01)
> // → Vector DB might confuse them with different arena states
>
> // ✅ GOOD: Normalize distances (what matters for tactics)
> var distanceToEnemy = 1 - api.DistanceNormalized();  // 0.0 to 1.0
> var angleToEnemy = api.Angle(normalized: true);      // -1.0 to 1.0
> ```
>
> **Why?** 
> - Raw coordinates are arena-absolute (position in world space)
> - Tactics depend on **relative geometry** (how far, what direction, edge proximity)
> - Normalized values (0-1 or -1 to 1) are invariant to arena size
> - Vector DB benefits from normalized, bounded features
> 
> **2. Easy to Overlook: Ignore the Distance Metric in Predictions**  
>
> ```csharp
> // ❌ BAD: Assume all API responses are equally confident
> var resp = JsonConvert.DeserializeObject<ActionResponse>(responseText);
> foreach (var action in resp.action)
> {
>     Enqueue(GetAction(action.Key, action.Value ?? 0.1f));
> }
> // Distance might be 0.8 (very dissimilar state!)
> // But code treats it same as distance 0.05
>
> // ✅ GOOD: Check distance, adjust confidence
> if (resp.distance > 0.5)
> {
>     Logger.Warn($"⚠️  Low confidence match (distance={resp.distance})");
>     // Maybe use a conservative action instead
>     Enqueue(new AccelerateAction(InputType.Script, 0.05f)); // Smaller magnitude
> }
> else if (resp.distance > 0.1)
> {
>     Logger.Info($"ℹ️  Moderate confidence (distance={resp.distance})");
>     Enqueue(GetAction(action.Key, action.Value ?? 0.2f)); // Normal action
> }
> else
> {
>     Logger.Debug($"✅ High confidence (distance={resp.distance})");
>     Enqueue(GetAction(action.Key, action.Value ?? 0.3f)); // Full action
> }
> ```
>
> **Why?**
> - **Distance = uncertainty**: High distance means "we haven't seen exactly this state before"
> - **Unseen states are risky**: The action might be wrong
> - **Conservative approach**: Lower magnitude or safer action when uncertain
> 
> **State Management: Query Without Checking if Battle is Active**  
>
> ```csharp
> // ❌ BAD: Query even during setup/end phases
> public override void OnBotUpdate()
> {
>     ActionRequest req = new()
>     {
>         state = GenerateState(),
>         top_k = "1"
>     };
>
>     _ = PostInferenceAsync(req);  // Always query!
>     Submit();
> }
> // Problem: During setup phase, some APIs might be uninitialized
> // → GenerateState() throws exception or returns garbage
>
> // ✅ GOOD: Guard with battle state check
> public override void OnBotUpdate()
> {
>     // Check if in active battle
>     if (api.BattleInfo?.State != BattleState.Battle_Ongoing)
>     {
>         Logger.Debug("Battle not active, skipping inference");
>         Submit();
>         return;
>     }
>
>     ActionRequest req = new()
>     {
>         state = GenerateState(),
>         top_k = "1"
>     };
>
>     _ = PostInferenceAsync(req);
>     Submit();
> }
> ```
>
> **Why?**
> - Battle lifecycle: Setup → Ongoing → Finished
> - Early phases: APIs incomplete, can cause null references
> - Wasted queries: API would get invalid state strings
> - Clean fallback: Bot does nothing (Submit without actions) during non-battle phases
> 
> **4. Defensive Programming: Assume API Response Format Without Validation**  
>
> ```csharp
> // ❌ BAD: Assume response always has exactly what we expect
> var resp = JsonConvert.DeserializeObject<ActionResponse>(responseText);
> foreach (var action in resp.action)
> {
>     Enqueue(GetAction(action.Key, action.Value ?? 0.1f));
> }
> // If API changes format or returns error, crash!
>
> // ✅ GOOD: Validate response structure
> try
> {
>     var resp = JsonConvert.DeserializeObject<ActionResponse>(responseText);
>     
>     if (resp == null || resp.action == null || resp.action.Count == 0)
>     {
>         Logger.Warn("❌ Invalid response: empty action dict");
>         Enqueue(new AccelerateAction(InputType.Script, 0.1f));
>         return;
>     }
>     
>     var firstAction = resp.action.FirstOrDefault();
>     if (string.IsNullOrEmpty(firstAction.Key))
>     {
>         Logger.Warn("❌ Invalid action name");
>         Enqueue(new AccelerateAction(InputType.Script, 0.1f));
>         return;
>     }
>     
>     Enqueue(GetAction(firstAction.Key, firstAction.Value ?? 0.1f));
> }
> catch (JsonException e)
> {
>     Logger.Error($"❌ Failed to parse API response: {e.Message}");
>     Enqueue(new AccelerateAction(InputType.Script, 0.1f));
> }
> ```
>
> **Why?**
> - API might return partial data if database query fails
> - Network corruption could garble JSON
> - Version mismatch between bot and API
> - Validation prevents silent failures and mysterious crashes

---

## Summary

The **Vector Database Retrieval** approach is a practical, data-driven alternative to learned models. Instead of training neural networks to predict actions, we store historical state-action pairs and retrieve the most similar past decision when facing new situations.

### Strengths

1. **Extremely Fast**: <1ms query latency using vector indexing
2. **Data-Driven**: Learns from human gameplay patterns directly (no manual tuning)
3. **Interpretable**: Can understand why bot made decision ("matched state X with distance 0.05")
4. **Scalable**: Milvus handles millions of vectors, distributed if needed
5. **No Training Cost**: Strategy emerges from data, not compute-heavy training loop
6. **Adaptive**: Easy to add new data, improve by collecting more gameplay

### Limitations

1. **Requires Good Training Data**: Bot quality = training data quality (garbage in, garbage out)
2. **No Lookahead**: Doesn't see consequences of actions (myopic)
3. **No Explicit Learning**: Can't improve during match (frozen strategy from training)
4. **Database-Dependent**: API server failure = bot non-functional
5. **Edge Case Vulnerability**: Unseen states have no good match, fallback to nearest neighbor (might be wrong)
6. **Memory Overhead**: 1.2M vectors × 5 dims × 4 bytes = ~24MB (plus index overhead ~50MB total)

**Best Used When:**
- You have high-quality gameplay data (human or simulation-based)
- Inference speed is critical (<5ms latency required)
- Decisions depend on recent/contextual patterns
- You want interpretable, auditable decisions

**Not Recommended When:**
- Training data is small (<10K examples)
- Actions require lookahead/planning
- Edge cases are common and unpredictable
- You need online learning during gameplay

</details>
