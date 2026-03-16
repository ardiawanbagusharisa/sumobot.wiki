# AIBot_NN

> [!NOTE] 
> This doc is an explanation of `AIBot_NN`.

## Overview

### Algorithm & Approach

**AIBot_NN** is an advanced bot architecture that uses **Artificial Neural Networks (ANN)** to learn optimal decision-making through **supervised learning**. Unlike hand-crafted heuristics (Fuzzy, Utility) or evolutionary algorithms (GA), neural networks discover decision patterns directly from data by adjusting millions of weight parameters through backpropagation.

#### Core Algorithm: Neural Network Training Pipeline

```
EPISODE LOOP (Multiple turns, ~10 seconds per episode)
│
├─ Frame N: FORWARD PASS + ACTION EXECUTION
│  ├─ INPUT LAYER (6 inputs):
│  │  ├─ Position X (normalized to arena radius)
│  │  ├─ Position Y (normalized to arena radius)
│  │  ├─ Angle to enemy [−180°, +180°]
│  │  ├─ Distance normalized [0, 1]
│  │  ├─ Is Dash on cooldown? [0 or 1]
│  │  └─ Is Skill on cooldown? [0 or 1]
│  │
│  ├─ HIDDEN LAYER (16 neurons, Tanh activation):
│  │  ├─ For each hidden neuron i:
│  │  │  hidden[i] = Tanh(bias1[i] + Σ(input[j] × weights1[j,i]))
│  │  └─ Tanh squashes values to [−1, 1] range
│  │
│  ├─ OUTPUT LAYER (5 neurons, Tanh activation):
│  │  ├─ Accelerate   [−1, 1] → clipped to [0, 1]
│  │  ├─ TurnLeft     [−1, 1] → only use if angle > 0
│  │  ├─ TurnRight    [−1, 1] → only use if angle < 0
│  │  ├─ Dash         [−1, 1] → binary, 0.05 threshold
│  │  └─ Skill        [−1, 1] → binary, 0.05 threshold
│  │
│  ├─ ACTION EXECUTION:
│  │  ├─ Generate action commands from outputs
│  │  ├─ Execute via Enqueue(action)
│  │  └─ Submit() to game
│  │
│  └─ TARGET LABEL GENERATION (Supervised Learning):
│     ├─ Target[0] (Accelerate) = Clamp01(actual_accelerate_used)
│     ├─ Target[1] (TurnLeft) = |angle| / 180 if angle > 0, else 0
│     ├─ Target[2] (TurnRight) = |angle| / 180 if angle < 0, else 0
│     ├─ Target[3] (Dash) = 1 if dash_available & aligned, else 0
│     └─ Target[4] (Skill) = 1 if skill_available & aligned, else 0
│
├─ BACKPROPAGATION (Gradient Descent):
│  ├─ Step 1: Compute output layer error:
│  │  dOutput[i] = (output[i] − target[i]) × (1 − output[i]²)
│  │  (Tanh derivative: d/dx[Tanh(x)] = 1 − Tanh²(x))
│  │
│  ├─ Step 2: Backpropagate to hidden layer:
│  │  dHidden[i] = Σ(dOutput[j] × weights2[i,j]) × (1 − hidden[i]²)
│  │
│  ├─ Step 3: Update output weights:
│  │  weights2[i,j] -= learningRate × dOutput[j] × hidden[i]
│  │  bias2[i] -= learningRate × dOutput[i]
│  │
│  └─ Step 4: Update input weights:
│     weights1[i,j] -= learningRate × dHidden[j] × input[i]
│     bias1[i] -= learningRate × dHidden[i]
│
├─ LOSS CALCULATION (Mean Squared Error):
│  MSE = Σ(output[i] − target[i])² / n_outputs
│
└─ REPEAT for next frame until episode timeout (10s)

EPISODE END:
└─ Save model if requested, reset timer
```

#### Core Concepts

**Supervised Learning**:
- Network sees input state and predicts action outputs
- Compares prediction against "ideal" target behavior
- Adjusts weights to reduce error (loss)
- Learns by imitation: "What SHOULD I do in this state?"

**Backpropagation**:
- Calculates how much each weight contributed to error
- Propagates error backward from outputs → hidden → inputs
- Updates weights in direction that reduces error
- Local optimization via gradient descent

**Activation Function - Tanh**:
$$\tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}$$
- Squashes input to [−1, 1] range
- Derivative: $\frac{d}{dx}[\tanh(x)] = 1 - \tanh^2(x)$
- Non-linear: enables learning complex patterns

**Architecture**:
- **Input Layer**: 6 dimensions (state representation)
- **Hidden Layer**: 16 neurons (learned feature extractor)
- **Output Layer**: 5 neurons (action decisions)
- **Weights**: 6×16 + 16×5 = 176 parameters + 21 biases = ~200 total parameters

#### Related Classes & Systems

| Class/System | Purpose |
|---|---|
| `AIBot_NN` | Main bot: manages game state, calls NN, executes actions, trains network |
| `NeuralNetwork` | Implements 2-layer MLP: forward pass, backpropagation, weight updates |
| `NetworkData` | Serializable container for saving/loading model weights to JSON |
| `Forward Pass` | Compute outputs from inputs via matrix multiply + activation |
| `Backpropagation` | Calculate gradients and update weights via chain rule |
| `Training Loop` | Iterative: forward → target generation → backprop → weight update |

---

## Code Explanations

### AIBot_NN Class: Bot Template Properties

```csharp
public class AIBot_NN : Bot
{
    #region Bot Template Properties
    public override string ID => "Bot_NN";
    public override SkillType DefaultSkillType => SkillType.Boost;
    private SumoAPI api;
    #endregion
```

**Explanation:**

- **`ID`**: Bot identifier ("Bot_NN")
- **`DefaultSkillType`**: Default skill ability (Boost or Stone)
- **`api`**: Cached reference to game API for state queries and action execution

---

### AIBot_NN Fields: Neural Network Configuration

```csharp
#region NN Configs
public bool loadModel = true;
public bool saveModel = false;
public string modelFileName = "NN_Model";
public string csvLogFileName = "NN_LearningLog.csv";
public float learningRate = 0.01f;
public float maxEpisodeTime = 10f;
public float angleThreshold = 10f;
public int totalEpisodes = 0;

public int input = 4; // Position X, Position Y, Angle, Distance Normalized
public int hidden = 16; // Hidden layer size
public int output = 5; // Accelerate, TurnLeft, TurnRight, Dash, Skill

private NeuralNetwork NN;
[SerializeField]
private float timer = 0f;
#endregion
```

**Configuration Parameters:**

- **`loadModel`** (default true): Load pre-trained model on startup
- **`saveModel`** (default false): Save model periodically during training (editor only)
- **`modelFileName`**: Which model to load/save ("NN_Model" → "ML/Models/NN/NN_Model.json")
- **`csvLogFileName`**: Logging file for learning metrics (losses, outputs, targets)
- **`learningRate`** (default 0.01f): Step size for weight updates
  - Higher = faster learning but unstable (may overshoot)
  - Lower = slower but more stable convergence
  - Sweet spot: 0.001−0.1 for this architecture

- **`maxEpisodeTime`** (default 10s): How long before episode resets
- **`angleThreshold`** (10°): Minimum alignment before accelerating (prevents running away from enemy)

**Network Architecture:**

- **`input = 4` (comment says 4, but code uses 6)**: Contradiction in comments
  - **Actual inputs**: 6 (posX, posY, angle, distNormalized, isDashCD, isSkillCD)
  - **Output actions**: 5 (Accelerate, TurnLeft, TurnRight, Dash, Skill)
  - **Hidden neurons**: 16 (learned feature extractor)

> [!NOTE]
> The comment says "4 inputs" but code uses 6. This is likely a documentation bug. The NeuralNetwork is instantiated with `new NeuralNetwork(input=4, hidden=16, output=5)` but ThinkAndAct() passes 6 inputs. This causes a **dimension mismatch** — the network will crash or silently drop the last 2 inputs.

- **`NN`**: The neural network instance (lazy-loaded on startup)
- **`timer`**: Tracks elapsed time in current episode

---

### Method: OnBotInit

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    api = botAPI;

    string path = "ML/Models/NN/" + modelFileName;
    if (loadModel)
    {
        NN = NeuralNetwork.Load(path);
        Logger.Info($"Loaded NN from {path}");
        return;
    }
    else
    {
        // 4 Inputs: Position X, Position Y, Angle, Distance Normalized
        // 5 Outputs: Accelerate, TurnLeft, TurnRight, Dash, Skill 
        NN = new NeuralNetwork(input, hidden, output);
        Logger.Info("Created new NN");
    }

    totalEpisodes = 0;
}
```

**Purpose**: Initialize bot with neural network (either load pre-trained or create new).

**Flow**:
1. Cache SumoAPI reference for state/action access
2. Check if `loadModel = true`:
   - If yes: Load weights from file (resume training on pre-trained model)
   - If no: Create fresh network with random weights (start from scratch)
3. Reset episode counter

**Critical Issue**: Uses `input=4` but needs `input=6` to match actual input count in ThinkAndAct().

---

### Method: OnBotUpdate (Main Execution Loop)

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
}
```

**Purpose**: Execute one frame of bot behavior.

**Flow**:
1. **Run network**: ThinkAndAct() computes outputs, trains network
2. **Submit actions**: Send enqueued actions to game
3. **Track time**: Increment timer by ~16.67ms (1 frame at 60 FPS)
4. **Episode reset**: Every 10 seconds:
   - Call ResetEpisode() to increment episode count
   - Log state info (angle, distance, positions)

---

### Method: OnBattleStateChanged

```csharp
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    Logger.Info($"{state}. Winner: {winner}");

    if (state == BattleState.Battle_End)
    {
        ClearCommands();
#if UNITY_EDITOR
        if (saveModel)
        {
            string path = "Assets/Resources/ML/Models/NN/" + modelFileName + ".json";
            NN.Save(path);
            Logger.Info($"Saved NN to {path}");
        }
#endif
    }
}
```

**Purpose**: Lifecycle event when battle ends.

**Behavior**:
- Log state change
- If battle ends:
  - Clear queued commands
  - Save model if `saveModel = true` (editor only)

---

### Method: OnBotCollision

```csharp
public override void OnBotCollision(BounceEvent bounceEvent)
{
    ClearCommands();
}
```

**Purpose**: Reset on collision (failed action sequence).

Simply clears command queue to prevent stale actions from executing.

---

### Method: ThinkAndAct (Main Decision Loop)

```csharp
private void ThinkAndAct()
{
    float posX = api.MyRobot.Position.x / api.BattleInfo.ArenaRadius;
    float posY = api.MyRobot.Position.y / api.BattleInfo.ArenaRadius;
    float angle = api.Angle();
    float distanceNormalized = api.DistanceNormalized();
    float isDashCD = api.MyRobot.IsDashOnCooldown ? 1f : 0f;
    float isSkillCD = api.MyRobot.Skill.IsSkillOnCooldown ? 1f : 0f;

    // Get inputs and outputs for NN
    // [Edit later] Consider to use IsDashCD and IsSkillCD as inputs too
    float[] inputs = new float[] { posX, posY, angle, distanceNormalized, isDashCD, isSkillCD };

    float[] outputs = NN.Forward(inputs);

    float accelerate = outputs[0];      // 0 to 1
    float turnLeft = outputs[1];        // -1 to 1
    float turnRight = outputs[2];       // -1 to 1
    float dash = outputs[3];          // 0 or 1
    float skill = outputs[4];         // 0 or 1

    float angleInDur = Mathf.Abs(angle) / api.MyRobot.RotateSpeed;

    if (angle > 0 && turnLeft > 0.05f)
    {
        Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, Mathf.Max(0.1f, Mathf.Clamp01(angleInDur))));
    }
    else if (angle < 0 && turnRight > 0.05f)
    {
        Enqueue(new TurnAction(InputType.Script, ActionType.TurnRight, Mathf.Max(0.1f, Mathf.Clamp01(angleInDur))));
    }

    if (Mathf.Abs(angle) < angleThreshold && accelerate > 0.05f)
    {
        Enqueue(new AccelerateAction(InputType.Script, Mathf.Max(0.1f, Mathf.Clamp01(accelerate))));
    }

    if (!api.MyRobot.IsDashOnCooldown && dash > 0.05f)
    {
        Enqueue(new DashAction(InputType.Script));
    }
    if (!api.MyRobot.Skill.IsSkillOnCooldown && skill > 0.05f)
    {
        if (DefaultSkillType == SkillType.Boost || (DefaultSkillType == SkillType.Stone && api.DistanceNormalized(api.MyRobot.Position, api.BattleInfo.ArenaPosition) > 0.8f))
        {
            Enqueue(new SkillAction(InputType.Script));
        }
    }

    // Train 
    float[] targetOutputs = new float[5];
    targetOutputs[0] = Mathf.Clamp01(accelerate);
    targetOutputs[1] = angle > 0 ? Mathf.Abs(angle) / 180f : 0f;
    targetOutputs[2] = angle < 0 ? Mathf.Abs(angle) / 180f : 0f;
    targetOutputs[3] = !api.MyRobot.IsDashOnCooldown && Mathf.Abs(angle) < angleThreshold ? 1f : 0f;
    targetOutputs[4] = !api.MyRobot.Skill.IsSkillOnCooldown && Mathf.Abs(angle) < angleThreshold ? 1f : 0f;

    NN.Train(inputs, targetOutputs, learningRate);

#if UNITY_EDITOR
    if (saveModel)
        LogNNLearning(inputs, outputs, targetOutputs, CalculateLoss(outputs, targetOutputs));
#endif
}
```

**Purpose**: Core decision-making loop. Queries network, executes actions, trains via backprop.

**Step 1: Input Normalization**

```
State → Inputs:
├─ posX = robot_position.x / arena_radius  [−1, 1]
├─ posY = robot_position.y / arena_radius  [−1, 1]
├─ angle = angle_to_enemy [−180°, 180°]
├─ distanceNormalized = 1 − (distance / max_distance) [0, 1]
├─ isDashCD = 1 if dash_on_cooldown, else 0 [0, 1]
└─ isSkillCD = 1 if skill_on_cooldown, else 0 [0, 1]

Total: 6 inputs (mismatches constructor's input=4)
```

**Step 2: Forward Pass**

```csharp
float[] outputs = NN.Forward(inputs);
// outputs[0] = accelerate (tanh output, [−1, 1])
// outputs[1] = turnLeft
// outputs[2] = turnRight
// outputs[3] = dash
// outputs[4] = skill
```

Network computes prediction. Tanh squashes all outputs to [−1, 1].

**Step 3: Action Execution**

```
Turn Logic:
├─ If angle > 0 (enemy to left) AND turnLeft > 0.05:
│  └─ Enqueue TurnLeft action
├─ If angle < 0 (enemy to right) AND turnRight > 0.05:
│  └─ Enqueue TurnRight action
└─ Both can execute (sequential turn)

Accelerate Logic:
├─ Only if well-aligned: |angle| < angleThreshold (10°)
└─ Only if network recommends: accelerate > 0.05 (threshold)

Dash Logic:
├─ Only if available (not on cooldown)
└─ Binary: dash > 0.05 triggers immediate dash

Skill Logic:
├─ Only if available (not on cooldown)
├─ Special geeks: Boost always OK; Stone only when near arena edge
└─ Binary: skill > 0.05 triggers
```

**Step 4: Target Label Generation (Supervised Learning)**

```
"Ideal" behavior we want network to learn:
├─ Target[0] (Accelerate) = actual_accelerate_used
│  └─ Network learns to output what we actually did
│
├─ Target[1] (TurnLeft) = |angle| / 180 if angle > 0, else 0
│  └─ Proportional to angular correction needed
│
├─ Target[2] (TurnRight) = |angle| / 180 if angle < 0, else 0
│  └─ Proportional to angular correction needed
│
├─ Target[3] (Dash) = 1 if dash_available AND well_aligned, else 0
│  └─ Dash should happen when positioned well
│
└─ Target[4] (Skill) = 1 if skill_available AND well_aligned, else 0
   └─ Skill should happen when positioned well
```

**Key Insight**: Targets are derived from **hand-crafted rules**, not opponent feedback. Network learns **imitation** of this rule policy, not reinforcement from wins/losses.

**Step 5: Training via Backpropagation**

```csharp
NN.Train(inputs, targetOutputs, learningRate);
```

Calls backprop to update all weights based on error between outputs and targets.

**Step 6: Logging (Editor Only)**

```csharp
if (saveModel)
    LogNNLearning(inputs, outputs, targetOutputs, CalculateLoss(outputs, targetOutputs));
```

Writes CSV row with all values for analysis later.

---

### Method: ResetEpisode

```csharp
void ResetEpisode()
{
    timer = 0f;
    totalEpisodes++;
}
```

**Purpose**: Mark end of 10-second episode.

Simply resets timer and increments episode counter.

---

### Method: OnApplicationQuit

```csharp
void OnApplicationQuit()
{
#if UNITY_EDITOR
    if (saveModel)
    {
        string path = "Assets/Resources/ML/Models/NN/" + modelFileName + ".json";
        NN.Save(path);
        Logger.Info($"Saved NN to {path}");
    }
#endif
}
```

**Purpose**: Final save when application closes.

If `saveModel = true` and running in editor, save model before shutdown.

---

### Method: LogNNLearning

```csharp
private void LogNNLearning(float[] inputs, float[] outputs, float[] targets, float loss)
{
    string csvPath = "ML/Models/NN/" + csvLogFileName;
    string path = Path.Combine(Application.streamingAssetsPath, csvPath);
    bool writeHeader = !File.Exists(path);
    using (StreamWriter sw = new StreamWriter(path, true))
    {
        if (writeHeader)
        {
            sw.WriteLine("Episode,Timer,Input_PosX,Input_PosY,Input_Angle,Input_DistNorm,Output_Accelerate,Output_TurnLeft,Output_TurnRight,Output_IsDashCD,Output_IsSkillCD,Target_Accelerate,Target_TurnLeft,Target_TurnRight,Target_IsDashCD,Target_IsSkillCD,Loss");
        }
        sw.WriteLine($"{totalEpisodes},{timer:F2},{inputs[0]:F4},{inputs[1]:F4},{inputs[2]:F4},{inputs[3]:F4},{outputs[0]:F4},{outputs[1]:F4},{outputs[2]:F4},{outputs[3]:F4},{outputs[4]:F4},{targets[0]:F4},{targets[1]:F4},{targets[2]:F4},{targets[3]:F4},{targets[4]:F4},{loss:F6}");
    }
}
```

**Purpose**: Log training metrics to CSV for offline analysis.

**Data logged per frame**:
- Episode number, elapsed time
- All 6 inputs
- All 5 network outputs
- All 5 target labels
- MSE loss

Used for visualizing learning curves, debugging, and analysis.

---

### Method: CalculateLoss

```csharp
private float CalculateLoss(float[] outputs, float[] targets)
{
    // MSE loss (for logging purposes)
    float loss = 0f;
    int len = Math.Min(outputs.Length, targets.Length);
    for (int i = 0; i < len; i++)
    {
        float diff = outputs[i] - targets[i];
        loss += diff * diff;
    }
    return loss / len;
}
```

**Purpose**: Calculate Mean Squared Error (MSE) loss.

**Formula**:

$$\text{MSE} = \frac{1}{n} \sum_{i=0}^{n-1} (\text{output}_i - \text{target}_i)^2$$

**Interpretation**:
- **Loss = 0**: Perfect predictions (outputs match targets)
- **Loss = 1**: Average error of ±1.0 per output
- **Loss → 0 over time**: Network learning

---

### NeuralNetwork Class: Properties

```csharp
public class NeuralNetwork
{
    #region NN Properties
    private float[,] weights1; // Input to hidden
    private float[] bias1;
    private float[,] weights2; // Hidden to output
    private float[] bias2;

    private int inputSize;
    private int hiddenSize;
    private int outputSize;

    [Serializable]
    private class NetworkData
    {
        public int inputSize, hiddenSize, outputSize;
        public float[] w1, w2, b1, b2;
    }
    #endregion
```

**Network Weights & Biases**:

- **`weights1`** [inputSize × hiddenSize]: Connections from input → hidden
  - `weights1[i, j]` = strength of input i → hidden neuron j
  - Shape: [6, 16] ideally (though set to [4, 16] due to bug)

- **`bias1`** [hiddenSize]: Bias term for each hidden neuron
  - Allows shifting activation curve left/right
  - Shape: [16]

- **`weights2`** [hiddenSize × outputSize]: Connections from hidden → output
  - `weights2[i, j]` = strength of hidden i → output neuron j
  - Shape: [16, 5]

- **`bias2`** [outputSize]: Bias term for each output neuron
  - Shape: [5]

**Serialization**:

- **`NetworkData`**: Container for saving/loading
  - Stores network architecture (sizes) and flattened weights
  - Serializes to JSON via Unity's JsonUtility

---

### NeuralNetwork Method: Constructor

```csharp
public NeuralNetwork(int inputSize, int hiddenSize, int outputSize)
{
    this.inputSize = inputSize;
    this.hiddenSize = hiddenSize;
    this.outputSize = outputSize;

    weights1 = new float[inputSize, hiddenSize];
    bias1 = new float[hiddenSize];
    weights2 = new float[hiddenSize, outputSize];
    bias2 = new float[outputSize];

    Randomize(weights1);
    Randomize(weights2);
}
```

**Purpose**: Allocate weight matrices and initialize randomly.

**Initialization Strategy**:
- Weights: Uniform random in [−1, 1]
- Biases: Zero-initialized
- Random weights break symmetry (prevents all neurons learning identical patterns)

---

### NeuralNetwork Method: Randomize

```csharp
private void Randomize(float[,] weights)
{
    System.Random rand = new System.Random();

    for (int i = 0; i < weights.GetLength(0); i++)
        for (int j = 0; j < weights.GetLength(1); j++)
            weights[i, j] = (float)(rand.NextDouble() * 2 - 1);
}
```

**Purpose**: Initialize weight matrix with random values.

**Distribution**:
```
rand.NextDouble() ∈ [0, 1]
rand.NextDouble() * 2 ∈ [0, 2]
rand.NextDouble() * 2 − 1 ∈ [−1, 1]  (Uniform)
```

**Note**: Better approaches exist (Xavier/He initialization) but uniform [−1, 1] is simple and works.

---

### NeuralNetwork Method: Activate (Forward Pass)

```csharp
private float[] Activate(float[] input)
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
        output[i] = MathF.Tanh(output[i]);
    }

    return output;
}
```

**Purpose**: Compute network outputs from inputs (forward propagation).

**Formula - Hidden Layer**:

$$\text{hidden}_i = \tanh\left(\text{bias1}_i + \sum_{j=0}^{\text{inputSize}} \text{input}_j \times \text{weights1}_{j,i}\right)$$

**Formula - Output Layer**:

$$\text{output}_i = \tanh\left(\text{bias2}_i + \sum_{j=0}^{\text{hiddenSize}} \text{hidden}_j \times \text{weights2}_{j,i}\right)$$

**Computational Flow**:

```
Inputs [6]
  ↓ (× weights1 [6,16], + bias1 [16])
Hidden [16] (Tanh activation)
  ↓ (× weights2 [16,5], + bias2 [5])
Outputs [5] (Tanh activation)
```

**Activation Function** (Tanh):
- Squashes any input to [−1, 1]
- Non-linear: enables learning XOR and complex patterns
- Smooth derivative: good for gradient-based learning

---

### NeuralNetwork Method: Forward

```csharp
public float[] Forward(float[] input) => Activate(input);
```

**Purpose**: Public interface to compute forward pass.

Simply calls `Activate()` internally.

---

### NeuralNetwork Method: Train (Backpropagation)

```csharp
public void Train(float[] input, float[] target, float learningRate = 0.01f)
{
    // Forward pass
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
        output[i] = MathF.Tanh(output[i]);
    }

    // Backpropagation
    float[] dOutput = new float[outputSize];
    for (int i = 0; i < outputSize; i++)
        dOutput[i] = (output[i] - target[i]) * (1 - output[i] * output[i]); // derivative of tanh

    float[] dHidden = new float[hiddenSize];
    for (int i = 0; i < hiddenSize; i++)
    {
        float error = 0f;
        for (int j = 0; j < outputSize; j++)
            error += dOutput[j] * weights2[i, j];
        dHidden[i] = error * (1 - hidden[i] * hidden[i]);
    }

    // Update weights
    for (int i = 0; i < hiddenSize; i++)
    {
        for (int j = 0; j < outputSize; j++)
            weights2[i, j] -= learningRate * dOutput[j] * hidden[i];
    }

    for (int i = 0; i < outputSize; i++)
        bias2[i] -= learningRate * dOutput[i];

    for (int i = 0; i < inputSize; i++)
    {
        for (int j = 0; j < hiddenSize; j++)
            weights1[i, j] -= learningRate * dHidden[j] * input[i];
    }

    for (int i = 0; i < hiddenSize; i++)
        bias1[i] -= learningRate * dHidden[i];
}
```

**Purpose**: Train network via backpropagation (gradient descent).

**Phase 1: Forward Pass** (identical to Forward())
- Compute hidden and output activations
- Cache for use in gradients

**Phase 2: Output Layer Gradient**

```
Error at output:
dOutput[i] = (output[i] − target[i]) × (1 − output[i]²)

Tanh derivative: d/dx[Tanh(x)] = 1 − Tanh²(x)
Chain rule: loss_gradient × activation_gradient
```

**Phase 3: Hidden Layer Gradient (Backpropagation)**

```
Error flows backward through weights2:
error_hidden[i] = Σ(dOutput[j] × weights2[i,j])

Apply hidden activation derivative:
dHidden[i] = error_hidden[i] × (1 − hidden[i]²)
```

**Phase 4: Weight Updates** (Gradient Descent)

```
Output layer:
weights2[i,j] -= learningRate × dOutput[j] × hidden[i]
bias2[i] -= learningRate × dOutput[i]

Input layer:
weights1[i,j] -= learningRate × dHidden[j] × input[i]
bias1[i] -= learningRate × dHidden[i]

Direction: Negative gradient (reduce error)
Magnitude: learningRate (0.01f default)
```

**Intuition**:
- `dOutput[j]`: How much output j contributes to error
- `hidden[i]`: How much did this hidden neuron influence the output
- `learningRate × dOutput[j] × hidden[i]`: Adjust weight proportionally

---

### NeuralNetwork Method: Save

```csharp
public void Save(string path)
{
    NetworkData d = new NetworkData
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
```

**Purpose**: Serialize network to JSON file for persistence.

**Process**:
1. Create NetworkData container with architecture + flattened weights
2. Convert to JSON string (Unity's JsonUtility)
3. Write to file

**Output file structure**:
```json
{
  "inputSize": 6,
  "hiddenSize": 16,
  "outputSize": 5,
  "w1": [0.524, -0.318, ..., (96 total)],
  "w2": [0.891, -0.145, ..., (80 total)],
  "b1": [0.0, 0.0, ..., (16 total)],
  "b2": [0.0, 0.0, 0.0, 0.0, 0.0]
}
```

---

### NeuralNetwork Method: Load

```csharp
public static NeuralNetwork Load(string path)
{
    TextAsset model = Resources.Load<TextAsset>(path);
    if (model == null)
        throw new FileNotFoundException(path);

    NetworkData d = JsonUtility.FromJson<NetworkData>(model.text);
    NeuralNetwork nn = new NeuralNetwork(d.inputSize, d.hiddenSize, d.outputSize);

    nn.Unflatten(d.w1, nn.weights1);
    nn.Unflatten(d.w2, nn.weights2);
    nn.bias1 = (float[])d.b1.Clone();
    nn.bias2 = (float[])d.b2.Clone();
    return nn;
}
```

**Purpose**: Deserialize network from JSON file.

**Process**:
1. Load JSON file via Resources.Load()
2. Parse into NetworkData container
3. Create new network with loaded architecture
4. Unflatten weight vectors back to matrices
5. Copy biases

---

### Helper Methods: Flatten & Unflatten

```csharp
private float[] Flatten(float[,] m)
{
    int rows = m.GetLength(0), cols = m.GetLength(1);
    float[] flat = new float[rows * cols];
    for (int i = 0; i < rows; i++)
        for (int j = 0; j < cols; j++)
            flat[i * cols + j] = m[i, j];
    return flat;
}

private void Unflatten(float[] flat, float[,] m)
{
    int rows = m.GetLength(0), cols = m.GetLength(1);
    for (int i = 0; i < rows; i++)
        for (int j = 0; j < cols; j++)
            m[i, j] = flat[i * cols + j];
}
```

**Purpose**: Convert between 2D weight matrices and 1D arrays for JSON serialization.

---

## Network Architecture Visualization

### Net Structure Diagram

```
INPUT LAYER (6 neurons)
┌─────────────────────────────┐
│[0] Position X               │
│[1] Position Y               │
│[2] Angle to Enemy           │
│[3] Distance Normalized      │
│[4] Dash On Cooldown         │
│[5] Skill On Cooldown        │
└──────────┬──────────────────┘
           │
    (weights1: 6×16)
    (bias1: ×16)
      ↓ (Tanh)
┌──────────────────────────────┐
│  HIDDEN LAYER (16 neurons)   │
│ ├─ h0: -0.523                │
│ ├─ h1: 0.891                 │
│ ├─ h2: -0.234                │
│ ├─ ...                       │
│ └─ h15: 0.667                │
│                              │
│ (Learned feature extractor)  │
└──────────┬───────────────────┘
           │
    (weights2: 16×5)
    (bias2: ×5)
      ↓ (Tanh)
┌─────────────────────────────────┐
│  OUTPUT LAYER (5 neurons)       │
│ [0] Accelerate: 0.234 ∈ [-1,1] │
│ [1] TurnLeft: -0.567            │
│ [2] TurnRight: 0.891            │
│ [3] Dash: 0.123                 │
│ [4] Skill: -0.456               │
└─────────────────────────────────┘
           │
      (Thresholding & Mapping)
      ↓
ACTION COMMANDS
├─ If TurnLeft > 0.05 & angle > 0: Turn Left
├─ If TurnRight > 0.05 & angle < 0: Turn Right
├─ If Accelerate > 0.05 & aligned: Accelerate
├─ If Dash > 0.05 & available: Dash
└─ If Skill > 0.05 & available: Skill
```

---

### Forward Pass Example

```
EXAMPLE FRAME:
Input Values:
  [0] posX = 0.5 (right of center)
  [1] posY = -0.3 (below center)
  [2] angle = 25° (enemy to left)
  [3] distNorm = 0.7 (moderately close)
  [4] isDashCD = 0 (dash available)
  [5] isSkillCD = 1 (skill on cooldown)

Hidden Layer Computation (first 3 shown):
  h[0] = Tanh(b1[0] + 0.5×w1[0,0] + (-0.3)×w1[1,0] + ...)
       = Tanh(0.1 + 0.5×0.8 + (-0.3)×(-0.5) + ... + 0×0.3 + 1×(-0.2))
       = Tanh(0.1 + 0.4 + 0.15 + ... + 0 - 0.2)
       = Tanh(0.75 + ...)  ≈ Tanh(0.85)
       ≈ 0.703  ✓

  h[1] = Tanh(b1[1] + ...) ≈ -0.234
  h[2] = Tanh(b1[2] + ...) ≈ 0.891
  ...

Output Layer Computation:
  out[0] = Tanh(b2[0] + 0.703×w2[0,0] + (-0.234)×w2[1,0] + ... + 0.667×w2[15,0])
         = Tanh(0.05 + 0.703×0.4 + (-0.234)×(-0.3) + ... + 0.667×0.1)
         = Tanh(0.05 + 0.281 + 0.070 + ... + 0.067)
         ≈ Tanh(0.234)
         ≈ 0.230  (Accelerate)

  out[1] = Tanh(...) ≈ -0.567 (TurnLeft)
  out[2] = Tanh(...) ≈ 0.891  (TurnRight)
  out[3] = Tanh(...) ≈ 0.123  (Dash)
  out[4] = Tanh(...) ≈ -0.456 (Skill)

ACTIONS GENERATED:
├─ TurnLeft: -0.567 < 0.05? NO → Skip
├─ TurnRight: 0.891 > 0.05? YES → Enqueue TurnRight
├─ Accelerate: 0.230 > 0.05 & |25°| < 10°? NO (not aligned) → Skip
├─ Dash: 0.123 > 0.05 & available? YES → Enqueue Dash
└─ Skill: -0.456 > 0.05? NO → Skip

Final Actions: [TurnRight, Dash]
```

---

### Training Loop Visualization

```
FRAME 0: STATE & DECISION

Input State:
├─ Robot position: slightly misaligned (angle=25°)
├─ Enemy close but not in perfect range
└─ Dash available, Skill on cooldown

Network Forward Pass:
  inputs → [0.5, -0.3, 25°, 0.7, 0, 1]
         → forward()
         → outputs [0.230, -0.567, 0.891, 0.123, -0.456]

Actions Executed:
  ├─ Enqueue TurnRight
  ├─ Enqueue Dash
  └─ Submit()

Target Labels (Hand-crafted Rule):
  ├─ accelerate_target = 0 (not well-aligned)
  ├─ turnLeft_target = 0 (enemy to left, not right)
  ├─ turnRight_target = |25°| / 180° ≈ 0.139
  ├─ dash_target = 1 (dash available & aligned)
  └─ skill_target = 0 (on cooldown)

Targets: [0.0, 0.0, 0.139, 1.0, 0.0]

BACKPROPAGATION:

Error Computation (Output Layer):
  dOut[0] = (0.230 - 0.0) × (1 - 0.230²) = 0.230 × 0.947 = 0.218
  dOut[1] = (-0.567 - 0.0) × (1 - (-0.567)²) = -0.567 × 0.678 = -0.384
  dOut[2] = (0.891 - 0.139) × (1 - 0.891²) = 0.752 × 0.207 = 0.156
  dOut[3] = (0.123 - 1.0) × (1 - 0.123²) = -0.877 × 0.985 = -0.863
  dOut[4] = (-0.456 - 0.0) × (1 - (-0.456)²) = -0.456 × 0.792 = -0.361

Key Errors:
  dOut[3] = -0.863 ← Large! Network should predict 1 for Dash, but predicted 0.123
  dOut[2] = 0.156 ← Moderate, network close but slightly off

Backprop to Hidden Layer (5 of 16 shown):
  error_h[0] = dOut[0]×w2[0,0] + dOut[1]×w2[0,1] + ... + dOut[4]×w2[0,4]
             = 0.218×0.4 + (-0.384)×(-0.3) + 0.156×0.1 + (-0.863)×0.2 + (-0.361)×(-0.5)
             = 0.087 + 0.115 + 0.016 - 0.173 + 0.181
             = 0.226

  dHidden[0] = 0.226 × (1 - 0.703²) = 0.226 × 0.506 = 0.114

Weight Updates (Sample):
  weights2[0,3] -= 0.01 × dOut[3] × hidden[0]
                = 0.01 × (-0.863) × 0.703
                = -0.00607  (subtract negative = add slightly)
                weights2[0,3] now slightly larger → predict Dash better next time ✓

  bias2[3] -= 0.01 × dOut[3]
            = 0.01 × (-0.863)
            = -0.00863
            bias2[3] decreased → makes Dash output larger ✓

  weights1[4,0] -= 0.01 × dHidden[0] × input[4]
                 = 0.01 × 0.114 × 0
                 = 0 (no change, input was 0)

  weights1[2,0] -= 0.01 × dHidden[0] × input[2]
                 = 0.01 × 0.114 × 25°
                 = 0.0285 (adjust based on angle input)

LOSS CALCULATION:
  MSE = [(0.230-0)² + (-0.567-0)² + (0.891-0.139)² + (0.123-1)² + (-0.456-0)²] / 5
      = [0.053 + 0.322 + 0.567 + 0.765 + 0.208] / 5
      = 1.915 / 5
      = 0.383

Interpretation:
  Loss = 0.383 is moderate error (high at start of training)
  Dash output off by 0.877 → contributes most to loss
  Network will adjust weights to increase Dash output next time

NEXT FRAME (after updates):
  Same inputs → slightly different hidden activations
           → slightly higher Dash output
           → Lower error
```

---

## Network Architecture & Visualization (detailed version)

### Net Structure Diagram (Enhanced)

```
INPUT LAYER (6 neurons)                    WEIGHTS & BIASES             HIDDEN LAYER (16 neurons)
┌─────────────────────────────┐
│[0] Position X:     0.5      │          ┌──────────────────┐         ┌──────────────────────────┐
│[1] Position Y:    -0.3      │          │ weights1[6×16]   │         │ h0:   0.523 ▓▓▓▓░░░░░░░░  │
│[2] Angle:        25.0       │    ×     │ bias1[16]    [0] ├────────►├ h1:  -0.891 ░░░░▓▓▓▓▓▓  │
│[3] Distance:      0.7       │          │              [1] │    ×    │ h2:   0.234 ▓▓▓░░░░░░░░  │
│[4] DashCD:        0.0       │          │                  │    +    │ h3:   0.667 ▓▓▓▓▓░░░░░░  │
│[5] SkillCD:       1.0       │          │              [15]│    +    │ ... (learned features)   │
└────────┬────────────────────┘          └──────────────────┘   Tanh  │ h15:  0.145 ▓░░░░░░░░░░  │
         │                                                       └──────┤ (16 total neurons)      │
         │ Forward Pass (×96 + 16 ops)                                 └──────────┬────────────────┘
         │ ══════════════════════════════════════════════════════════════════════│
         │                                                                       │
         └──────────────────────────────────────────────────────────────────────┼────►
                                                                                │
WEIGHTS & BIASES                          OUTPUT LAYER (5 neurons)            │
┌──────────────────┐                      ┌────────────────────────────────┐  │
│ weights2[16×5]   │                      │ o0:   0.234  ▓▓▓░░░░░ Accel   │◄─┘
│ bias2[5]     [0] ├─────────────────────►├ o1:  -0.567  ░░░░▓▓▓░ Turn-L │
│              [1] │    ×    (80 + 5 ops) │ o2:   0.891  ▓▓▓▓▓░░░ Turn-R │
│              [2] │    +                 │ o3:   0.123  ▓▓░░░░░░ Dash    │
│              [3] │   Tanh               │ o4:  -0.456  ░░░▓▓▓░░ Skill   │
│              [4] │                      │ (5 action outputs)             │
└──────────────────┘                      └────────────────────────────────┘
                                                   │
                                                   ↓ Thresholding (x > 0.05?)
                                                   
                                           ACTION COMMANDS
                                           ├─ TurnRight (0.891 ✓)
                                           ├─ Dash (0.123 ✗)
                                           └─ ...

COMPUTATIONAL COMPLEXITY: 
  Inputs:      6 values
  Hidden ops:  6×16 multiply + 16 add + 16 Tanh = 96 + 16 + 16 = 128 ops
  Output ops:  16×5 multiply + 5 add + 5 Tanh  = 80 + 5 + 5 = 90 ops
  Total:       ~218 operations per frame (instant on modern CPU)
```

---

### Activation Function Behavior (Tanh)

```
TANH CURVE: Squashes [-∞, +∞] → [-1, 1]

       tanh(x)
          |        Steep region
        1 |      (high sensitivity)
          |     /
        0 |────/─────────  Flat region
          |/               (low sensitivity)
       -1 |
          |________________ x
         -3  -1   0   1   3

Key Properties:
┌────────────────────────────────────────────┐
│ Input: -3.0  → Output: -0.995 (saturated) │
│ Input: -1.0  → Output: -0.762 (steep)    │
│ Input:  0.0  → Output:  0.000 (center)   │
│ Input: +1.0  → Output: +0.762 (steep)    │
│ Input: +3.0  → Output: +0.995 (saturated)│
└────────────────────────────────────────────┘

Derivative: d/dx[tanh(x)] = 1 - tanh²(x)
┌────────────────────────────────────────────┐
│ At x=-3:  d/dx = 1 - 0.995² = 0.010       │
│ At x=-1:  d/dx = 1 - 0.762² = 0.419       │
│ At x= 0:  d/dx = 1 - 0.000² = 1.000 ◄─── MAX gradient (best learning)
│ At x=+1:  d/dx = 1 - 0.762² = 0.419       │
│ At x=+3:  d/dx = 1 - 0.995² = 0.010       │
└────────────────────────────────────────────┘

Training Implication:
- Neurons at 0 learn fastest (gradient = 1.0)
- Neurons at ±3 learn slowly (gradient = 0.01)
- Random init in [-1,1] means avg gradient ≈ 0.4-0.5 (good practice)
```

---

### Forward & Backward Pass Visualization (Complete Cycle)

```
╔════════════════════════════════════════════════════════════════════════════╗
║                        COMPLETE TRAINING CYCLE                            ║
╚════════════════════════════════════════════════════════════════════════════╝

┌─ FORWARD PASS (Prediction)
│  
│  Input: [0.5, -0.3, 25°, 0.7, 0, 1]
│          │      ↓ Matrix × 6×16
│          └──────────────────────────────┐
│                                         │ Multiplication:
│                                         │ h[0] = Σ(input[j] × weights1[j,0])
│  Hidden: [0.523, -0.891, 0.234, ...]    │ h[0] = 0.5×0.8 + (-0.3)×(-0.5) + ...
│          │      ↓ Matrix × 16×5         │
│          └──────────────────────────────┤
│                                         │ Multiplication:
│  Output: [0.234, -0.567, 0.891, 0.123] │ o[0] = Σ(hidden[j] × weights2[j,0])
│                                         │ o[0] = 0.523×0.4 + (-0.891)×(-0.3) + ...
│                                         │
│                                         └──► (218 ops, <1ms)

│
├─ COMPARE WITH TARGET
│  
│  Output:  [0.234, -0.567,  0.891,  0.123, -0.456]
│  Target:  [0.0,    0.0,    0.139,  1.0,    0.0]
│  Error:   [0.234, -0.567,  0.752, -0.877, -0.456]  ◄─ Large errors!
│
│  Loss: MSE = (0.234² + 0.567² + 0.752² + 0.877² + 0.456²) / 5
│       = 1.915 / 5
│       = 0.383

│
├─ BACKPROPAGATION (Fixing Weights)
│
│  ┌─ Output Layer Error
│  │  
│  │  dOutput[0] = (0.234 - 0.0) × (1 - 0.234²) = 0.218  
│  │  dOutput[1] = (-0.567 - 0.0) × (1 - 0.567²) = -0.384
│  │  dOutput[2] = (0.891 - 0.139) × (1 - 0.891²) = 0.156
│  │  dOutput[3] = (0.123 - 1.0) × (1 - 0.123²) = -0.863  ◄─ LARGE ERROR
│  │  dOutput[4] = (-0.456 - 0.0) × (1 - 0.456²) = -0.361
│  │
│  │  Interpretation: Network predicted Dash=0.123 but should be 1.0
│  │                  Error of -0.863 is largest → most urgent to fix
│
│  ├─ Hidden Layer Error (via backprop)
│  │
│  │  error_hidden[i] = Σ(dOutput[j] × weights2[i,j])
│  │  dHidden[i] = error_hidden[i] × (1 - hidden[i]²)
│  │
│  │  Example: dHidden[0] = (0.218×w2[0,0] + 0.384×w2[0,1] + ... + 0.863×w2[0,3] + ...)
│  │                      = (0.218×0.4 + (-0.384)×(-0.3) + ... + (-0.863)×0.2 + ...)
│  │                      = 0.226  (backpropagated error)
│  │                    × (1 - 0.523²)
│  │                      = 0.226 × 0.727
│  │                      = 0.114  (after gradient suppression)
│
│  └─ Weight Updates (Gradient Descent)
│
│     ΔW = -learningRate × gradient × activation
│
│     Example connections to fix Dash error:
│     
│     weights2[0,3] -= 0.01 × (-0.863) × 0.523
│                    = -0.00451  (subtract negative = add)
│                    weights2[0,3] increases by 0.00451
│                    ✓ Will make Dash output larger next time
│
│     weights2[1,3] -= 0.01 × (-0.863) × (-0.891)
│                    = -0.00769  (subtract positive = decrease)
│                    weights2[1,3] decreases by 0.00769
│                    ✓ Weights shift to predict Dash better
│
│     bias2[3] -= 0.01 × (-0.863)
│              = 0.00863  (subtract negative = add)
│              bias2[3] increases
│              ✓ Bias term helps output layer boost Dash signal
│
│     Hidden layer updates follow similar pattern
│     weights1[i,j] -= 0.01 × dHidden[j] × input[i]

│
└─ NEXT FRAME: Same inputs but weights now adjusted
   
   hidden activations slightly different → output closer to target
   Loss: 0.383 → 0.378  (small improvement per frame, accumulates)
```

---

### Weight Matrix Evolution Throughout Training

```
╔════════════════════════════════════════════════════════════════════════════╗
║              WEIGHT CHANGES DURING LEARNING (Illustrative)                ║
╚════════════════════════════════════════════════════════════════════════════╝

WEIGHTS1: Input to Hidden Layer [6×16]

FRAME 1 (Initial - Random):
┌─────────────────────────────────────────────────────┐
│    j→  0     1     2     3     4     5   ...  15   │
│ i↓                                                  │
│ 0  [ 0.642 -0.128  0.891 -0.234  0.456  ...  0.312] │
│ 1  [-0.521  0.734 -0.342  0.678  0.123  ...  -0.456]│
│ 2  [ 0.834 -0.456  0.095  0.612 -0.789  ...  0.234]│
│ 3  [-0.123  0.567 -0.634  0.251  0.445  ...  0.667]│
│ 4  [ 0.445 -0.789  0.234 -0.512  0.312  ...  -0.128]│
│ 5  [ 0.678  0.432 -0.156  0.834  0.567  ...  0.345]│
└─────────────────────────────────────────────────────┘
Random: large values scattered everywhere (≈ 50% positive, 50% negative)

FRAME 100 (After Training - Organized):
┌─────────────────────────────────────────────────────┐
│    j→  0     1     2     3     4     5   ...  15   │
│ i↓                                                  │
│ 0  [ 0.234 -0.089  0.445 -0.123  0.167  ...  0.078] │ ◄─ Smaller values!
│ 1  [-0.156  0.312 -0.178  0.234  0.045  ...  -0.089]│    More structure
│ 2  [ 0.389 -0.167  0.056  0.278 -0.334  ...  0.123]│    Specialization
│ 3  [-0.067  0.211 -0.244  0.089  0.156  ...  0.267]│    (weights converged)
│ 4  [ 0.167 -0.289  0.089 -0.156  0.123  ...  -0.045]│
│ 5  [ 0.234  0.156 -0.067  0.334  0.211  ...  0.134]│
└─────────────────────────────────────────────────────┘
Learned: smaller average magnitude, values clustered by importance

WEIGHTS2: Hidden to Output Layer [16×5]

FRAME 1 (Initial):
┌──────────────────────────┐
│  o→  0    1    2    3   4 │
│ h↓                        │
│ 0 [ 0.523 -0.342  0.756  0.212 -0.634] │
│ 1 [-0.456  0.834 -0.289  0.567  0.123] │
│ 2 [ 0.789 -0.145  0.654 -0.378  0.445] │
│ 3 [-0.267  0.456 -0.512  0.834  0.289] │
│... (16 rows)                           │
│15[ 0.345 -0.678  0.423  0.156 -0.534] │
└──────────────────────────────────────────┘

FRAME 100 (Learned - Action-Specific):
┌──────────────────────────┐
│  o→  0    1    2    3   4 │
│ h↓                        │
│ 0 [ 0.234 -0.089  0.178  0.312 -0.145] │ ◄─ Strong to Accel (o0)
│ 1 [-0.156  0.234 -0.078  0.156  0.067] │    Weak to others
│ 2 [ 0.289 -0.045  0.256 -0.178  0.189] │
│ 3 [-0.089  0.156 -0.234  0.345  0.123] │ ◄─ Strong to Dash (o3)
│... (16 rows)                           │
│15[ 0.145 -0.267  0.178  0.067 -0.234] │
└──────────────────────────────────────────┘

Interpretation:
- Row-wise: Each hidden neuron develops specialization
  - h0 → strong to Accel, weak elsewhere
  - h3 → strong to Dash, weak elsewhere
  - h7 → strong to Skill, weak elsewhere
- Column-wise (per action): Different hidden neurons combine for each action
  - Accel = h0 + h5 + h12 (these neurons predict acceleration)
  - Dash = h3 + h8 + h14 (these neurons predict dash timing)
```

---

### Training Loss Curve (Typical Learning Progression)

```
╔════════════════════════════════════════════════════════════════════════════╗
║                    LOSS DURING TRAINING (100 Episodes)                    ║
╚════════════════════════════════════════════════════════════════════════════╝

LOSS (MSE) vs EPISODE

2.0 │
    │ ▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  Start
1.5 │ ▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  (randomly
    │ ▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  weights)
1.0 │ ▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
    │ ▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  Steep
0.5 │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░  descent
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░  (fast
0.2 │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░  learning)
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░
0.1 │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░  Tapering
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░  (slow
0.05│ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░  learning)
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░
    └─────────────────────────────────────────────────► Episode
      0    10    20    30    40    50    60    70    80    90   100

PHASE BREAKDOWN:

┌─ PHASE 1: Initial Learning (Episodes 0-20)
│  ├─ Slope: Very steep (−0.09 loss/episode)
│  ├─ Mechanism: Random weights far from optimal
│  ├─ Large gradient signals guide rapid adjustment
│  ├─ Loss drops from 2.0 → 0.5 quickly
│  └─ Network finding "right direction"
│
├─ PHASE 2: Continued Improvement (Episodes 20-60)
│  ├─ Slope: Moderate (−0.008 loss/episode)
│  ├─ Mechanism: Weights approaching local optimum
│  ├─ Fine-tuning important connections
│  ├─ Loss drops from 0.5 → 0.1 steadily
│  └─ Network refining decision boundaries
│
└─ PHASE 3: Convergence (Episodes 60-100)
   ├─ Slope: Very shallow (−0.001 loss/episode)
   ├─ Mechanism: Weights nearly optimal, diminishing returns
   ├─ Gradient signals become small
   ├─ Loss plateaus around 0.05-0.08
   └─ Network essentially learned, further training minimal benefit

WHAT THIS TELLS US:
✓ Healthy training curve (monotonically decreasing)
✓ No divergence (would spike up)
✓ No overfitting plateau (would stop improving then get worse)
✓ Learning rate appropriate (not too steep, not stalled)
✓ Model capacity sufficient (loss reaches acceptable level)
```

---

### Decision Output Visualization (State to Action Mapping)

```
╔════════════════════════════════════════════════════════════════════════════╗
║           HOW NETWORK MAKES DECISIONS IN DIFFERENT STATES                 ║
╚════════════════════════════════════════════════════════════════════════════╝

SCENARIO 1: Well-Aligned, Far Away (Perfect Setup)
─────────────────────────────────────────────────────
Input State:
├─ Angle: 2° (nearly aligned to enemy)
├─ Distance: 0.3 (medium range)
├─ Position: Center arena
└─ Cooldowns: All available

Network Forward Pass:
├─ Hidden neurons activate: [0.89, -0.23, 0.67, -0.45, 0.78, ...]
├─ Output computation: "Good angle + medium distance = approach & prepare"
└─ Final outputs:

    Accelerate:   ████████░  0.87  ✓ HIGH (accelerate forward!)
    TurnLeft:     ░░░░░░░░░░ -0.12
    TurnRight:    ░░░░░░░░░░ -0.08
    Dash:         ░░░░░░░░░░ -0.15  ✗ LOW (too far to dash)
    Skill:        ▓▓▓░░░░░░░  0.32  ? Maybe

Actions Taken: [Accelerate 0.87]
Confidence: HIGH (output clearly > 0.05 threshold)

SCENARIO 2: Misaligned, Very Close (Danger Zone)
─────────────────────────────────────────────────
Input State:
├─ Angle: -45° (enemy to right, far from aligned)
├─ Distance: 0.95 (very close, critical)
├─ Position: Almost edge
└─ Cooldowns: Dash available, Skill on CD

Network Forward Pass:
├─ Hidden neurons activate: [0.12, 0.91, -0.67, 0.34, -0.88, ...]
├─ Output computation: "Misaligned + very close + danger = turn & dodge"
└─ Final outputs:

    Accelerate:   ░░░░░░░░░░ -0.34  ✗ NO (would go off edge)
    TurnLeft:     ░░░░░░░░░░ -0.18
    TurnRight:    ████████░░  0.76  ✓ HIGH (rotate right to enemy)
    Dash:         ▓▓▓▓▓░░░░░  0.42  ✓ YES (dodge the threat!)
    Skill:        ░░░░░░░░░░  0.00  × UNAVAILABLE

Actions Taken: [TurnRight 0.76, Dash 0.42]
Confidence: MEDIUM (network uncertain, heuristics needed)

SCENARIO 3: Perfectly Aligned, Very Close (Attack Ready)
─────────────────────────────────────────────────────────
Input State:
├─ Angle: 1° (perfectly aligned, ready to strike)
├─ Distance: 0.92 (close, in striking distance)
├─ Position: Off-center but safe
└─ Cooldowns: All available

Network Forward Pass:
├─ Hidden neurons activate: [0.95, 0.15, 0.88, 0.67, 0.23, ...]
├─ Output computation: "Perfect alignment + close + ready = attack!"
└─ Final outputs:

    Accelerate:   ██████████  0.94  ✓ VERY HIGH (charge!)
    TurnLeft:     ░░░░░░░░░░ -0.02
    TurnRight:    ░░░░░░░░░░  0.01
    Dash:         ████████░░  0.65  ✓ HIGH (dash for impact!)
    Skill:        ██████░░░░  0.56  ✓ MEDIUM (use ability?)

Actions Taken: [Accelerate 0.94, Dash 0.65, Skill 0.56]
Confidence: VERY HIGH (network very sure, aligned inputs → consistent outputs)

═══════════════════════════════════════════════════════════════════════════════

OUTPUT DISTRIBUTION BY SCENARIO TYPE:
(Showing what trained network typically outputs)

                     Well-Aligned   Misaligned    Close But   Very Close
                     Far Away       Medium Dist   Safe Edge   Aligned
                     ─────────────  ─────────────  ─────────  ──────────
                     (Safe setup)   (Decision)    (Caution)   (Attack!)
Accelerate:          ███████░ 0.87  ░░░░░░░ -0.34 ░░░░░ -0.12 ██████░ 0.94
TurnLeft/Right:      ░░░░░░░ -0.10  ████░░░ 0.76  ░░░░░░ -0.08 ░░░░░░░ 0.01
Dash:                ░░░░░░░ -0.15  ████░░░ 0.42  ░░░░░░  0.18 ████░░░ 0.65
Skill:               ░░░░░░░  0.32  ░░░░░░░  0.00 ░░░░░░  0.15 ███░░░░ 0.56

Pattern: Network output changes significantly based on state input
         (Good sign: learned state-dependent behavior)
```

---

### Training Lifecycle (Complete Frame-by-Frame)

---

### Forward Pass Example

```
EXAMPLE FRAME:
Input Values:
  [0] posX = 0.5 (right of center)
  [1] posY = -0.3 (below center)
  [2] angle = 25° (enemy to left)
  [3] distNorm = 0.7 (moderately close)
  [4] isDashCD = 0 (dash available)
  [5] isSkillCD = 1 (skill on cooldown)

Hidden Layer Computation (first 3 shown):
  h[0] = Tanh(b1[0] + 0.5×w1[0,0] + (-0.3)×w1[1,0] + ...)
       = Tanh(0.1 + 0.5×0.8 + (-0.3)×(-0.5) + ... + 0×0.3 + 1×(-0.2))
       = Tanh(0.1 + 0.4 + 0.15 + ... + 0 - 0.2)
       = Tanh(0.75 + ...)  ≈ Tanh(0.85)
       ≈ 0.703  ✓

  h[1] = Tanh(b1[1] + ...) ≈ -0.234
  h[2] = Tanh(b1[2] + ...) ≈ 0.891
  ...

Output Layer Computation:
  out[0] = Tanh(b2[0] + 0.703×w2[0,0] + (-0.234)×w2[1,0] + ... + 0.667×w2[15,0])
         = Tanh(0.05 + 0.703×0.4 + (-0.234)×(-0.3) + ... + 0.667×0.1)
         = Tanh(0.05 + 0.281 + 0.070 + ... + 0.067)
         ≈ Tanh(0.234)
         ≈ 0.230  (Accelerate)

  out[1] = Tanh(...) ≈ -0.567 (TurnLeft)
  out[2] = Tanh(...) ≈ 0.891  (TurnRight)
  out[3] = Tanh(...) ≈ 0.123  (Dash)
  out[4] = Tanh(...) ≈ -0.456 (Skill)

ACTIONS GENERATED:
├─ TurnLeft: -0.567 < 0.05? NO → Skip
├─ TurnRight: 0.891 > 0.05? YES → Enqueue TurnRight
├─ Accelerate: 0.230 > 0.05 & |25°| < 10°? NO (not aligned) → Skip
├─ Dash: 0.123 > 0.05 & available? YES → Enqueue Dash
└─ Skill: -0.456 > 0.05? NO → Skip

Final Actions: [TurnRight, Dash]
```

---

### Training Loop Visualization

```
FRAME 0: STATE & DECISION

Input State:
├─ Robot position: slightly misaligned (angle=25°)
├─ Enemy close but not in perfect range
└─ Dash available, Skill on cooldown

Network Forward Pass:
  inputs → [0.5, -0.3, 25°, 0.7, 0, 1]
         → forward()
         → outputs [0.230, -0.567, 0.891, 0.123, -0.456]

Actions Executed:
  ├─ Enqueue TurnRight
  ├─ Enqueue Dash
  └─ Submit()

Target Labels (Hand-crafted Rule):
  ├─ accelerate_target = 0 (not well-aligned)
  ├─ turnLeft_target = 0 (enemy to left, not right)
  ├─ turnRight_target = |25°| / 180° ≈ 0.139
  ├─ dash_target = 1 (dash available & aligned)
  └─ skill_target = 0 (on cooldown)

Targets: [0.0, 0.0, 0.139, 1.0, 0.0]

BACKPROPAGATION:

Error Computation (Output Layer):
  dOut[0] = (0.230 - 0.0) × (1 - 0.230²) = 0.230 × 0.947 = 0.218
  dOut[1] = (-0.567 - 0.0) × (1 - (-0.567)²) = -0.567 × 0.678 = -0.384
  dOut[2] = (0.891 - 0.139) × (1 - 0.891²) = 0.752 × 0.207 = 0.156
  dOut[3] = (0.123 - 1.0) × (1 - 0.123²) = -0.877 × 0.985 = -0.863
  dOut[4] = (-0.456 - 0.0) × (1 - (-0.456)²) = -0.456 × 0.792 = -0.361

Key Errors:
  dOut[3] = -0.863 ← Large! Network should predict 1 for Dash, but predicted 0.123
  dOut[2] = 0.156 ← Moderate, network close but slightly off

Backprop to Hidden Layer (5 of 16 shown):
  error_h[0] = dOut[0]×w2[0,0] + dOut[1]×w2[0,1] + ... + dOut[4]×w2[0,4]
             = 0.218×0.4 + (-0.384)×(-0.3) + 0.156×0.1 + (-0.863)×0.2 + (-0.361)×(-0.5)
             = 0.087 + 0.115 + 0.016 - 0.173 + 0.181
             = 0.226

  dHidden[0] = 0.226 × (1 - 0.703²) = 0.226 × 0.506 = 0.114

Weight Updates (Sample):
  weights2[0,3] -= 0.01 × dOut[3] × hidden[0]
                = 0.01 × (-0.863) × 0.703
                = -0.00607  (subtract negative = add slightly)
                weights2[0,3] now slightly larger → predict Dash better next time ✓

  bias2[3] -= 0.01 × dOut[3]
            = 0.01 × (-0.863)
            = -0.00863
            bias2[3] decreased → makes Dash output larger ✓

  weights1[4,0] -= 0.01 × dHidden[0] × input[4]
                 = 0.01 × 0.114 × 0
                 = 0 (no change, input was 0)

  weights1[2,0] -= 0.01 × dHidden[0] × input[2]
                 = 0.01 × 0.114 × 25°
                 = 0.0285 (adjust based on angle input)

LOSS CALCULATION:
  MSE = [(0.230-0)² + (-0.567-0)² + (0.891-0.139)² + (0.123-1)² + (-0.456-0)²] / 5
      = [0.053 + 0.322 + 0.567 + 0.765 + 0.208] / 5
      = 1.915 / 5
      = 0.383

Interpretation:
  Loss = 0.383 is moderate error (high at start of training)
  Dash output off by 0.877 → contributes most to loss
  Network will adjust weights to increase Dash output next time

NEXT FRAME (after updates):
  Same inputs → slightly different hidden activations
           → slightly higher Dash output
           → Lower error
```

---

### Training Lifecycle (Complete Frame-by-Frame)

```
╔════════════════════════════════════════════════════════════════════════════╗
║                   SINGLE FRAME TRAINING EXECUTION                         ║
╚════════════════════════════════════════════════════════════════════════════╝

FRAME 50 (Mid-Training Example):

TIME: T=0.8s (frame #50 at 60 FPS)
EPISODE: 8 (after 8 × 10s episodes)

┌─ STEP 1: UPDATE TIMER & COLLECT STATE
│  
│  timer += 0.0167s (1/60)
│  timer = 8.00s (within 10s episode)
│  
│  api.GetState():
│  ├─ MyRobot.Position: (12.5, -8.3) in 100-unit arena
│  ├─ EnemyRobot.Position: (8.2, 14.1)
│  ├─ Angle calculation: arctan2(14.1 - (-8.3), 8.2 - 12.5) ≈ 32°
│  ├─ Distance: √[(8.2-12.5)² + (14.1-(-8.3))²] ≈ 23.1 units
│  ├─ IsDashOnCooldown: false (available)
│  └─ IsSkillOnCooldown: true (cooldown remains)

├─ STEP 2: NORMALIZE INPUTS
│  
│  posX = 12.5 / 100 = 0.125
│  posY = -8.3 / 100 = -0.083
│  angle = 32.0
│  distanceNormalized = 1 - (23.1 / 50) = 0.538
│  isDashCD = 0.0 (false → 0)
│  isSkillCD = 1.0 (true → 1)
│  
│  inputs[] = [0.125, -0.083, 32.0, 0.538, 0.0, 1.0]

├─ STEP 3: FORWARD PASS
│  
│  Forward computation (showing first hidden neuron h[0]):
│  
│  sum = bias1[0] + (0.125×w1[0,0] + (-0.083)×w1[1,0] + 32.0×w1[2,0] + ...)
│      = 0.05 + (0.125×0.234 + (-0.083)×(-0.456) + 32.0×0.012 + ...)
│      = 0.05 + (0.029 + 0.038 + 0.384 + 0.167 + 0.0 - 0.134)
│      = 0.05 + 0.484
│      = 0.534
│  
│  h[0] = Tanh(0.534) = 0.489
│  
│  [Repeat for h[1] through h[15]]
│  hidden[] = [0.489, -0.234, 0.612, 0.167, ..., 0.345]
│
│  Output computation (showing o[0] Accelerate):
│  
│  sum = bias2[0] + (0.489×w2[0,0] + (-0.234)×w2[1,0] + 0.612×w2[2,0] + ...)
│      = 0.02 + (0.489×0.345 + (-0.234)×(-0.212) + 0.612×0.178 + ...)
│      = 0.02 + (0.169 + 0.050 + 0.109 + 0.078 + ...)
│      = 0.02 + 0.389
│      = 0.409
│  
│  o[0] = Tanh(0.409) = 0.390  (Accelerate output)
│  
│  [Similar for o[1] through o[4]]
│  outputs[] = [0.390, -0.123, 0.267, 0.489, -0.156]

├─ STEP 4: ACTION EXECUTION
│  
│  Threshold check (> 0.05):
│  ├─ Accelerate: 0.390 > 0.05 ✓ AND |angle| < 10°? NO (32° > 10°)
│  │             → Don't accelerate (not aligned)
│  ├─ TurnLeft: -0.123 > 0.05? NO → Skip
│  ├─ TurnRight: 0.267 > 0.05 ✓ AND angle > 0? YES (32° > 0)
│  │            → Enqueue TurnRight
│  ├─ Dash: 0.489 > 0.05 ✓ AND available? YES
│  │        → Enqueue Dash
│  └─ Skill: -0.156 > 0.05? NO → Skip
│  
│  Enqueue: [TurnRight(duration=0.5), Dash()]
│  Submit()

├─ STEP 5: GENERATE TARGET LABELS (Supervised Learning)
│  
│  What SHOULD the network have output?
│  
│  Target[0] = Clamp01(accelerate_actually_used)
│            = 0 (we didn't accelerate)
│            Target[0] = 0.0
│
│  Target[1] = angle > 0 ? |angle|/180 : 0
│            = 32.0 > 0? YES → 32/180
│            Target[1] = 0.178
│
│  Target[2] = angle < 0 ? |angle|/180 : 0
│            = 32.0 < 0? NO
│            Target[2] = 0.0
│
│  Target[3] = dash_available && well_aligned ? 1 : 0
│            = (true && NO) → 0 (dash available but not aligned)
│            Target[3] = 0.0
│
│  Target[4] = skill_available && well_aligned ? 1 : 0
│            = (false && NO) → 0 (skill on cooldown)
│            Target[4] = 0.0
│
│  targets[] = [0.0, 0.178, 0.0, 0.0, 0.0]

├─ STEP 6: BACKPROPAGATION
│  
│  Calculate output layer errors:
│  
│  dOutput[0] = (0.390 - 0.0) × (1 - 0.390²)
│             = 0.390 × (1 - 0.152)
│             = 0.390 × 0.848
│             = 0.331
│
│  dOutput[1] = (-0.123 - 0.178) × (1 - (-0.123)²)
│             = -0.301 × (1 - 0.015)
│             = -0.301 × 0.985
│             = -0.296  ◄─ Should have turned more, but didn't
│
│  dOutput[2] = (0.267 - 0.0) × (1 - 0.267²)
│             = 0.267 × 0.929
│             = 0.248
│
│  dOutput[3] = (0.489 - 0.0) × (1 - 0.489²)
│             = 0.489 × 0.761
│             = 0.372
│
│  dOutput[4] = (-0.156 - 0.0) × (1 - (-0.156)²)
│             = -0.156 × 0.976
│             = -0.152
│
│  Backpropagate to hidden layer (showing h[0]):
│  
│  error = Σ(dOutput[j] × w2[0,j])
│        = 0.331×0.345 + (-0.296)×(-0.212) + 0.248×0.178 + 0.372×0.089 + (-0.152)×(-0.134)
│        = 0.114 + 0.063 + 0.044 + 0.033 + 0.020
│        = 0.274
│
│  dHidden[0] = 0.274 × (1 - 0.489²)
│             = 0.274 × 0.761
│             = 0.208

├─ STEP 7: WEIGHT UPDATES (Gradient Descent, LR = 0.01)
│  
│  Output layer samples:
│  
│  weights2[0,1] -= 0.01 × dOutput[1] × hidden[0]
│                 = 0.01 × (-0.296) × 0.489
│                 = -0.00145
│  w2[0,1] decreases (more negative) ✓ Will reduce TurnLeft suppression next time
│
│  bias2[1] -= 0.01 × dOutput[1]
│           = 0.01 × (-0.296)
│           = -0.00296
│  b2[1] decreases ✓ Bias helps TurnLeft output more next time
│
│  Hidden layer samples:
│  
│  weights1[2,0] -= 0.01 × dHidden[0] × input[2]
│                = 0.01 × 0.208 × 32.0
│                = 0.0666  (substantial change!)
│  w1[2,0] increases significantly ✓ Angle=32 now contributes more to h[0]
│
│  bias1[0] -= 0.01 × dHidden[0]
│           = 0.01 × 0.208
│           = 0.00208

├─ STEP 8: LOSS CALCULATION & LOGGING
│  
│  MSE = [(0.390-0)² + (-0.123-0.178)² + (0.267-0)² + (0.489-0)² + (-0.156-0)²] / 5
│      = [0.152 + 0.090 + 0.071 + 0.239 + 0.024] / 5
│      = 0.576 / 5
│      = 0.115
│
│  Log to CSV:
│  "50,8.00,0.125,-0.083,32.0,0.538,0.390,-0.123,0.267,0.489,-0.156,0.0,0.178,0.0,0.0,0.0,0.115"

└─ END OF FRAME 50
   Network weights updated, ready for frame 51
   Loss decreased from 0.118 (frame 49) to 0.115 (frame 50) ✓ Learning

═══════════════════════════════════════════════════════════════════════════════

CUMULATIVE EFFECT OVER 100+ FRAMES:

Frame   Loss    Change    Interpretation
────────────────────────────────────────────────────────────────
1      1.892    ----      Random weights, terrible predictions
5      1.456   -0.436     Adjusting, learning main patterns
10     0.987   -0.469     Major improvements, clear gradients
20     0.445   -0.542     Halfway through learning
50     0.115   -0.330     Network mostly learned
80     0.072   -0.043     Fine-tuning, diminishing returns
100    0.061   -0.011     Converged, weights stabilized

Weights Evolution:
  Frame 1:   Random in [-1, 1], |avg| ≈ 0.5
  Frame 50:  Organized by importance, |avg| ≈ 0.15 (smaller, specialized)
  Frame 100: Fully learned, |avg| ≈ 0.08 (even smaller, most weight to signal)
```

---

### Error Backpropagation Path Diagram

```
╔════════════════════════════════════════════════════════════════════════════╗
║                    ERROR SIGNAL FLOW (Backpropagation)                    ║
╚════════════════════════════════════════════════════════════════════════════╝

EXAMPLE: Network predicted Dash=0.489 but target is 0.0
         Error at output layer is large: (0.489 - 0.0) = 0.489

FORWARD CONNECTIONS (How did error occur?):

hidden[0] ──×0.089──┐
hidden[1] ──×0.156──┤
...                 ├──→ sum ──┐
hidden[14]─×(-0.45)─┤          ├─ Tanh ─→ o[3] = 0.489
hidden[15]─×0.234───┤          │
bias[3]    ─────────┘          └───────────────────┐
                                                   ↓
                                          "Error: Should be 0!"
                                          dOutput[3] = -0.372

BACKWARD PROPAGATION (How to fix it?):

dOutput[3] = −0.372  (error signal at output)

                                                   ↓

hidden[0]'s responsibility: dOutput[3] × w2[0,3]
                            = −0.372 × 0.089
                            = −0.033  ◄─ Small contribution

hidden[1]'s responsibility: dOutput[3] × w2[1,3]
                            = −0.372 × 0.156
                            = −0.058  ◄─ Moderate contribution

hidden[3]'s responsibility: dOutput[3] × w2[3,3]
                            = −0.372 × 0.334
                            = −0.124  ◄─ Largest contribution!
                            
hidden[14]'s responsibility: dOutput[3] × w2[14,3]
                             = −0.372 × (−0.45)
                             = +0.167  ◄─ Opposite sign correction

                                                   ↓

AGGREGATED HIDDEN ERRORS (Each neuron sums errors from all outputs):

dHidden[0] = Σ(dOutput[j] × w2[0,j]) × (1 - h[0]²)
           = (−0.331×0.345 + (−0.296)×(−0.212) + ... ) × 0.761
           = −0.208

dHidden[3] = Σ(dOutput[j] × w2[3,j]) × (1 - h[3]²)
           = (−0.331×0.089 + (−0.296)×0.167 + −0.124 + ...) × 0.718
           = −0.312  ◄─ Hidden[3] most responsible for Dash error
           
                                                   ↓

INPUT ERRORS (Which inputs caused hidden neuron to be wrong?):

dInput: implicit (inputs themselves not updated, but weights of input→hidden are)

                                                   ↓

WEIGHT ADJUSTMENTS (Fix the problematic connections):

w2[3,3] -= 0.01 × (−0.372) × h[3]
        = +0.01 × 0.372 × 0.167  ← Reduce connection strength
        Adjusted down ✓
        
w1[2,3] -= 0.01 × dHidden[3] × input[2]
        = 0.01 × 0.312 × 32.0  ← Angle input had strong influence
        Adjusted up significantly ✓

bias2[3] -= 0.01 × (−0.372)
         = +0.00372  ← Bias increases slightly
         ✓

═══════════════════════════════════════════════════════════════════════════════

PATH OF ERROR SIGNAL (Most Critical Path for Dash Error):

                    INPUT                    HIDDEN                OUTPUT
                  
                   angle [32°]                                 
                     │                                      
                     ├──×w1[2,3]──→ hidden[3]──×w2[3,3]──→ o[3] = 0.489
                     │ (0.012)       (0.167)      (0.334)     │
                     │               │                        │ Error:
                     ↓               │                        │ Should be 0
               Strongest path!       │                        │
                                     ↓                        ↓
                               dHidden[3]                dOutput[3]
                                -0.312                    -0.372
                                  ↑                         ↑
                            "This neuron is too active    "Output too high"
                             for this input!"
                             
TRAINING RESULT:
  w1[2,3] decreased → hidden[3] less responsive to large angles
  w2[3,3] decreased → o[3] less influenced by hidden[3]
  bias2[3] increased → o[3] better suppressed overall
  
  ✓ Next frame with angle=32°: Dash prediction will be lower!
```

---

### Learning Progress: Training vs Overfitting Zones

```
╔════════════════════════════════════════════════════════════════════════════╗
║         TRAINING PROGRESS: DETECTING HEALTHY vs PROBLEMATIC LEARNING      ║
╚════════════════════════════════════════════════════════════════════════════╝

LOSS CURVE OVER 200 EPISODES

2.5 │
    │ A: INITIAL RANDOM ZONE
2.0 │ ▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
    │ ▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
1.5 │ ▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
1.0 │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
0.5 │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   B: STEEP DESCENT
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
0.2 │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░
0.08│ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░   C: PLATEAU
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░
    └──────┬──────┬────────────┬──────────────────┬──────────────► Episode
        0   20   40          100               150             200
        ◄─A─► ◄─────B────────► ◄────C────────► ◄─────D─────────►

ZONE ANALYSIS:

┌─ ZONE A: Initial Random (Episodes 0-20)
│  ├─ Characteristics:
│  │  ├─ Loss: 1.8 → 0.4 (steep descent)
│  │  ├─ Slope: -0.07 per episode (very steep)
│  │  ├─ Variance: High (noisy loss)
│  │  └─ Network: Learning basic patterns from random start
│  │
│  ├─ What's happening:
│  │  ├─ Random weights → terrible initial predictions
│  │  ├─ Error signals huge → gradients large
│  │  ├─ Weights adjust dramatically
│  │  └─ Network rapidly discovering "right direction"
│  │
│  └─ What to do:
│     ├─ Keep learning rate moderate (0.01 OK, 0.1 risky)
│     └─ Monitor for divergence (loss would spike)

├─ ZONE B: Steep Descent (Episodes 20-100)
│  ├─ Characteristics:
│  │  ├─ Loss: 0.4 → 0.08 (moderate descent)
│  │  ├─ Slope: -0.004 per episode (slowing)
│  │  ├─ Variance: Small & consistent (smooth curve)
│  │  └─ Network: Refining learned patterns
│  │
│  ├─ What's happening:
│  │  ├─ Weights approaching optimal configuration
│  │  ├─ Error signals moderate → gradients moderate
│  │  ├─ Weights adjust carefully
│  │  └─ Network discovering action-specific specializations
│  │
│  ├─ Signs of health:
│  │  ├─ ✓ Monotonically decreasing (no jumps)
│  │  ├─ ✓ Smooth curve (not oscillating)
│  │  ├─ ✓ Learning rate not too high (would bounce)
│  │  └─ ✓ Learning rate not too low (would stall)
│  │
│  └─ What to do:
│     ├─ Continue training, this is normal
│     ├─ Could reduce learning rate slightly for more stability
│     └─ Monitor for training stalling (would plateau early)

├─ ZONE C: Plateau (Episodes 100-150)
│  ├─ Characteristics:
│  │  ├─ Loss: 0.08 → 0.06 (minimal descent)
│  │  ├─ Slope: -0.0004 per episode (very shallow)
│  │  ├─ Variance: Very small (flat line)
│  │  └─ Network: Mostly learned, fine-tuning
│  │
│  ├─ What's happening:
│  │  ├─ Weights near optimal local minimum
│  │  ├─ Error signals very small → gradients tiny
│  │  ├─ Learning rate becomes limiting factor
│  │  └─ Diminishing returns on further training
│  │
│  ├─ Signs of health:
│  │  ├─ ✓ Loss stabilized at low value
│  │  ├─ ✓ No sudden spikes (would indicate overfitting!)
│  │  ├─ ✓ Flat line not oscillating (good learning rate)
│  │  └─ ✓ Reached acceptable performance level
│  │
│  └─ What to do:
│     ├─ Continue training stops yielding improvement
│     ├─ Could try lower learning rate (might escape plateau)
│     ├─ Or stop training here (sufficient for gameplay)
│     └─ Monitor for overfitting (loss would jump up later)

└─ ZONE D: Equilibrium/Convergence (Episodes 150+)
   ├─ Characteristics:
   │  ├─ Loss: 0.06 → 0.06 (flat)
   │  ├─ Slope: ~0.0 (no change)
   │  ├─ Variance: Noise only
   │  └─ Network: Fully learned, no progress
   │
   ├─ What's happening:
   │  ├─ Weights at stable configuration
   │  ├─ All gradients near zero
   │  ├─ Each frame's update ≈ random noise
   │  └─ No meaningful learning, just jitter
   │
   ├─ POSSIBLE PROBLEM ZONES:
   │  ├─ If loss suddenly INCREASES: Likely overfitting!
   │  │  (Network memorizing opponent, failing on new variants)
   │  │  Symptoms: Loss at 150→0.06, then 160→0.08, 170→0.12
   │  │  Fix: Add regularization, use different opponent
   │  │
   │  ├─ If loss OSCILLATES (0.06 ↔ 0.08 ↔ 0.06...):
   │  │  Learning rate TOO HIGH
   │  │  Weights bouncing past optimal
   │  │  Fix: Reduce learning rate
   │  │
   │  └─ If loss STAYS HIGH (plateaus at 0.5):
   │  │  Model underfitting (too simple)
   │  │  Or learning rate TOO LOW
   │  │  Fix: Add hidden layers or increase learning rate
   │

WHAT HEALTHY TRAINING LOOKS LIKE:
✓ A: Steep initial descent (random → directed)
✓ B: Consistent moderate descent (learning patterns)
✓ C: Slow descent tapering (diminishing returns)
✓ D: Flat line (stable at low value)
✗ NO sudden spikes (overfitting)
✗ NO rapid oscillations (LR too high)
✗ NO early plateau (underfitting or stalled)
```

---

## Improvement

### Potential Improvements

#### Improvement 1: Fix Input Size (Critical Bug)

**Current Issue**: Constructor expects `input=4` but code passes 6 inputs. This causes dimension mismatch.

```csharp
// CURRENT (WRONG)
NN = new NeuralNetwork(input=4, hidden=16, output=5);
// But in ThinkAndAct():
float[] inputs = new float[] { posX, posY, angle, distanceNormalized, isDashCD, isSkillCD };
//                             ^6 inputs passed but network expects 4
// Result: Only first 4 used; last 2 (cooldown flags) ignored
```

**Solution**:

```csharp
// FIXED
public int input = 6;  // Change from 4 to 6
public int hidden = 16;
public int output = 5;

NN = new NeuralNetwork(input, hidden, output);
// Now all 6 inputs processed:
// [0] posX, [1] posY, [2] angle, [3] distNorm, [4] isDashCD, [5] isSkillCD
```

**Benefits**:
- Network uses cooldown information (currently ignored)
- Decision quality improves (can learn "don't Dash if on cooldown")
- Fixes silent data loss bug

---

#### Improvement 2: Implement L2 Regularization (Prevent Overfitting)

**Current Issue**: Network can overfit to specific opponent (learns useless patterns). No regularization penalizes large weights.

**Solution**:

```csharp
public void Train(float[] input, float[] target, float learningRate = 0.01f, float lambda = 0.0001f)
{
    // ... existing forward & backprop code ...

    // L2 Regularization: Add penalty for large weights
    float weightPenalty = 0f;
    for (int i = 0; i < inputSize; i++)
        for (int j = 0; j < hiddenSize; j++)
            weightPenalty += weights1[i, j] * weights1[i, j];
    for (int i = 0; i < hiddenSize; i++)
        for (int j = 0; j < outputSize; j++)
            weightPenalty += weights2[i, j] * weights2[i, j];

    // Update weights with regularization
    for (int i = 0; i < hiddenSize; i++)
    {
        for (int j = 0; j < outputSize; j++)
            weights2[i, j] -= learningRate * (dOutput[j] * hidden[i] + lambda * weights2[i, j]);
    }

    for (int i = 0; i < inputSize; i++)
    {
        for (int j = 0; j < hiddenSize; j++)
            weights1[i, j] -= learningRate * (dHidden[j] * input[i] + lambda * weights1[i, j]);
    }
}
```

**Effect**:
- Weights stay small (λ = 0.0001 typical, multiply existing weights by penalty)
- Prevents overfitting to noise in target labels
- Network finds simplified decision boundaries

---

#### Improvement 3: Implement Learning Rate Schedule (Adaptive Learning)

**Current Issue**: Fixed learning rate (0.01) may be too high early (unstable) or too low late (slow convergence).

**Solution**:

```csharp
public class AIBot_NN : Bot
{
    public float initialLearningRate = 0.01f;
    public float learningRateDecay = 0.999f;  // Multiply by 0.999 each episode
    private float currentLearningRate;

    public override void OnBotInit(SumoAPI botAPI)
    {
        // ... existing code ...
        currentLearningRate = initialLearningRate;
    }

    private void ThinkAndAct()
    {
        // ... existing code ...
        NN.Train(inputs, targetOutputs, currentLearningRate);
    }

    void ResetEpisode()
    {
        timer = 0f;
        totalEpisodes++;
        
        // Decay learning rate
        currentLearningRate *= learningRateDecay;  // 0.01 → 0.00999 → 0.00998 ...
        Logger.Info($"Episode {totalEpisodes}, LR = {currentLearningRate:F6}");
    }
}
```

**Benefits**:
- Early training: LR = 0.01 (learn fast, explore weights)
- Late training: LR → 0.001 (fine-tune, converge stably)
- Classical technique from optimization theory

---

### Do's & Don'ts

#### Do's

> [!NOTE]
> **1. Always normalize inputs to network-friendly ranges**  
> Current code normalizes position [−arena, +arena] → [−1, 1] and distance [0, max] → [0, 1]. This is critical.
>
> ```csharp
> // BAD: Raw inputs
> float[] inputs = { api.MyRobot.Position.x, api.MyRobot.Position.y, ... };
> // Position might be [-100, 100], angle [-180, 180], distance [0, 1000]
> // Network trained on mixed scales: ignores small angle signal
> 
> // GOOD: Normalize to tanh-friendly ranges
> float posX = api.MyRobot.Position.x / api.BattleInfo.ArenaRadius;  // [-1, 1]
> float posY = api.MyRobot.Position.y / api.BattleInfo.ArenaRadius;  // [-1, 1]
> float angle = api.Angle();  // Already [-180, 180]
> float distNorm = api.DistanceNormalized();  // [0, 1]
> // All inputs now in comparable ranges → network learns better
> ```
>
> **2. Log loss values to detect training problems early**  
> The code logs to CSV every frame. Use this to monitor learning.
>
> ```csharp
> // GOOD: Check loss trends
> // Frame 1-100: Loss = 0.5 → 0.4 → 0.3 (✓ Learning)
> // Frame 100-200: Loss = 0.3 → 0.3 → 0.3 (⚠ Stalled, may need higher LR)
> // Frame 200-300: Loss = 0.3 → 0.5 → 2.0 (✗ Diverging, LR too high)
> 
> // Use csv log to diagnose:
> // - Monotonically decreasing loss = healthy training
> // - Oscillating loss = learning rate too high
> // - Stuck loss = learning rate too low or architecture too small
> 
> if (totalEpisodes % 10 == 0)
>     PlotLossCSV("NN_LearningLog.csv");  // Visualize trends
> ```
>
> **3. Save model regularly during training, not just at end**  
> Current code only saves on battle end. If training crashes, hours of learning lost.
>
> ```csharp
> // GOOD: Checkpoint every N episodes
> void ResetEpisode()
> {
>     timer = 0f;
>     totalEpisodes++;
>     
>     if (totalEpisodes % 100 == 0)  // Every 100 episodes (~16.7 min at 10s/episode)
>     {
>         string checkpointPath = $"NN_Model_Episode{totalEpisodes}.json";
>         NN.Save(checkpointPath);
>         Logger.Info($"Checkpoint saved: {checkpointPath}, Loss = {lastLoss:F4}");
>     }
> }
> 
> // Later, can revert to best checkpoint if model decays
> ```

#### Don'ts

> [!CAUTION]
> **1. Don't use random target labels (breaks supervised learning)**  
> Current code generates targets from hand-crafted rules. Must be consistent.
>
> ```csharp
> // BAD: Random targets
> float[] targets = new float[5];
> for (int i = 0; i < 5; i++)
>     targets[i] = Random.value;  // [0, 1]
> NN.Train(inputs, targets, lr);
> // Network sees: "state X → actions should be random"
> // Learns nothing useful
> 
> // GOOD: Deterministic, rule-based targets
> float[] targets = new float[5];
> targets[0] = Mathf.Clamp01(accelerate_used);
> targets[1] = angle > 0 ? Mathf.Abs(angle) / 180f : 0f;
> // ... consistent logic every frame
> // Network learns: "when state is X, do Y"
> ```
> 
> **2. Don't train on conflicting targets (reduces learning stability)**  
> Current code trains network to imitate hand-crafted rules. But if rules give bad targets, network learns bad behavior.
>
> ```csharp
> // PROBLEMATIC: Rule-based targets might be wrong
> if (angle > 0 && turnLeft > 0.05f)
>     Enqueue(TurnLeft);
> targets[1] = angle > 0 ? Mathf.Abs(angle) / 180f : 0f;
> //
> // But what if turning left is BAD? Network learns to turn left anyway.
> // Better: Use reinforcement learning (reward wins/losses) instead of imitation
> 
> // IDEAL (but not implemented):
> // targets[i] = reward_for_action[i]  (win signal)
> // Network learns from consequences, not fixed rules
> ```
> 
> **3. Don't use single hidden layer for complex games (limits learning)**  
> Current 4→16→5 network is tiny. Medium games need more capacity.
>
> ```csharp
> // CURRENT (may underfit for complex behavior)
> NN = new NeuralNetwork(input=4, hidden=16, output=5);
> // 4*16 + 16*5 = 144 parameters (small)
> // Can learn simple patterns but not complex strategies
> 
> // BETTER: Deeper or wider networks
> NN = new NeuralNetwork(input=6, hidden=64, output=5);
> // 6*64 + 64*5 = 704 parameters
> // Trade-off: need more training data but learns better
> 
> // OR: Add more hidden layers
> // Input → 32 → 32 → Output (not implemented, but possible)
> // Hierarchical feature learning
> ```

---

## Summary

**AIBot_NN** demonstrates **supervised learning via backpropagation** using:

- ✅ Simple 2-layer feedforward neural network
- ✅ Tanh activation functions (non-linear, differentiable)
- ✅ Backpropagation for gradient computation
- ✅ Stochastic gradient descent (SGD) weight updates
- ✅ Model serialization to JSON
- ✅ Training loss logging to CSV

**Strengths**:
- **Learns continuous functions**: Can output fractional action values
- **Adaptive behavior**: Weights adjust frame-by-frame
- **Generalizable**: Single model works against multiple opponents
- **Fast inference**: Forward pass ~instant (<1ms)
- **Interpretable**: Can visualize learned weights

**Limitations**:
- **Wrong input dimension**: Expects 4 inputs but code passes 6 (critical bug)
- **Limited model size**: 16 hidden neurons may be too small
- **Supervised only**: Learns imitation, not from wins/losses
- **Brittle targets**: Quality depends on hand-crafted rule consistency
- **No exploration**: Network may overfit to specific patterns
