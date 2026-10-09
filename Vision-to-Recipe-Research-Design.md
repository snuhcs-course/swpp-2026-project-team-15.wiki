# Design Documentation

> **Archive note (2026-10-09):** This page preserves the Iteration 1 research design discussion that formerly occupied `Design-Documentation`. The current course design document is [[Design-Documentation]]. Treat the pipeline details here as candidates and simulated-benchmark findings.

> **Implementation note (2026-10-09):** The pipeline and ADRs below describe research candidates and target architecture. The Android prototype still uses mock data; the server flow has not been integrated. Benchmark scores in this Wiki come from simulated inputs and should not be interpreted as real-photo recognition results.

> **Team**: 15 (My Little Chef)
> **Topic**: Vision-to-Recipe Pipeline Architecture & Technical Decisions

---

## 3. Vision-to-Recipe Pipeline Architecture & Technical Decisions

> *For the comprehensive benchmark suite methodology, raw JSON data, and loss formulations, see the dedicated research report: [[Pipeline-Candidate-Comparative-Evaluation]].*

### 3.1 Architecture Overview & Data Flow
The vision-to-recipe pipeline bridges mobile camera imagery with safe, realistic meal recommendation through four deterministic stages:

```mermaid
flowchart LR
    A["Camera Image"] -->|"Gemini 1.5 Flash-8B"| B["Open-Vocab Tags<br/>(BBox omitted, 45 tok)"]
    B -->|"FastEmbed MiniLM + P2 Adapter"| C["Canonical ID Resolution<br/>(In-Memory 0.768 MB)"]
    C -->|"Figma Client UI"| D["Tag Chip Review<br/>(1-Tap Confirm/Delete)"]
    D -->|"Deterministic Check"| E["Allergen Safe Subset<br/>(ci.allergens ∩ U_A = ∅)"]
    E -->|"P4 Lexicographical DAG"| F["Ranked Recipe Cards<br/>(Core >= 1 Prerequisite)"]
```

---

### 3.2 Key Architectural Decisions & Rationale (ADR)

1. **ADR 1: Open-Vocabulary Tag Ingestion over Spatial Bounding Boxes**
   * *Decision*: Discard spatial coordinate arrays ($[ymin, xmin, ymax, xmax]$) from VLM prompt/response.
   * *Rationale*: Evaluated against legacy YOLO/BBox (P0), omitting BBox reduces visual prompt token usage by **77.7% (202 $\to$ 45 tokens)**, slashing API latency and cost while improving Korean brand recognition recall from **0.0% to 100.0%**.
2. **ADR 2: In-Memory BLAS Matrix Multiplication over External Vector DB**
   * *Decision*: Store standardized ingredient embeddings ($500 \times 384$ float32, **0.768 MB**) directly in backend process RAM as a contiguous NumPy array.
   * *Rationale*: Eliminates external container infrastructure (Milvus/Qdrant) and network serialization overhead (saving $2 \sim 10\,\text{ms}$ per query). Similarity search completes in **$< 0.05\,\text{ms}$** via single BLAS dot-product.
3. **ADR 3: Learned Metric Adaptation for Culinary Sibling Disambiguation (P2)**
   * *Decision*: Train a lightweight $384 \times 384$ linear projection head ($W$) using InfoNCE contrastive loss with domain hard negatives (`국간장` vs `진간장`, `애호박` vs `단호박`).
   * *Rationale*: Pre-trained sentence transformers confuse culinary siblings (50.0% accuracy). P2 elevates sibling accuracy to **100.0%** in latent space without brittle string rules. The matrix is static (42 $\mu\text{s}$ CPU overhead); training set size does not impact runtime latency.
4. **ADR 4: Lexicographical Structural Utility over Arbitrary Float Weights (P4)**
   * *Decision*: Enforce a discrete prerequisite (`matched_core >= 1` for main meals) and rank recipes via strict relational tuple `(Category -> Feasibility -> Core Ratio -> Sub Ratio -> Pantry Ratio -> Missing Count)`.
   * *Rationale*: Eliminates arbitrary float weights (e.g., 0.6/0.3/0.1) and prevents "condiment spam" (recommending dipping sauce as a dinner meal), raising dinner cooking utility from **0.50 to 0.95**.
5. **ADR 5: Deferring Out-of-Vocabulary Clutter to Client Tag Chip UI (Rejection of P3)**
   * *Decision*: Avoid strict backend cosine rejection gating (P3) and route non-food clutter to the Figma "Ingredient Tag Chip Confirmation" screen.
   * *Rationale*: Empirical testing revealed scalar cosine thresholds on sentence embeddings fail to reliably classify food-ness, inadvertently dropping valid groceries (`깐마늘 500g`, `파프리카`) while letting clutter (`물티슈`) pass. The client UI's 1-tap delete chip provides a safe, transparent human-in-the-loop filter.

---

### 3.3 Prototype Exploration: What Worked vs. What Did Not Work
*(In compliance with SNU SWPP Iteration 1 Guidelines - Slide 19)*

| Component / Technique | Attempted Implementation | Outcome | Decision & Post-Mortem |
| :--- | :--- | :---: | :--- |
| **P0: Closed-Vocab BBox** | 15-class fixed detector + SQL `LIKE` | **Failed** | Collapsed on real brand packaging (Recall: 0.0%). Deprecated. |
| **P1: Open-Tag FastEmbed** | Gemini tags + in-memory 384-d vectors | **Success** | 100% brand recall, 77.7% token savings, 0 allergen violations. Adopted as base. |
| **P2: Metric Adapter** | InfoNCE contrastive projection head | **Success** | Sibling accuracy 50% $\to$ 100%. 0.768 MB static weights. Adopted. |
| **P3: Cosine Gating** | ROC-AUC calibrated threshold ($\tau = 0.8634$)| **Failed** | Dropped real groceries (`깐마늘`, `파프리카`). Standalone gating rejected. |
| **P4: Structural DAG** | Discrete prerequisite + lexicographical sort | **Success** | Utility 0.50 $\to$ 0.95 without magic numbers. Adopted. |
| **P5: Practical Fusion** | P1 Base + P2 Adapter + P4 DAG Sorter | **Success** | Combines 100% sibling acc + 0.95 utility in 15.64 ms. **Proposed production stack.** |

---

### 3.4 Production Candidates & Empirical Benchmark Summary

| Evaluation Dimension | Candidate A (Lean P1) | Candidate B (Practical Fusion P5) |
| :--- | :--- | :--- |
| **Component Stack** | VLM Tagging + FastEmbed + SQL | VLM + FastEmbed + P2 Adapter + P4 DAG Sort |
| **End-to-End Latency** | **11.99 ms** | **15.64 ms** (Real-time OK) |
| **Visual Prompt Tokens** | **45 tokens** | **45 tokens** (77.7% reduction vs baseline) |
| **Brand Package Recall** | **100.0%** | **100.0%** |
| **Sibling Confusable Acc** | 50.0% (User must correct chips) | **100.0% (Engine automatically resolves)** |
| **Dinner Cooking Utility** | 0.50 (Prone to condiment spam) | **0.95 (Core prerequisite strictly enforced)** |
| **Allergen Violations** | **0 (Guaranteed Safe)** | **0 (Guaranteed Safe)** |
| **Production Fit** | Fast integration baseline | **Recommended MVP Production Stack** |

---

### 3.5 Interface & API Data Contract (Backend to Mobile Client)

The vision ingestion endpoint emits a normalized JSON contract directly consumed by the Android/Figma Tag Chip screen:

```json
{
  "status": "success",
  "latency_ms": 15.64,
  "detected_mentions": [
    {
      "raw_text": "제주산 신선 흑돼지 삼겹살 500g",
      "canonical_id": 12,
      "canonical_name": "돼지고기",
      "role": "CORE",
      "confidence": 0.94,
      "allergens": []
    },
    {
      "raw_text": "백설 맑은 국간장 500ml",
      "canonical_id": 41,
      "canonical_name": "국간장",
      "role": "PANTRY",
      "confidence": 0.91,
      "allergens": ["대두", "밀"]
    }
  ],
  "client_action_required": "CONFIRM_TAG_CHIPS"
}
```
* **Client Hand-off**: The user sees `"돼지고기"` and `"국간장"` chips rendered on screen. Any non-food clutter can be removed with a single tap `[x]` prior to triggering the recipe recommendation query.
