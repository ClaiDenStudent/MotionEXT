# MotionEXT

MotionEXT extends a short description of one or two people into a multi-person
scene. The extender assigns roles and motions; a language model plans group
formations, interpersonal distances and orientations; a guided diffusion sampler
generates the joint trajectories. This release reconstructs the inference
pipeline and includes a replayable distance experiment.

## Generate a motion

Follow the [synthesis setup](docs/runtime.md) to install the runtime and obtain
the pretrained weights. Then, from the root of this repository:

```bash
python synthesize.py --spec examples/solver_spec_boxing.json \
    --window 150 --ddim 50 --seed 42 --out-dir out/boxing
```

This 13-person example needs neither an LLM API key nor a Stage 1 adapter.
The output is a NumPy array of joints `(people, frames, 22, 3)` and a separate
array of 262-dimensional motion features. DDIM-50 is intended for previews;
the distance experiment uses 1000-step DDPM (`--ddim 0`).

For a smaller example, use `--spec examples/solver_spec_handshake.json`. This
four-person plan was generated from “two people shake hands” through the SFT
extender and v4 converter, then sampled at DDIM-50. Both intermediate JSONs
are in `examples/`; the 13-person boxing plan is the older, rule-based example.

## Start from a description

1. Use [`extend.py`](docs/extender.md) with Qwen2.5-7B-Instruct and the MotionEXT
   LoRA adapter to expand a seed and target count. To skip the model download,
   start with `examples/structured_extension_boxing.json`.
2. Set `OPENAI_API_KEY` in your environment and install `openai`. The command below
   uses the [frozen v4 prompt](prompts/spatial_v4.json) to generate a solver spec:

```bash
mkdir -p out
python extension_to_spec.py --mode llm --base-url https://api.deepseek.com \
    --model deepseek-chat --extension examples/structured_extension_boxing.json \
    --out out/plan.json --scene-id boxing
python synthesize.py --spec out/plan.json --window 150 --ddim 50 --seed 42 --out-dir out/boxing-llm
```

The converter also accepts `--mode rule` without `openai` or network access.
That deterministic fallback supports per-role `spatial_hints`; it is not the
LLM backend used for the reported distances.

## Reproduction

For PeneBone, Contact, CFrame and Jitter, use the [physical evaluation](reproduction/README.md#physical-metrics)
on the unfiltered test motions. The distance check below uses separate development plans.

The [reproduction guide](reproduction/README.md) includes the 40 fixed v4 plans,
the generation and measurement commands, and both random seeds. Mean pelvis
distances (mutual / one-way / none) were **1.269 / 2.312 / 1.965 m** for seed 42
and **1.277 / 2.286 / 1.878 m** for seed 43. These are development-set measurements
of the reconstruction, not new measurements on the original paper test set.

For a CPU-only check of the prompt, example plan and pair classification,
install NumPy and run `python -m unittest discover -s tests -v`.

## License and dependencies

MotionEXT's own release code is distributed under the [MIT License](LICENSE).
External code, datasets and pretrained weights are not relicensed by this repository.
See the [runtime](docs/runtime.md) and [extender](docs/extender.md) notes for
their sources and requirements.
