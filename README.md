# 🌐 RitualOps
RitualOps is the operational, tooling, and agent orchestration layer for the Ritual React ecosystem.

## Purpose
RitualOps provides:
- Agent specifications (Claude, Gemini, internal agents)
- Recon tools for scanning repositories
- UI extraction tools
- GitHub inspection tooling
- Foundations for the Universal Data Layer (UDL)

RitualOps does NOT store results.  
All outputs are written to the RDX repository.

## Directory Structure
RitualOps/
├── AGENT_SPECS/ # Agent governance documents
├── TOOLS/ # Recon tools, UI extractors, GitHub utilities
├── DOCS/ # Additional RitualOps documentation
└── README.md

markdown
Copy code

## Workflow
1. Agents read specs in `AGENT_SPECS/`
2. Tools execute recon or extraction
3. Results are written into the RDX repository
4. Agents and developers review outputs inside RDX
5. Repo organization decisions flow from RDX analysis

RitualOps is **stateless**.  
RDX is the **state layer**.

## Multi-Agent Execution
Recommended setup:
- Terminal A → Claude
- Terminal B → Gemini
- Terminal C → Vincent

Each agent may generate their own analysis into RDX.
