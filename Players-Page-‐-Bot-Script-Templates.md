# Overview 

As you know, in Sumobot, players can control the bot by using several inputs: UI buttons, terminal command, or AI script. As we mentioned, we aim to let the user gradually learning how to program a bot through game playing. Players may get into the game by using UI buttons, and once the are familiar with it, they can move to try writing a command, and ultimately write their own AI script. 

This page provides some AI script templates for the bots where player can easily modify and test it within the game against other bots. We categorize the templates into three categories: rule-based, evolutionary algorithm, and machine learning. Each template script has a certain complexity (⭐). If you are new to programming, start with a template with fewer ⭐. 

Each tutorial includes a complete source code and overview or flow diagrams so you can comprehend it easily. Once you finish understanding a tutorial on a template, we encourage you to experiment by modifying the template to make small changes on the variables' values, or even the bot decision process. 

Regardless of how advance your programming skills, start with reading the [Core Concept](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-API), [API](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-API), [Template Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-0-%E2%80%90-Template-Bot), and [Primitive Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-1-%E2%80%90-Primitive-Bot) templates to understand: 
* The `Bot` base class. 
* The `SumoAPI` interface. 
* Action queue system. 
* Basic game mechanics.  

| Category | Bot Script | Difficulty | Description |
| --- | --- | --- | --- |
| **Foundation** | 0. **[Template Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-0-%E2%80%90-Template-Bot)**  |  | Framework fundamentals, API reference, action system. |
| **Rule-Based** | 1. **[Primitive Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-1-%E2%80%90-Primitive-Bot)** | ⭐ | If-else logic, simple decision making → new to AI programming. |
| | 2. **[FSM Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-2-%E2%80%90-FSM-Bot)** | ⭐ | Finite state machines, state transitions → easy to debug. |
| | 3. **[Behavior Tree Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-3-%E2%80%90-Behavior-Tree-Bot)** | ⭐ | Hierarchical task decomposition → reusable hierarchical components. |
| | 4. **[Fuzzy Logic Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-4-%E2%80%90-Fuzzy-Logic-Bot)** | ⭐ | Gradual membership functions → smooth, human-like decisions. |
| | 5. **[Utility AI Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-5--%E2%80%90-Utility-Bot)**  | ⭐ | Score-based action selection → maximum flexibility . |
| **Evolution-based** | 6. **[GA Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-6-%E2%80%90-Template-Bot)** | ⭐⭐ | Treat actions as a gene that can evolve using Genetic Algorithm. |
| **Tree-based** | 7. **[MCTS Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-7-%E2%80%90-Monte-Carlo-Tree-Search-Bot)** | ⭐⭐ | Planning the actions using Monte Carlo tree search. |
| **ML - Traditional** | 8. **[Neural Network Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-8-%E2%80%90-Neural-Network-Bot)** | ⭐⭐ | Feedforward NN from scratch. |
| | 9. **[Classification Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-9-%E2%80%90-ML-Classification-Bot)** | ⭐⭐ | Planning the actions using Monte Carlo tree search. |
| **ML - Reinforcement Learning** | 10. **[DQN Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-10-%E2%80%90-Deep-Q%E2%80%90Network-Bot)** | ⭐⭐⭐ | Deep Q-Learning reinforcement learning. |
| | 11. **[PPO Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-11-%E2%80%90-Proximal-Policy-Optimization)** | ⭐⭐⭐ | Proximal Policy Optimization RL. |
| **Language Model** | 12. **[LLM Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-12-%E2%80%90-Small-Language-Model)** | ⭐⭐⭐ | Large language model (API). |
| | 13. **[SLM Bot](https://github.com/ardiawanbagusharisa/sumobot/wiki/Players-Page-%E2%80%90-Template-13-%E2%80%90-Large-Language-Model)** | ⭐⭐⭐ | Small language model (on-device). |

---