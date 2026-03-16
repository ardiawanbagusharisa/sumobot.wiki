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