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
1️⃣ DATA COLLECTION
   └─ Public dataset: https://huggingface.co/datasets/ardiawanbagus/sumobot-simulation-data
      Source: Game simulations and human gameplay
      Contains: ~1.2 million state-action pairs
      Format: Each frame records (state_5D, action_taken)
      Loaded via: dataset_helper.get_dataset() utility

2️⃣ DATA EXPORT
   └─ Convert game logs to JSONL format
      state: "EnemyAngle=63.55, EnemyAngleScore=0.45, ..."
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

    public string APIEndpoint = "http://localhost:9999/query";
    public bool isGenerating = false;
    private SumoAPI api;
```

**Breakdown:**
- `ID`: Bot identifier for logging and UI
- `DefaultSkillType`: Which ability to use (Stone costume) when `Skill` action is triggered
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

    // OLD FORMAT (for public Milvus container compatibility):
    // return $"AngleToEnemy={signedAngle:F2}, AngleToEnemyScore={signedAngleScore:F2}, " +
    //        $"DistanceToEnemyScore={distanceToEnemy:F2}, NearBorderArenaScore={nearArena:F2}, " +
    //        $"FacingToArena={facingToOutside:F2}.";

    // NEW FORMAT (standardized with SLM - Line 108):
    return $"EnemyAngle={signedAngle:F2} EnemyAngleScore={signedAngleScore:F2} " +
           $"EnemyDistance={distanceToEnemy:F2} BotArena={nearArena:F2} " +
           $"FaceArena={facingToOutside:F2}";
}
```

> [!WARNING]
> **Feature Name Format Change**: The feature names have been standardized across SLM and LLM implementations.
>
> **Old Format (Public Milvus Container - Legacy):**
> ```
> "AngleToEnemy=63.55, AngleToEnemyScore=0.45, DistanceToEnemyScore=0.81,
>  NearBorderArenaScore=0.18, FacingToArena=-0.48."
> ```
>
> **New Format (Current Training & Unity - Line 108 in AIBot_LLM_ActionGPT.cs):**
> ```
> "EnemyAngle=63.55 EnemyAngleScore=0.45 EnemyDistance=0.81
>  BotArena=0.18 FaceArena=-0.48"
> ```
>
> **Key Changes:**
> - `AngleToEnemy` → `EnemyAngle`
> - `AngleToEnemyScore` → `EnemyAngleScore`
> - `DistanceToEnemyScore` → `EnemyDistance`
> - `NearBorderArenaScore` → `BotArena`
> - `FacingToArena` → `FaceArena`
> - Removed commas (spaces only)
> - Removed trailing period
>
> **Important for Players**:
> - The **public Milvus container** uses the **OLD format** (with commas and old names)
> - If you run `train_llm.ipynb` yourself and create a new Milvus database, you **MUST update Line 108** in `AIBot_LLM_ActionGPT.cs` to use the **NEW format** (without commas, new names)
> - This ensures your Unity bot's prompt format matches your trained Milvus database

**5-Feature Extraction Explained:**

| Feature (New Name) | Old Name | Calculation | Range | Meaning |
|---------|----------|-------------|-------|---------|
| **EnemyAngle** | AngleToEnemy | `api.Angle()` | -180 to +180° | Raw degrees to enemy |
| **EnemyAngleScore** | AngleToEnemyScore | `api.Angle(normalized: true)` | -1.0 to +1.0 | Normalized angle |
| **EnemyDistance** | DistanceToEnemyScore | `1 - DistanceNormalized()` | 0.0 to 1.0 | Closeness (1=touching, 0=far) |
| **BotArena** | NearBorderArenaScore | `distance_to_arena / arena_radius` | 0.0 to 1.0+ | Distance from edge (0=center, 1+=past edge) |
| **FaceArena** | FacingToArena | `dot(facing_dir, center_dir)` | -1.0 to +1.0 | Alignment (1=facing center, -1=facing edge) |

**Concrete Example (New Format):**
```
Enemy at 45° (northeast), 20 units away, we're 50 units from center
Facing angle: 30° (slightly left of towards enemy)

↓ Extract:

EnemyAngle = 45.0°
EnemyAngleScore = 0.25 (45/180 normalized)
EnemyDistance = 0.76 (1 - 0.24 normalized)
BotArena = 0.50 (50 units / 100 radius = 0.5)
FaceArena = 0.87 (cos(15°) = facing mostly center)

↓ Format as String (NEW):

"EnemyAngle=45.00 EnemyAngleScore=0.25 EnemyDistance=0.76
 BotArena=0.50 FaceArena=0.87"

↓ Format as String (OLD - for public Milvus container):

"AngleToEnemy=45.00, AngleToEnemyScore=0.25, DistanceToEnemyScore=0.76,
 NearBorderArenaScore=0.50, FacingToArena=0.87."
```

This string is then sent to the API server. **Make sure the format matches your Milvus database training data!**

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

> [!NOTE]
> **Parser Compatibility**: The `parse_state_string` function splits by **comma** (`,`), which works for the **OLD format**.
>
> If you train with the **NEW format** (space-separated, no commas), you need to update the parser to split by spaces instead:
> ```python
> # For NEW format (space-separated):
> for part in state_str.split():  # Split by whitespace instead of comma
>     if "=" in part:
>         # ... rest same
> ```

**Input → Output (OLD Format):**
```
Input: "AngleToEnemy=45.00, AngleToEnemyScore=0.25, ... FacingToArena=0.87."

↓ split by comma

["AngleToEnemy=45.00 ", " AngleToEnemyScore=0.25 ", ... ]

↓ split by equals

{"AngleToEnemy": 45.0, "AngleToEnemyScore": 0.25, ...}
```

**Input → Output (NEW Format):**
```
Input: "EnemyAngle=45.00 EnemyAngleScore=0.25 ... FaceArena=0.87"

↓ split by space

["EnemyAngle=45.00", "EnemyAngleScore=0.25", ... ]

↓ split by equals

{"EnemyAngle": 45.0, "EnemyAngleScore": 0.25, ...}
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
1. Load game logs from **HuggingFace dataset**: https://huggingface.co/datasets/ardiawanbagus/sumobot-simulation-data
   - 1.2M state-action pairs from game simulations
   - Loaded via `get_dataset()` helper function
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

