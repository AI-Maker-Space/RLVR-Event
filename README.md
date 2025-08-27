<p align = "center" draggable=”false” ><img src="https://github.com/AI-Maker-Space/LLM-Dev-101/assets/37101144/d1343317-fa2f-41e1-8af1-1dbb18399719" 
     width="200px"
     height="auto"/>
</p>

# RLVR AIM Event - Verifiers!

> NOTE: ⚠️You will need a GPU for the following demo!⚠️

## CREDITS:

This is an example extracted from the [verifiers](https://github.com/willccbb/verifiers/tree/main) library. All credit to the work of the `verifiers` team!

## Pre-Reqs 

> NOTE: You'll need to ensure you have [uv installed](https://docs.astral.sh/uv/getting-started/installation/) before proceeding.

From the `verifiers` library [Setup](https://github.com/willccbb/verifiers/tree/main?tab=readme-ov-file#setup) step - let's take the one we need: 

```bash
uv add 'verifiers[all]' && uv pip install flash-attn --no-build-isolation
```

This will ensure we can train the model on our local machine using the `verifiers` trainer (using `vf.GRPOTrainer`) and environments.

## Running the Example

Now, we can follow a few simple steps - we can install the environment, which, in this case - is the `verifiers` example environment for [GSM8K](https://huggingface.co/datasets/openai/gsm8k).

> NOTE: The environment is more than just the dataset, which we discuss in detail in the accompanying event!

```bash
uv run vf-install gsm8k
```

Next, we can train our model using the `vf.GRPOTrainer` on our GPU! You can dive deep into this process [here](https://verifiers.readthedocs.io/en/latest/training.html) in the `verifiers` documentation.

```bash
CUDA_VISIBLE_DEVICES=0 uv run accelerate launch --num-processes 1 \
    --config-file configs/zero3.yaml train_gsm8k.py
```

That's all! It's really that easy.

## CONCLUSION:

Again, all credit to the [verifiers](https://github.com/willccbb/verifiers/tree/main) library! 