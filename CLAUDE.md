# CLAUDE.md

Guidance for Claude Code (claude.ai/code) when working in this repository.

## What this is

Code of *Code-as-Symbolic-Planner: Foundation Model-Based Robot Planning via Symbolic Code Generation*
(IROS 2025, arXiv 2503.01700). One LLM plays three agents that write and refine a Python program whose output is the
robot plan. The repository holds the discrete task-planning benchmarks; the motion-planning tasks, the PyBullet and
real-robot experiments and the baseline runners are not included.

## Run

```bash
pip install -r requirements.txt
python Code-as-Symbolic-Planner.py     # needs an OpenAI key in generation_models.py (openai_api_key)
```

`Test-Baseline-Methods.py` stops at its imports: the `benchmark/run_*_baseline_methods.py` files are missing.
The benchmarks execute code written by the LLM on this machine: run them in a container.

## Architecture

- `Code-as-Symbolic-Planner.py`: calls the `run_*` functions with dataset, output folder, model and maximum rounds.
- `benchmark/run_<Task>_RoboSteer_test.py`: one file per task (Blocksworld, BoxLift, BoxNet1, Boxnet_v2, Gridworld).
  Each has the prompt, the loop over the dataset and the validator. Loop per sample: TaskLLM answer -> run its code
  (45 s; BoxLift 10 s) -> CheckLLM writes and runs checking code -> complexity score -> SteerLLM guidance or
  `Return Answer`. Then the last program runs again and its `<<<...>>>` output is validated.
- `generation_models.py`: API clients, retries, token counting, answer and code extraction, `LLM_answer_code_checker`
  (CheckLLM, always `gpt-4o`).
- `prompt.py`: prompts of the agents. `symbolic_code_check.py`: rule-based complexity checker.
- `dataset_gather/`: problems. Results go to `results_gather/`.

Know before changing the loops: `run_Blocksworld_*` reuses the name `index` in an inner loop, and each
`BoxNet1_v2_dataset` file is a list of which only element 0 is read, so both repeat problems.

## Docker

- `Dockerfile`: Python 3.11, requirements as of January 2026, cached tokenizer, llama.cpp server (Vulkan).
- `docker/run_benchmark.py`: runs the unchanged upstream functions against a local server. Default: scripted answers
  (`docker/scripted_llm.py`, programs in `docker/solvers/`), a self-test that prints `[demo] RESULT: PASS|FAIL`.
- `docker/run_llm.sh`: the same loops with a free local model instead of GPT-4o.

```bash
docker build -t osrr/yongchao98__code-as-symbolic-planner:demo .
docker run --rm --network none osrr/yongchao98__code-as-symbolic-planner:demo
```
