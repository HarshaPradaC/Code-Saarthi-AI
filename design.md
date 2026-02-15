# CodeSaarthi AI — System Design Document
### Turning Code into Knowledge Infrastructure

---

## 1. Design Philosophy

Most tools treat repositories as collections of files.

CodeSaarthi AI treats repositories as **knowledge systems**.

Our design is built around a single principle:

> Raw code must be transformed into structured intelligence before it can be explained.

Instead of feeding entire repositories into an LLM and hoping for good answers, we build a multi-layer architecture that separates:

- Structural reasoning
- Graph intelligence
- Semantic embeddings
- AI explanation
- Learning transformation

Each layer adds meaning. Each layer reduces ambiguity.

This is not a chatbot on top of GitHub.  
This is an intelligence pipeline.

---

## 2. System Overview — From Code to Understanding

A developer uploads a repository.

What they receive is not a summary —  
they receive a guided map of the system.

```mermaid
flowchart TD

A[GitHub Repository] --> B[Repository Intake]
B --> C[Structural Parser]
C --> D[Graph Intelligence Engine]
D --> E[Complexity Analyzer]
D --> F[Embedding Engine]

F --> G[Vector Knowledge Store]

E --> H[Structured Metadata]
G --> H

H --> I[AI Explanation Layer]

I --> J[Architecture Guide]
I --> K[Interactive Q&A]
I --> L[Learning Path Generator]

J --> UI[Frontend Dashboard]
K --> UI
L --> UI
```

This pipeline converts code into comprehension.

---

## 3. Repository Intake — Controlled Entry

Repositories enter the system through a controlled intake layer.

This is a sanitization and preparation stage designed to ensure safe, predictable analysis.

```mermaid
flowchart LR

U[User Input] --> CLONE[Clone Repository]
CLONE --> CLEAN[Remove node_modules / build artifacts]
CLEAN --> TREE[Generate File Tree]
TREE --> VALIDATE[Structure Validation]
VALIDATE --> READY[Ready for Analysis]
```

Responsibilities:

- Safe cloning
- Removal of irrelevant directories
- File indexing
- Language detection
- Integrity checks

The goal is to reduce noise before intelligence begins.

---

## 4. Structural Parser — Understanding Code as Structure

Code is not text. Code is architecture.

The Structural Parser converts files into a structural representation using AST analysis.

```mermaid
flowchart TD

FILES[Source Files] --> AST[AST Parsing]
AST --> IMPORTS[Import Extraction]
AST --> FUNCTIONS[Function Mapping]
AST --> CLASSES[Class Hierarchy]

IMPORTS --> STRUCTURE[Structural Graph]
FUNCTIONS --> STRUCTURE
CLASSES --> STRUCTURE
```

This produces a machine-readable model of:

- File relationships
- Call structure
- Module boundaries
- Execution entry points

The output is a graph, not a string.

And graphs are explainable.

---

## 5. Graph Intelligence Engine

The repository becomes a living network.

Files are nodes. Dependencies are edges.

This engine detects architectural shape.

```mermaid
graph TD

A[Controller] --> B[Service]
B --> C[Database Layer]
A --> D[Router]
D --> B
```

From this network we infer:

- Architecture patterns (MVC, layered, modular)
- Central modules
- Coupling hotspots
- Flow direction
- Structural bottlenecks

This layer is the brain of the system.

---

## 6. Complexity Analyzer — Measuring Cognitive Load

Understanding difficulty must be measurable.

The Complexity Engine converts structure into quantitative insight.

```mermaid
flowchart TD

GRAPH[Dependency Graph] --> CYC[Cyclomatic Complexity]
GRAPH --> COUP[Coupling Index]
GRAPH --> DEPTH[Hierarchy Depth]

CYC --> SCORE[Complexity Score]
COUP --> SCORE
DEPTH --> SCORE
```

Outputs:

- Beginner-friendliness rating
- Maintainability score
- Structural risk index
- Estimated onboarding effort

This is not cosmetic scoring —  
it is cognitive modeling.

---

## 7. Embedding Engine — Semantic Memory Layer

Structure explains relationships.  
Embeddings explain meaning.

Each file is converted into a semantic vector representation.

```mermaid
flowchart LR

FILES[Code Files] --> EMB[Embedding Model]
EMB --> STORE[Vector Database]

QUESTION[User Query] --> QEMB[Query Embedding]
QEMB --> SEARCH[Similarity Search]
SEARCH --> CONTEXT[Relevant Code Context]
```

This enables:

- Repo-aware Q&A
- Semantic search
- Context retrieval
- Meaningful explanation grounding

The system does not hallucinate blindly.  
It retrieves before it speaks.

---

## 8. AI Explanation Layer — Translating Structure into Language

The AI layer never sees raw code alone.

It receives structured intelligence.

```mermaid
flowchart TD

META[Structured Metadata JSON] --> PROMPT[Prompt Constructor]
PROMPT --> LLM[Large Language Model]
LLM --> EXPLAIN[Human Explanation]
EXPLAIN --> OUTPUT[User Interface]
```

We feed:

- Entry points
- Module clusters
- Architecture pattern
- Complexity metrics
- Dependency summaries

The LLM translates structure into clarity.

This reduces hallucination and increases trust.

---

## 9. Interactive Q&A — Repository-Aware Intelligence

The system behaves like a mentor who has read the entire project.

Pipeline:

```mermaid
flowchart TD

USER[User Question] --> EMBQ[Question Embedding]
EMBQ --> SEARCH[Vector Search]
SEARCH --> SNIPPETS[Relevant Code Snippets]
SNIPPETS --> LLM[Contextual Answer]
LLM --> ANSWER[Grounded Response]
```

Every answer is anchored to the repository.

Not generic knowledge —  
project-specific intelligence.

---

## 10. Learning Path Generator — From Understanding to Growth

Understanding a project should lead to learning.

This module transforms detected technologies into an educational roadmap.

```mermaid
flowchart TD

STACK[Detected Tech Stack] --> MAP[Skill Mapping]
MAP --> ROADMAP[Learning Plan]
ROADMAP --> TASKS[Practice Recommendations]
TASKS --> GUIDE[Developer Guidance]
```

This closes the loop:

Code → Insight → Learning → Skill

---

## 11. Visualization Engine — Seeing Architecture

Humans understand systems visually.

We convert dependency graphs into interactive maps.

```mermaid
flowchart LR

GRAPH[Architecture Graph] --> RENDER[Diagram Engine]
RENDER --> UI[Interactive Visualization]
```

Users explore:

- Module hierarchy
- Flow direction
- Critical components
- System layers

Architecture becomes navigable.

---

## 12. AWS Deployment Architecture

The infrastructure is cloud-native and scalable.

```mermaid
flowchart TD

USER[Browser] --> AMP[AWS Amplify]

AMP --> API[API Gateway]

API --> LAMBDA[Lambda Intake]
LAMBDA --> S3[Repository Storage]

S3 --> EC2[Analysis Engine Container]

EC2 --> BEDROCK[Bedrock LLM]
EC2 --> VECTOR[OpenSearch Vector DB]

BEDROCK --> EC2
VECTOR --> EC2

EC2 --> API
API --> AMP
```

Design principles:

- Serverless-first
- Auto-scaling compute
- Stateless workers
- Cost efficiency
- Secure isolation

---

## 13. Security Architecture

Repositories are never executed.

They are interpreted in a sandbox.

```mermaid
flowchart TD

REPO[Incoming Repo] --> SANDBOX[Read-Only Parser]
SANDBOX --> ANALYSIS[Safe Structural Analysis]
```

Security guarantees:

- No runtime execution
- No external calls
- Read-only processing
- Size limits
- Timeout protection

---

## 14. Performance Strategy

Speed is achieved through:

- Parallel parsing
- Incremental graph building
- Lazy embedding generation
- Caching structured metadata
- Asynchronous pipelines

Target: < 60 seconds for medium repositories.

---

## 15. Scalability Model

```mermaid
flowchart LR

QUEUE[Task Queue] --> WORKERS[Auto-Scaling Workers]
WORKERS --> STORAGE[Shared Results Store]
```

The system scales horizontally without state coupling.

---

## 16. Observability

We treat analysis as a measurable pipeline.

- Structured logging
- Performance metrics
- Error tracing
- Latency monitoring
- Failure dashboards

Transparency ensures reliability.

---

## 17. Future System Evolution

CodeSaarthi AI is designed as a foundation, not a prototype.

Future directions:

- VS Code extension
- Private repository support
- Team onboarding analytics
- AI mentorship mode
- Code quality assistant
- Educational integration

---

## 18. Closing Statement

CodeSaarthi AI transforms repositories into structured knowledge.

It reduces developer anxiety.  
It accelerates onboarding.  
It democratizes understanding.

This is not just a tool.

It is infrastructure for Bharat’s developer future.
