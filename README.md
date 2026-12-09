<div align="center">

# 📦 Project Kingmaker Datasets

### Curated Vision & Hierarchical Semantic Datasets for Local-First AI Engineering

[![Hugging Face Datasets](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-itslenoid%2Fdatasets-FFD21E?style=for-the-badge)](https://huggingface.co/itslenoid/datasets)
[![GitHub Org](https://img.shields.io/badge/GitHub-project--kingmaker-181717?style=for-the-badge&logo=github)](https://github.com/project-kingmaker)
[![Apple Silicon](https://img.shields.io/badge/Built%20For-Apple%20Silicon%20%26%20MLX-000000?style=for-the-badge&logo=apple)](https://github.com/ml-explore/mlx)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-22c55e?style=for-the-badge)](https://opensource.org/licenses/Apache-2.0)

[**Dataset Catalog**](#-dataset-catalog) • [**Ecosystem Architecture**](#-ecosystem-architecture) • [**Visual & Diffusion**](#-visual--diffusion-datasets) • [**Audio & Music**](#-audio--music-datasets) • [**Semantic Benchmarks**](#-hierarchical-semantic-benchmarks) • [**Quickstart**](#-python-quickstart)

</div>

---

**`project-kingmaker/datasets`** is the central hub and documentation index for the open-source datasets published under [**`huggingface.co/itslenoid/datasets`**](https://huggingface.co/itslenoid/datasets).

Every dataset in this collection was engineered to eliminate manual data-labeling bottlenecks—combining **local Apple Silicon VLM auto-captioning** ([Project Kingmaker](https://github.com/project-kingmaker)) and **multi-agent computational synthesis** ([Project Cinderblock](https://github.com/project-cinderblock)) to produce clean, reproducible, Apache 2.0-licensed corpora ready for LoRA training, vector retrieval, RAG, and local LLM fine-tuning.

---

## 📊 Dataset Catalog

| Dataset | Domain & Modality | Scale & Contents | Embeddings / Format | Creation Engine | Downstream Models & Tools |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [**`itslenoid/comic-illustration-dataset`**](https://huggingface.co/datasets/itslenoid/comic-illustration-dataset) | **Text-to-Image / LoRA**<br>Monochrome Ink Art | **86** illustrations + paired `[TRIGGER]` captions | ImageFolder (`metadata.jsonl` + `captions/*.txt` + JPEGs) | [**`imaginator`**](https://github.com/project-kingmaker/imaginator)<br>*(Apple Silicon MLX VLM)* | [**`flux2-klein-4b-comic`**](https://github.com/project-kingmaker/flux2-klein-4b-comic)<br>([HF LoRA & Fused Suite](https://huggingface.co/itslenoid/flux2-klein-4b-comic-lora)) |
| [**`itslenoid/jazz-lofi`**](https://huggingface.co/datasets/itslenoid/jazz-lofi) | **Text-to-Audio / MIR**<br>Lo-Fi Jazz Instrumentals | **120** studio tracks (24 keys × 5 sub-genres) | AudioFolder (`metadata.jsonl` + 48 kHz stereo MP3s) | [**`synthetic-conductor`**](https://github.com/delta-orchid/synthetic-conductor)<br>*(Time Circle + LivePilot + Ableton 12)* | Text-to-audio, MIR & music generation |
| [**`itslenoid/comparative-mythology`**](https://huggingface.co/datasets/itslenoid/comparative-mythology) | **Knowledge Graph / RAG**<br>Comparative Mythology | **78** pantheons, **1,173** deities, **1,166** myth collections | **1,024-dim** `qwen3-embedding:0.6b` (`float32`), Parquet | [**`syncretica`**](https://github.com/project-cinderblock/syncretica)<br>*(Rails 8.1 + `pgvector`)* | [**`llm-goalie`**](https://github.com/project-kingmaker/llm-goalie)<br>*(Sweeps, Eval & RAG)* |
| [**`itslenoid/political-geography`**](https://huggingface.co/datasets/itslenoid/political-geography) | **Knowledge Graph / RAG**<br>Political Geography | **7** continents, **195** countries, **1,622** cities (**2,866** tags) | **1,024-dim** `qwen3-embedding:0.6b` (`float32`), Parquet | [**`statesman`**](https://github.com/project-cinderblock/statesman)<br>*(Rails 8.1 + `pgvector`)* | [**`llm-goalie`**](https://github.com/project-kingmaker/llm-goalie)<br>*(Sweeps, Eval & RAG)* |
| [**`itslenoid/stellar-cartography`**](https://huggingface.co/datasets/itslenoid/stellar-cartography) | **Knowledge Graph / RAG**<br>Astrophysics | **28** cosmic structures, **109** star systems, **877** celestial bodies | **1,024-dim** `qwen3-embedding:0.6b` (`float32`), Parquet | [**`astronomer`**](https://github.com/project-cinderblock/astronomer)<br>*(Rails 8.1 + `pgvector`)* | [**`llm-goalie`**](https://github.com/project-kingmaker/llm-goalie)<br>*(Sweeps, Eval & RAG)* |
| [**`itslenoid/particle-physics`**](https://huggingface.co/datasets/itslenoid/particle-physics) | **Knowledge Graph / RAG**<br>Particle Physics | **9** particle groups, **151** subatomic particles, **1,238** quantum states | **1,024-dim** `qwen3-embedding:0.6b` (`float32`), Parquet | [**`physicist`**](https://github.com/project-cinderblock/physicist)<br>*(Rails 8.1 + `pgvector`)* | [**`llm-goalie`**](https://github.com/project-kingmaker/llm-goalie)<br>*(Sweeps, Eval & RAG)* |
| [**`itslenoid/organismal-biology`**](https://huggingface.co/datasets/itslenoid/organismal-biology) | **Knowledge Graph / RAG**<br>Organismal Biology | **16** biomes, **623** species, **4,806** organisms | **1,024-dim** `qwen3-embedding:0.6b` (`float32`), Parquet | [**`biologist`**](https://github.com/project-cinderblock/biologist)<br>*(Rails 8.1 + `pgvector`)* | [**`llm-goalie`**](https://github.com/project-kingmaker/llm-goalie)<br>*(Sweeps, Eval & RAG)* |
| [**`itslenoid/computational-chemistry`**](https://huggingface.co/datasets/itslenoid/computational-chemistry) | **Knowledge Graph / RAG**<br>Computational Chemistry | **61** chemical classes, **1,198** molecules, **8,794** functional groups | **1,024-dim** `qwen3-embedding:0.6b` (`float32`), Parquet | [**`chemist`**](https://github.com/project-cinderblock/chemist)<br>*(Rails 8.1 + `pgvector`)* | [**`llm-goalie`**](https://github.com/project-kingmaker/llm-goalie)<br>*(Sweeps, Eval & RAG)* |

---

## 🧭 Ecosystem Architecture

These datasets bridge two complementary open-source pipelines: **Project Kingmaker** (local-first Apple Silicon MLX training and evaluation) and **Project Cinderblock** (structured multi-agent domain laboratories).

```mermaid
flowchart LR
    subgraph PK_CREATE ["Project Kingmaker: Local Vision Pipeline"]
        IMG["imaginator<br/>(Apple Silicon VLM + Preprocessing)"]
    end

    subgraph AUDIO_CREATE ["Delta Orchid: Generative Audio Pipeline"]
        SC["synthetic-conductor<br/>(Time Circle + LivePilot + Ableton 12)"]
    end

    subgraph PC_CREATE ["Project Cinderblock: Computational Labs"]
        SYN["syncretica<br/>(Rails 8.1 + pgvector + RubyLLM)"]
        STA["statesman<br/>(Rails 8.1 + pgvector + RubyLLM)"]
        AST["astronomer<br/>(Rails 8.1 + pgvector + RubyLLM)"]
        PHY["physicist<br/>(Rails 8.1 + pgvector + RubyLLM)"]
        BIO["biologist<br/>(Rails 8.1 + pgvector + RubyLLM)"]
        CHE["chemist<br/>(Rails 8.1 + pgvector + RubyLLM)"]
    end

    subgraph HF ["Hugging Face Hub (itslenoid/datasets)"]
        DS_COMIC["comic-illustration-dataset<br/>86 Images + Captions"]
        DS_JAZZ["jazz-lofi<br/>120 Tracks + Captions"]
        DS_MYTH["comparative-mythology<br/>Parquet + 1024-dim Vectors"]
        DS_GEO["political-geography<br/>Parquet + 1024-dim Vectors"]
        DS_STAR["stellar-cartography<br/>Parquet + 1024-dim Vectors"]
        DS_PHYS["particle-physics<br/>Parquet + 1024-dim Vectors"]
        DS_BIO["organismal-biology<br/>Parquet + 1024-dim Vectors"]
        DS_CHE["computational-chemistry<br/>Parquet + 1024-dim Vectors"]
    end

    subgraph PK_TRAIN ["Project Kingmaker: Downstream Training & Eval"]
        FLUX["flux2-klein-4b-comic<br/>(FLUX.2 Klein 4B LoRA & Fused)"]
        GOALIE["llm-goalie<br/>(LoRA/DoRA Sweeps & Benchmarks)"]
    end

    IMG --> DS_COMIC --> FLUX
    SC --> DS_JAZZ
    SYN --> DS_MYTH --> GOALIE
    STA --> DS_GEO --> GOALIE
    AST --> DS_STAR --> GOALIE
    PHY --> DS_PHYS --> GOALIE
    BIO --> DS_BIO --> GOALIE
    CHE --> DS_CHE --> GOALIE
```

---

## 🖋️ Visual & Diffusion Datasets

### [`itslenoid/comic-illustration-dataset`](https://huggingface.co/datasets/itslenoid/comic-illustration-dataset)

A curated collection of **86 high-contrast monochrome comic and graphic novel illustrations** paired with dense, natural-language captions—engineered specifically for **Text-to-Image Style LoRA training** on FLUX.2, FLUX.1, and SDXL.

<div align="center">
  <img src="https://huggingface.co/itslenoid/flux2-klein-4b-comic-lora/resolve/main/example-output.png" alt="Comic Illustration LoRA Example Output" width="600" />
  <br />
  <sub><em>Sample generation from the downstream <a href="https://github.com/project-kingmaker/flux2-klein-4b-comic">flux2-klein-4b-comic</a> LoRA trained on this dataset.</em></sub>
</div>

#### How It Was Created
This dataset was engineered end-to-end using [**`project-kingmaker/imaginator`**](https://github.com/project-kingmaker/imaginator) on consumer **Apple Silicon (16 GB unified RAM)** without cloud GPUs:
1. **Automated Image Preprocessing**: Square center-cropping, 512×512 resolution scaling, grayscale/tonal normalization, and collision-free batch management.
2. **Zero-OOM VLM Auto-Captioning**: Uses `imaginator`'s token-reduction pipeline (pre-scaling visual inputs from ~1,000 tokens down to ~100, cutting peak VRAM from >8 GB to **1.2 GB**) to generate rich structural descriptions.
3. **Dual Trainer Compatibility**: Packaged with both `metadata.jsonl` (standard Hugging Face `ImageFolder` format) and synchronized `captions/*.txt` files (ready for Kohya_ss / AI-Toolkit), prefixed with a configurable `[TRIGGER]` token.

#### Downstream Project Kingmaker Models
Training with this dataset powers the [**`project-kingmaker/flux2-klein-4b-comic`**](https://github.com/project-kingmaker/flux2-klein-4b-comic) repository and its four Hugging Face releases:
- [`itslenoid/flux2-klein-4b-comic-lora`](https://huggingface.co/itslenoid/flux2-klein-4b-comic-lora) — Dynamic safetensors LoRA adapter (~99 MB)
- [`itslenoid/flux2-klein-4b-comic-fused-1x`](https://huggingface.co/itslenoid/flux2-klein-4b-comic-fused-1x) — Standalone fused weights (1.0× scale)
- [`itslenoid/flux2-klein-4b-comic-fused-1.5x`](https://huggingface.co/itslenoid/flux2-klein-4b-comic-fused-1.5x) — Standalone fused weights (1.5× scale)
- [`itslenoid/flux2-klein-4b-comic-fused-2x`](https://huggingface.co/itslenoid/flux2-klein-4b-comic-fused-2x) — Standalone fused weights (2.0× scale)

---

## 🎷 Audio & Music Datasets

### [`itslenoid/jazz-lofi`](https://huggingface.co/datasets/itslenoid/jazz-lofi)

A theory-first collection of **120 studio-rendered lo-fi jazz instrumentals** (**48 kHz, stereo, 320 kbps MP3**) spanning all **12 major and 12 minor keys** across **5 sub-genres** (*Rainy Rhodes Chill*, *Midnight Study Beats*, *Noir Minor Lo-Fi*, *Neo-Soul & Jazz Hop*, and *Reharmonized Tape Loops*).

#### How It Was Created
This dataset was generated end-to-end using [**`synthetic-conductor`**](https://github.com/delta-orchid/synthetic-conductor), an agent-first generative music pipeline:
1. **Harmony & Theory Design**: [**Time Circle**](https://github.com/delta-orchid/time-circle) MCP defines key signatures, chord progressions (`maj7`/`min7`/`9th`/`11th` voicings, `ii–V–I` turnarounds, tritone substitutions), BPM, and swing percentage.
2. **DAW Automation & Rendering**: [**LivePilot**](https://github.com/dreamrec/LivePilot) MCP drives **Ableton Live 12** using a consistent **Warm Lo-Fi Trio** (Rhodes electric piano, muted bass, brushed lo-fi drums).
3. **Structured Metadata**: Packaged in native Hugging Face **AudioFolder** (`metadata.jsonl`) format with natural-language `caption` prompts, `key`, `mode`, `bpm`, `swing_pct`, `instruments`, and `mood` tags under an **MIT License**.

---

## 🌐 Hierarchical Semantic Benchmarks

The six tabular/vector benchmarks under `itslenoid/datasets` share a unified **3-tier hierarchical taxonomy** and **1,024-dimensional dense semantic embeddings** (`qwen3-embedding:0.6b`, `float32`), stored in clean **Apache Parquet** format for instant loading via `datasets`, `pandas`, or `polars`.

### How They Were Created
Each benchmark was synthesized and curated by its corresponding open-source computational laboratory in [**Project Cinderblock**](https://github.com/project-cinderblock):
- **Core Stack**: Ruby on Rails 8.1, PostgreSQL with `pgvector` (HNSW `vector_cosine_ops` indexing), Solid Queue background orchestration, and `RubyLLM`.
- **Multi-Agent Discovery & Clustering**: Autonomous agents populate 3-tier domain taxonomies, run **15-level agglomerative graph clustering**, and normalize thematic tags.
- **Dense Vector Enrichment**: 100% embedding coverage across primary entities using `qwen3-embedding:0.6b` (1,024-dim cosine-ready vectors), exported as multi-config Parquet splits.

### Dataset Breakdown

1. **[`itslenoid/comparative-mythology`](https://huggingface.co/datasets/itslenoid/comparative-mythology)** *(via [`project-cinderblock/syncretica`](https://github.com/project-cinderblock/syncretica))*
   - **Taxonomy**: `Pantheons (78)` → `Gods / Deities (1,173)` → `Myth Collections (1,166)`
   - **Configs**: `default`, `pantheons`, `gods`, `myths`
   - **Use Cases**: Cross-cultural archetype retrieval, motif clustering, comparative theology QA.

2. **[`itslenoid/political-geography`](https://huggingface.co/datasets/itslenoid/political-geography)** *(via [`project-cinderblock/statesman`](https://github.com/project-cinderblock/statesman))*
   - **Taxonomy**: `Continents (7)` → `Sovereign Nations (195)` → `Global Cities (1,622)`
   - **Configs**: `default`, `continents`, `countries`, `cities`
   - **Use Cases**: Geopolitical counterpart resolution, urban economics RAG (**2,866** normalized municipal/geopolitical tags), hierarchical classification.

3. **[`itslenoid/stellar-cartography`](https://huggingface.co/datasets/itslenoid/stellar-cartography)** *(via [`project-cinderblock/astronomer`](https://github.com/project-cinderblock/astronomer))*
   - **Taxonomy**: `Cosmic Structures (28)` → `Star Systems (109)` → `Celestial Bodies (877)`
   - **Use Cases**: Astronomical entity resolution, exoplanet/stellar neighborhood similarity search, scientific RAG.

4. **[`itslenoid/particle-physics`](https://huggingface.co/datasets/itslenoid/particle-physics)** *(via [`project-cinderblock/physicist`](https://github.com/project-cinderblock/physicist))*
   - **Taxonomy**: `Particle Groups (9)` → `Subatomic Particles (151)` → `Quantum States (1,238)`
   - **Configs**: `default`, `particle_groups`, `subatomic_particles`, `quantum_states`
   - **Use Cases**: High-energy phenomenology, Standard Model & quantum number taxonomy retrieval, scientific RAG.

5. **[`itslenoid/organismal-biology`](https://huggingface.co/datasets/itslenoid/organismal-biology)** *(via [`project-cinderblock/biologist`](https://github.com/project-cinderblock/biologist))*
   - **Taxonomy**: `Biomes (16)` → `Species (623)` → `Organisms (4,806)`
   - **Configs**: `default`, `biomes`, `species`, `organisms`
   - **Use Cases**: Ecological counterpart resolution, hierarchical taxonomic retrieval, niche & trait clustering, biological RAG.

6. **[`itslenoid/computational-chemistry`](https://huggingface.co/datasets/itslenoid/computational-chemistry)** *(via [`project-cinderblock/chemist`](https://github.com/project-cinderblock/chemist))*
   - **Taxonomy**: `Chemical Classes (61)` → `Molecules (1,198)` → `Functional Groups (8,794)`
   - **Configs**: `default`, `chemical_classes`, `molecules`, `functional_groups`
   - **Use Cases**: Functional group counterpart resolution, hierarchical chemical retrieval, cross-class reactivity & medicinal chemistry RAG.

### Connecting to Project Kingmaker LLM Workflows
These structured benchmarks pair naturally with [**`project-kingmaker/llm-goalie`**](https://github.com/project-kingmaker/llm-goalie) for local Apple Silicon LLM engineering—serving as held-out evaluation corpora, RAG retrieval indices, or source material for synthetic instruction-tuning and LoRA/DoRA hyperparameter sweeps (alongside domain fine-tuning projects like [**`project-kingmaker/llama3.2-3b-ninjutsu`**](https://github.com/project-kingmaker/llama3.2-3b-ninjutsu)).

---

## ⚡ Python Quickstart

Install the Hugging Face `datasets` library:

```bash
pip install datasets
```

### Load the Comic Illustration Dataset (Vision / LoRA)

```python
from datasets import load_dataset

ds = load_dataset("itslenoid/comic-illustration-dataset", split="train")
sample = ds[0]

print(sample["image_id"])
print(sample["text"])  # "[TRIGGER], comic illustration, monochrome ink style. ..."
sample["image"].show()
```

### Load the Lo-Fi Jazz Audio Dataset (Text-to-Audio / MIR)

```python
from datasets import load_dataset

jazz = load_dataset("itslenoid/jazz-lofi", split="train")
track = jazz[0]

print(f"{track['key']} {track['mode']} @ {track['bpm']} BPM — {track['caption']}")
```

### Load a Hierarchical Semantic Benchmark (Parquet + 1,024-dim Vectors)

```python
import numpy as np
from datasets import load_dataset

# Load a specific tier config (e.g., "cities", "gods", or "default")
cities = load_dataset("itslenoid/political-geography", "cities", split="train")
print(f"Loaded {len(cities)} cities with {len(cities[0]['embedding'])}-dim vectors")

# Example: Cosine similarity search against the first record
embeddings = np.array(cities["embedding"], dtype=np.float32)
norms = np.linalg.norm(embeddings, axis=1, keepdims=True)
normalized = embeddings / np.clip(norms, 1e-12, None)

scores = normalized @ normalized[0]
top_k = np.argsort(-scores)[:5]
for idx in top_k:
    print(f"{scores[idx]:.4f} — {cities[int(idx)]}")
```

---

## 🔗 Related Repositories

### Project Kingmaker (`github.com/project-kingmaker`)
- [**`imaginator`**](https://github.com/project-kingmaker/imaginator) — End-to-End FLUX.2 LoRA Training & Data Engineering Engine for Apple Silicon (created `comic-illustration-dataset`)
- [**`flux2-klein-4b-comic`**](https://github.com/project-kingmaker/flux2-klein-4b-comic) — High-contrast pen-and-ink comic diffusion model series trained on `comic-illustration-dataset`
- [**`llm-goalie`**](https://github.com/project-kingmaker/llm-goalie) — Automated synthetic data generation and LoRA/DoRA hyperparameter sweep & benchmarking toolkit for Apple Silicon
- [**`llama3.2-3b-ninjutsu`**](https://github.com/project-kingmaker/llama3.2-3b-ninjutsu) — Locally hosted fine-tuned coaching models built with `llm-goalie`

### Project Cinderblock (`github.com/project-cinderblock`)
- [**`syncretica`**](https://github.com/project-cinderblock/syncretica) — Comparative mythology computational platform (generated `comparative-mythology`)
- [**`statesman`**](https://github.com/project-cinderblock/statesman) — Political geography & urban economics laboratory (generated `political-geography`)
- [**`astronomer`**](https://github.com/project-cinderblock/astronomer) — Astrophysics & stellar cartography laboratory (generated `stellar-cartography`)
- [**`physicist`**](https://github.com/project-cinderblock/physicist) — Particle physics & quantum states laboratory (generated `particle-physics`)
- [**`biologist`**](https://github.com/project-cinderblock/biologist) — Organismal biology & ecology laboratory (generated `organismal-biology`)
- [**`chemist`**](https://github.com/project-cinderblock/chemist) — Computational chemistry & organic synthesis laboratory (generated `computational-chemistry`)

### Delta Orchid & Audio Tooling
- [**`synthetic-conductor`**](https://github.com/delta-orchid/synthetic-conductor) — Agent-first generative music pipeline (created `jazz-lofi`)
- [**`time-circle`**](https://github.com/delta-orchid/time-circle) — Harmony, progression, and swing engine

---

## 📄 License

- **`comic-illustration-dataset`**, **`comparative-mythology`**, **`political-geography`**, **`stellar-cartography`**, **`particle-physics`**, **`organismal-biology`**, and **`computational-chemistry`** are released under the [**Apache 2.0 License**](https://opensource.org/licenses/Apache-2.0).
- **`jazz-lofi`** is released under the [**MIT License**](https://opensource.org/licenses/MIT).
