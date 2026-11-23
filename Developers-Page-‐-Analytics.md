> [!NOTE]
> This page is dedicated to developers who want to analyze Sumobot match data, for example to evaluate AI scripts, compare bots, or study game pacing.

# 1. Overview

Sumobot records every simulated match as JSON logs. To turn those logs into numbers and charts, we maintain a separate Python toolkit:

> [!IMPORTANT]
> **Repository: [ardiawanbagusharisa/sumobot-analytic](https://github.com/ardiawanbagusharisa/sumobot-analytic)**
>
> The analytics code lives in its own repository, not in this Unity project. Clone it next to your Sumobot project and follow its [README](https://github.com/ardiawanbagusharisa/sumobot-analytic#readme) for the full, up-to-date instructions.

**sumobot-analytic** processes Sumobot simulation logs, generates statistical summaries, and visualizes them through Jupyter notebooks and an optional interactive Streamlit dashboard. It answers questions like:

- **Win rates**: which bot wins, and under which configuration (Timer, Action Interval, Round, Skill)?
- **Action patterns**: how often does each bot use each action?
- **Collision dynamics**: how often does a bot hit, get struck, or tie?
- **Temporal analysis**: how do action and collision intensity change over a match?
- **Arena heatmaps**: where does each bot move in the arena during early, mid, and late game?
- **Correlation analysis**: how do actions, collisions, and win rates relate to each other?

## 1.1 Where it fits

```mermaid
flowchart LR
    A[Sumobot Unity project<br/>BattleSimulator] -->|game_*.json logs| B[sumobot-analytic<br/>compile/]
    H[Hugging Face dataset<br/>sumobot-simulation-data] -->|pre-converted Parquet| P
    B -->|Parquet / CSV| P[Converted data]
    P --> C[Batched summaries<br/>summary_*.csv]
    P --> F[Arena heatmaps]
    C --> D[Jupyter notebooks<br/>analysis*.ipynb]
    C --> E[Streamlit dashboard<br/>streamlit_plot.py]
```

1. **Get match data**, in one of two ways:
   - **Simulate** your own bot matches in the Sumobot Unity project, then **convert** the raw logs to Parquet/CSV with sumobot-analytic, or
   - **Download** the existing reference simulation from Hugging Face. It is already converted to Parquet ([section 4.1b](#41b-alternative-use-existing-simulation-data-from-hugging-face)).
2. **Summarize** the converted data into summary tables and heatmaps.
3. **Analyze** the summaries in the notebooks or the dashboard.

> [!TIP]
> You don't need to run your own simulation to start analyzing. If you just want to explore the data, or compare against the reference bots, use the Hugging Face dataset and skip [section 2](#2-generating-simulation-logs-sumobot-side) and [section 4.1](#41-convert-logs-to-parquet--csv).

# 2. Generating Simulation Logs (Sumobot side)

The analytics toolkit consumes logs written by the **`BattleSimulator`** component (`Assets/Scripts/Helper/BattleSimulator.cs`). In **Advanced** mode, it runs every selected bot matchup across every configuration combination and writes one JSON file per game.

Logs are saved under Unity's `Application.persistentDataPath`, in `Logs/Batch/<batch_id>/`:

| OS | Default location |
| --- | --- |
| macOS | `~/Library/Application Support/DefaultCompany/Sumobot/Logs/Batch/` |
| Windows | `C:\Users\<user>\AppData\LocalLow\DefaultCompany\Sumobot\Logs\Batch\` |
| Linux | `~/.config/unity3d/DefaultCompany/Sumobot/Logs/Batch/` |

Each batch folder is organized by matchup and configuration:

```
<batch_id>/                                   e.g. 20251231_170916_batch
└── BotA_vs_BotB/
    └── Timer60_ActInterval0.1_Round1_SkillNone_SkillNone/
        ├── game_0.json
        ├── game_1.json
        └── ...
```

This batch folder is what you point the analytics toolkit at (`SIMULATION_DIR`).

> [!NOTE]
> Skip this section if you use the Hugging Face dataset instead ([section 4.1b](#41b-alternative-use-existing-simulation-data-from-hugging-face)).

# 3. Setting Up sumobot-analytic

## 3.1 Prerequisites
- Python 3.8 or higher
- Jupyter Notebook / JupyterLab, or VS Code with the Jupyter extension

## 3.2 Install

```bash
git clone https://github.com/ardiawanbagusharisa/sumobot-analytic.git
cd sumobot-analytic

# Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Register the environment as a Jupyter kernel
pip install ipykernel
python -m ipykernel install --user --name=sumobot-env --display-name "Python (sumobot-env)"
```

Then select the **Python (sumobot-env)** kernel when you open a notebook.

`requirements.txt` includes `huggingface_hub`, which you need to download the existing simulation data from Hugging Face ([section 4.1b](#41b-alternative-use-existing-simulation-data-from-hugging-face)).

## 3.3 Configure paths

Copy `.env.example` to `.env` in the project root and set `SIMULATION_DIR` to your batch folder from [section 2](#2-generating-simulation-logs-sumobot-side):

```env
# Required: path to the Unity batch simulation logs
SIMULATION_DIR=/path/to/Sumobot/Logs/Batch/20251231_170916_batch

# Output directories (relative or absolute)
CONVERT_TARGET_DIR=converted
BATCH_CHECKPOINT_DIR=batched
SUMMARIZED_TARGET_DIR=result
ARENA_HEATMAP_TARGET_DIR=result/arena_heatmaps
```

If you only use the Hugging Face dataset, you don't need `SIMULATION_DIR`. The download step returns the converted data path for you.

Arena geometry and per-bot plot markers and line styles are set in `config.json`. Add an entry for your bot there if you want it to have its own marker in the plots.

# 4. Analysis Workflow

The main entry point is **`analysis.ipynb`**. Run its cells from top to bottom. The steps below summarize what each section does.

## 4.1 Convert logs to Parquet / CSV

```python
from compile.log_to_parquet import convert_all_configs   # recommended
# from compile.log_to_csv import convert_all_configs     # CSV alternative
convert_all_configs(simulation_root, converted_dir)
```

We recommend Parquet because it is faster to process and produces smaller files.

## 4.1b Alternative: use existing simulation data from Hugging Face

If you don't have your own match logs, or you want to analyze the reference simulation, download the pre-converted dataset **[`ardiawanbagus/sumobot-simulation-data`](https://huggingface.co/datasets/ardiawanbagus/sumobot-simulation-data)** instead. It contains matches between 13 agents, stored as Parquet in the same folder layout that [section 4.1](#41-convert-logs-to-parquet--csv) produces. **Skip the conversion step** and continue from [section 4.2](#42-generate-summaries), using the returned path as `converted_dir`.

```python
from compile.hf_dataset import pull_simulation_dataset

# Full dataset (13 agents, ~20GB)
converted_dir = pull_simulation_dataset()

# Or download only what you need
converted_dir = pull_simulation_dataset(
    bots=["Bot_NN", "Bot_MCTS"],          # matchups where these bots play (left or right)
    # matchups=["Bot_NN_vs_Bot_MCTS"],    # exact matchup folders
    timers=[60],                          # only Timer_60 configs
)
```

You can also run it from the command line:

```bash
python3 -m compile.hf_dataset                                    # full dataset
python3 -m compile.hf_dataset --bots Bot_NN Bot_MCTS --timers 60
python3 -m compile.hf_dataset --matchups Bot_NN_vs_Bot_MCTS
```

| Option (Python / CLI) | Description |
| --- | --- |
| `bots` / `--bots` | Download every matchup where any of these bots plays, on the left or right side |
| `matchups` / `--matchups` | Download exact matchup folders, e.g. `Bot_NN_vs_Bot_MCTS` |
| `timers` / `--timers` | Only download configurations with these match timers, e.g. `30 60` |
| `output_dir` / `--output-dir` | Download location. Default: `.analytic-cache/converted/hf` |

Notes:
- By default, files go to `.analytic-cache/converted/hf/simulated-13agents`. Git ignores this folder.
- Re-running only downloads missing files, so you can safely call it again or widen the filters later.
- `bots` and `matchups` are combined (union), and `timers` narrows both.
- The dataset is public, so you don't need to log in. When you pull the full dataset, you can optionally set `HF_TOKEN` (or run `huggingface-cli login`) to get higher rate limits.

> [!TIP]
> To compare your own bot against the reference agents, simulate only your bot's matchups (section 2 and 4.1), download the reference matchups you need from Hugging Face, and put both under the same `converted_dir` before you run [section 4.2](#42-generate-summaries).

## 4.2 Generate summaries

```python
from compile.generator import batch_process_csvs, generate, generate_timebins_from_batches

batch_process_csvs(
    converted_dir,
    batch_size=2,
    time_bin_size=5,          # seconds per time bin
    checkpoint_dir="batched",
    compute_timebins=True,
    input_format="auto"       # "auto" (prefers parquet), "parquet", or "csv"
)

generate("batched", "result")
generate_timebins_from_batches("batched", "result")
```

The toolkit processes matches in batches and saves checkpoints, so large simulation runs fit in memory. Outputs:

| File | Content |
| --- | --- |
| `summary_bot.csv` | Per-bot aggregated statistics (win rate, actions, collisions, duration, rank) |
| `summary_matchup.csv` | Per-matchup, per-configuration results for left and right bots |
| `summary_action_timebins.csv` | Action counts per time bin |
| `summary_collision_timebins.csv` | Hit / Struck / Tie events per time bin |
| `summary_pacing_factors.csv` | Pacing factors summary (when pacing is computed) |
| `summary_pacing_per_bot.csv` | Per-bot, per-time-bin pacing statistics, used for setting pacing constraints |

To compute or recompute pacing factors on their own (for example for a single bot, or with a different time bin size), use `compile.generator.batch_process_pacing`.

## 4.3 Generate arena heatmaps

```python
from compile.arena_generator import create_phased_heatmaps_all_bots

create_phased_heatmaps_all_bots(
    converted_dir,
    output_dir="result/arena_heatmaps",
    actor_position="both",
    use_time_windows=True,
    skip_initial=2.5
)
```

This produces movement heatmaps for each game phase: early (2.5–15s), mid (15–30s, 30–45s), and late (45–60s).

## 4.4 Plot and interpret

The plotting modules come in two groups:

- **Overall analysis** (`plotting/overall_analyzer.py`): win rate matrix, action and collision radar charts, win rates grouped by configuration, action distribution, action/collision intensity over time, and Pearson correlations.
- **Individual bot analysis** (`plotting/individual_analyzer.py`): per-bot correlations, configuration impact, arena heatmaps, and position/distance distributions.

```python
from plotting.overall_analyzer import plot_winrate_matrix
fig = plot_winrate_matrix(df, width=10, height=6)
```

Things to look for:
1. **Win rate patterns**: which configurations favor which bots?
2. **Action effectiveness**: do more actions correlate with higher win rates?
3. **Temporal dynamics**: how do bots behave in early vs late game?
4. **Spatial patterns**: do winning bots control specific arena zones?
5. **Collision analysis**: does aggressive collision behavior pay off?

## 4.5 Other notebooks

The repository also contains notebooks for specific studies. They use the same `compile/` and `plotting/` modules:

| Notebook | Purpose |
| --- | --- |
| `analysis.ipynb` | General analysis, **start here** |
| `analysis.simulation.ipynb` | Analysis of a simulation batch |
| `analysis.competition.ipynb` | Analysis of AI competition results |
| `analysi.pacing.ipynb` | Pacing analysis, including filtered vs unfiltered pacing comparisons |
| `analysis.nn.ipynb`, `analysis.mlp-llm-slm.ipynb` | Analysis of specific bot families (NN, MLP / LLM / SLM) |

# 5. Interactive Dashboard (optional)

After you finish the compile steps in [section 4](#4-analysis-workflow), you can explore the results in a browser:

```bash
streamlit run streamlit_plot.py
```

The dashboard opens at `http://localhost:8501`. It shows the notebook plots in interactive form, with sidebar controls for plot size, summary tables, filtering by configuration, a modal view of full matchup data, and arena heatmaps.

# 6. Repository Structure

```
sumobot-analytic/
├── analysis.ipynb              # Main analysis notebook (START HERE)
├── analysis.*.ipynb            # Study-specific notebooks
├── streamlit_plot.py           # Interactive dashboard (optional)
├── config.json                 # Arena geometry, bot markers, plot styles
├── .env.example                # Template for path configuration
├── requirements.txt
├── compile/                    # Data processing
│   ├── log_to_parquet.py       # Logs -> Parquet (recommended)
│   ├── log_to_csv.py           # Logs -> CSV
│   ├── hf_dataset.py           # Download pre-converted simulation data from Hugging Face
│   ├── generator.py            # Summary statistics, time bins, pacing
│   └── arena_generator.py      # Arena heatmaps
├── plotting/                   # Visualization
│   ├── overall_analyzer.py     # Cross-bot plots
│   ├── individual_analyzer.py  # Per-bot plots
│   └── ...
├── .analytic-cache/            # (auto-created) Hugging Face downloads
├── converted/                  # (auto-created) Parquet/CSV
├── batched/                    # (auto-created) batch checkpoints
└── result/                     # (auto-created) summaries & heatmaps
```
