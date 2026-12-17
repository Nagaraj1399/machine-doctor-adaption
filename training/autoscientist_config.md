# AutoScientist configuration (as confirmed in the Adaption UI, 17 Dec 2026)

- Dataset: `msme_machine_troubleshooting` (ID `5bd0399c-c3ee-46b3-bd0a-d2129345f9c2`), 1,000 rows, Adaption Quality Score 7.4 (Grade B)
- Training method: Instruction Tuning (SFT)
- Size constraint: Tiny AutoScientist (models below 10B, for single-device deployment on a shop-floor PC)
- Columns: prompt = `Enhanced prompt`, completion = `Enhanced completion`
- Augmentation: Adaption recommended defaults (+9,500 same-domain rows, +9,500 other-domain rows to preserve general capability)

Starting recipe (AutoScientist searches from here and keeps the config with the highest win rate):

```json
{
  "model": "Qwen/Qwen3.5-4B",
  "hyperparams": {
    "base_model_size": "4B",
    "n_epochs": 1,
    "batch_size": "max",
    "learning_rate": 0.00001,
    "lora": true,
    "lora_r": 16,
    "lora_alpha": 32,
    "lora_dropout": 0,
    "lora_trainable_modules": "k_proj,up_proj,o_proj,q_proj,down_proj,v_proj,gate_proj",
    "lr_scheduler_type": "cosine",
    "min_lr_ratio": 0.1,
    "scheduler_num_cycles": 0.5,
    "warmup_ratio": 0.1,
    "max_grad_norm": 1,
    "weight_decay": 0,
    "n_evals": 5,
    "training_method": "sft",
    "train_on_inputs": false
  }
}
```

Compute: 1x NVIDIA H100 80GB (training) + 1x NVIDIA H100 80GB (eval).
