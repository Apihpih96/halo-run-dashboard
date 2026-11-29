# Halo Run Dashboard

Read, compare and share White Circle Halo post-training runs in your browser. No server, no GPUs, no sign-up.

Built by Mohammad Afif Bin Mohd Saberi for the White Circle Halo competition (Lovable track).

## Why
Halo makes post-training much faster, but a run still ends as a folder of checkpoints and a `trainer_state.json`. Newcomers struggle to answer simple questions: did the loss actually drop, how fast was it, what did it cost, and was my DPO run better than my SFT run? This dashboard answers them in one screen.

## What it does
- **Drop in a run**: `trainer_state.json` (the `log_history` Halo writes at every checkpoint) plus its `.yaml` config. Files with the same name merge into one run. Nothing leaves your browser.
- **Run cards**: method (SFT, SFT LoRA, DPO-style preference, GRPO), model, steps, loss first to last with % drop, best eval loss, runtime, tokens seen, throughput, learning rate and LoRA rank.
- **Charts**: one per metric (loss, eval loss, learning rate, grad norm, tokens seen, reward accuracy and margins, and any other metric), with every run on the same axes.
- **Cost estimate**: pick a GPU (H100, H200, B200, A100, L40S), the GPU count and the hourly rate to see what each run cost.
- **Share link**: the runs are packed into the URL, so a teammate opens exactly what you see.
- **Run Replay**: watch training play back step by step, with pop-ups at warmup end, evals, best eval, spikes and NaNs.
- **Run Doctor**: a plain-English diagnosis and an A–D grade per run, from transparent rules (no AI calls).
- **Run Arena**: a leaderboard ranking runs by learning per dollar (% loss drop ÷ cost).
- **Halo Savings**: what the same run would cost on TRL (3.82×) or Megatron Bridge (3.57×), using White Circle's published benchmark speedups.
- **Health checks**: flags loss spikes, grad-norm spikes, NaN/Inf steps and possible overfitting.
- **Config diff**: exactly which YAML settings differ between runs.
- **Results card**: a 1200×630 PNG to post on X or LinkedIn.

## Try it
Live demo: https://hark.com/site/57ad4702-3d48-4a7a-91a9-2ff3ab3cdf99?hark_region=us

Open `index.html`. Two demo runs load automatically (Qwen3-4B SFT with LoRA and DPO). The demo numbers are synthetic sample data; drop your own Halo run to replace them.

## Use with your own Halo run
```bash
halo launch sft <your-config>.yaml
# then drop these into the dashboard:
#   <output_dir>/checkpoint-*/trainer_state.json
#   <your-config>.yaml  (give both files the same base name to merge them)
```

## Roadmap (competition week)
1. Rebuild the UI in Lovable and publish it
2. Real Halo runs on partner compute as the default demo
3. Live mode: watch a running job's checkpoints update
4. GRPO-specific views (reward curves, completion length)

## License
MIT
