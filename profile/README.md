# BIM Guard

**OpenBIM compliance, ISO 19650 CDE governance, and automated building code checking.**

BIM Guard bridges buildingSMART OpenBIM standards (IFC, IDS, bSDD, BCF, openCDE) with traceable regulatory document ingestion and deterministic compliance engines.

---

## Team

- **Malak Yaseen**
- **Osama Ata** ([ORCID](https://orcid.org/0009-0006-2951-5712))

---

## Repositories

| Repository | Visibility | Purpose |
| --- | --- | --- |
| [`bim-guard`](https://github.com/bim-guard/bim-guard) | Public | Core platform: FastAPI API gateway, Svelte 5 SPA, ISO 19650 CDE state machine, buildingSMART integrations, Docling/DocLang ingestion, deterministic architectural engines (`ARCH-EGRESS-001`, `ARCH-SPATIAL-001`), Digital Inspector, and MCP server. |
| [`bim-guard-evaluation`](https://github.com/bim-guard/bim-guard-evaluation) | Public | Empirical evaluation harnesses, linguistic NLP annotation (`nlp_annotation/`, DocLang v0.7 XML), extraction/confusion-matrix scoring (`eval/`), and claims-to-evidence validation (`research/CLAIMS.md`, `LIMITATIONS.md`). |
| `bim-guard-test-models` | Private | Curated, SHA-256-verified IFC test corpus (39 models across hospital, office, and industrial/lab categories) for regression and engine validation. |

---

## Architecture & Standards

| Domain | Technologies & Standards |
| --- | --- |
| **OpenBIM & CDE** | IFC (`ifcopenshell`, IFC2X3 / IFC4 / IFC4.3), IDS 0.9.6 / 1.0 (`ifctester`), bSDD, BCF REST API v2.1 / v3.0, openCDE, ISO 19650 |
| **Compliance & Knowledge** | NetworkX, RDFlib, pySHACL, Docling, DocLang, LlamaIndex, LangGraph, LiteLLM |
| **Platform & Data** | Python 3.12+, FastAPI, Supabase (PostgreSQL + RLS), Vite + Svelte 5 |

---

## Links

- **Platform:** [bim-guard.xyz](https://bim-guard.xyz)
- **Platform Docs:** [bim-guard.github.io/bim-guard](https://bim-guard.github.io/bim-guard/)
- **Evaluation Docs:** [bim-guard.github.io/bim-guard-evaluation](https://bim-guard.github.io/bim-guard-evaluation/)
