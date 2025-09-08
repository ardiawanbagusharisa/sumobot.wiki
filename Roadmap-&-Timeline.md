# September's Tasks

The updated table can bee seen from this link: https://github.com/users/ardiawanbagusharisa/projects/2/views/1 

| Task | Description | Status | Time | 
| --- | --- | --- | --- |
| | | | |
| ~**1. AI Templates**~ |  | `Doing` | July |
| ~1.1 Rule-based/ Control~ | ~Simple rules, Fuzzy, FSM, Behavior Tree, Utility~ | `Done` | July | 
| ~1.2 Computational Intelligence~ | ~Neural Network, Fuzzy Set, Evolutionary~ | `Done` | Aug | 
| ~1.3 Machine Learning-based~ | ~Supervised, Unsupervised, Reinforcement Learning~ | `Done` | Aug | 
| ~1.4 ML/Neural-Network~ | ~Deep Learning*, Generative Model (Transformer -> LLM), Computer Vision*~ | `Done` | Aug | 
| 1.5 Pre-trained Models* | Qwen2, TinyLama, Phi, Gemma | `Todo` | Sep | 
| | | | |
| **1.6 UIs and game sprites** | | `Doing` | Sep |
| 1.6.1 Pre-battle | Background, layout, doodle shader, sfx. | `Doing` | Sep |
| 1.6.2 Battle | Background, layout, sprite, doodle shader, pause panel & UIs, sfx, fvx. | `Doing` | Sep |
| 1.6.1 Post-battle | Background, layout, doodle shader, sfx. | `Doing` | Sep |
| 1.6.1 Replay scene | Background, layout, doodle shader, sfx. | `Doing` | Sep |
| | | | |
| **2. Documentation** | *Throw everything that is not really related. | `Doing` | Sep |
| 2.1 Update Home | about, contribute, current state | `Doing` | Sep | 
| 2.2 Player page | game flow, mechanics, control, competition, <br>API, AI templates, AI submission, learning programming resource, future feature | `Doing` | Sep | 
| 2.3 Developer page | Game Design: about, game flow, mechanics, future features (campaign, online multiplayer, avatar customization & inventory, market: skin, script/ module), <br>Technical Design: tips/ principles, git flow, coding style, design pattern, architecture (system overview, battle system, input system, log system, replay system, sfx system, ui system, API, AI templates, AI submission system)  <br>future work (campaigns & npc, market, visual scripting) | `Doing` | Sep | 
| 2.4 Update Roadmap & Timeline | | `Doing` | Sep | 
| | | | |
| **3. Experiments** | *May need to create functions or script to automate the simulations and record the data. <br>I suggest that we have tool (or editor functionalities) to easily convert between data format (json, csv, sheet) for the gamelog, replay, recorded gameplay, etc. | `Doing` | Sep |
| 3.1 Experiment 1: Initial | Run simulations for all 14 agents with the current agents' settings. Try different simulation settings (Round modes: bestof1, bestof2, bestof3; battle time: 15, 30, 45, 60; action interval: 0.1, 0.2, 0.5; agent pos: left, right; skill: same boost, same stone, boost stone, stone boost), but don't change the agents' setting just yet. Let's try, for each setting, we run 50 simulations. Therefore, Goal: Get the initial performance data from the agents, that later can be used as parameters and considerations for balanced agents settings and pacing implementation. Analyses: performance data (actions, win rates, collisions, timing), code analyses: code complexity, time, and memory. <br>*Therefore, we expecting hundred thousands or a million of rounds of gameplay. | `Doing` | Sep |
| 3.2 Experiment 2: Pacing-based Challenges | Let the original agents as baselines, duplicate the settings, and apply the concept of pacing values (0-1; threat and tempo). Use the previously recorded performance data as consideration to implement and map the game pacing. Run simulations and compare with the baselines. Then do similar analysis like in experiment 1. Goal: compare the paced agents with the baselines agents, and find interesting patterns. | `Doing` | Sep |
| 3.3 Experiment 3: Balanced | By this time, we already have the original baselines data, and the paced-agents data. In this experiment, we try to achieve: 1) whether each agent can produce the actual result by applying various pacing values (0-1), and 2) whether using similar pacing values to different agents could produce the similar output of gameplay. Because our goal here is to use the pacing values as a universal and more abstract input for different agent to provide controlled challenges accordingly. Also perform similar analysis. | `Doing` | Sep |
| | | | |
| **4. User study** | Conduct user studies, players vs agents | `Doing` | Sep |
| 4.1 UI buttons | Player against 14 agents using selected game settings, but various pacing values. The goal is to observe the actual player experience and whether refinement on pacing parameters is needed. | `Doing` | Sep |
| 4.2 Live command | Player against 14 agents using selected game settings, but various pacing values. Presumably, players won't have problems in facing low paced agents. But, it will be impossible to face against higher paced agents simply because of the input time limitations. But at least, we will still get some insight about the lower and upper boundaries of pacing settings to provide the correct challenges for the players. | `Doing` | Sep |
| 4.3 AI script | This experiment will take longest time since it involve programming knowledge and self-test by the players. Therefore, this user study will be expanded in our next study, although the insight from this session could also be useful in the current study. <br> <br>Note that in the current study, the AI script submission will be done as follow: <br>1) Player (user) fork our Sumobot project source code including the AI templates from GitHub and then clone it locally; the learning resources are also provided on the GitHub Wiki. <br>2) Player write the AI script or modify from the available templates, test privately on their local machine. <br>3) Player may submit their AI scripts by creating a branch on their fork and make a PR (pull request) to our main project repository. After manual and LLM-based validation, we will merge the PR into our simulation branch. Then we (developer) may perform simulations after all submission have been made. <br><br>In the future, we may make the simulation to be automatically compiled using GitHub actions or other tools. | `Doing` | Sep |
| | | | |
| **5. Write a paper** | | `Todo` | Oct |
| 5.1 Find a journal and submit | Find an SCI journal with IF > 2.0 | `Todo` | Oct |
| | | | |

<details>
<summary> Legacy tasks (Feb-June 2025)</summary>

## Task Done

| Task | Description | Status | Time | 
| --- | --- | --- | --- |
| | | | |
| ~**1. Clean-up MVP**~ | | `Done` | June |
| ~1.1 Check script cleanliness & comment~ |  | `Done` | June |
| ~1.2 Check nomenclature~ |  | `Done` | June |
| ~1.3 Check design pattern~ |  | `Done` | June |
| ~1.4 Check project structure~ |  | `Done` | June |
| ~1.5 Visual features~ |  | `Done` | June |
| | | | |
| ~**2. Log System**~ | | `Todo` | June |
| ~2.1 Log structure: time, tick?~ | ~Match > Run > Rounds~ | `Done` | June | 
| ~2.2 Contents~ | ~Metadata, <br>Initial & final states, <br>Gameplay Info, <br>Players' actions~ | `Done` | June | 
| ~2.3 Replay system~ | ~Replay system,~ <br>~Analytic visualizer~ | `Done` | June | 
| | | | |
| ~**3. Public API** | | `Doing` | June |
| ~3.1 Validator~ | ~Regex, IO~ | `Done` | June | 
| ~3.2 Gameplay Info~ | ~Gameplay/ Log, Robots,~ | `Doing` | June | 
| ~3.3 Player actions (command)~ | ~Accelerate, Turn,~ <br>~Dash, Skill~ | `Done` | June | 
| | | | |
| ~**4. Battle Config**~ | | `Done` | July |
| ~4.1 Player modes~ | ~PVP, PVAI, AIVAI~ | `Done` | July | 
| ~4.2 Control modes~ | ~UI Buttons, Live Command, AI Script~ <br>~(Implement interface for all those three)~ | `Done` | July | 
| ~4.3 Other~ | ~HUD sprite, Skill, Player info~ | `Done` | July | 
| | | | |

--- 

## Timeline for Sumobot Development

Notes: 
* This document focus on the core game development, excluding the AI/ML. 
* This is just a guideline. For more practical, create issues and use git project instead. 
* Possible status of a task: `Todo`, `Doing`, `Done`, `Pending`, `TBD`, `Dropped`. 

| Task | Subtask | Status | 1* | 2 | 3 | 4 | 5 | 6* |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | |
| **1. Requirement & Planning** | ~**1.1 Game Design**~ | `Done` | V | | | | | |
| | ~**1.2 Technical Design**~ | `Done` | V | | | | | |
| | ~a. Architecture~ | `Done` | V | | | | | |
| | b. PCG Modules | `Pending` | X | X | X | X | X | | |
| | c. Network | `Todo` | | X | X | | | |
| | ~**1.3 Timeline**~ | `Done` | V | | | | | |
| | | | | | | | | |
| **2. Core Gameplay Implementation** | **2.1 Basic Mechanics** | `Doing` | X | X | | | | |
| | a. Core Gameplay | `Doing` |  | ~ | | | | | 
| | b. Core Scenes | `Doing` |  | ~ | | | | |  
| | c. Network RnD| `Todo` | | X | X | | | | 
| | **2.2 Setup Project Repo** | `Done` | V | | | | | | 
| | a. Learn basic Git | `Done` | V | | | | | | 
| | b. Clone & Create Local | `Done` | V | | | | | |
| | | | | | | | | |
| **3. UI & Control Interfaces** | **3.1 Basic Control** | `Doing` | X | X | | | | | 
| | a. Core UI Buttons | `Doing` | ~ | ~ | | | | | 
| | b. Gameplay UI Buttons | `Doing` |  | ~ | | | | | 
| | **3.2 Live Code Feature** | `Doing` |  | ~ | X | | | | 
| | a. Live Code UI | `Doing` | | ~ | | | | | 
| | b. Live Code Interface & Integration | `Todo` | | X | X | | | | 
| | **3.2 AI Script Feature** | `Todo` | | X | X | | | |
| | a. Script Editor UI | `Todo` | | X | X | | | | 
| | b. Script Editor Interface & Integration | `TBD`| | | | | | |
| | c. AI Script Template | `TBD` | | | | | | | 
| | d. New Language Interpreter | `TBD` | | | | | | | 
| | **3.3 Analyse Impact to Pacing** | `TBD` | | | | | | |
| | | | | | | | | | 
| **4. PCG Module: <br/> Arena/Environment Generation** | **4.1 Arena Generator Module** | `Todo` | | X | X | X | | | 
| | a. Define Arena Structure Layout | `Todo` | | X | X | X | | | 
| | b. Define Rules and Parameters | `Todo` | | X | X | X | | | 
| | c. Embed with Pacing Concept | `Todo` | | | X | X | | | 
| | d. Main Arena Generation | `Todo` | | | X | X | | | 
| | e. Crowds Generation | `Todo` | | | X | X | | | 
| | f. Analyse Impact to Pacing | `TBD` | | | | | | | 
| | **4.2 Benchmarking** | `TBD` | | | | | | | 
| | a. Implement 2nd method | `TBD` | | | | | | | 
| | b. Implement 3rd method | `TBD` | | | | | | | 
| | c. Compare and Analyse | `TBD` | | | | | | | 
| | | | | | | | | | 
| **5. PCG Module: <br/> Avatar Customisation & Dialog** | **5.1 Avatar Generator Module** | `Todo` | | | X | X | | | 
| | a. Define Avatar & Dialog Structure | `Todo` | | | X | X | | | 
| | b. Define Rules and Parameters | `Todo` | | | X | X | | | 
| | c. Embed with Pacing Concept | `TBD` | | | | | | | 
| | d. Avatar Generation | `TBD` | | | | | | | 
| | e. Dialog Generation | `TBD` | | | | | | | 
| | f. Analyse Item's Impact to Pacing | `TBD` | | | | | | |
| | **5.2 Benchmarking** | `TBD` | | | | | | | 
| | a. Implement 2nd method | `TBD` | | | | | | |
| | b. Implement 3rd method | `TBD` | | | | | | | 
| | c. Compare and Analyse | `TBD` | | | | | | |
| | | | | | | | | |
| **6. PCG Module: <br/> Visual Effects (FX)** | **6.1 Dynamic Visual Effect** | `Todo` | | | X | X | | | 
| | a. Define Damage and Smoke FX Structure | `Todo` | | | X | X | | | 
| | b. Define Rules and Parameters | `Todo` | | | X | X | | | 
| | c. Embed with Pacing Concept | `TBD` | | | | | | | 
| | d. Damage FX Generation | `TBD` | | | | | | | 
| | e. Smoke FX Generation | `TBD` | | | | | | | 
| | f. Analyse Item's Impact to Pacing | `TBD` | | | | | | | 
| | **6.2 Benchmarking** | `TBD` | | | | | | | 
| | a. Implement 2nd method | `TBD` | | | | | | | 
| | b. Implement 3rd method | `TBD` | | | | | | | 
| | c. Compare and Analyse | `TBD` | | | | | | | 
| | | | | | | | | | 
| **7. PCG Module: <br/> Inventory, Item Fusion, Market** | **7.1 Inventory System & Item** | `Todo` | | | | X | X | | 
| | a. Define Inventory & Item Structure | `Todo` | | | | | X | X | 
| | b. Implementation | `Todo` | | | | | X | X | 
| | **7.2 Item Fusion** | `TBD` | | | | | | | | 
| | a. Define Rules and Parameters | `TBD` | | | | | |
| | b. Embed with Pacing Concept | `TBD` | | | | | | |
| | **7.3 Market** | `TBD` | | | | | | | 
| | a. Define Market Structure | `TBD` | | | | | | | 
| | b. Economy Design | `TBD` | | | | | | | 
| | **7.4 Analyse Impact** | `TBD` | | | | | | | 
| | a. Stats to Gameplay/ Pacing | `TBD` | | | | | | |
| | b. Visuals to Gameplay/ Pacing | `TBD` | | | | | | 
| | **7.5 Benchmarking** | `TBD` | | | | | | | 
| | a. Implement 2nd method | `TBD` | | | | | | | 
| | b. Implement 3rd method | `TBD` | | | | | | | 
| | c. Compare and Analyse | `TBD` | | | | | | | 
| | | | | | | | | 
| **8. Networking Module** | **8.1 Basic Networking** | `Todo` | | | X | X | X | | 
| | a. Learn Basic Networking | `Todo` | | | X | X | X | | 
| | b. Define Data Structure | `Todo` | | | X | X | X | | 
| | **8.2 Implement Service Prototype (PvP, PvAI, AIvAI)** | `TBD` | | | | | | 
| | a. Communication Method, Lobby System, States Sync | `TBD` | | | | | | | 
| | b. Local Alternative? | `TBD` | | | | | | | 
| | c. Test | `TBD` | | | | | | | 
| | | | | | | | | | 
| **9. Testing** | **9.1 Alpha Testing** | `Todo` | | | | X | X | X | 
| | a. Integration Testing | `Todo` | | | | X | X | X | 
| | b. Bug Fixing | `Todo` | | | | | | X |
| | **9.2 Beta Testing** | `Todo` | | | | | X | X |
| | a. Public Testing | `Todo` | | | | | | X |
| | b. Final System Testing | `Todo` | | | | | | X |
| **10. Final Polish & Deployment** | **10.1 Optimization** | `Todo` | | | | | X | X |
| | | | | | | | | |
| **11. Documentation** | **11.1 Update Documentation** | `Todo` | X | X | X | X | X | X |
| | **11.2 Update Learning Resource** | `Todo` | | | | | X | X |
| | | | | | | | | 
| **12. Pitching**| **12.1 Pitch!** | `TBD` | | | | | | 
| | a. List Potential Funder (Investor/ Publisher/ Grant) | `TBD` | | | | | | 
| | b. Make Appointment | `TBD` | | | | | | 
| | c. Pitch! | `TBD` | | | | | | | 

---

## Research Roadmap 

Sumobot research more detailed document is [here](https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Sumobot.pdf).  
Sumobot brief slide is [here](https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Research%20Ideas.pdf).

Notes: 
* This research roadmap is highly subject to change. 
* This document focus on the core game development, excluding the AI/ML. 
* This is just a guideline. For more practical, create issues and use git project instead. 
* Possible status of a task: `Todo`, `Doing`, `Done`, `Pending`, `TBD`, `Dropped`. 

### Research 1: Improving Dynamic Pacing-based Challenge in Sumobot
| Task | Subtask | Status | 1* | 2 | 3 | 4 | 5 | 6* |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | |
| **1. Requirement & Planning** | **1.1 Research Planning** | `Doing` | ~ | ~ | | | | |
| | **1.2 Literature Review** | `Doing` | ~ | ~ | ~ | ~ | | |
| | a. Dynamic Difficulty | `Todo` |  | X | | | | |
| | b. Game Pacing | `Todo` | | | | X | | |
| | c. Other | `Todo` | | | | X | | |
| **2. Ideas Brainstorming**| **2.1 Ideas** | `Todo` |  | X | X | | | |
| | **2.2 System Design: <br> Parameters-Process-Outputs** | `Todo` | | X | X | | | |
| **3. Prototyping**| **3.1 Initial Prototype** | `Todo` |  | X | X | | | |
| | **3.2 Integrate to core**| `Todo` | | X | X | | | |
| | **3.3 Get Preliminary Data**| `Todo` | | X | X | | | |
| **4. Experiment**| **4.1 Initial Experiments** | `Todo` |  | | X | X | | |
| | **4.2 Various Experiments**| `Todo` | | | X | X | X | X |
| | **4.3 Iterative Refinements**| `Todo` | | | X | X | X | X |
| | **4.4 Compare with other methods**| `Todo` | | | X | X | X | X |
| **5. Analysis:** | **5.1 Gameplay Data** | `Todo` | | | X | X | X | |
| | **5.2 User Feedback** | `Todo` | | | X | X | X | |
| | **5.3 Pacing vs Traditional Challenge** | `Todo` | | | X | X | X | |
| | **5.4 Refinement** | `Todo` | | | X | X | X | |
| **6. Paper Writing:** | **6.1 Intro** | `Todo` | | | | | X | X |
| | **6.2 Literature Review <br> & Related Work** | `Todo` | | | | | X | X |
| | **6.3 Method** | `Todo` | | | | | X | X |
| | **6.4 Experiments** | `Todo` | | | | | X | X | 
| | **6.5 Analysis** | `Todo` | | | | | X | X | 
| | **6.6 Conclusion** | `Todo` | | | | | X | X | 

### Research 2: PCG Experimentation to Enhance Replayability
| Task | Subtask | Status | 1* | 2 | 3 | 4 | 5 | 6* |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | |
| **1. Requirement & Planning** | **1.1 Research Planning** | `Doing` | ~ | ~ | | | | |
| | **1.2 Literature Review** <br> choose one | `Doing` | ~ | ~ | ~ | ~ | | |
| | a. PCG for avatars | `Todo` |  | X | | | | |
| | b. PCG for environments/ fx | `Todo` |  | X | | | | |
| | c. Inventory hybridization/ fusion* | `Todo` |  | X | | | | |
| **2. Ideas Brainstorming**| **2.1 Ideas** | `Todo` |  | X | X | | | |
| | **2.2 System Design: <br> Parameters-Process-Outputs** <br> (avatar skins, dialog, arena layouts, FX) | `Todo` | | X | X | | | |
| **3. Prototyping**| **3.1 Initial Prototype** | `Todo` |  | X | X | | | |
| | **3.2 Integrate to core** <br> PCG & Fusion | `Todo` | | X | X | | | |
| | **3.3 Get Preliminary Data**| `Todo` | | X | X | | | |
| **4. Experiment**| **4.1 Initial Experiments** | `Todo` |  | | X | X | | |
| | **4.2 Various Experiments**| `Todo` | | | X | X | X | X |
| | **4.3 Iterative Refinements**| `Todo` | | | X | X | X | X |
| | **4.4 Compare with other methods**| `Todo` | | | X | X | X | X |
| **5. Analysis:** | **5.1 Gameplay Data** | `Todo` | | | X | X | X | |
| | **5.2 User Feedback** | `Todo` | | | X | X | X | |
| | **5.3 Pacing Changes & Replayability** | `Todo` | | | X | X | X | |
| | **5.4 Refinement** | `Todo` | | | X | X | X | |
| **6. Paper Writing:** | **6.1 Intro** | `Todo` | | | | | X | X |
| | **6.2 Literature Review <br> & Related Work** | `Todo` | | | | | X | X |
| | **6.3 Method** | `Todo` | | | | | X | X |
| | **6.4 Experiments** | `Todo` | | | | | X | X | 
| | **6.5 Analysis** | `Todo` | | | | | X | X | 
| | **6.6 Conclusion** | `Todo` | | | | | X | X | 

### Research 3: Strategy Modelling in Sumobot
* **Months 1-4:**
  * Literature Review & Methodology: Review research on strategy modeling, action trees, and real-time pacing analysis.
  * Define Data Collection Protocols: Set up robust logging of in-game actions and pacing metrics.
  * Data Collection: Record extensive gameplay data across different modes and control schemes.
  * Initial Analysis: Start analyzing the relationship between individual actions and pacing changes.
* **Months 4-6:**
  * Model Development: Use pattern recognition and machine learning techniques to derive action trees and identify branching points (using the 0.25 threshold as a hypothesis to test).
  * Visualization Tools: Develop graphs and visualization tools to represent the evolving strategy.
* **Months 7-9:**
  * Validation & Refinement: Validate the strategy models through simulation and predictive testing.
  * Manuscript Preparation: Finalize analysis, document results, and draft the paper for submission. 

</details>