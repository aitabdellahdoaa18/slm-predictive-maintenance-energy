# SLM Predictive Maintenance Energy Profiling (Groupe D)

Comparative evaluation of Small Language Models (**Qwen2.5-1.5B-Instruct** and **Qwen2.5-3B-Instruct**, quantized in GGUF) running on **CPU-only** infrastructure for industrial predictive maintenance.

## Objective
Measure and compare:
- **Energy consumption** (Joules / kWh via `CodeCarbon`) and estimated $\text{gCO}_2\text{eq}$
- **Latency & TTFT** (Time To First Token)
- **Output reliability** (JSON schema validity) and **decision accuracy**

## Experimental Setup
- **Runtime:** Google Colab (CPU, `llama-cpp-python`)
- **Models:** `Qwen2.5-1.5B-Instruct` (`Q4_K_M`) vs. `Qwen2.5-3B-Instruct` (`Q4_K_M`)
- **Dataset / Cases:** 30 maintenance cases (15 alarm classification cases + 15 AI4I 2020 fault diagnostic cases: `TWF`, `HDF`, `PWF`, `OSF`, `RNF`)
- **Prompting Configurations:**
  - `axe2_concis`: low temperature (`0.0`), compact token limit (`80`)
  - `axe2_libre`: higher temperature (`0.7`), higher token limit (`220`)

## Repository Structure
- `*.ipynb`: Google Colab notebooks for execution and metric analysis
- `results/*.csv`: Logged inference metrics (`energy_j`, `ttft_ms`, `latency_s`, `json_valid`, `decision`, `expected`, `correct`)
