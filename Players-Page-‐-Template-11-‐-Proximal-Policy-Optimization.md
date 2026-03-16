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
