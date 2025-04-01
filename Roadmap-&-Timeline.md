## Timeline for Sumobot Development

Notes: 
* This document focus on core game development, excluding the AI/ML and PCG modules development. 
* Possible status of a task: `Todo`, `Doing`, `Done`, `Pending`, `TBD`, `Dropped`. 
* This is just a guideline. For more practical, create issues and use git project instead. 

| Task | Subtask | Status | 1* | 2 | 3 | 4 | 5 | 6* | 7 | 8 | 9 | 10 | 11 | 12 | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | | | | | | |
| **1. Requirement & Planning** | **1.1 Game Design** | `Doing` | X | | | | | | | | | | | |
| | **1.2 Technical Design** | `Doing` | X | | | | | | | | | | | |
| | a. Architecture | `Doing` | X | | | | | | | | | | | |
| | b. PCG Modules | `Doing` | X | X | | | | | | | | | | |
| | c. Network | `Todo` | | X | X | | | | | | | | | |
| | **1.3 Timeline** | `Doing` | X | X | | | | | | | | | | |
| | | | | | | | | | | | | | | |
| **2. Core Gameplay Implementation** | **2.1 Basic Mechanics** | `Doing` | X | X | | | | | | | | | | |
| | a. Core Gameplay | `Todo` | X | X | | | | | | | | | | |
| | b. Core Scenes | `Todo` | X | X | | | | | | | | | | |
| | c. Network RnD| `Todo` | | X | X | | | | | | | | | |
| | **2.2 Setup Project Repo** | `Doing` | X | | | | | | | | | | | |
| | a. Learn basic Git | `Doing` | X | | | | | | | | | | | |
| | b. Clone & Create Local | `Doing` | X | | | | | | | | | | | |
| | | | | | | | | | | | | | | |
| **3. UI & Control Interfaces** | **3.1 Basic Control** | `Doing` | X | X | | | | | | | | | | |
| | a. Core UI Buttons | `Doing` | X | X | | | | | | | | | | |
| | b. Gameplay UI Buttons | `Doing` | X | X | | | | | | | | | | |
| | **3.2 Live Code Feature** | `Doing` | X | X | X | | | | | | | | | |
| | a. Live Code UI | `Todo` | | X | | | | | | | | | | |
| | b. Live Code Interface & Integration | `Todo` | | X | X | | | | | | | | | |
| | **3.2 AI Script Feature** | `Todo` | | X | X | | | | | | | | | |
| | a. Script Editor UI | `Todo` | | X | X | | | | | | | | | |
| | b. Script Editor Interface & Integration | `TBD`| | | | | | | | | | | | |
| | c. AI Script Template | `TBD` | | | | | | | | | | | | |
| | d. New Language Interpreter | `TBD` | | | | | | | | | | | | |
| | **3.3 Analyse Impact to Pacing** | `TBD` | | | | | | | | | | | | |
| | | | | | | | | | | | | | | |
| **4. PCG Module: <br/> Arena/Environment Generation** | **4.1 Arena Generator Module** | `Todo` | | X | X | X | | | | | | | | |
| | a. Define Arena Structure Layout | `Todo` | | X | X | X | | | | | | | | |
| | b. Define Rules and Parameters | `Todo` | | X | X | X | | | | | | | | |
| | c. Embed with Pacing Concept | `Todo` | | | X | X | | | | | | | | |
| | d. Main Arena Generation | `Todo` | | | X | X | | | | | | | | |
| | e. Crowds Generation | `Todo` | | | X | X | | | | | | | | |
| | f. Analyse Impact to Pacing | `TBD` | | | | | | | | | | | | |
| | **4.2 Benchmarking** | `TBD` | | | | | | | | | | | | |
| | a. Implement 2nd method | `TBD` | | | | | | | | | | | | |
| | b. Implement 3rd method | `TBD` | | | | | | | | | | | | |
| | c. Compare and Analyse | `TBD` | | | | | | | | | | | | |
| | | | | | | | | | | | | | | |
| **5. PCG Module: <br/> Avatar Customisation & Dialog** | **5.1 Avatar Generator Module** | `Todo` | | | X | X | | | | | | | | |
| | a. Define Avatar & Dialog Structure | `Todo` | | | X | X | | | | | | | | |
| | b. Define Rules and Parameters | `Todo` | | | X | X | | | | | | | | |
| | c. Embed with Pacing Concept | `TBD` | | | | | | | | | | | | |
| | d. Avatar Generation | `TBD` | | | | | | | | | | | | |
| | e. Dialog Generation | `TBD` | | | | | | | | | | | | |
| | f. Analyse Item's Impact to Pacing | `TBD` | | | | | | | | | | | | |
| | **5.2 Benchmarking** | `TBD` | | | | | | | | | | | | |
| | a. Implement 2nd method | `TBD` | | | | | | | | | | | | |
| | b. Implement 3rd method | `TBD` | | | | | | | | | | | | |
| | c. Compare and Analyse | `TBD` | | | | | | | | | | | | |
| | | | | | | | | | | | | | | |
| **6. PCG Module: <br/> Visual Effects (FX)** | **6.1 Dynamic Visual Effect** | `Todo` | | | X | X | | | | | | | | |
| | a. Define Damage and Smoke FX Structure | `Todo` | | | X | X | | | | | | | | |
| | b. Define Rules and Parameters | `Todo` | | | X | X | | | | | | | | |
| | c. Embed with Pacing Concept | `TBD` | | | | | | | | | | | | |
| | d. Damage FX Generation | `TBD` | | | | | | | | | | | | |
| | e. Smoke FX Generation | `TBD` | | | | | | | | | | | | |
| | f. Analyse Item's Impact to Pacing | `TBD` | | | | | | | | | | | | |
| | **6.2 Benchmarking** | `TBD` | | | | | | | | | | | | |
| | a. Implement 2nd method | `TBD` | | | | | | | | | | | | |
| | b. Implement 3rd method | `TBD` | | | | | | | | | | | | |
| | c. Compare and Analyse | `TBD` | | | | | | | | | | | | |
| | | | | | | | | | | | | | | | 
| **7. PCG Module: <br/> Inventory, Item Fusion, Market** | **7.1 Inventory System & Item** | `Todo` | | | | X | X | | | | | | | |
| | a. Define Inventory & Item Structure | `Todo` | | | | | X | X | | | | | | |
| | b. Implementation | `Todo` | | | | | X | X | | | | | | |
| | **7.2 Item Fusion** | `TBD` | | | | | | | | | | | | |
| | a. Define Rules and Parameters | `TBD` | | | | | | | | | | | | |
| | b. Embed with Pacing Concept | `TBD` | | | | | | | | | | | | |
| | **7.3 Market** | `TBD` | | | | | | | | | | | | |
| | a. Define Market Structure | `TBD` | | | | | | | | | | | | |
| | b. Economy Design | `TBD` | | | | | | | | | | | | |
| | **7.4 Analyse Impact** | `TBD` | | | | | | | | | | | | |
| | a. Stats to Gameplay/ Pacing | `TBD` | | | | | | | | | | | | |
| | b. Visuals to Gameplay/ Pacing | `TBD` | | | | | | | | | | | | |
| | **7.5 Benchmarking** | `TBD` | | | | | | | | | | | | |
| | a. Implement 2nd method | `TBD` | | | | | | | | | | | | |
| | b. Implement 3rd method | `TBD` | | | | | | | | | | | | |
| | c. Compare and Analyse | `TBD` | | | | | | | | | | | | |
| | | | | | | | | | | | | | | | 
| **8. Networking Module** | **8.1 Basic Networking** | `Todo` | | | X | X | X | | | | | | | |
| | a. Learn Basic Networking | `Todo` | | | X | X | X | | | | | | | |
| | b. Define Data Structure | `Todo` | | | X | X | X | | | | | | | |
| | **8.2 Implement Service Prototype (PvP, PvAI, AIvAI)** | `TBD` | | | | | | | | | | | | |
| | a. Communication Method, Lobby System, States Sync | `TBD` | | | | | | | | | | | | |
| | b. Local Alternative? | `TBD` | | | | | | | | | | | | |
| | c. Test | `TBD` | | | | | | | | | | | | |
| | | | | | | | | | | | | | | |
| **9. Testing** | **9.1 Alpha Testing** | `Todo` | | | | X | X | X | | | | | | |
| | a. Integration Testing | `Todo` | | | | X | X | X | | | | | | |
| | b. Bug Fixing | `Todo` | | | | | | X | X | | | | | |
| | **9.2 Beta Testing** | `Todo` | | | | | X | X | | | | | | |
| | a. Public Testing | `Todo` | | | | | | X | | | | | | |
| | b. Final System Testing | `Todo` | | | | | | X | X | | | | | |
| **10. Final Polish & Deployment** | **10.1 Optimization** | `Todo` | | | | | X | X | X  | | | | | |
| | | | | | | | | | | | | | | |
| **11. Documentation** | **11.1 Update Documentation** | `Todo` | X | X | X | X | X | X | | | | | | |
| | **11.2 Update Learning Resource** | `Todo` | | | | | X | X | | | | | | |
| | | | | | | | | | | | | | | |
| **12. Pitching**| **12.1 Pitch!** | `TBD` | | | | | | | | | | | | |
| | a. List Potential Funder (Investor/ Publisher/ Grant) | `TBD` | | | | | | | | | | | | |
| | b. Make Appointment | `TBD` | | | | | | | | | | | | |
| | c. Pitch! | `TBD` | | | | | | | | | | | | |

---

## Research Roadmap 

Sumobot research more detailed document is [here](https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Sumobot.pdf).  
Sumobot brief slide is [here](https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Research%20Ideas.pdf).

*Notes: This research roadmap is highly subject to change. 

### Research 1: Improving Dynamic Pacing-based Challenge in Sumobot
* **Months 1-4:***
  * Literature Review & Conceptual Framework: Deep dive into dynamic difficulty and pacing models.
  * Define Metrics: Operationalize “threat” and “tempo” with clear definitions and baseline metrics.
  * Initial Prototype: Develop basic AI modules in Unity that adjust pacing based on these metrics.
  * Core Gameplay Integration: Implement various game modes (PvP, PvAI, AIvAI) with dynamic pacing features.
  * Preliminary Playtesting: Run initial tests with small user groups and log pacing data.
* **Months 5-7:**
  * Iterative Refinement: Adjust AI algorithms based on playtest feedback; refine pacing metrics.
  * Controlled Experiments: Design experiments to compare traditional static challenges versus dynamic pacing.
* **Months 7-9:**
  * Data Analysis & Validation: Analyze user feedback and gameplay data statistically.
  * Manuscript Preparation: Write, peer-review, and prepare the paper for submission.

### Research 2: PCG Experimentation to Enhance Replayability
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