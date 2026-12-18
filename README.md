<div align="center">

# 🔧 Machine Doctor

### A multilingual, safety-first maintenance model for India's MSME shop floors

**7 languages: Tamil · Hindi · Telugu · Kannada · Malayalam · Tanglish · English** — built end-to-end on **[Adaption](https://adaptionlabs.ai)**

[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-machine--doctor--tamil-yellow)](https://huggingface.co/nagarajan1320/machine-doctor-tamil)
[![Kaggle](https://img.shields.io/badge/Kaggle-Model-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/models/nagarajan1320/machine-doctor-tamil)
[![Base model](https://img.shields.io/badge/Base-Qwen3.5--4B%20%2B%20LoRA-blueviolet)](#4-training-with-autoscientist)
[![License](https://img.shields.io/badge/License-Apache--2.0-green)](#license)
[![Built on Adaption](https://img.shields.io/badge/Built%20on-Adaption-black)](https://adaptionlabs.ai)

*Adaptive Intelligence Challenge · Adaption × HackCulture · Dec 2026 · by Nagarajan R*

</div>

---

## 📌 TL;DR

On a Tamil Nadu factory floor, faults are reported like this:

> *"Hydraulic press thak-thak sound varudhu, pressure 180 bar-la fluctuate aagudhu. Enna pannanum?"*

General-purpose LLMs answer in long English paragraphs, skip **lockout-tagout**, and sometimes invent part numbers. **Machine Doctor** is a small open-weights model that answers **in the technician's own language** with a **safety-first, structured fix** — and runs on a single PC the factory owns.

| | |
|---|---|
| 🗣️ **Languages** | v2 dataset (Adaption **Expand → Localize**): Tamil, Hindi, Telugu, Kannada, Malayalam (native scripts, ~400 rows each) + Tanglish 756 + English 251 = 2,995 rows |
| 🛡️ **Safety** | 96.9% of training answers open with a safety / LOTO check (Adaption Visualize) |
| 📊 **Data** | 1,000 shop-floor pairs, Adaption Quality Score **7.4 (Grade B)** + 19,000 augmentation rows |
| 🤖 **Model** | Qwen3.5-4B + LoRA, recipe searched by Adaption **AutoScientist** (Tiny < 10B) |
| 📈 **Result** | AutoScientist win rate **42 → 58** on task · **40 → 70** general · 57.9% gain |
| 🚀 **Release** | Open weights: [nagarajan1320/adaption_msme_machine_troubleshooting](https://huggingface.co/nagarajan1320/adaption_msme_machine_troubleshooting) |

---

## 🌐 1. Why multilingual matters here

India's MSME workforce does not troubleshoot in formal English. On the same shift you hear:

| Style | Example input |
|---|---|
| **Tanglish** (code-mixed) | `Sir, MCH_003 CNC la ALM-204 flash aaguthu, motor romba hot aagiduchu. Enna panradhu?` |
| **English** | `Hydraulic press making loud thak-thak sound, gauge fluctuating 180–200 bar. What to check first?` |
| **Tamil · Hindi · Telugu · Kannada · Malayalam** (native script, v2) | Localized with Adaption Expand → Localize (India locales) — ~400 rows per language |

Machine Doctor **mirrors the user's language style** in its reply, so a technician never has to translate a fault into English — or an answer back into Tamil — while a machine is down.

---

## 🔄 2. End-to-end flow

```mermaid
flowchart LR
    A["🧑‍🏭 Shop-floor need<br/>Tamil / Tanglish / English<br/>fault reports"] --> B["🧪 Adaptive Data<br/><b>Invent a Dataset</b><br/>1,000 instruction pairs"]
    B --> C["📐 Blueprint-style rules<br/>Safety first · ranked causes<br/>numbered fixes · escalate<br/>no invented part numbers"]
    C --> D["📊 <b>Visualize</b><br/>coverage · language mix<br/>safety-opening rate"]
    D --> E["🤖 <b>AutoScientist</b><br/>Instruction tuning<br/>Qwen3.5-4B + LoRA<br/>+19k augmentation rows"]
    E --> F["🏆 Best checkpoint<br/>(highest win rate)"]
    F --> G["🤗 Hugging Face"]
    F --> H["📘 Kaggle"]
    D -. gaps found .-> I["🌐 <b>Expand</b> (next)<br/>Tamil script · Hindi · Telugu<br/>under-covered machines"]
    I -. next iteration .-> B
```

---

## 🏗️ 3. Architecture

```mermaid
flowchart TB
    subgraph USER["Factory floor"]
        T["Technician / Operator"]
        V["Voice or text input<br/>Tamil · Tanglish · English"]
        T --> V
    end

    subgraph EDGE["On-premise shop-floor PC (single device)"]
        P["Prompt"]
        M["Qwen3.5-4B base<br/>+ Machine Doctor LoRA adapter"]
        R["Structured reply<br/>same language style"]
        P --> M --> R
    end

    subgraph ADAPTION["Adaption platform (training time)"]
        D1["Invent a Dataset"] --> D2["msme_machine_troubleshooting<br/>1,000 rows · Grade B"]
        D2 --> VZ["Visualize<br/>insights & gaps"]
        D2 --> AS["AutoScientist<br/>data + recipe co-optimisation<br/>H100 train / eval"]
        AS --> CK["Best LoRA checkpoint"]
    end

    subgraph RELEASE["Open release"]
        HF["Hugging Face"]
        KG["Kaggle"]
        GH["GitHub<br/>configs · data spec · insights"]
    end

    V --> P
    CK --> HF & KG
    HF --> M
    R --> T
```

### Response contract (what every answer contains)

```mermaid
flowchart LR
    Q["Fault report"] --> S1["1️⃣ Safety check<br/>LOTO · isolate power<br/>release pressure · cool down · PPE"]
    S1 --> S2["2️⃣ 2–3 likely root causes<br/>ranked by probability"]
    S2 --> S3["3️⃣ Numbered diagnostic<br/>& fix steps (basic tools)"]
    S3 --> S4["4️⃣ Stop & escalate point<br/>electrician / OEM engineer"]
    S4 --> S5["5️⃣ One preventive tip"]
    Q -. vague input .-> C1["❓ One clarifying question first"]
```

---

## 🧪 4. Data — Adaption *Invent a Dataset*

- Full input and derived rules: [`data/dataset_prompt.md`](data/dataset_prompt.md)
- Machines: CNC lathes, VMCs, hydraulic presses, air compressors, motors, pumps, injection moulding, conveyors, gearboxes, welding machines
- Fault types: mechanical, electrical, hydraulic, pneumatic, lubrication, overheating, alarms

**Insights from Adaption Visualize** ([`data/visualize_insights.md`](data/visualize_insights.md)):

| Metric | Value |
|---|---|
| Rows | 1,000 (avg prompt 25 words, avg completion 178 words) |
| Quality Score | 7.4 · Grade B |
| Answers opening with safety / LOTO | **96.9%** |
| Prompt language | Tanglish 76.8% · English 23.2% |
| Top machines | Hydraulic press 291 · Motor 140 · Pump 109 |


### 🌐 v2 — Multilingual expansion (Adaption Expand → Localize)

The Visualize gaps from v1 (no native-script prompts) were fixed with **Adaption Expand → Localize** (India: Tamil, Hindi, Telugu, Kannada, Malayalam · 40% of rows per locale). Adaption Visualize on the v2 dataset:

| Prompt language / script | Rows | Completions opening with safety / LOTO |
|---|---|---|
| Tanglish | 756 | 99.9% |
| Tamil script | ~400 | 100% |
| Hindi (Devanagari) | ~400 | 100% |
| Telugu script | ~400 | 99.7% |
| Kannada script | ~400 | 100% |
| Malayalam script | ~400 | 100% |
| English | 251 | 99.6% |
| **Total** | **2,995** | **99.9%** |

AutoScientist v2 (Qwen3.5-4B + LoRA, 2 epochs, +17k augmentation rows) was launched on 18 Dec 2026; results are added here when the run completes.

## 🤖 5. Training — Adaption *AutoScientist*

- Method: Instruction tuning (SFT), **Tiny AutoScientist** (< 10B) for single-device deployment
- Base: `Qwen/Qwen3.5-4B` · LoRA r=16, α=32, all attention + MLP projections
- Augmentation: +9,500 same-domain and +9,500 general-domain rows (Adaption recommendation) to keep general ability
- Full recipe: [`training/autoscientist_config.md`](training/autoscientist_config.md)

## 📈 6. Results — Adaption AutoScientist

<div align="center"><img src="https://huggingface.co/nagarajan1320/adaption_msme_machine_troubleshooting/resolve/main/win-rates.png" width="640" alt="AutoScientist win rates"/></div>

| Evaluation (Adaption AutoScientist) | Base Qwen3.5-4B | **Machine Doctor** | Δ |
|---|---|---|---|
| Win rate on the shop-floor task | 42 | **58** | **+16 pts** |
| General win rate (all general tasks) | 40 | **70** | **+30 pts** |

- Adaption dashboard reports a **57.9% gain** for this run.
- Better on the target task **and** on general tasks — Adaption's general-domain augmentation preserved broad ability.
- 19,999 training rows · ~500 steps · LoRA r=16 · 1x H100 · [training curves](https://huggingface.co/nagarajan1320/adaption_msme_machine_troubleshooting/resolve/main/training-metrics.png)
- **Open weights (PEFT LoRA, 170 MB):** [huggingface.co/nagarajan1320/adaption_msme_machine_troubleshooting](https://huggingface.co/nagarajan1320/adaption_msme_machine_troubleshooting)

## 🚀 7. Quick start

```python
from transformers import AutoTokenizer, AutoModelForCausalLM
from peft import PeftModel

base, adapter = "Qwen/Qwen3.5-4B", "nagarajan1320/adaption_msme_machine_troubleshooting"
tok = AutoTokenizer.from_pretrained(adapter)
model = PeftModel.from_pretrained(
    AutoModelForCausalLM.from_pretrained(base, device_map="auto", torch_dtype="auto"), adapter)

msgs = [{"role": "user", "content": "VMC la spindle start aagala, 'SP overload' alarm varudhu. Enna pannalam?"}]
ids = tok.apply_chat_template(msgs, add_generation_prompt=True, return_tensors="pt").to(model.device)
print(tok.decode(model.generate(ids, max_new_tokens=400)[0][ids.shape[-1]:], skip_special_tokens=True))
```

## 🗺️ 8. Roadmap

- [x] Invent a Dataset (Tanglish + English, safety rules)
- [x] Visualize — coverage & language-mix analysis
- [x] AutoScientist instruction-tuning run (Qwen3.5-4B + LoRA) — win rate 42 → 58
- [x] Open weights exported to Hugging Face
- [x] **Expand → Localize** → Tamil, Hindi, Telugu, Kannada, Malayalam (2,995 rows, 99.9% safety-first)
- [ ] AutoScientist v2 on the multilingual dataset (running)
- [ ] Expand under-covered machines (VMC, welding, conveyors, injection moulding)
- [ ] Voice front-end for noisy shop floors

## 📁 Repository structure

```
machine-doctor-adaption/
├── README.md
├── data/
│   ├── dataset_prompt.md        # Invent a Dataset input + derived rules + sample row
│   └── visualize_insights.md    # Adaption Visualize findings
└── training/
    └── autoscientist_config.md  # AutoScientist recipe & settings
```

## ⚠️ Limitations & safety

Machine Doctor is **decision support, not a replacement for a qualified electrician or OEM engineer**. Always follow plant safety procedures and the machine manual. Training data is synthetic (generated on Adaption from a written specification) and not yet validated on real plant logs; native-script data is machine-localized by Adaption and should be reviewed by native speakers.

## License

Apache-2.0 (adapter weights subject to the base model's license).

<div align="center"><sub>Built for the shop floor 🇮🇳 · Powered by Adaption</sub></div>
