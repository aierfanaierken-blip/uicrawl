# UI Crawl Framework

**Goal:** Agentic AI framework for autonomous UI crawling, feature extraction, and knowledge-base generation.

### Structure
- **orchestrator/** — TypeScript orchestrator talking to AgentKit + Redis
- **workers/** — TypeScript (crawl/fetch) and Python (parse/clean)
- **schemas/** — JSON Schema specs for artifacts
- **config/** — policy files and run profiles
- **tests/** — module-level smoke tests
- **docs/** — design notes + runbook