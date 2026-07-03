# Project Brief: Open Device Description Ingest (ODD Ingest)

## Overview

Open Device Description Ingest (ODD Ingest) is a lightweight command-line utility that uses Large Language Models (LLMs) to convert manufacturer documentation into candidate objects for the Open Device Description (ODD) project.

The tool is intended to reduce the manual effort involved in creating structured device descriptions while ensuring that the ODD repository remains the single source of truth.

ODD Ingest is **not** an autonomous documentation system. It is an engineering assistant whose sole responsibility is to transform unstructured reference material into structured candidate objects for human review.

---

# Problem Statement

Creating high-quality ODD objects from manufacturer documentation is currently a manual process.

Engineers must review PDFs, web pages, API documentation, datasheets and technical notes before manually extracting information into YAML objects.

This process is:

* Time consuming
* Repetitive
* Prone to inconsistency
* Difficult to scale across hundreds of devices

Large Language Models are well suited to this type of structured extraction, provided the generated output is always treated as a draft rather than canonical data.

---

# Vision

Provide a simple command-line tool capable of ingesting arbitrary technical documentation and producing candidate ODD objects that require only engineering review before inclusion in the ODD repository.

The emphasis is on accelerating contribution rather than automating it.

---

# Objectives

The project shall:

* Accept a directory containing reference material.
* Discover supported documentation formats automatically.
* Extract and normalise textual content.
* Generate structured candidate ODD objects using an LLM.
* Optionally validate generated objects against ODD schemas.
* Produce useful validation and confidence reports.
* Remain simple to install and operate.

---

# Design Principles

## Single Responsibility

ODD Ingest exists solely to generate candidate ODD objects.

It does not maintain repositories, perform documentation generation or manage workflows.

---

## Human Review Required

Generated objects are never considered authoritative.

Every output is expected to be reviewed before becoming part of an ODD repository.

---

## Runtime Awareness

Where possible, ODD Ingest should load prompts, schemas and examples directly from an ODD repository.

If an ODD repository is unavailable, the application shall gracefully fall back to bundled prompt templates.

---

## Minimal Dependencies

The project should remain lightweight and avoid unnecessary frameworks.

Preference is given to conventional Python libraries over large orchestration or agent frameworks.

---

## Deterministic Pipeline

Every execution should follow the same logical stages:

1. Discover input files.
2. Extract textual content.
3. Normalise documentation.
4. Generate an LLM prompt.
5. Produce a candidate object.
6. Validate (when possible).
7. Write output files.

The pipeline should remain easy to understand, debug and extend.

---

# Scope

## In Scope

* PDF ingestion
* HTML ingestion
* Markdown ingestion
* Plain text ingestion
* Image support where practical (future OCR)
* LLM-assisted object generation
* Candidate YAML generation
* Validation reporting
* Confidence reporting
* Runtime integration with ODD repositories

---

## Out of Scope

The following are explicitly excluded from Version 1:

* Automatic commits to Git repositories
* Automatic pull requests
* Automatic repository modification
* Workflow automation
* Multi-agent systems
* Knowledge graphs
* Vector databases
* Persistent indexing
* Fine-tuning language models
* Autonomous decision making
* Continuous document monitoring

These features may be considered by separate projects but are not part of ODD Ingest.

---

# Architecture

The application consists of five logical stages.

```text
Reference Material
        │
        ▼
Document Loaders
        │
        ▼
Normalisation
        │
        ▼
LLM Extraction
        │
        ▼
Validation
        │
        ▼
Candidate ODD Object
```

Each stage should have a clearly defined responsibility.

---

# Repository Integration

When available, the application should load resources from an ODD repository.

Resolution order:

1. Connected ODD repository
2. Local overrides
3. Bundled fallback resources

This enables ODD Ingest to mature alongside the ODD specification without creating a hard dependency during early development.

---

# Expected Inputs

Typical input directories may contain any combination of:

* Technical manuals
* API documentation
* Firmware release notes
* Datasheets
* HTML documentation
* Markdown notes
* Plain text files
* Supporting images

The ingestion process should automatically identify supported formats.

---

# Expected Outputs

A successful ingestion should typically produce:

* Candidate ODD YAML object
* Validation report
* Confidence report
* Extraction notes

The generated YAML should be suitable for review but should never be considered authoritative.

---

# Initial Development Target

The first fully modelled device will be:

**Blackmagic Streaming Encoder HD**

Development should focus on proving the ingestion workflow against real manufacturer documentation before expanding support to additional hardware.

---

# Success Criteria

Version 1 will be considered successful if it can:

* Generate a complete candidate API object from manufacturer documentation.
* Generate a complete candidate Device object from mixed documentation.
* Successfully validate generated objects when schemas are available.
* Operate using bundled prompts when no ODD repository exists.
* Produce reproducible outputs using a deterministic pipeline.

---

# Future Opportunities

Future enhancements may include:

* Additional document formats
* OCR support
* Interactive review mode
* Incremental document updates
* Batch ingestion
* Additional LLM providers
* Improved confidence scoring

These enhancements should not compromise the project's core philosophy of simplicity and human review.

---

# Guiding Principle

ODD Ingest is an engineering tool, not an autonomous system.

Its purpose is to reduce repetitive documentation work while preserving engineering judgement.

Every generated object should make it faster for a contributor to produce high-quality ODD content, but no generated output should become canonical without review.
