# MDEMG Research Roadmap

**Document Version:** 1.4
**Last Updated:** 2026-12-08
**Status:** Active Development - Workstreams 1 & 2 complete; Workstream 3 fine-tuning shipped (recursive retraining loop in progress)

---

## Vision Statement

Transform MDEMG from an inference-time memory augmentation system into a **native long-term persistent memory harness** for frontier AI models. The end goal is a memory system that:

1. Models are **trained on** (via extensive interaction examples in training data)
2. Provides **internal dialog** capabilities during inference
3. Stores **context-specific concepts** (not general knowledge LLMs already possess)
4. **Intercepts and corrects** agent outputs against organizational standards
5. Uses **hierarchical graph convolution** for generalized concept representations

---

## Architecture Overview

### Current State (Inference-Time Augmentation)

```
[LLM] ←── context injection ←── [MDEMG] ←── [Neo4j Graph]
  │                                              ↑
  └──────── save insights ─────────────────────→┘
```

### Target State (Native Memory Harness)

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Training Phase                                  │
│  [Base Model] + [Extensive MDEMG interaction examples]              │
│         ↓                                                           │
│  [Fine-tuned Model with native MDEMG understanding]                 │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                     Inference Phase                                 │
│                                                                     │
│  [Coding Agent] ──→ [MDEMG Interceptor] ──→ [Validated Output]      │
│        │                    │                                       │
│        ↓                    ↓                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    MDEMG Graph                               │   │
│  │  Layer 2: Concepts    ←── AGGREGATES ←── Hidden Layer        │   │
│  │  Layer 1: Hidden      ←── GENERALIZES ←── Base Data          │   │
│  │  Layer 0: Base Data   (raw observations, stylesheets, etc.)  │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Progress Summary

| Workstream | Status | Completion |
|------------|--------|------------|
| 1. Hidden Layer Architecture | **COMPLETE** | 100% |
| 2. Interceptor Agent | **COMPLETE** | 100% |
| 3. Training Data & Fine-Tuning | **SHIPPED** (`mdemg-llm-v1` in production) | Recursive retraining loop in progress |
| 4. Research & Funding | In Progress | 10% |

---

## Workstream 1: Hidden Layer Architecture (MDEMG Core) ✅ COMPLETE

### Implementation Summary

All phases of the hidden layer architecture have been implemented:

| Phase | Description | Status |
|-------|-------------|--------|
| 1.1 | Layer Infrastructure | ✅ Complete |
| 1.2 | Hidden Node Creation (DBSCAN Clustering) | ✅ Complete |
| 1.3 | Forward Pass (Base → Hidden → Concept) | ✅ Complete |
| 1.4 | Backward Pass (Concept → Hidden → Base) | ✅ Complete |
| 1.5 | Context-Dependent Coexistence | ✅ Complete |
| 1.6 | Consolidation CLI Integration | ✅ Complete |

### Files Created/Modified

**Schema & Types:**

- `mdemg_build/migrations/V0005__hidden_layer_support.cypher` - Schema migration
- `mdemg_build/service/internal/domain/types.go` - Updated MemoryNode struct

**Configuration:**

- `mdemg_build/service/internal/config/config.go` - Hidden layer config options

**Hidden Layer Service:**

- `mdemg_build/service/internal/hidden/types.go` - Type definitions
- `mdemg_build/service/internal/hidden/clustering.go` - DBSCAN implementation
- `mdemg_build/service/internal/hidden/service.go` - Message passing service

**CLI Integration:**

- `mdemg_build/service/cmd/consolidate/main.go` - Updated with hidden layer flags

### New Configuration Options

```bash
HIDDEN_LAYER_ENABLED=true           # Feature toggle
HIDDEN_LAYER_CLUSTER_EPS=0.3        # DBSCAN epsilon
HIDDEN_LAYER_MIN_SAMPLES=3          # DBSCAN min samples
HIDDEN_LAYER_MAX_HIDDEN=100         # Max hidden nodes per run
HIDDEN_LAYER_FORWARD_ALPHA=0.6      # Forward pass current weight
HIDDEN_LAYER_FORWARD_BETA=0.4       # Forward pass aggregated weight
HIDDEN_LAYER_BACKWARD_SELF=0.2      # Backward pass self weight
HIDDEN_LAYER_BACKWARD_BASE=0.5      # Backward pass base weight
HIDDEN_LAYER_BACKWARD_CONC=0.3      # Backward pass concept weight
```

### CLI Usage

```bash
# Full hidden layer pipeline
go run ./cmd/consolidate --space-id my-project --hidden-layer --dry-run=false

# Individual operations
go run ./cmd/consolidate --space-id my-project --hidden-layer --cluster-only
go run ./cmd/consolidate --space-id my-project --hidden-layer --forward-only
go run ./cmd/consolidate --space-id my-project --hidden-layer --backward-only

# Combined with legacy consolidation
go run ./cmd/consolidate --space-id my-project --legacy --hidden-layer
```

### Technical Details

See `docs/HIDDEN_LAYER_SPEC.md` for full technical specification including:

- Message passing algorithms
- DBSCAN clustering parameters
- Forward/backward pass formulas
- Layer traversal for retrieval

---

## Workstream 2: Interceptor Agent (aci-claude-go) ✅ COMPLETE

### Status: COMPLETE

Interceptor pattern (detect → correct → iterate → learn) implemented across 5 components: Jiminy Guide (pre-action), Guardrail Validate + pre-bash-check (during-action), Jiminy Evaluate (post-action), EffectivenessTracker (feedback), SignalLearner + RSIC SK1 (Hebbian learning loop).

### Problem Statement

Current architecture injects memory context *before* agent execution. We need to also validate and correct agent output *after* execution against organizational standards stored in MDEMG.

### Solution: MDEMG Interceptor Agent

An agent that:

1. Intercepts raw agent output (code, thoughts)
2. Queries MDEMG for relevant concepts/standards
3. Compares output against standards using LLM
4. Generates corrections if deviations detected
5. Facilitates the "internal dialog" by recording the interaction

### Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Orchestrator                                 │
│                                                                     │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────┐    ┌──────┐ │
│  │ Planner  │───→│  Coder   │───→│ MDEMG Interceptor│───→│Output│ │
│  └──────────┘    └──────────┘    └──────────────────┘    └──────┘ │
│       │               │                   │                        │
│       │               │                   │                        │
│       ↓               ↓                   ↓                        │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                         MDEMG                                │  │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │  │
│  │  │Concepts │  │ Hidden  │  │  Base   │  │ Dialog  │        │  │
│  │  │(rules)  │  │(patterns)│ │ (data)  │  │(thoughts)│        │  │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘        │  │
│  └─────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Implementation Plan

See `docs/INTERCEPTOR_DESIGN.md` for full design specification.

**Phase 2.1: Interceptor Agent Design** ✅ Complete

- [x] Define InterceptorAgent interface
- [x] Define InterceptionResult and Deviation types
- [x] Define configuration options

**Phase 2.2: Interceptor Implementation** ✅ Complete

- [x] Implement MDEMG query for relevant concepts
- [x] Implement LLM-based deviation detection
- [x] Implement correction generation
- [x] Implement internal dialog recording

**Phase 2.3: Orchestrator Integration** ✅ Complete

- [x] Add interception point after coder returns
- [x] Add configuration for interception behavior
- [ ] Implement revision loop (TODO: feedback loop with counter)

### Files Created (aci-claude-go)

> **Historical:** `aci-claude-go` was the original host project and is superseded. The interceptor pattern now runs inside MDEMG itself (see the status above and `docs/architecture/01_Architecture.md`). The file list below is kept as a record.

- `internal/interceptor/types.go` - Type definitions for interceptor
- `internal/interceptor/interceptor.go` - Interceptor interface and implementation
- Updated `internal/agent/types.go` - Added AgentTypeInterceptor
- Updated `internal/config/config.go` - Added interceptor configuration
- Updated `internal/orchestrator/orchestrator.go` - Integrated interceptor into pipeline

### Post v1.2 Updates (2026-04-09)

- Jiminy effectiveness investigation completed (v0.7.0-v0.7.1): feedback loop restored, outcome classifier fixed, negation detection deferred to LLM
- J17 tier promotion validated T3→T2→T1 in 15 cycles (v0.7.2)
- Code comprehension feedback loop added (v0.7.4, feature-gated)

---

## Workstream 3: Training Data & Model Fine-Tuning ✅ SHIPPED

### Status: SHIPPED (`mdemg-llm-v1` in production; recursive retraining loop in progress)

Complete LoRA fine-tuning pipeline delivered in PRs #217-250:
- TSDB interaction recording: 16 LLM consumers, all recording
- Export + curation pipeline: quality_filter, format_converter, dataset_versioner
- Training pipeline: train_ft.py, evaluate_ft.py, regression_gate.py, quantize_deploy.py
- Teacher distillation: teacher_distill.py, reward_functions.py (21 GRPO functions)

First training cycle completed (Phase 5 SFT, 2026-04-22 → 2026-04-23). Production model `mdemg-llm-v1` is a single-tier LoRA (rank 32, α 64, 7 dense target modules) on dense `mlx-community/Qwen3-14B-4bit`, served as GGUF Q5_K_M by llama-server on `127.0.0.1:8102` since the Phase 13.5 runtime cutover (2026-05-03). Current aggregate: 0.9188 (APE-REFLECT-EVAL-REFRESH-001, 2026-07-21).

Remaining: the recursive retraining loop (Phases 6, 7 and 9; see `docs/development/ft-lora/00_README_v2.md`). The next retrain is gated: PHASE-4B-GATE-DECISION-001 (2026-09-11) deferred it because the follow-rate ceiling is not classifier-quality-bound.

### Phases

**Phase 3.1: Interaction Logging** - COMPLETE (PRs #217-219, #253)

- Structured TSDB recording for all 16 LLM consumers
- Export in training-ready format (JSONL) via `mdemg data export`
- Privacy scrubbing via SanitizeResponse

**Phase 3.2: Synthetic Data Generation** - COMPLETE (FT-LORA-DATA, 2026-04-22)

- Mixed-teacher synthesis via `neural/training/distill_driver.py`
- Synthetic rows mixed with real interaction logs (Tier 1: 2,501 real + 999 synthetic)
- Balanced, stratified and SHA-pinned into the Phase 5 SFT datasets

**Phase 3.3: Fine-Tuning Pipeline** - COMPLETE (PRs #246-250)

- Base model: dense `mlx-community/Qwen3-14B-4bit` (the Qwen3.6-35B-A3B MoE target was abandoned 2026-04-22: the Metal 499K MTLResource ceiling on M5 Max blocks MoE LoRA backward passes)
- Training: LoRA fine-tuning with MLX on Apple Silicon
- Serving: GGUF Q5_K_M via llama.cpp llama-server (replaced vllm-mlx / mlx_lm.server at the Phase 13.5 cutover)
- Evaluation: per-task scoring, regression gate, deployment pipeline

### Post v1.2 Updates (2026-04-09)

- FT plan updated to v4.0: tool-use architectural constraint, curated dataset pipeline, Jiminy quality signals
- LoRA training pipeline validated E2E (train, evaluate, gate, quantize, deploy)
- Collection campaign running since v0.5.3
- Default LLM migrated from gpt-5-nano to gpt-4.1-nano (v0.7.2)

---

## Workstream 4: Research & Funding

### Status: In Progress

### X Post Drafts

See `docs/XAI_POST_DRAFTS.md` for prepared posts targeting xAI/Elon Musk for compute funding.

### Potential Grant Programs

| Program | Focus | Relevance |
|---------|-------|-----------|
| NSF AI Institutes | Continual learning | Memory persistence |
| DARPA L2M | Lifelong Learning Machines | Directly relevant |
| ONR Science of AI | Fundamental research | Memory architectures |
| ARO AI | Cognitive architectures | Internal dialog |
| Simons Foundation | Fundamental research | Theoretical foundations |
| Allen Institute for AI | Applied AI research | Practical systems |

---

## Related Documentation

| Document | Location | Description |
|----------|----------|-------------|
| Hidden Layer Spec | `docs/HIDDEN_LAYER_SPEC.md` | Technical specification |
| Interceptor Design | `docs/INTERCEPTOR_DESIGN.md` | Interceptor architecture |
| X Post Drafts | `docs/XAI_POST_DRAFTS.md` | Funding outreach |
| Claude Mem Guide | `docs/CLAUDE_MEM_GUIDE.md` | Claude-mem integration |

---

## Changelog

| Date | Version | Changes |
|------|---------|---------|
| 2026-01-21 | 1.0 | Initial roadmap created |
| 2026-01-21 | 1.1 | Updated with Phase 1 completion, added progress summary |
| 2026-01-21 | 1.2 | Phase 2 (Interceptor) implementation complete in aci-claude-go |
| 2026-04-09 | 1.3 | Post v1.2 updates: Jiminy arc, FT plan v4.0, LLM migration, WS3 progress to 92% |
| 2026-12-08 | 1.4 | WS3 corrected to shipped state: dense Qwen3-14B base (MoE abandoned 2026-04-22), first training cycle done, Phase 3.2 synthesis complete, llama-server runtime; aci-claude-go marked historical |
