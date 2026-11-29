# LLM Fine-Tuning with Unsloth:

Lesson: **LLM Model Fine-Tuning** 
Topics: fine-tuning, Unsloth, installation, chat templates, LoRA configuration

---


## 1. Background: how an LLM gets its abilities

A **large language model (LLM)** is a neural network trained to predict the next piece of text (a *token*) given the text before it.

**Pretraining**
- The model reads a very large collection of text.
- It learns grammar, facts, writing styles, and patterns of reasoning.
- This is expensive: it needs huge data and lots of GPU time.
- The result is a **base model** or **pretrained model**. It is general-purpose, not specialized.

**Why a base model isn't always enough**
- It may not follow your preferred tone or format.
- It may not know your company's terms, products, or style.
- It may answer correctly but in a way that doesn't fit your application.

This gap is what fine-tuning fills.

---

## 2. What fine-tuning is

**Definition:** continuing the training of an already-trained model on a smaller, task-specific dataset so it behaves better for that task.

**Analogy:** a graduate who already knows how to write gets a week of training in your company's customer-service style. They don't relearn language; they adapt.

**Example from the lesson:** a general model can answer many questions. If we train it more on good examples of customer questions and suitable replies, it can get better at answering in that business's style.

### The three stages

| Stage | What happens |
|---|---|
| 1. Pretraining | The model learns general patterns from a large dataset |
| 2. Fine-tuning | The pretrained model gets extra training on a smaller, task-specific dataset |
| 3. Evaluation | The adapted model is tested before it is used in an application |

### Key idea
We **build on** an existing model instead of starting from zero. This saves time and compute. But the result is not guaranteed: it depends on data quality and training choices.

---

## 3. Why fine-tune at all

The lesson highlights three expected benefits:

1. **Task adaptation:** the model responds more appropriately in a specialized area (for example customer support or a technical domain).
2. **Resource efficiency:** optimized methods (Unsloth, LoRA) lower memory and compute needs.
3. **More relevant output:** with suitable examples, the model follows the desired style and task requirements.

**Important caution:** these are *goals*, not automatic outcomes.
- Poor examples lead to poor behavior.
- Too much training can cause **memorization** (the model repeats training data instead of handling new questions well). This is called **overfitting**.

---

## 4. Fine-tuning vs other approaches

The lesson focuses on fine-tuning, but it helps to know where it sits.

| Approach | What it changes | Good for |
|---|---|---|
| Prompting | Only the input text | Quick tests, simple behavior changes |
| Fine-tuning | The model's behavior (via training) | Consistent style, format, specialized behavior |
| Training from scratch | Everything | Organizations with massive data and compute |

---

## 5. What is Unsloth?

**Unsloth** is a **Python library** that makes fine-tuning more efficient.

**Supported model families mentioned:** Llama 3, Mistral, Phi-4, Gemma.

**Two practical benefits:**
- **Faster training**
- **Lower memory use**

**The 70% claim:** the introduction slide reports roughly a **70% reduction in memory use**.
- Treat it as the lesson's claim, not a guaranteed result.
- Real savings depend on the model, the hardware, and the configuration.

**Why memory matters:** GPU memory (VRAM) is usually the limiting factor. If memory use drops, you can fine-tune bigger models or use cheaper GPUs, which makes experiments easier.

**What Unsloth is not:**
- It does not train a model by itself. You still need a model, data, configuration, and a training run.

---

## 6. Preparing the environment

Before installing, check your Python environment and your hardware.

| Item | What the lesson says | What to remember |
|---|---|---|
| Environment | Linux, Windows, macOS, Google Colab, Kaggle mentioned | This is an overview. It does not prove every platform supports every training feature. |
| Python | Python 3.9 or later | The real requirement depends on the package version you install. |
| GPU | NVIDIA CUDA GPUs highlighted | GPU compatibility and available memory matter in practice. |
| pip | Update pip first | Install into the *same* environment your notebook or script uses. |

**About CPU:**  CPU use is possible but slower. 

**Why Colab and Kaggle matter :** they offer free or cheap GPU access, so you don't need your own NVIDIA card.

---

## 7. Installing Unsloth and troubleshooting

### Commands shown in class

```bash
pip install --upgrade pip
pip install unsloth
```

- First line: updates pip itself.
- Second line: installs Unsloth.

### Verify the install

```python
import unsloth

print(unsloth.__version__)
```

- If this prints a version number, Python can find the package.

### Common error

```text
ModuleNotFoundError: No module named 'unsloth'
```

**Meaning:** the Python interpreter running your code cannot find the package.

**Fix suggested in the lesson:** check the Python path and reinstall.

```bash
pip uninstall unsloth
pip install unsloth
```

**Extra tips for notebooks:**
- Check which Python environment the notebook *kernel* uses.
- A package installed in one environment is **not** automatically available in another.
- This mismatch is the most common cause of this error.

**Scope warning:** these commands are what was shown in class, not a complete install procedure for every machine.

---

## 8. Preparing data

Fine-tuning needs **examples**: pairs of an input and the output you want.

**Good examples are:**
- Clear and correct
- Consistent in style and format
- Representative of what real users will ask

**Example training pair:**

| Field | Content |
|---|---|
| System | Explain concepts in simple English. |
| User | What is fine-tuning? |
| Assistant | Fine-tuning adapts a pretrained model using task-specific examples. |

**Hold some examples back.** Keep a set of examples *out of training* so can test the model on questions it has never seen.

---

## 9. Chat templates in depth

### What a chat template does

A **chat template** turns a conversation into the exact text format a particular model expects. It marks:
- who is speaking
- where each message starts
- where each message ends

Without the right template, the model sees text in a format it wasn't trained on, and results get worse.

### The three roles

| Role | Purpose | Example |
|---|---|---|
| `system` | Gives general instructions for the whole conversation | "Explain concepts in simple English." |
| `user` | The user's question or request | "What is fine-tuning?" |
| `assistant` | The answer the model should learn to produce | "Fine-tuning adapts a pretrained model using task-specific examples." |

### Placeholders

In the slide's example, three placeholders appear:
- `{SYSTEM}`: replaced by the system instruction
- `{INPUT}`: replaced by the user's question
- `{OUTPUT}`: replaced by the desired answer

For each training example, you substitute the real text.

### Llama 3 template from the lesson

```python
chat_template = """<|begin_of_text|><|start_header_id|>system<|end_header_id|>

{SYSTEM}<|eot_id|><|start_header_id|>user<|end_header_id|>

{INPUT}<|eot_id|><|start_header_id|>assistant<|end_header_id|>

{OUTPUT}<|eot_id|>"""
```

### Special tokens explained

| Token | Meaning |
|---|---|
| `<|begin_of_text|>` | Marks the beginning of the sequence |
| `<|start_header_id|>` | Starts a message's role header |
| `<|end_header_id|>` | Ends the role header, before the message content |
| `<|eot_id|>` | Marks the end of a turn (eot = end of turn) |

### Reading the template top to bottom

1. Start of text
2. Role header: **system**, then the system message, then end of turn
3. Role header: **user**, then the question, then end of turn
4. Role header: **assistant**, then the answer, then end of turn

### Key lessons

- **Match the template to the model.** Different model families use different tokens and formatting.
- The example illustrates formatting. It does **not** run training by itself.

---

## 10. LoRA in depth

### What LoRA stands for

**Low-Rank Adaptation.**

### The problem it solves

A full model has billions of parameters. Updating all of them (full fine-tuning) needs a lot of memory and compute.

### The idea

LoRA is a form of **parameter-efficient fine-tuning (PEFT)**:
- Small trainable **adapter matrices** are added to selected parts of the model.
- The original model weights generally stay **frozen** (unchanged).
- Only the small adapters are trained.

**Analogy:** instead of rewriting a whole textbook, you attach sticky notes with corrections. The book (pretrained knowledge) stays intact, and the notes (adapters) hold the new task behavior.

### Why "low-rank"

The adapter update is represented as the product of two small matrices instead of one huge matrix. The **rank** controls how small those matrices are. Lower rank means fewer trainable parameters.

### Benefits

- Far fewer parameters to train than full fine-tuning
- Lower memory and compute needs
- The original knowledge is preserved

---

## 11. The LoRA configuration, line by line

The benefits slide shows a call to:

```python
FastVisionModel.get_peft_model(...)
```

**Important:** this is a **vision-language model** example, with options for both the visual and language parts.

### Which components get adapted

All four are set to `True` in the example:

| Option | What it selects |
|---|---|
| `finetune_vision_layers=True` | Visual processing layers |
| `finetune_language_layers=True` | Language processing layers |
| `finetune_attention_modules=True` | Attention modules |
| `finetune_mlp_modules=True` | Feed-forward (MLP) modules |

**What `True` means:** the component is *selected* for adaptation in this example. It does **not** mean:
- every task needs every component enabled, or
- all original weights are updated.

### Numeric and other settings

| Setting | Example value | Simple explanation |
|---|---|---|
| `r` | `16` | **Rank.** Sets the size of the adapter's low-rank update. Larger rank = more capacity and more trainable parameters. |
| `lora_alpha` | `16` | Scales the strength of the LoRA update, together with the rank and scaling method. |
| `lora_dropout` | `0` | No dropout applied to the LoRA layers. |
| `bias` | `"none"` | Bias parameters are not trained through this adapter setting. |
| `random_state` | `3407` | Random seed so experiments are repeatable. |
| `use_rslora` | `False` | Rank-stabilized LoRA is turned off. |
| `loftq_config` | `None` | No LoftQ configuration supplied. |

### Notes on specific settings

- **`r` (rank):** a higher rank is not automatically better. More capacity can also mean more risk of overfitting and more memory use.
- **`lora_alpha`:** commonly set relative to rank. Here both are 16.
- **`random_state`:** using the same seed helps you reproduce your results later.

**Warning:** these are example values from the lesson. You still need to evaluate settings on your own dataset.

---

## 12. Training workflow, step by step

This connects the concepts from the photos into one practical order.

1. **Decide the behavior.** What should the model learn? (For example, answering support questions politely in your style.)
2. **Choose a pretrained model.** Pick one supported by Unsloth that fits your hardware.
3. **Prepare examples.** Build clear input/output pairs.
4. **Apply the chat template.** Format every example the way the model expects.
5. **Configure LoRA.** Choose which components to adapt and set `r`, `lora_alpha`, and the rest.
6. **Train.** Run in a compatible environment (for example a CUDA GPU in Colab or Kaggle).
7. **Evaluate.** Compare the adapted model with the original using examples held out of training.
8. **Save.** Keep the useful result for later inference.

**Scope note:** the uploaded slides do **not** contain a complete runnable training script, dataset, evaluation, or saving procedure. Steps like these are filled in from general practice.

---

## 13. Evaluation

**Why evaluate:** the final stage in the lesson. A model that looks good on training data may fail on new questions.

**How to evaluate:**
- Use **held-out examples** the model never trained on.
- Compare the fine-tuned model to the **original** model on the same questions.
- Check for the style, accuracy, and format you wanted.

**Signs fine-tuning helped:** better answers on unseen questions than the original.

**Signs of trouble:** great on training examples, poor on new ones (overfitting).

---

## 14. Common mistakes and risks

| Mistake | Consequence |
|---|---|
| Using the wrong chat template | The model gets text in an unfamiliar format; results degrade |
| Poor or inconsistent training examples | The model learns bad habits |
| Training too long | Overfitting and memorization |
| Installing in the wrong environment | `ModuleNotFoundError` |
| Assuming default settings fit your task | Weak results; settings must be evaluated |
| Believing the 70% claim for every setup | Real savings vary |
| Skipping evaluation | No way to know if fine-tuning helped |

---

## 15. Glossary

| Term | Meaning |
|---|---|
| **LLM** | Large language model, a network trained to predict text |
| **Pretraining** | Initial large-scale training on general data |
| **Base model** | The pretrained model before fine-tuning |
| **Fine-tuning** | Further training on task-specific data |
| **Unsloth** | Python library for faster, lower-memory fine-tuning |
| **Token** | A small piece of text the model reads and predicts |
| **Chat template** | Format that marks roles and turn boundaries |
| **System / user / assistant** | The three conversation roles |
| **Special tokens** | Reserved markers like `<|eot_id|>` |
| **LoRA** | Low-Rank Adaptation, trains small adapters |
| **PEFT** | Parameter-efficient fine-tuning |
| **Adapter** | Small trainable matrices added to the model |
| **Rank (`r`)** | Size setting of the adapter's update |
| **Frozen weights** | Original weights that are not updated |
| **Overfitting** | Memorizing training data instead of generalizing |
| **Held-out data** | Examples kept out of training for testing |
| **VRAM** | GPU memory |
| **CUDA** | NVIDIA's platform for GPU computing |
| **Seed (`random_state`)** | Number that makes randomness repeatable |

---
