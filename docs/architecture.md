# Open Device Description Ingest (ODD Ingest)

# Architecture

**Version:** 1.0

**Status:** Authoritative

---

# Purpose

This document defines the authoritative architecture for the Open Device Description Ingest (ODD Ingest) project.

It describes the major components, execution flow and architectural boundaries that all implementations should follow.

Implementation details may change over time; however, the architectural principles defined here should remain stable.

---

# Architectural Goals

The architecture has been designed to satisfy the following objectives:

* Keep the ingestion pipeline simple and deterministic.
* Separate document ingestion from the ODD specification.
* Allow the application to operate with or without an ODD repository.
* Minimise dependencies.
* Keep the LLM isolated behind a well-defined interface.
* Ensure generated content is always treated as a candidate rather than authoritative data.

---

# High-Level Architecture

```text
                    +----------------------+
                    |    User / CLI        |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    |     CLI Parser       |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    |  Document Discovery  |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    | Document Loaders     |
                    | PDF / HTML / MD/TXT  |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    |   Normalisation      |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    | Resource Resolver    |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    |    Prompt Builder    |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    |     LLM Client       |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    | YAML Generation      |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    | Validation (Optional)|
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    | Output Writer        |
                    +----------------------+
```

---

# Component Responsibilities

## CLI

The CLI provides the public interface to the application.

Responsibilities include:

* Parsing command-line arguments.
* Discovering input locations.
* Selecting the requested object type.
* Coordinating execution.

The CLI contains no business logic.

---

## Document Discovery

Discovers supported files within the input directory.

Responsibilities:

* Recursive directory traversal.
* File type detection.
* Unsupported file reporting.
* Input manifest generation.

---

## Document Loaders

Each supported document type has its own loader.

Supported loaders include:

* PDF
* HTML
* Markdown
* Plain Text

Future loaders may include:

* Microsoft Word
* OpenDocument
* OCR image processing

Each loader converts its source into normalised Markdown.

---

## Normalisation

Normalisation converts extracted content into a consistent intermediate representation.

Typical operations include:

* Heading cleanup
* Table conversion
* Whitespace removal
* Duplicate removal
* Markdown standardisation

The remainder of the pipeline operates only on this normalised representation.

---

## Resource Resolver

The Resource Resolver locates prompts, schemas and examples.

Resolution order:

1. Connected ODD repository
2. Local overrides
3. Bundled resources

This allows ODD Ingest to function independently while automatically benefiting from improvements made within ODD.

---

## Prompt Builder

Constructs the prompt presented to the language model.

Inputs include:

* Normalised documentation
* Object type
* Prompt template
* Schema (when available)
* Example objects (when available)

The Prompt Builder contains no networking logic.

---

## LLM Client

Provides a provider-independent interface to language models.

Responsibilities include:

* Prompt submission
* Provider configuration
* Authentication
* Retry handling
* Response retrieval

The remainder of the application should not depend on any specific LLM provider.

---

## YAML Generation

Transforms the language model response into structured YAML.

Responsibilities:

* Parsing responses
* Removing formatting artefacts
* Ensuring valid YAML
* Producing candidate objects

---

## Validation

Validation is optional.

When schemas are available the generated object should be validated before writing output.

If schemas are unavailable the application should continue in Bootstrap Mode.

Validation failures should be reported but should not prevent report generation.

---

## Output Writer

Responsible for writing generated artefacts.

Typical outputs include:

* Candidate YAML
* Validation report
* Confidence report
* Extraction notes

The Output Writer shall never modify an existing ODD repository.

---

# Bootstrap Mode

Bootstrap Mode allows development before the ODD specification is complete.

Characteristics:

* Prompt-only generation
* No schema validation
* Best-effort YAML
* Validation report indicates schemas were unavailable

Bootstrap Mode is expected during early project development.

---

# Execution Pipeline

Every execution follows the same deterministic sequence.

```text
Input Directory
        │
        ▼
Discover Files
        │
        ▼
Load Documents
        │
        ▼
Normalise Content
        │
        ▼
Resolve Resources
        │
        ▼
Build Prompt
        │
        ▼
Query LLM
        │
        ▼
Generate YAML
        │
        ▼
Validate (Optional)
        │
        ▼
Write Outputs
```

No stage should bypass another.

---

# Architectural Boundaries

ODD Ingest intentionally avoids responsibility for:

* Maintaining ODD repositories
* Git operations
* Pull requests
* Documentation generation
* Workflow orchestration
* Continuous monitoring
* Autonomous decision making

These concerns belong to other tools.

---

# Design Principles

## Single Responsibility

Each module should perform one clearly defined task.

---

## Loose Coupling

Components communicate through well-defined interfaces.

Replacing an LLM provider or document loader should not affect unrelated components.

---

## Deterministic Behaviour

Given identical inputs, configuration and model versions, the application should produce repeatable outputs wherever practical.

---

## Fail Gracefully

Missing schemas, unsupported document types or unavailable providers should result in informative warnings rather than unexpected failures where possible.

---

## Human Authority

The language model assists the engineer.

It does not replace engineering judgement.

All generated objects remain candidate objects until reviewed.

---

# Repository Layout

The implementation should broadly follow the following structure.

```text
src/
    oddingest/
        cli.py
        config.py
        loader/
        normalize/
        llm/
        output/
        util/
```

Internal implementation details may evolve provided the architectural boundaries remain intact.

---

# Guiding Principle

ODD Ingest is a deterministic document-to-object conversion pipeline.

Its responsibility is to transform manufacturer documentation into structured candidate ODD objects while remaining lightweight, predictable and independent of the ODD specification itself.
