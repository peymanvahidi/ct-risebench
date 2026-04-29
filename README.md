# ct2code — Proof of Concept

End-to-end experiment converting a Croissant Tasks problem file into a running evaluation using AI-assisted code generation.

## What we did

1. **TaskSolution files** — Used the `paper2ct` skill to generate solution JSON-LD files for three baselines (see `risebench/solutions/`).
2. **Evaluation code** — Used the `ct2code` skill (`.agents/skills/SKILL_ct2code.md`) to generate `risebench/code/gemini-2-flash-exp/run_eval.py` from the problem file (`risebench/problem.jsonld`) and the solution skeleton.
3. **PoC run** — Ran a single-sample smoke test with:
   ```bash
   # poc_script.sh
   GOOGLE_API_KEY=... OPENAI_API_KEY=... python risebench/code/gemini-2-flash-exp/run_eval.py \
     --sample logical_reasoning_1 --model gemini-2.5-flash-image
   ```

## Outputs

| File | Description |
|---|---|
| `risebench/code/gemini-2-flash-exp/outputs/images/logical_reasoning/logical_reasoning_1.png` | Model-generated image for the maze task |
| `risebench/code/gemini-2-flash-exp/outputs/gemini-2.5-flash-image_scores.csv` | GPT-4.1-as-judge scores for the PoC sample |

The judge (GPT-4.1) evaluated the output on `ApprConsistency` and `Reasoning`; the `VisualPlausibility` dimension was not scored in this single-sample run.

## Side Note
the paper2ct worked wihtout any problem (just the agent changed the croissant-tasks-shapes.ttl again, see the [changes](ttl_file_changes.md)). (I only kept the solutions for gemini-2 and deleted others)
ct2code worked, then I used 2 prompts to only use one image for the PoC (since the real dataset was huge, and gemini-2.0 is not available anymore on google ai studio)