## Timeline for Sumobot Development

Notes: 
* This document focus on the core game development, excluding the AI/ML. 
* This is just a guideline. For more practical, create issues and use git project instead. 
* Possible status of a task: `Todo`, `Doing`, `Done`, `Pending`, `TBD`, `Dropped`. 

| Task | Subtask | Status | 1* | 2 | 3 | 4 | 5 | 6* |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | |
| **1. Requirement & Planning** | **1.1 Game Design** | `Done` | V | | | | | |
| | **1.2 Technical Design** | `Done` | V | | | | | |
| | a. Architecture | `Done` | V | | | | | |
| | b. PCG Modules | `Doing` | X | X | | | | | |
| | c. Network | `Todo` | | X | X | | | |
| | **1.3 Timeline** | `Done` | V | | | | | |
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
| | **2.2 Parameters Process Outputs**| `Todo` | | X | X | | | |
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
| | **1.2 Literature Review** | `Doing` | ~ | ~ | ~ | ~ | | |
| | a. Dynamic Difficulty | `Todo` |  | X | | | | |
| | b. Game Pacing | `Todo` | | | | X | | |
| | c. Other | `Todo` | | | | X | | |
| **2. Ideas Brainstorming**| **2.1 Ideas** | `Todo` |  | X | X | | | |
| | **2.2 Parameters Process Outputs**| `Todo` | | X | X | | | |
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

* **Months 1-6:**
  * Literature Review & Design: Investigate PCG techniques for avatars, environments, FX, and inventory fusion.
  * System Design: Draft the architecture for procedural modules and player-driven item hybridization.
  * Development Phase I: Implement initial procedural modules in Unity (avatar skins, dialog, arena layouts, FX).
  * Prototype Item Fusion: Develop a basic system for mixing inventory items that affect gameplay pacing.
  * Integration & Playtesting: Integrate the PCG modules into Sumobot; conduct user studies to measure replayability and pacing changes.
  * Iterative Tuning: Adjust systems based on user data and qualitative feedback.
* **Months 7-9:**
  * Final Data Analysis: Compare replayability metrics (e.g., session lengths, repeat play rates) with and without PCG interventions.
  * Paper Drafting: Compile findings, draft the manuscript, and prepare for journal submission.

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