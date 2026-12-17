Legal Case Precedent Briefing Assistant
An AI-powered, multi-agent legal research prototype that transforms a structured case fact sheet into an organised legal brief supported by relevant judicial precedents. Built with Python and Microsoft Agent Framework, the system combines hybrid Retrieval-Augmented Generation (RAG), collaborative agent memory, adversarial argument generation, and citation verification in a debate-and-compiler workflow.
Academic demonstration only — not legal advice. The fact sheets use fictional parties and scenarios. The local corpus contains paraphrased teaching summaries of 50 publicly reported English tort and contract judgments; it is not a collection of official law reports. Always verify authorities against authoritative legal sources.

Overview
Given a case fact sheet, the application:
1. Extracts parties, chronology, claims, and legally relevant facts.
2. Identifies potential legal issues and their doctrines.
3. Searches a local judgment corpus for relevant supporting and opposing authorities.
4. Runs a structured debate between agents representing opposing perspectives.
5. Compiles the discussion into a concise brief and validates its citations.
6. Saves the brief, debate transcript, shared issue board, and execution trace.
The application supports a deterministic offline mode that requires no API key, as well as optional LLM-backed execution through supported providers.
Key Features
- Five specialised agents: Fact Extractor, Precedent Retrieval, Argument, Counter-Argument, and Brief Compiler.
- Debate-based workflow: opposing agents develop arguments, respond to each other's points, and can raise additional issues for retrieval.
- Hybrid RAG: combines BM25 keyword retrieval with Latent Semantic Analysis (LSA) over TF-IDF vectors.
- Doctrine-aware retrieval: uses legal-doctrine metadata to adjust relevance ranking.
- Shared issue board: a blackboard-style memory where agents record issues, authorities, positions, notes, and an attributed event history.
- Citation guard: checks passage references, fact references, and case names against the local corpus; unverifiable claims or citations are removed from the final brief.
- Structured outputs: generates Markdown and JSON briefs, debate transcripts, issue-board snapshots, and execution traces.
- Evaluation framework: measures precedent recall, citation existence, and claim citation coverage against known relevant authorities.
- Provider flexibility: offline baseline or optional model integration with Microsoft Foundry, OpenAI, Azure OpenAI, Anthropic, and Ollama-compatible endpoints.
System Architecture
```mermaid
flowchart TD
    A[Case fact sheet] --> B[Fact Extractor]
    B --> C[Precedent Retrieval]
    C --> D[Argument Agent]
    D --> E[Counter-Argument Agent]
    E -->|Next debate round| D
    D -->|New issue requires research| C
    E -->|New issue requires research| C
    E --> F[Brief Compiler]
    F --> G[Citation Guard]
    G --> H[Verified legal brief]

    I[(Judgment corpus)] --> C
    J[(Shared issue board)] <--> B
    J <--> C
    J <--> D
    J <--> E
    J <--> F
```
Agent Responsibilities
Agent	Responsibility
Fact Extractor	Reads the fact sheet and produces structured parties, dated events, claims, and referenced facts.
Precedent Retrieval	Retrieves and ranks relevant judgments and passages for the open issues. In LLM mode, it can reformulate searches while retaining the hybrid retrieval shortlist.
Argument Agent	Develops the client's position using supporting authorities and records issue-specific arguments.
Counter-Argument Agent	Develops the opposing position, challenges arguments, distinguishes authorities, and can raise additional defence issues.
Brief Compiler	Consolidates both sides, prepares issue assessments and conclusions, and sends the result through citation validation.
The debate workflow is implemented with Microsoft Agent Framework's Workflow and WorkflowBuilder. Debate rounds are configurable; the default is two. When an agent introduces a new issue, the workflow can return to precedent retrieval before continuing the debate.
Retrieval and Shared Memory
Hybrid retrieval
The retrieval index operates over 50 judgments and 150 passages in data/corpus/judgments.json.
- BM25 helps identify exact legal terminology and keyword matches.
- LSA applies truncated Singular Value Decomposition (SVD) to TF-IDF vectors to identify semantically related wording without downloading an embedding model.
- The normalised retrieval signals are fused using a 0.6 / 0.4 weighting and aggregated at judgment level.
- An optional doctrine metadata boost (default 0.35) adjusts ranking using the issue's legal doctrine. Set it to 0 to disable the boost.
The doctrine taxonomy provides a shared vocabulary for issue identification and authority stances, including supporting (pro), opposing (contra), and mixed authorities.
Shared issue board
All agents can read and update a shared issue board. It stores issue questions, doctrine labels, candidate precedents, supporting and opposing positions, debate notes, assessments, and an event log attributing updates to agents. This makes the evolution of the analysis inspectable after a run.
Citation Validation
The project uses references such as J06:p3 for a judgment passage, J06 for a judgment, and F2 for a fact-sheet paragraph. The citation checker validates structured references, inline references, and case names against the local corpus.

Before writing the final brief, the citation guard removes unverifiable references and claims that no longer have a valid citation. Validation is limited to whether a source exists in this project's local dataset; it does not establish that a legal proposition is authoritative, current, correctly interpreted, or applicable to a real dispute.
Technology Stack
- Language: Python 3.10+
- Agent orchestration: Microsoft Agent Framework (agent-framework-core)
- Data validation and schemas: Pydantic
- Retrieval: BM25, TF-IDF, Truncated SVD / LSA, NumPy
- CLI and terminal output: argparse, Rich
- Testing: Pytest
- Optional model integrations: OpenAI, Microsoft Foundry, Azure OpenAI, Anthropic Claude, and Ollama / OpenAI-compatible endpoints
Project Structure
.
├── data/
│   ├── corpus/
│   │   └── judgments.json          # 50 judgments and 150 passages
│   ├── fact_sheets/                # 8 synthetic case fact sheets
│   └── eval/
│       └── gold.json               # Known relevant precedents for evaluation
├── docs/
│   ├── Legal_Case_Precedent_Briefing_Assistant_Report.pdf
│   └── Legal_Case_Precedent_Briefing_Assistant.pptx
├── outputs/                        # Example generated briefs and evaluation runs
├── src/legal_brief/
│   ├── agents/                     # Five agent implementations and shared base
│   ├── orchestration/              # Debate workflow
│   ├── retrieval/                  # Hybrid retrieval index
│   ├── memory/                     # Shared issue board
│   ├── evaluation/                 # Evaluation metrics and runner
│   ├── citations.py                # Citation checking and guard
│   ├── doctrines.py                # Doctrine taxonomy and issue detection
│   ├── tools.py                    # Agent tools
│   ├── llm.py                      # Provider and structured-output integration
│   ├── models.py                   # Pydantic data models
│   ├── render.py                   # Output rendering
│   └── cli.py                      # Command-line interface
├── tests/                          # Automated test suite
├── .env.example                    # Example configuration
├── pyproject.toml
└── requirements.txt
Getting Started
1. Prerequisites
- Python 3.10 or later
- pip
- Internet access only if you need to install dependencies or use a hosted LLM provider
2. Clone the repository
git clone <your-repository-url>
cd LEGAL-CASE-PRECEDENT-BRIEFING-ASSISTANT
3. Create and activate a virtual environment
Windows (PowerShell):
python -m venv .venv
.venv\Scripts\Activate.ps1
macOS / Linux:
python3 -m venv .venv
source .venv/bin/activate
4. Install dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
The core dependencies are sufficient for offline execution. The requirements file also includes the OpenAI-compatible connector. For development and testing, install the test extra if needed:
pip install -e ".[dev]"
Usage
Run commands from the repository root with the virtual environment activated.
Generate a brief
python -m legal_brief brief data/fact_sheets/FS01_nair_v_brightwater.md --show
The generated files are written to outputs/FS01/ by default.
Evaluate all fact sheets
python -m legal_brief eval
Evaluate selected fact sheets only:
python -m legal_brief eval --only FS01,FS04
Skip the text-only retrieval ablation:
python -m legal_brief eval --no-ablation
Search the judgment corpus
python -m legal_brief search "advertisement reward money deposited to show sincerity" --doctrine offer_acceptance
List judgments in the corpus
python -m legal_brief corpus
Check an LLM provider connection
python -m legal_brief check
Useful runtime options
These options are available on the relevant CLI commands:
Option	Purpose	Default
--rounds	Number of debate rounds	2
--top-k	Number of precedents retrieved per issue	5
--boost	Doctrine metadata boost (0 disables it)	0.35
--provider	Select an LLM provider	Environment setting or offline
--model	Model or deployment name	Provider default / environment setting
--out	Change the output directory	outputs/
-v, --verbose	Show detailed agent-step logs	Off
You can also run the installed console command after pip install -e .:
legal-brief brief data/fact_sheets/FS01_nair_v_brightwater.md --show
Configure an LLM Provider (Optional)
The project runs without an LLM by default. To enable model-backed agents, copy the example environment file and fill in the variables for your selected provider:
# macOS / Linux
cp .env.example .env

# Windows PowerShell
Copy-Item .env.example .env
Set LLM_PROVIDER to one of the supported values:
Provider	LLM_PROVIDER	Required configuration
Offline baseline	offline	No API key required
Microsoft Foundry	foundry	FOUNDRY_ENDPOINT, FOUNDRY_API_KEY, and LLM_MODEL deployment name
OpenAI	openai	OPENAI_API_KEY and LLM_MODEL
Azure OpenAI	azure_openai	AZURE_OPENAI_ENDPOINT, AZURE_OPENAI_API_KEY, and LLM_MODEL deployment name
Anthropic Claude	anthropic	ANTHROPIC_API_KEY; install the preview connector below
Ollama / compatible endpoint	ollama	OLLAMA_BASE_URL and LLM_MODEL
For OpenAI, Azure OpenAI, and Ollama-compatible providers, install the connector if it is not already installed:
pip install "agent-framework-openai==1.18.0"
For Anthropic Claude, install the preview connector:
pip install --pre "agent-framework-anthropic==1.0.0b261030"
Then test the configuration:
python -m legal_brief check
Keep credentials private. Do not commit .env or API keys to source control. The repository includes .env.example for configuration reference.

If an LLM call fails or returns an invalid response, the corresponding agent can fall back to the deterministic baseline and record a warning. Set STRICT_LLM=true in .env to make LLM failures raise an error instead of silently falling back.
Generated Outputs
For a fact sheet with case ID FS01, the application creates outputs/FS01/ with the following files:
File	Description
brief.md	Readable legal brief with issues, arguments, authorities, assessments, conclusions, and citation checks.
brief.json	Structured representation of the compiled brief.
raw_brief.json	Compiler output before citation-guard corrections; useful for evaluation and auditing.
issue_board.json	Shared issue board, including agent contributions and event history.
debate.md	Debate transcript showing the agents' rounds and issue-board activity.
trace.json	Execution trace with extracted facts, agent steps, timings, warnings, and citation reports.
The repository also contains example outputs and evaluation reports under outputs/.
Evaluation
The evaluation dataset contains eight synthetic fact sheets, each paired with known relevant precedents in data/eval/gold.json. The scenarios cover topics including negligence, informed consent, unilateral offers, frustration, remoteness, exclusion clauses, consideration, and psychiatric harm.

The evaluation runner reports:
- Precedent recall: proportion of known relevant precedents retrieved and retained in the final brief.
- Citation existence: proportion of citations that resolve to a judgment passage or fact paragraph in the local corpus.
- Claim citation coverage: proportion of brief statements carrying at least one verified citation.
- Retrieval ablation: comparison with doctrine metadata boosting disabled.
The committed offline evaluation report records 100% macro precedent recall at retrieval and in the final brief, 100% citation existence, and 100% claim citation coverage for its eight test fact sheets. These are results on a small, project-specific dataset, not evidence of general legal-research accuracy. The fact sheets and gold authorities were designed around the included corpus, and citation existence verifies source identifiers rather than legal correctness.

LLM evaluation runs and their reports are also retained in outputs/ for comparison. Model-generated briefs can vary between runs; consult the corresponding report for the exact configuration, run, and metrics rather than assuming the offline figures apply to LLM mode.
Run Tests
python -m pytest -q
The test suite covers retrieval and corpus loading, fact extraction, citation validation and guarding, the end-to-end workflow, provider configuration, and the LLM execution path using a scripted chat client.
Limitations and Future Work
- The included corpus is small and consists of paraphrased summaries, not full official judgments.
- The offline baseline relies on doctrine tags and deterministic heuristics; it is intended as a reproducible baseline, not independent legal reasoning.
- Citation validation confirms that references exist in the local dataset. It does not verify the legal interpretation or current status of an authority.
- LLM output quality depends on the selected model and configuration; generated briefs require human review.
- Potential extensions include full-text judgment ingestion, paragraph-level source linking, embedding-based retrieval, reranking, stronger completeness checks for authorities, and evaluation of argument quality.
Project Documents
- [Project Report (PDF)](docs/Legal_Case_Precedent_Briefing_Assistant_Report.pdf)
- [Project Presentation (PPTX)](docs/Legal_Case_Precedent_Briefing_Assistant.pptx)
Disclaimer
This repository is an academic software project intended for learning, experimentation, and demonstration. It is not a substitute for a qualified lawyer, legal research service, or authoritative law report. Do not rely on its output for legal decisions or proceedings. Verify all legal authorities and propositions independently.
