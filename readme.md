# Open Device Description Ingest (ODD Ingest)

> AI-assisted ingestion of manufacturer documentation into candidate Open Device Description (ODD) objects.

ODD Ingest is a lightweight command-line utility that converts unstructured documentation—such as PDF manuals, HTML documentation, Markdown files and plain text—into structured candidate objects for the **Open Device Description (ODD)** project.

The tool is designed to accelerate the creation of ODD objects while keeping a human firmly in the review loop.

Generated objects are **never considered authoritative** and should always be reviewed before being added to an ODD repository.

---

## Project Status

🚧 Early development

The project is currently focused on proving the ingestion workflow using real-world broadcast equipment.

Initial development is centred around the **Blackmagic Streaming Encoder HD** and related documentation.

---

## Goals

ODD Ingest has a deliberately narrow scope.

It should:

- Read manufacturer documentation
- Normalise multiple document formats
- Submit the content to an LLM
- Generate candidate ODD objects
- Optionally validate against an ODD schema
- Produce human-readable reports

It should **not**:

- Modify an ODD repository
- Commit changes to Git
- Replace human review
- Become a workflow engine
- Become a documentation system

---

## Supported Inputs

Current planned input formats include:

- PDF
- HTML
- Markdown
- Plain Text

Additional formats may be added where there is a clear use case.

---

## Planned Outputs

The primary output is a candidate YAML object suitable for review before inclusion in an ODD repository.

Additional outputs include:

- Validation report
- Confidence report
- Extraction notes

---

## Relationship to ODD

ODD Ingest is **not** the Open Device Description specification.

Instead, it is a companion tool that helps generate candidate objects.

```
Manufacturer Documentation
            │
            ▼
      ODD Ingest
            │
            ▼
 Candidate ODD Object
            │
     Human Review
            │
            ▼
      ODD Repository
```

---

## Runtime Integration

When available, ODD Ingest loads object definitions directly from an Open Device Description repository.

Preferred resolution order:

1. Connected ODD repository
2. Local overrides
3. Built-in fallback prompt templates

This allows the tool to remain useful while the ODD specification is still evolving.

---

## Planned Usage

Generate a candidate API object:

```bash
oddingest generate api \
    --input ./reference \
    --output blackmagic-streaming-api.yaml
```

Generate a candidate device object:

```bash
oddingest generate device \
    --input ./reference \
    --output streaming-encoder-hd.yaml
```

---

## Philosophy

ODD Ingest follows a simple principle:

> Generate first. Validate second. Review always.

Large Language Models are used to accelerate repetitive documentation tasks, not to replace engineering judgement.

---

## Development

The project is intentionally built using a small and conventional Python stack.

Key technologies include:

- Python
- uv
- Typer
- Pydantic
- PyMuPDF
- BeautifulSoup
- OpenAI-compatible APIs
- PyYAML

No agent frameworks or orchestration systems are required.

---

## License

This project is licensed under the MIT License.

See the `LICENSE` file for details.

---

## Related Projects

- **Open Device Description (ODD)** — The canonical specification and object library.
- **Open Device Description Ingest** — AI-assisted object generation.

ODD Ingest exists to support ODD and remains intentionally independent of the specification itself.
