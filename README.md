# RAG Evaluation with Evidently

This component of the repository implements an automated evaluation and visualization pipeline for Retrieval-Augmented Generation systems. It establishes a controlled synthetic testing environment, interfaces with advanced evaluation metrics to stress-test retrieval and generation quality, and compiles structural performance data into an interactive visual dashboard.

## Technical Architecture

The evaluation pipeline is orchestrated through four interconnected phases:

Synthetic Knowledge Base Construction

    Initializes a curated knowledge corpus covering diverse scientific, cosmological, and technical domains.

    Employs dense vector transformations to map document semantics into a continuous mathematical vector space.

    Indexes the synthetic payload using an exact flat Euclidean distance metric to guarantee optimal baseline retrieval precision during testing.

## Batch Test Set Engineering

    Pairs localized questions with high-fidelity, human-verified target outputs to serve as the ground-truth foundation.

    Leverages a programmatic lambda mapping workflow to pass each historical query through the vector index, automatically extracting the top-k most relevant supporting contexts.

    Consolidates queries, generated responses, retrieved contexts, and targeted benchmarks into a unified, tabular training dataset.

## Multi-Dimensional Performance Evaluation

    Context Relevance: Evaluates the information retrieval engine by calculating both Mean Relevance across all segments and the absolute Hit Rate to verify if the correct answer was successfully captured.

    Faithfulness: Analyzes the language model generator to detect hallucinations by checking if every generated claim is structurally supported by the retrieved context.

    Factual Correctness: Directly correlates the similarity of the system output against human target benchmarks using large language model reasoners.

    Semantic and Syntactic Profiling: Integrates deep contextual alignment metrics alongside raw textual length properties to analyze the behavioral relationship between answer length and factual precision.

    Tone and Behavioral Auditing: Assesses user-facing safety by mapping output sentiment and tracking programmatic refusal rates when answering out-of-domain queries.

## Dashboard Compilation and Reporting

    Automatically extracts raw floating-point metrics from evaluation datasets and maps them into a clean, programmatic tabular schema.

    Restructures operational outputs into an inline HTML-formatted reporting dashboard, rounding complex decimals for rapid visual analysis.

    Implements a defensive fallback mechanism by writing the generated markup directly to a local, web-standard HTML file, ensuring that the visual audit trail can be exported, shared, and reviewed in any modern web browser.

## Core Evaluation Metrics Covered

    The RAG Triad: Combines Context Relevance, Faithfulness, and Factual Correctness to isolate bottlenecks in both the retriever and generator components independently.

    Semantic Overlap: Utilizes state-of-the-art vector similarity embeddings to track how well the system matches user intent, moving beyond rigid, word-for-word string comparisons.

    Safety Verification: Continuously audits systemic tone and refusal pathways to ensure the agent maintains a neutral, objective posture across all automated responses.
