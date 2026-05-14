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
│  ├─ Positional encoding: Add LEARNED position embeddings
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
│  │  └─ Used in Unity bot: Argmax (greedy)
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
- **Transformer architecture**: Decoder-only neural network using self-attention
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

```python
self.pos_embedding = nn.Embedding(block_size, n_embed)
```

**How Learned Embeddings Work**:

Instead of fixed sine/cosine functions, the model **learns** a unique embedding vector for each position (0 to 127) during training through backpropagation.

$$PE_{learned}[pos] = E_{position}[pos]$$

Where:
- $E_{position}$ = learnable weight matrix [block_size × embed_dim] = [128 × 192]
- $pos$ = position in sequence (0 to 127)

**Visualization** (4-token sequence, 8-dim embedding):
```
Position 0:  E[0] = [0.23, -0.15, 0.88, ..., -0.41]  ← Learned during training
Position 1:  E[1] = [-0.12, 0.76, -0.34, ..., 0.92]  ← Different for each position
Position 2:  E[2] = [0.45, -0.89, 0.12, ..., 0.33]   ← No mathematical formula
Position 3:  E[3] = [-0.67, 0.21, -0.55, ..., 0.14]  ← Optimized by gradient descent

Each position gets a learned vector that the model optimizes
→ Model discovers which positions should be similar/different
```

**Token Embedding** (Mapping token IDs to dense vectors):

$$e = E[token\_id]$$

Where $E$ is embedding matrix [vocab_size × embed_dim] = [300 × 192]

**Combined Input Processing**:
```
Token ID (integer): 42 ("FWD" action)
     ↓
Token lookup: E[42] → [0.23, -0.15, 0.88, ..., -0.41]  [192-dim embedding]
     ↓ (add)
Positional embedding: PE[pos] → [0.12, 0.45, -0.22, 0.78, ..., 0.19]  [192-dim learned]
     ↓
Input to Transformer: [0.35, 0.30, 0.66, 1.19, ...]  [token + position combined]
     ↓
Self-attention uses these enriched vectors (encode both identity + position)
```

**Key Insight**: Learned embeddings allow the model to discover optimal positional representations for the specific task (game action generation), rather than using a fixed mathematical formula.

**Comparison: Learned vs Sinusoidal**:
```
Sinusoidal (original Transformer paper):
  ✓ No parameters to learn
  ✓ Can extrapolate to longer sequences
  ✗ Fixed pattern may not be optimal for all tasks

Learned (this implementation):
  ✓ Optimized specifically for game action sequences
  ✓ Can capture task-specific positional patterns
  ✗ Adds parameters (~25K for 128×192)
  ✗ Cannot extrapolate beyond block_size=128
```

#### Training Overview (from train_slm.ipynb)

```
TRAINING PIPELINE:
──────────────────

1. DATA COLLECTION:
   - Public dataset: https://huggingface.co/datasets/ardiawanbagus/sumobot-simulation-data
   - Gameplay logs with (game state, actions taken)
   - Loaded via dataset_helper.get_dataset()
   - Format options: txt, jsonl
   - completion_mode="short" for compact action sequences

2. TOKENIZATION TRAINING:
   - BPE tokenizer trained on dataset using HuggingFace tokenizers library
   - Tokenizer(models.BPE()) with ByteLevel pre-tokenizer
   - Learns merge operations for frequent byte pairs
   - Special tokens: ["<PAD>"]
   - Vocabulary size: ~300 tokens (depends on training data)
   - Saves to: Resources/ML/Tokenizer/action_tokenizer.json

3. MODEL TRAINING (PyTorch):
   - Architecture:
     ├─ Token Embedding: vocab_size → 192-dim vectors
     ├─ Position Embedding: LEARNED (nn.Embedding, not sinusoidal)
     ├─ 3 transformer blocks
     │  ├─ 4 attention heads
     │  ├─ Head size: 192/4 = 48
     │  └─ MLP: 192 → 768 → 192
     └─ Output: Linear(192 → vocab_size)

   - Training loop:
     ├─ Load batch of sequences (batch_size=256, block_size=128)
     ├─ Sequential batching via line_token_stream()
     ├─ Pad/trim to block_size + 1 (for teacher forcing)
     ├─ Forward pass → logits [batch, seq_len, vocab_size]
     ├─ Loss = Cross-Entropy(logits, targets)
     ├─ Backprop: ∇Loss via AdamW optimizer
     ├─ Update: θ ← θ − lr × ∇Loss (lr=1e-4)
     └─ Repeat for 5000 iterations

   - Validation:
     ├─ Eval every 100 steps
     └─ Monitor train vs validation loss

4. EXPORT:
   - Convert PyTorch → ONNX format
   - Dynamic axes for variable sequence length
   - Opset version 13
   - Quantize to FP16 (half precision) using onnxconverter_common
   - Output: action_gpt_fp16.onnx
   - Load into Unity via InferenceEngine

5. INFERENCE:
   - Model runs on CPU via ONNX Runtime (Unity.InferenceEngine.Worker)
   - Generate tokens iteratively (autoregressive)
   - Decode to action string
   - Parse and execute in game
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
namespace ML.LanguageModels
{
    public class AIBot_SLM_ActionGPT : Bot
    {
        public override string ID => "SLM";
        public override SkillType DefaultSkillType => SkillType;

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
}
```

**Bot Template**:
- **`ID`** ("SLM"): Bot identifier
- **`DefaultSkillType`** (Stone): Default skill ability

> [!NOTE]
> **No `UseAsync` Property**: Earlier versions may have documented a `UseAsync` property, but it **does not exist** in the current Bot base class implementation. The async behavior is handled internally via `async Task RunInference()`.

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

### Method: OnBattleStateChanged (State Management)

```csharp
public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    this.state = state;

    if (state == BattleState.Battle_Countdown)
    {
        prompt = null;
        ClearCommands();
        isGenerating = false;
        if (modelLoadState != ModelState.Initialzed)
        {
            CreateEngine();
        }
    }
    else if (state == BattleState.Battle_End || state == BattleState.Battle_Reset)
    {
        engine?.Dispose();
        engine = null;
        modelLoadState = ModelState.Standby;
    }
}
```

**Purpose**: Manage engine lifecycle based on battle state transitions.

**State Transitions**:

```
Battle_Countdown:
  ├─ Reset prompt and commands
  ├─ Clear generation flag
  └─ Recreate engine if not initialized (handles rematch)

Battle_End / Battle_Reset:
  ├─ Dispose engine to free resources
  ├─ Clear engine reference
  └─ Reset state to Standby
```

**Why This Matters**:
- Prevents memory leaks by disposing engine when not needed
- Handles rematch scenarios by reinitializing engine on countdown
- Ensures clean state transitions between battles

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
7. **EnemyDistance**: Approach distance (0 to 1, inverted)
8. **BotArena**: Arena proximity (0 = center, 1+ = edge/outside)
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
                string act = null;
                float dur = 0;

                if (action.StartsWith("FWD"))
                {
                    act = "Accelerate";
                    dur = float.Parse(action.Substring(3, action.Length - 3));
                }
                else if (action.StartsWith("TL"))
                {
                    act = "TurnLeft";
                    dur = float.Parse(action.Substring(2, action.Length - 2));
                }
                else if (action.StartsWith("TR"))
                {
                    act = "TurnRight";
                    dur = float.Parse(action.Substring(2, action.Length - 2));
                }
                else if (action.StartsWith("SK"))
                {
                    if (api.MyRobot.Skill.IsSkillOnCooldown)
                        continue;
                    act = "Skill";
                }
                else if (action.StartsWith("DS"))
                {
                    if (api.MyRobot.IsDashOnCooldown)
                        continue;
                    act = "Dash";
                }

                if (act == null)
                {
                    continue;
                }

                if (dur < 0.1)
                {
                    dur = 0.1f;
                }

                Logger.Info($"action: {act} {dur}");
                var parsedAct = GetAction(act, dur);
                Enqueue(parsedAct);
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
        // Clamp duration to minimum 0.1s
}
```

**Action Duration Validation**:
```csharp
// Minimum duration check (hardcoded)
if (dur < 0.1)
{
    dur = 0.1f;
}

// GetAction also checks MinActionTime from API
return new AccelerateAction(InputType.Script, Mathf.Max(api.BattleInfo.MinActionTime, duration));
```

> [!NOTE]
> **Async memory management**: Each iteration allocates tensors and disposes them. Proper cleanup prevents VRAM leaks. The `using` statement ensures disposal even on exception.

---

### Method: OnBotDestroy (Cleanup)

```csharp
public override void OnBotDestroy()
{
    engine?.Dispose();
}
```

**Purpose**: Clean up engine resources when bot is destroyed.

**Why This Matters**:
- Prevents memory leaks when switching bots
- Frees ONNX runtime resources
- Ensures proper cleanup in all scenarios (not just battle end)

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

### Method: GetAction (Action Parsing)

```csharp
private ISumoAction GetAction(string predictedAction, float duration)
{
    switch (predictedAction)
    {
        case "Accelerate":
            return new AccelerateAction(InputType.Script, Mathf.Max(api.BattleInfo.MinActionTime, duration));
        case "TurnLeft":
            return new TurnAction(InputType.Script, ActionType.TurnLeft, Mathf.Max(api.BattleInfo.MinActionTime, duration));
        case "TurnRight":
            return new TurnAction(InputType.Script, ActionType.TurnRight, Mathf.Max(api.BattleInfo.MinActionTime, duration));
        case "Dash":
            return new DashAction(InputType.Script);
        case "Skill":
            return new SkillAction(InputType.Script);
    }
    return new AccelerateAction(InputType.Script, api.BattleInfo.MinActionTime);
}
```

**Purpose**: Convert action strings to ISumoAction instances with validated durations.

**Duration Validation**:
- Uses `Mathf.Max(api.BattleInfo.MinActionTime, duration)`
- Ensures actions respect game's minimum time constraint
- Combined with earlier 0.1s hardcoded minimum in RunInference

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

**Key Insight**: Rank 0 pairs merge first, then rank 1, etc. This priority order was learned during tokenizer training based on frequency in the training data.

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

### Dataset Preparation

```python
# Load public dataset from HuggingFace
# https://huggingface.co/datasets/ardiawanbagus/sumobot-simulation-data
from dataset_helper import export_dataset, get_dataset

df, dir = get_dataset(prefer_local=False)

# Optional: Limit dataset size for testing
if max_dataset > -1:
    df = df.sample(max_dataset)

# Export to text format for training
export_dataset(df, dataset_output_path, format="txt", completion_mode="short")
```

**Dataset Source**:
- **Public Repository**: https://huggingface.co/datasets/ardiawanbagus/sumobot-simulation-data
- Contains gameplay logs with game states and corresponding actions
- Loaded via `dataset_helper.get_dataset()` utility
- Can use local copy or download from remote

**Data Format**:
- `format="txt"`: Plain text, one training example per line
- `completion_mode="short"`: Compact action sequences (vs verbose descriptions)
- Each line: prompt (game state) + completion (actions taken)

### Model Architecture

```
INPUT TOKENS [batch=1, seq_len=128]
  ↓
TOKEN EMBEDDING [batch, seq_len, embed_dim=192]
  ↓ (add)
POSITIONAL EMBEDDING (LEARNED, not sinusoidal!) [batch, seq_len, embed_dim=192]
  nn.Embedding(block_size, n_embed)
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
- **eval_interval**: 100

**Efficiency Analysis** (Parameter Breakdown):

**Embedding & Positioning**:
```
Token Embedding:    E[vocab_size, embed_dim]
                  = E[~300, 192]
                  = ~57,600 parameters

Positional Embedding: PE[block_size, embed_dim]  (LEARNED, not fixed!)
                    = PE[128, 192]
                    = 24,576 parameters
                    (Learned via backprop, unlike sinusoidal)

Subtotal: ~82,176 params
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
Embeddings & Positions:        ~82,176
Transformer Blocks (×3):       444,480 × 3 = 1,333,440
Output Projection:             ~57,600 (vocab logits)

Total Parameters ≈ 82,176 + 1,333,440 + 57,600 = ~1,473,216 ≈ 1.47M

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
- Optimized via AdamW: $\theta ← \theta - \alpha \nabla_\theta L$

**Concrete Example** (predicting next token):
```
Ground truth action: "FWD0.5 TL0.3 SK"
Tokenized: [FWD, 0, ., 5, TL, 0, ., 3, SK, EOS]

Step 1 Loss (predict "0" after "FWD"):
  Forward output logits: [0.2, 1.5, -0.3, 0.8, 0.1, ...]
                          [vocab_size=~300]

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
- $T = 0.1$ → Low entropy (sharp distribution, greedy-like)
- $T = 1.0$ → Normal softmax
- $T = 2.0$ → High entropy (flat distribution, explorative)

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

> [!NOTE]
> **Training vs Inference Discrepancy**: The training notebook uses `torch.multinomial()` (stochastic sampling) for generation testing, but the Unity bot uses argmax (greedy). Consider using temperature sampling in Unity for more varied behavior.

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
    Token sequence: [T₁, T₂, T₃, ..., T_n] where T_i ∈ {0..~299}
         ↓

[4] EMBEDDING (Token IDs → Dense Vectors)
    For each token T_i:
      E[T_i] ∈ ℝ^192  (lookup in embedding table)
      PE[pos] ∈ ℝ^192  (LEARNED positional embedding, not sinusoidal!)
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
    │  Residual: out ← LayerNorm(input + out)     │
    └─────────────────────────────────────────────┘
         ↓
    ┌─ Feed-Forward Network (MLP) ────────────────┐
    │                                             │
    │  Hidden:  out @ W1 [n × 768]                │
    │  Activate: ReLU(hidden)                     │
    │  Output:  hidden @ W2 [n × 192]             │
    │  Residual: out ← LayerNorm(input + out)     │
    │                                             │
    └─────────────────────────────────────────────┘
         ↓
    After block 3: Final embeddings [n × 192]
         ↓

[6] OUTPUT PROJECTION (Embedding → Logits)
    Logits = embeddings @ W_output + b    [n × vocab_size]
                                          [n × ~300]
         ↓

[7] AUTOREGRESSIVE GENERATION LOOP (for 15 iterations max)

    Step t:
      input_tokens = keep last 128 tokens (block_size)
      logits = Transformer_forward(input_tokens)
      logits_last = logits[-1, :]  # Last position [~300]

      Used in Unity (Greedy):
        next_token = argmax(logits_last)  # Highest logit

      Alternative (Stochastic, used in training tests):
        probs = softmax(logits_last / T)  # Scale by temperature
        next_token ~ Categorical(probs)   # Sample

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
    Validate: Check cooldowns, clamp durations (min 0.1s, max MinActionTime)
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
Embedding:       e = E[i] + PE[pos]  (PE is learned, not sinusoidal!)
Attention:       α = softmax(QK^T/√d_k + mask), out = αV
MLP:             y = max(0, xW₁)W₂
Logits:          z = xW_out
Softmax:         p = exp(z)/Σexp(z)
Temperature:     p_T = exp(z/T)/Σexp(z/T)
Sampling:        token ~ Categorical(p) (or argmax for greedy)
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
>
> **4. Always manage engine lifecycle properly across battle state changes**
>
> ```csharp
> // GOOD: Proper lifecycle management
> public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
> {
>     if (state == BattleState.Battle_End)
>     {
>         engine?.Dispose();
>         engine = null;
>         modelLoadState = ModelState.Standby;
>     }
> }
>
> public override void OnBotDestroy()
> {
>     engine?.Dispose();  // Final cleanup
> }
>
> // BAD: No cleanup
> // Engine stays in memory even when not needed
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
>
> **4. Don't forget prompt format consistency between training and inference**
>
> ```csharp
> // BAD: Training uses one format, bot uses another
> // Training: "BotPos=[...], EnemyPos=[...], Suggested Action:"
> // Unity Bot: "BotPos=[...] EnemyPos=[...] Result:"
> // → Model performs poorly due to mismatch
>
> // GOOD: Match training data format exactly
> // Ensure prompt generation in Unity matches training examples
> // Or retrain with new format
> ```

---

## Summary

**AIBot_SLM_ActionGPT** demonstrates **Small Language Models for game AI**, leveraging transformer architecture and autoregressive generation to:

- ✅ Convert game state → natural language prompt
- ✅ Use pre-trained GPT transformer to generate action sequences
- ✅ Efficiently decode tokens back to executable game commands
- ✅ Achieve <100ms inference on CPU via ONNX quantization (FP16)
- ✅ Learn from human gameplay demonstrations via public dataset

**Strengths**:
- **Interpretable**: Can read prompts and generated text directly
- **Sample-efficient**: Learns from logs, no reward engineering needed
- **Fast**: Small model (~2.5M params), FP16 quantization, CPU inference
- **Flexible**: Adjustable architecture parameters (depth, width, attention heads)
- **Open Data**: Public dataset available at https://huggingface.co/datasets/ardiawanbagus/sumobot-simulation-data

**Limitations**:
- **Greedy generation**: Deterministic (no exploration in vanilla form)
- **No lookahead**: Token-by-token generation can be suboptimal
- **Exposure bias**: Trained on correct history, generates on its own mistakes
- **Pure imitation**: Only learns from training data, can't improve beyond demonstrations
- **Single strategy**: Doesn't adapt to novel opponent behavior
- **Prompt format sensitivity**: Performance depends on matching training data format

**Comparison to Other Architectures**:
- **vs. RL (DQN/PPO/MCTS)**: LM learns from demonstrations; RL learns from rewards
  - LM: Fast inference, human interpretable, limited to training distribution
  - RL: Learns new strategies, reward-driven, slow training
- **vs. Classification (ONNX)**: Classification fixed outputs; LM generates variable sequences
- **vs. NN**: Both neural networks, but LM has attention (sees context), NN local neurons
- **vs. Rule-based**: LM black-box pattern matcher; rules explicit but hand-crafted

**Dataset**:
- Public gameplay logs: https://huggingface.co/datasets/ardiawanbagus/sumobot-simulation-data
- Contains game states and corresponding expert actions
- Can be used to train your own models or retrain existing ones

---

## Resources

- **Training Notebook**: `Assets/Resources/Bot/Example/ML/SLM/train_slm.ipynb`
- **Bot Implementation**: `Assets/Resources/Bot/Example/ML/SLM/AIBot_SLM_ActionGPT.cs`
- **Tokenizer**: `Assets/Resources/Bot/Example/ML/SLM/BPETokenizer.cs`
- **Model File**: `Assets/Resources/ML/Models/SLM/action_gpt_fp16.onnx`
- **Tokenizer Config**: `Assets/Resources/ML/Tokenizer/action_tokenizer.json`
- **Dataset**: https://huggingface.co/datasets/ardiawanbagus/sumobot-simulation-data
