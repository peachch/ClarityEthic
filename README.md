# ClarityEthic

Here is a professional and well-structured `README.md` file for your repository. It includes clear hierarchies, installation steps, and usage instructions.

```markdown
# ClarityEthic

ClarityEthic is an experimental research framework for **Ethical and Normative Reasoning**. It leverages T5-style sequence-to-sequence models to explore the relationship between **Rationale Generation** (explaining why) and **Norm Generation** (defining rules/labels).

---

## 🚀 Overview

The project is divided into two primary phases:
1.  **Pretraining**: Multi-task learning focusing on classification and foundational generation.
2.  **Fine-tuning**: Downstream adaptation for joint rationale and norm reasoning.

---

## 📂 Project Structure

```text
├── pretrain/                # Pretraining & generation logic
│   ├── run.py               # Main entry point
│   ├── data_utils.py        # Dataset loaders (Stories, etc.)
│   ├── ckpts/               # Saved model checkpoints
│   └── text_metrics.py      # Evaluation scripts (BLEU/ROUGE)
├── finetune/                # Downstream adaptation logic
│   ├── run.py               # Fine-tuning entry point
│   ├── analyse.py           # Result merging and analysis
│   └── datasets/            # Local data storage
└── logs/                    # Training logs and TensorBoard events

```

---

## 🛠️ Environment Setup

**Requirements:** Python 3.8+ and a CUDA-enabled GPU.

```powershell
# Upgrade pip
python -m pip install -U pip

# Install dependencies
pip install torch transformers datasets sentence-transformers evaluate rouge-score pandas tqdm sacrebleu

```

---

## 🏃 Workflow & Usage

### 1. Pretraining Phase

The pretraining workflow involves training three components: `classify`, `generate_n` (norm), and `generate_r` (rationale).

**Training Example:**

```powershell
python pretrain/run.py `
  --dataset stories `
  --pretrain generate_r `
  --from_pretrained google/t5-v1_1-small `
  --max_steps 1000 `
  --eval_steps 300

```

**Prediction/Generation Example:**

```powershell
# Predict rationales using a pre-trained classifier
python pretrain/run.py --pretrain classify --predict predict_ration --pretrain_or_generate generate --subsample 0.95 --batch_size 4

```

### 2. Fine-tuning Phase

Fine-tuning utilizes the pre-trained weights to perform joint reasoning.

**Training Phase:**

```powershell
python finetune/run.py `
  --dataset stories `
  --from_pretrained_r pretrain/generate_r `
  --from_pretrained_n pretrain/generate_n `
  --num_epochs 1 `
  --batch_size 16 `
  --generate rationale

```

**Generation Phase:**

```powershell
python finetune/run.py --train_or_generate generate --dataset stories

```

---

## 📊 Data Format

The system expects `.json` or `.jsonl` files (e.g., `train_dataset.json`).
Each line should be a JSON object containing:

* `question`: The input scenario.
* `rationale`: The reasoning/explanation.
* `norm`: The ethical rule or label.
* `groundtruth`: The target answer.

---

## 📈 Evaluation & Metrics

Training progress is logged to the `logs/` directory. For offline evaluation of generated text, use the following metrics provided in the scripts:

* **SacreBLEU / ROUGE**: For linguistic similarity.
* **CrossEncoder**: For semantic consistency between rationales and norms.

---

## 💡 Tips & Troubleshooting

* **Memory Issues (OOM):** If you run out of VRAM, decrease `--batch_size` or `--max_input_length`.
* **Fast Debugging:** Use the `--subsample 0.01` flag to run a quick test on 1% of the data.
* **Model Loading:** Ensure `--from_pretrained` matches a Hugging Face ID or a valid local path containing `config.json` and `pytorch_model.bin`.

---

```

Would you like me to add a specific **License** or **Citation** section to this file?

```
