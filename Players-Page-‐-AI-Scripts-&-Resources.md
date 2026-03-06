# Overview 

As you know, in Sumobot, players can control the bot by using several inputs: UI buttons, terminal command, or AI script. As we mentioned, we aim to let the user gradually learning how to program a bot through game playing. Players may get into the game by using UI buttons, and once the are familiar with it, they can move to try writing a command, and ultimately write their own AI script. 

This page provides some AI script templates for the bots where player can easily modify and test it within the game against other bots. We categorize the templates into three categories: rule-based, evolutionary algorithm, and machine learning. Each template script has a certain complexity (⭐). If you are new to programming, start with a template with fewer ⭐. Each tutorial includes a complete source code and overview or flow diagrams so you can comprehend it easily. Once you finish understanding a tutorial on a template, we encourage you to experiment by modifying the template to make small changes on the variables' values, or even the bot decision process. 

Regardless of how advance your programming skills, start with reading the Template Bot and Primitive Bot templates to understand: 
* The `Bot` base class. 
* The `SumoAPI` interface. 
* Action queue system. 
* Basic game mechanics.  

#### 🔨 Foundation 
0. **Template Bot** - Framework fundamentals, API reference, action system

#### 📐 Rule-Based 
1. **Primitive Bot** ⭐ - If-else logic, simple decision making → new to AI programming 
2. **FSM Bot** ⭐ - Finite state machines, state transitions → easy to debug 
3. **Behavior Tree Bot** ⭐ - Hierarchical task decomposition → reusable hierarchical components
4. **Fuzzy Logic Bot** ⭐ - Gradual membership functions → smooth, human-like decisions
5. **Utility AI Bot** ⭐ - Score-based action selection → maximum flexibility  

#### 🧬 Evolutionary Algorithms 
6. **Genetic Algorithm Bot** ⭐⭐ - Population-based evolution
7. **MCTS Bot** ⭐⭐ - Monte Carlo tree search, planning

#### 🤖 Machine Learning 
8. **Neural Network Bot** ⭐⭐ - Feedforward NN from scratch
9. **Classification Bot** ⭐⭐ - Pre-trained MLP with ONNX
10. **DQN Bot** ⭐⭐⭐ - Deep Q-Learning reinforcement learning
11. **PPO Bot** ⭐⭐⭐ - Proximal Policy Optimization RL
12. **LLM Bot** ⭐⭐⭐ - Large language model (API)
13. **SLM Bot** ⭐⭐⭐ - Small language model (on-device)

---

# Core Concepts

You don't really have to worry if you are having difficult time to understand these concepts now. You will understand gradually once you start reading the template tutorials. 

## The Bot Base Class

Every bot inherits from `Bot` and overrides:

```csharp
public override void OnBotInit(SumoAPI botAPI)
{
    // Initialize your bot (called once)
}

public override void OnBotUpdate()
{
    // Main AI logic (called every frame)
}

public override void OnBotCollision(BounceEvent bounceEvent)
{
    // Handle collisions
}

public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    // Handle game state changes
}
...
```

## The SumoAPI

Your interface to the game:

```csharp
// Your bot
api.MyRobot.Position             // Track your robot position
api.MyRobot.Velocity             // Get your robot velocity
api.MyRobot.Rotation             // Get your robot rotation
api.MyRobot.IsDashOnCooldown     // Get whether your robot dash is cooling down
api.MyRobot.Skill                // Get the state of the robot skill

// Enemy bot
api.EnemyRobot.Position
api.EnemyRobot.Velocity

// Arena
api.BattleInfo.ArenaPosition     // Get the info of the battle arena position
api.BattleInfo.ArenaRadius        

// Utilities
api.Angle()                     // Angle to enemy
api.DistanceNormalized()        // Distance to enemy (0-1)
api.Distance(targetPos, oriPos) // Custom distance
```
Some use cases:
Get angle to enemy
```csharp
float angle = api.Angle();
```

Check if facing enemy
```csharp
bool facing = Mathf.Abs(api.Angle()) < 20f;
```

Get distance to enemy
```csharp
float dist = Vector2.Distance(api.MyRobot.Position, api.EnemyRobot.Position);
```

Check cooldowns
```csharp
bool canDash = !api.MyRobot.IsDashOnCooldown;
bool canSkill = !api.MyRobot.Skill.IsSkillOnCooldown;
```

Avoid arena edge
```csharp
float distFromCenter = Vector2.Distance(api.MyRobot.Position, api.BattleInfo.ArenaPosition);
bool nearEdge = distFromCenter > api.BattleInfo.ArenaRadius * 0.9f;
```

## Actions

Queue actions with `Enqueue()` and execute with `Submit()`:

```csharp
// Movement
Enqueue(new AccelerateAction(InputType.Script));
Enqueue(new TurnAction(InputType.Script, ActionType.TurnLeft, duration));

// Abilities
Enqueue(new DashAction(InputType.Script));
Enqueue(new SkillAction(InputType.Script));

// Execute all queued actions
Submit();
```

## Logging 
Log Everything
```csharp
Logger.Info($"Distance: {api.DistanceNormalized():F2}");
Logger.Info($"Angle: {api.Angle():F2}");
Logger.Info($"State: {currentState}");
```

Visualize Decisions
```csharp
Logger.Info($"[Decision] {action.Type} because {reason}");
```

Track Performance
```csharp
private int wins = 0;
private int losses = 0;

public override void OnBattleStateChanged(BattleState state, BattleWinner? winner)
{
    if (state == BattleState.Battle_End)
    {
        if (winner == mySide) wins++;
        else losses++;
        Logger.Info($"Record: {wins}W - {losses}L");
    }
}
```
---

# Tips 

You may now realize that you can consider some factors to create the strategy for your own bot. Such as:   
1. **Arena Awareness**: stay away from edges, use center positioning, push enemies toward edge. 
2. **Timing**: track enemy cooldowns, bait enemy abilities, counter-attack.
3. **Adaptability**: react to enemy patterns, multiple strategies, risk vs reward decisions. 
4. **Efficiency**: don't waste abilities, optimize action timing, minimize unnecessary turns, etc. 

### Performance Considerations
- Keep `OnBotUpdate()` efficient (runs every frame)
- Cache expensive calculations
- Use early returns to skip unnecessary processing

### Common Pitfalls
- Forgetting to call `Submit()`
- Not checking cooldowns before queueing actions
- Dividing by zero in calculations
- Not normalizing input values

### Best Practices
- Use meaningful variable names
- Comment complex logic
- Log important decisions
- Test edge cases (arena boundaries, low health, etc.)

TBD

# Other references  
## AI Overview  
* [Machine Learning Summary](https://www.youtube.com/watch?v=Fa_V9fP2tpU) 
* [Generative AI Overview](https://www.youtube.com/watch?v=2IK3DFHRFfw)
* [Gen AI with LLM](https://www.deeplearning.ai/courses/generative-ai-with-llms/) 

## Introductory Course 
* [AI for Everyone](https://www.deeplearning.ai/courses/ai-for-everyone/)
* [Gen AI for Everyone](https://www.deeplearning.ai/courses/generative-ai-for-everyone/)
* [AI powered Game](https://www.deeplearning.ai/short-courses/building-an-ai-powered-game/)
* [ML for Games](https://huggingface.co/learn/ml-games-course/unit0/introduction)
* [Deep RL in Games](https://huggingface.co/learn/deep-rl-course/unit0/introduction)
* [Agent Course](https://huggingface.co/learn/agents-course/unit0/introduction)
* [Unity ML](https://www.youtube.com/watch?v=zPFU30tbyKs&list=PLzDRvYVwl53vehwiN_odYJkPBzcqFw110)

## Specialization 
* [ML](https://www.deeplearning.ai/courses/machine-learning-specialization/)
* [GAN](https://www.deeplearning.ai/courses/generative-adversarial-networks-gans-specialization/) 
* [DL](https://www.deeplearning.ai/courses/deep-learning-specialization/)


## Cloud
* [How to Use Cloudflare Tunnel to Expose Multiple Local Services](https://tech.aufomm.com/how-to-use-cloudflare-tunnel-to-expose-multiple-local-services/)