# ClaimsMCP Repository Analysis Report

## 1. Repository Overview

### Executive summary

**ClaimsMCP** is a Python-based Model Context Protocol (MCP) server for extracting verifiable, decontextualized factual claims from text. It implements a four-stage Claimify-inspired pipeline: sentence splitting, verifiable-sentence selection, ambiguity resolution, and atomic claim decomposition. The system is intended for MCP-compatible clients such as Cursor or Claude Desktop and uses MCP sampling first when available, with OpenAI structured outputs as a fallback.

| Attribute | Assessment |
|---|---|
| Repository name | ClaimsMCP / Claimify claim extraction server |
| Purpose | Expose research-based factual claim extraction as a local MCP stdio server |
| Primary problem solved | Turning unstructured text into atomic, self-contained, fact-checkable claims |
| Intended users | Researchers, fact-checkers, developers using MCP clients, and teams building claim-verification workflows |
| Domain | AI-assisted research tooling, factual claim extraction, MCP integration |
| Maturity evidence | The documentation describes the project as production-ready, but the repository contains observable test and setup drift that lowers operational maturity |

The repository exists to operationalize the Claimify methodology from “Towards Effective Extraction and Evaluation of Factual Claims” as a local tool available through MCP. The implementation emphasizes structured outputs, prompt-governed LLM stages, resource storage for extracted claims, and prompt templates for downstream verification workflows.

## 2. Project Structure Analysis

### Tree view

```text
ClaimsMCP/
├── AGENTS.md
├── README.md
├── LICENSE
├── env.example
├── requirements.txt
├── setup.py
├── claimify_server.py
├── pipeline.py
├── llm_client.py
├── structured_models.py
├── structured_prompts.py
├── test_claimify.py
├── test_logging.py
├── test_mcp_tool.py
└── test_resources.py
```

### Significant files and responsibilities

| Path | Purpose | Relationships |
|---|---|---|
| `claimify_server.py` | MCP server entry point, tool/prompt/resource registration, stdio runtime, in-memory claim storage | Imports `LLMClient` and `ClaimifyPipeline`; exposes pipeline through MCP tools and resources |
| `pipeline.py` | Core extraction orchestration and stage flow | Imports prompts from `structured_prompts.py` and Pydantic schemas from `structured_models.py`; calls `LLMClient` for stage requests |
| `llm_client.py` | LLM communication layer for MCP sampling and OpenAI API fallback | Validates responses against Pydantic models; depends on `openai`, `mcp`, `pydantic`, environment variables |
| `structured_models.py` | Pydantic schemas for structured LLM responses | Used by `pipeline.py` and `llm_client.py` to validate stage outputs |
| `structured_prompts.py` | Large system prompts for selection, disambiguation, and decomposition | Consumed by `pipeline.py`; encodes much of the domain methodology |
| `README.md` | User-facing overview, installation, MCP client setup, prompt workflow documentation | Documents intended runtime and workflows |
| `AGENTS.md` | Agent-oriented project documentation and architecture notes | Reinforces architecture, configuration, and operational patterns |
| `requirements.txt` | Python runtime dependencies | Used by setup/install workflow |
| `setup.py` | Script-style environment bootstrapper, not Python packaging metadata | Installs dependencies, downloads NLTK data, creates `.env`, checks old prompt-file paths |
| `env.example` | Environment variable template | Documents OpenAI fallback, sampling token limits, retry count, logging configuration |
| `test_claimify.py` | Ad-hoc setup and basic functionality checks | Contains outdated imports for a non-existent `prompts` module |
| `test_logging.py` | Manual logging configuration check | Instantiates `LLMClient` and optionally verifies log-file output |
| `test_mcp_tool.py` | Manual pipeline extraction script | References `text_with_claims.txt`, which is not present in the repository |
| `test_resources.py` | Manual MCP integration/resource test | Starts the MCP server over stdio and calls `extract_claims` |

## 3. Technology Stack

### Languages

| Language | Evidence | Usage |
|---|---|---|
| Python 3.10+ | README and `setup.py` version check | All application, pipeline, server, and test scripts |

### Frameworks and libraries

| Technology | Usage |
|---|---|
| Model Context Protocol (`mcp`) | Server framework, stdio transport, tool/prompt/resource registration, sampling support |
| OpenAI Python SDK | Structured-output fallback through `beta.chat.completions.parse` |
| Pydantic v2 | Strict schema definitions and validation for LLM responses |
| NLTK | Sentence tokenization with `punkt_tab` / `punkt` |
| python-dotenv | Loads `.env` configuration |
| asyncio | Async MCP server and async pipeline execution |

### Infrastructure and deployment technologies

No Dockerfile, Kubernetes manifests, Terraform, cloud deployment configuration, or CI/CD workflows are present. Deployment evidence is limited to local Python execution via MCP stdio.

### Data technologies

There is no database, search engine, vector store, message broker, or persistent storage layer. Extracted claims are stored in process memory in dictionaries.

## 4. Architecture Analysis

### Architectural style

The repository is best characterized as a **modular MCP server with a sequential LLM pipeline architecture**. It is not a microservice system; it is a local stdio MCP process with clearly separated modules for protocol handling, pipeline orchestration, LLM access, schemas, and prompts.

### Component boundaries and dependency directions

```mermaid
flowchart LR
    MCPClient[MCP-compatible client] -->|stdio MCP tool call| Server[claimify_server.py]
    Server --> Pipeline[pipeline.py]
    Pipeline --> Prompts[structured_prompts.py]
    Pipeline --> Models[structured_models.py]
    Pipeline --> LLMClient[llm_client.py]
    LLMClient -->|primary when session exists| MCPSampling[MCP sampling]
    LLMClient -->|fallback| OpenAI[OpenAI structured outputs API]
    Server --> Store[In-memory claims_store / claim_index]
    Server --> Resources[MCP resources]
    Server --> PromptTemplates[MCP prompts]
```

### Design decisions observed

1. **Protocol layer separated from extraction logic**: `claimify_server.py` handles MCP concerns while `pipeline.py` handles extraction flow.
2. **Stage-specific structured schemas**: `structured_models.py` defines separate Pydantic response models for selection, disambiguation, decomposition, and claim objects.
3. **LLM provider access isolated**: `llm_client.py` encapsulates MCP sampling, OpenAI fallback, JSON extraction, retries, and logging.
4. **Prompt methodology centralized**: `structured_prompts.py` contains the stage prompts rather than scattering prompt text through pipeline logic.
5. **In-memory resources**: The server exposes extracted claims as MCP resources without adding a storage dependency.
6. **Stdio-first MCP runtime**: Logs are directed to stderr or file so stdout remains available for MCP protocol messages.

## 5. Execution Flow

### Startup flow

1. `claimify_server.py` sets the working directory to the script directory.
2. It loads `.env` from the script directory.
3. It creates an MCP `Server` instance named `claimify-extraction-server`.
4. It registers tools, prompts, and resource handlers using MCP decorators.
5. `main()` prints startup configuration to stderr.
6. The server starts over stdio with `stdio_server()` and `server.run()`.

```mermaid
sequenceDiagram
    participant OS as Python process
    participant Server as claimify_server.py
    participant Env as .env
    participant MCP as MCP stdio transport

    OS->>Server: python claimify_server.py
    Server->>Server: chdir to script directory
    Server->>Env: load_dotenv(.env)
    Server->>Server: create Server("claimify-extraction-server")
    Server->>Server: register tools/prompts/resources
    Server->>MCP: open stdio_server()
    MCP-->>Server: read/write streams
    Server->>MCP: server.run(...)
```

### Claim extraction flow

1. Client calls MCP tool `extract_claims` with `text_to_process` and optional `question`.
2. Server obtains the active MCP session for sampling support.
3. Server constructs `LLMClient(session=session)`.
4. Server constructs `ClaimifyPipeline(llm_client, question)`.
5. Pipeline splits input text into sentences with NLTK.
6. For each sentence, the pipeline builds a context window with up to five preceding and five following sentences.
7. Selection stage calls LLM and filters unverifiable sentences.
8. Disambiguation stage calls LLM and filters unresolved ambiguity.
9. Decomposition stage calls LLM and extracts final claim strings.
10. Pipeline de-duplicates claims.
11. Server stores the aggregate extraction and individual claim resources in memory.
12. Server returns a JSON-formatted string array of claims.

```mermaid
sequenceDiagram
    participant Client as MCP Client
    participant Server as claimify_server.py
    participant Pipeline as ClaimifyPipeline
    participant NLTK as NLTK tokenizer
    participant LLM as LLMClient
    participant Sampling as MCP Sampling
    participant OpenAI as OpenAI API
    participant Store as In-memory store

    Client->>Server: call_tool extract_claims(text, question)
    Server->>LLM: LLMClient(session)
    Server->>Pipeline: ClaimifyPipeline(llm_client, question)
    Server->>Pipeline: run_async(text)
    Pipeline->>NLTK: split_into_sentences(text)
    loop For each sentence
        Pipeline->>Pipeline: create_context_for_sentence(p=5, f=5)
        Pipeline->>LLM: selection structured request
        LLM->>Sampling: create_message JSON response
        Sampling-->>LLM: structured text
        alt sampling unavailable/fails
            LLM->>OpenAI: beta.chat.completions.parse
            OpenAI-->>LLM: parsed Pydantic model
        end
        Pipeline->>LLM: disambiguation structured request
        Pipeline->>LLM: decomposition structured request
    end
    Pipeline-->>Server: unique claims
    Server->>Store: save extraction and claim indexes
    Server-->>Client: TextContent(JSON array)
```

## 6. Core Components

| Component | Purpose | Inputs | Outputs | Dependencies | Internal logic | Important functions/classes |
|---|---|---|---|---|---|---|
| MCP server | Exposes claim extraction and resource/prompt workflows | MCP tool calls, prompt requests, resource URIs | Tool `TextContent`, prompt messages, resource payloads | `mcp`, `LLMClient`, `ClaimifyPipeline` | Registers handlers, instantiates pipeline, stores extracted claims in dictionaries | `list_tools`, `call_tool`, `list_prompts`, `get_prompt`, `list_resources`, `read_resource`, `main` |
| Claimify pipeline | Implements multi-stage extraction | Text, question, LLM client | List of unique claim strings | `nltk`, `structured_prompts`, `structured_models`, LLM client interface | Sentence splitting, context construction, stage calls, filtering, deduplication | `ClaimifyPipeline`, `run`, `run_async`, `split_into_sentences`, `create_context_for_sentence` |
| Selection stage | Identify sentences with specific verifiable propositions | Question, context excerpt, target sentence | `verifiable`, `unverifiable`, or `error` with processed sentence | `SelectionResponse`, selection prompt | Uses LLM output to keep, trim, or reject sentence | `run_selection_stage`, `parse_structured_selection_output` |
| Disambiguation stage | Resolve ambiguous references or reject unresolved sentences | Question, context excerpt, selected sentence | `resolved`, `unresolvable`, or `error` with clarified sentence | `DisambiguationResponse`, disambiguation prompt | Uses LLM output to produce decontextualized sentence | `run_disambiguation_stage`, `parse_structured_disambiguation_output` |
| Decomposition stage | Break clarified sentence into atomic claims | Question, context excerpt, clarified sentence | List of claim strings | `DecompositionResponse`, decomposition prompt | Extracts `claim.text` from `final_claims` | `run_decomposition_stage`, `parse_structured_decomposition_output` |
| LLM client | Abstract LLM access and validation | Prompts, Pydantic response model, stage name | Parsed Pydantic model or `None` | `openai`, `mcp`, `pydantic`, env vars | Tries MCP sampling in async path, extracts JSON, validates, retries malformed sampling responses, falls back to OpenAI structured outputs | `LLMClient`, `_make_sampling_request`, `_extract_json_from_text`, `make_structured_request_async`, `make_structured_request`, `_make_openai_request` |
| Structured models | Define response schemas | LLM JSON / structured output | Typed Pydantic objects | `pydantic` | Field-level schema definitions for each stage | `SelectionResponse`, `DisambiguationResponse`, `Claim`, `DecompositionResponse` |
| Setup script | Bootstrap local development environment | Local Python environment | Installed dependencies, NLTK data, `.env` file | `pip`, `nltk`, `env.example` | Checks version, installs requirements, downloads tokenizer data, creates `.env` | `check_python_version`, `install_dependencies`, `download_nltk_data`, `create_env_file`, `main` |

## 7. Code Flow Trace: realistic end-to-end use case

### Use case

A user in an MCP-compatible client asks the server to extract factual claims from: “Apple Inc. was founded in 1976 by Steve Jobs. The company released the iPhone in 2007.”

### Invocation path and call hierarchy

```text
MCP client
└── claimify_server.call_tool(name="extract_claims", arguments={...})
    ├── LLMClient(session=server.request_context.session)
    ├── ClaimifyPipeline(llm_client, question)
    ├── ClaimifyPipeline.run_async(text_to_process)
    │   ├── split_into_sentences(text_to_process)
    │   │   └── ensure_nltk_data()
    │   ├── create_context_for_sentence(sentences, i, p=5, f=5)
    │   ├── run_selection_stage_async(...)
    │   │   └── LLMClient.make_structured_request_async(..., SelectionResponse, "selection")
    │   ├── parse_structured_selection_output(...)
    │   ├── run_disambiguation_stage_async(...)
    │   │   └── LLMClient.make_structured_request_async(..., DisambiguationResponse, "disambiguation")
    │   ├── parse_structured_disambiguation_output(...)
    │   ├── run_decomposition_stage_async(...)
    │   │   └── LLMClient.make_structured_request_async(..., DecompositionResponse, "decomposition")
    │   └── parse_structured_decomposition_output(...)
    ├── store extraction in claims_store
    ├── store per-claim slugs in claim_index
    └── return TextContent(JSON claims array)
```

### Data transformations

| Step | Input shape | Output shape |
|---|---|---|
| Tool boundary | MCP JSON object with `text_to_process` and `question` | Python strings |
| Sentence splitting | Raw text block | `List[str]` sentences |
| Context creation | Sentence list and index | Newline-joined excerpt |
| Selection | Sentence + excerpt + question | Status plus original/trimmed verifiable sentence |
| Disambiguation | Verifiable sentence + context | Status plus decontextualized sentence |
| Decomposition | Decontextualized sentence + context | `List[str]` claim texts |
| Pipeline output | Accumulated claims | De-duplicated claim list |
| Server output | Python list | Pretty-printed JSON string in MCP `TextContent` |
| Resource indexing | Claim/extraction data | `claim://...` resources in memory |

### Persistence and external interactions

No durable persistence occurs. The server stores data in module-level dictionaries for the lifetime of the process. External LLM interactions occur through MCP sampling if a session exists, and through OpenAI API fallback when needed and configured.

## 8. Data Model Analysis

### Entity table

| Entity | Purpose | Key attributes |
|---|---|---|
| `SelectionResponse` | Captures selection-stage analysis and decision | `sentence`, `thought_process`, `final_submission`, `sentence_with_only_verifiable_information` |
| `DisambiguationResponse` | Captures ambiguity analysis and decontextualized sentence | `incomplete_names_acronyms_abbreviations`, `linguistic_ambiguity_analysis`, `changes_needed`, `decontextualized_sentence` |
| `Claim` | Represents one final factual claim | `text`, `verifiable` |
| `DecompositionResponse` | Captures decomposition-stage intermediate and final outputs | `sentence`, `referential_terms`, `max_clarified_sentence`, `proposition_range`, `propositions`, `final_claims` |
| Extraction record | In-memory aggregate resource for one extraction run | `id`, `slug`, `timestamp`, `question`, `text_preview`, `claims`, `claim_count` |
| Claim index entry | In-memory individual claim resource | slug → claim text |
| MCP Tool | Public extraction interface | `extract_claims`, `text_to_process`, `question` |
| MCP Prompt | Public prompt templates for verification workflows | `verify_claim`, `create_claims_report`, `complete_claim_workflow` |
| MCP Resource | Readable claim/extraction artifact | `claim://<slug>`, MIME type, description |

### Relationship analysis

- One extraction record has many claim strings.
- One extracted claim has one slug-indexed individual resource.
- The pipeline uses one LLM client but performs many stage calls per input, generally up to three LLM calls per sentence after splitting.
- Structured responses are transient DTOs, not persisted.

```mermaid
erDiagram
    EXTRACTION ||--o{ CLAIM : contains
    EXTRACTION {
        string id
        string slug
        string timestamp
        string question
        string text_preview
        int claim_count
    }
    CLAIM {
        string slug
        string text
        boolean verifiable
    }
    PIPELINE_RUN ||--o{ STAGE_RESPONSE : produces
    STAGE_RESPONSE {
        string stage
        string status
        json payload
    }
```

## 9. Configuration and Environment

### Environment variables

| Variable | Purpose | Default/evidence |
|---|---|---|
| `OPENAI_API_KEY` | Optional OpenAI fallback credential when MCP sampling is unavailable | Placeholder in `env.example` |
| `LLM_MODEL` | OpenAI fallback model | `gpt-4o-mini` in `env.example`, `gpt-4o-2024-08-06` in `llm_client.py` default |
| `SAMPLING_MAX_TOKENS_SELECTION` | MCP sampling token limit for selection | `500` |
| `SAMPLING_MAX_TOKENS_DISAMBIGUATION` | MCP sampling token limit for disambiguation | `400` |
| `SAMPLING_MAX_TOKENS_DECOMPOSITION` | MCP sampling token limit for decomposition | `800` |
| `SAMPLING_MAX_RETRIES` | Retry count for malformed sampling JSON | `2` |
| `LOG_LLM_CALLS` | Enable LLM/pipeline logging | Defaults to enabled |
| `LOG_OUTPUT` | Logging sink, `stderr` or `file` | Template says `stderr`; LLM client code defaults to `file` |
| `LOG_FILE` | File logging target | `claimify_llm.log` |
| `LLM_PROVIDER` | Referenced in server and older tests/setup but not actually used by `LLMClient` beyond hard-coded `openai` | Not present in `env.example` |

### Loading strategy

- `claimify_server.py` loads `.env` from the script directory after changing the working directory.
- `LLMClient.__init__` also calls `load_dotenv()`.
- `setup.py` can create `.env` from `env.example`.

### Security implications

- Secrets are intended to live in `.env`; no committed real secrets are visible.
- The OpenAI API key is not logged directly in observed code.
- Prompt and response logging can write full user prompts and parsed responses. This is useful for debugging but can capture sensitive input text if enabled.

## 10. Build, Deployment, and Runtime

### Build process

There is no compiled build. The local setup process is:

1. Create a Python virtual environment.
2. Install `requirements.txt` with pip.
3. Download NLTK tokenizer data.
4. Create and edit `.env`.
5. Configure an MCP client to launch `claimify_server.py` using the virtualenv Python executable.

`setup.py` is a bootstrap script rather than a standard package installer. It calls pip on `requirements.txt`, downloads NLTK data, and creates `.env`.

### Deployment model

Evidence supports only **local process deployment via MCP stdio**. There is no evidence of containerized, cloud, or orchestrated deployment.

### Runtime model

- Single Python process.
- MCP communication over stdin/stdout.
- Logs to stderr or a file.
- Async server loop.
- Async claim extraction path in MCP tool handler.
- In-memory resource storage reset on process restart.
- No health check endpoint is present because the server is not HTTP-based.

```mermaid
flowchart TD
    Dev[Developer/User workstation] --> Venv[Python virtual environment]
    Venv --> Pip[pip install -r requirements.txt]
    Pip --> NLTK[Download NLTK punkt data]
    NLTK --> Env[Create .env]
    Env --> MCPConfig[MCP client config]
    MCPConfig --> Process[python claimify_server.py]
    Process --> Stdio[stdin/stdout MCP transport]
    Process --> Logs[stderr or log file]
    Process --> LLM[MCP sampling / OpenAI API]
```

## 11. External Dependencies

| Dependency | Category | Why used | Criticality | Risk level |
|---|---|---|---|---|
| `mcp` | Third-party protocol library | Implements MCP server, stdio transport, client/session types, resources, prompts, sampling | High | Medium: protocol/library compatibility is central |
| OpenAI API / `openai` SDK | External service + SDK | Fallback structured LLM responses | High when MCP sampling unavailable | Medium/High: network, cost, model support, API changes |
| MCP host sampling | External host capability | Primary LLM path when session supports sampling | High for no-API-key operation | Medium: capability varies by MCP host |
| `pydantic` | Third-party library | Validates structured LLM outputs | High | Low/Medium: major-version semantics matter |
| `nltk` + tokenizer data | Third-party library/data | Sentence splitting | Medium/High | Medium: first-run data download can fail without network/cache |
| `python-dotenv` | Third-party library | Loads local config | Medium | Low |
| Local filesystem | Runtime environment | `.env`, optional log file, NLTK cache | Medium | Low/Medium: permissions affect logging and tokenizer downloads |

No internal package dependencies beyond local modules are present. No databases or messaging services are used.

## 12. Testing Strategy

### Observable tests

| Test file | Type | What it checks | Gaps/issues |
|---|---|---|---|
| `test_claimify.py` | Manual/ad-hoc setup smoke test | Imports, env config, NLTK availability, prompt loading, LLM client creation, sentence splitting, optional API call | References `prompts` module that does not exist in current file list; expects old `LLM_PROVIDER` behavior; optional API test calls `make_request`, which is not present in `LLMClient` |
| `test_logging.py` | Manual logging smoke test | Instantiates `LLMClient`, inspects logger handlers, writes test log | Depends on local logging settings; not an automated assertion-based test |
| `test_mcp_tool.py` | Manual extraction script | Runs pipeline directly on `text_with_claims.txt` | Referenced input file is not present; requires LLM access |
| `test_resources.py` | Manual MCP integration test | Starts server over stdio, calls extraction, lists and reads resources | Requires LLM access and dependencies; not isolated or mocked |

### Assessment

There is evidence of basic manual and integration-oriented test scripts, but not a mature automated testing suite. The current tests are fragile because several references appear stale relative to the current implementation. There is no visible pytest configuration, CI workflow, mocking strategy for LLM calls, or deterministic unit tests for parser logic.

## 13. Security Review

Only issues observable from repository contents are reported.

### Authentication and authorization

Not enough evidence available in the repository. The server is a local MCP stdio process and does not implement application-level user authentication or authorization.

### Secrets management

Good practices:

- Secrets are expected in `.env`, not hard-coded.
- `env.example` contains placeholders rather than real keys.
- Startup messages reveal whether a key exists but not the key value.

Potential issues:

- Full user prompts and parsed LLM responses may be logged when `LOG_LLM_CALLS` is enabled, which can expose sensitive input text in stderr or log files.

### Input validation

- The tool schema requires `text_to_process`, but there is no hard input length limit in server code.
- The tool description warns users not to pass long texts because execution may time out.
- The pipeline returns an empty list for blank strings.

### Data protection

- Extracted claims and text previews are held in memory and exposed as MCP resources for the process lifetime.
- No persistent encryption or retention controls are present because no persistent store is present.

### Supply chain risks

- `requirements.txt` specifies broad lower bounds only, not pinned versions or hashes.
- No lock file is present.
- No dependency scanning workflow is present.

## 14. Maintainability Assessment

### Strengths

- Clear module boundaries between server, pipeline, LLM client, schemas, and prompts.
- Type hints and Pydantic schemas improve data-contract clarity.
- Stage functions are independently named and easy to trace.
- README and AGENTS documentation explain methodology, setup, and known operational concerns.
- The LLM client centralizes fallback, logging, JSON extraction, and validation concerns.

### Weaknesses and technical debt indicators

- Test scripts and setup script contain stale references to a `prompts` module and prompt files that are not present.
- `setup.py` is named like packaging metadata but behaves as a custom bootstrap script, which can confuse Python developers.
- Runtime defaults are inconsistent: `env.example` uses `LOG_OUTPUT="stderr"`, while `LLMClient` defaults to file logging if `LOG_OUTPUT` is absent.
- In-memory storage makes resources non-durable and process-local.
- The sync pipeline path is retained alongside async path, increasing duplicate logic.
- Broad exception handlers often return `None` or empty results without structured error propagation.
- The repository lacks CI, linting, formatting, and typed-test enforcement evidence.

## 15. Development Workflow

### Detected workflows

- No GitHub Actions workflows are present.
- No release workflow is present.
- No branching model is documented.
- No versioning approach is evident.
- No contribution guide is present.

### Developer workflow from repository evidence

1. **Clone repository**
   ```bash
   git clone <repository-url>
   cd ClaimsMCP
   ```
2. **Create environment**
   ```bash
   python -m venv claimify-env
   source claimify-env/bin/activate
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
4. **Download NLTK data**
   ```bash
   python -c "import nltk; nltk.download('punkt_tab')"
   ```
5. **Configure environment**
   ```bash
   cp env.example .env
   # edit OPENAI_API_KEY and logging/model settings if using OpenAI fallback
   ```
6. **Configure MCP client**
   Add a local MCP server entry that runs the virtualenv Python executable with `claimify_server.py` as an argument.
7. **Run server**
   Usually through the MCP client. Direct execution is also supported:
   ```bash
   python claimify_server.py
   ```
8. **Test locally**
   ```bash
   python test_claimify.py
   python test_logging.py
   python test_resources.py
   ```
   Current evidence indicates `test_claimify.py` and `test_mcp_tool.py` need maintenance before they can be relied on.

## 16. Documentation Assessment

### Rating: Good

The README provides a strong conceptual overview, installation steps, MCP client configuration, usage examples, and prompt workflow documentation. AGENTS.md adds unusually detailed architecture, component, configuration, and operations notes.

### Documentation strengths

- Clear explanation of the four-stage claim extraction methodology.
- Explicit MCP stdio setup instructions.
- Environment variable guidance.
- Downstream verification prompt workflow documented.
- Notes on logging and production-readiness concerns.

### Documentation gaps

- Setup script and tests are not fully aligned with current code structure.
- No API reference beyond high-level MCP tool schema.
- No ADRs are present.
- No architecture diagrams are committed before this report.
- No CI/testing documentation with deterministic expected outcomes.
- No operations guide for log retention, resource lifetime, rate limits, or cost controls.

## 17. Repository Health Indicators

| Category | Score | Rationale |
|---|---:|---|
| Documentation quality | 8/10 | README and AGENTS are detailed, but some setup/test docs drift from code |
| Test presence | 3/10 | Test scripts exist, but are ad-hoc, stale in places, and not CI-backed |
| Dependency management | 4/10 | Minimal requirements file exists, but no lock file/pinning/scan workflow |
| CI/CD maturity | 1/10 | No workflow evidence available |
| Architecture consistency | 7/10 | Module boundaries are clear; duplicated sync/async paths and stale scripts reduce consistency |
| Security posture | 5/10 | No visible secrets and local stdio scope help; prompt logging and unpinned dependencies are concerns |
| Operational readiness | 5/10 | Local MCP runtime is documented; no health checks, persistence, monitoring, or deployment automation |
| Maintainability | 6/10 | Clean conceptual decomposition, but test/setup drift and broad exception handling need attention |

## 18. Improvement Recommendations

### Quick wins

1. **Fix stale tests**: Replace `from prompts import ...` with `structured_prompts` imports or remove obsolete prompt-loading checks.
2. **Add deterministic unit tests**: Test `split_into_sentences`, context-window creation, structured response parsers, slug generation, and JSON extraction without making LLM calls.
3. **Align configuration defaults**: Make `LOG_OUTPUT` defaults consistent between `env.example`, README, `pipeline.py`, and `llm_client.py`.
4. **Rename or repurpose `setup.py`**: Either convert it to packaging metadata or rename it to `bootstrap.py` / `setup_dev.py`.
5. **Add `.gitignore`**: Ensure `.env`, logs, virtualenvs, caches, and NLTK artifacts are ignored.

### Medium-term improvements

1. **Introduce pytest and mocks**: Mock `LLMClient` responses to test pipeline paths without network calls.
2. **Add CI**: Run syntax checks, unit tests, and dependency audits on pull requests.
3. **Improve error modeling**: Return structured MCP errors or status objects rather than plain text error strings for tool failures.
4. **Add input limits and chunking guidance in code**: Enforce or configurable-guard maximum text size/sentence count to prevent timeouts and runaway cost.
5. **Persist resources optionally**: Add a file-backed or SQLite-backed resource store for users who need extraction history across restarts.

### Strategic improvements

1. **Provider abstraction**: Generalize `LLMClient` to support multiple providers cleanly if that remains a roadmap goal.
2. **Pipeline observability**: Emit structured stage metrics, durations, model path used, and per-stage failure reasons.
3. **Parallelization with throttling**: Process independent sentences concurrently with rate-limit controls and deterministic result ordering.
4. **Evaluation harness**: Add benchmark datasets and quality metrics to compare prompt/model changes against expected claim outputs.
5. **Formal package distribution**: Adopt `pyproject.toml`, console scripts, semantic versioning, and release automation.

## 19. Executive Summary

ClaimsMCP is a Python MCP stdio server that extracts verifiable factual claims from text using a Claimify-inspired, four-stage LLM pipeline. It splits text into sentences, uses surrounding context to select verifiable sentences, resolves ambiguity, decomposes clarified sentences into atomic claims, and returns the final claims as a JSON array. The server also stores aggregate extractions and individual claims as in-memory MCP resources and exposes prompt templates for claim verification workflows.

The architecture is a modular MCP pipeline: `claimify_server.py` handles protocol integration, `pipeline.py` orchestrates extraction, `llm_client.py` manages MCP sampling and OpenAI structured-output fallback, `structured_models.py` defines schemas, and `structured_prompts.py` encodes the methodology. Key technologies are Python 3.10+, MCP, OpenAI SDK, Pydantic, NLTK, dotenv, and asyncio.

Major strengths include clear separation of concerns, strong structured-output modeling, thoughtful MCP integration, comprehensive conceptual documentation, and a practical local deployment model. Major weaknesses are mostly around engineering maturity: stale test/setup scripts, no CI/CD, broad dependency ranges, no lock file, no durable storage, no automated deterministic test suite, and operational limitations such as long-running per-sentence LLM calls.

Recommended next actions are to repair tests, add deterministic unit coverage with mocked LLM responses, align configuration defaults, add CI, and clarify setup/package conventions. After those quick wins, the project would benefit from structured observability, input/cost controls, optional persistence, and an evaluation harness for measuring extraction quality across prompt and model changes.
