# Automated Metadata Extraction for Heterogeneous PDFs

**Design and Implementation of an Automated Metadata Extraction System for Heterogeneous PDFs Using Vision-Language and Large Language Models**

A Python-based, schema-driven metadata extraction system designed for heterogeneous PDF collections in digital libraries. The approach combines Vision-Language Model (VLM) parsing, deterministic extraction rules, PDF structural analysis, and a Large Language Model (LLM) fallback to extract structured metadata while preserving complex document content such as mathematical LaTeX notation.

---

## Overview

Digital libraries contain large collections of PDF documents, including academic papers, institutional documents, syllabi, and administrative publications. Their metadata is often incomplete or unavailable in machine-readable form. Differences in page layout, scanned content, and scientific notation make reliable metadata extraction challenging.

This project presents an automated, confidence-aware pipeline that converts PDFs into AI-ready content and extracts **23 structured metadata fields** through a three-tier extraction cascade.

The system is designed around a schema-driven architecture: each field is managed through a per-field extractor registry and is associated with a confidence score and an extraction-method tag. Low-confidence records can therefore be routed to a human-review queue.

## Key Features

- **VLM-based PDF parsing:** Converts PDF content into AI-ready Markdown.
- **LaTeX preservation and raw LaTeX output:** Preserves scientific formulas, mathematical equations, and symbols in raw LaTeX format.
- **Three-tier metadata extraction:** Combines deterministic rules, PDF structural analysis, and an LLM fallback.
- **23 structured metadata fields:** Extracts metadata using a defined schema.
- **Caching and resumability:** Saves completed results and resumes processing from where it stopped. Reuses cached LLM responses to avoid unnecessary API calls and reduce processing costs.
- **Anti-hallucination and source-grounded metadata extraction:** Extracts metadata from the document and accepts only values that can be matched to the source text, helping reduce incorrect or fabricated metadata.
- **Long-document support:** Can process documents with dozens or even hundreds of pages.
- **Reading-order and multi-column support:** Maintains the correct reading order and handles multi-column layouts.
- **Scanned/image PDF support:** Can read and extract content from scanned and image-based PDFs.
- **Scalability and batch processing:** Supports bulk processing of large numbers of PDF documents in a single run.
- **Confidence-aware extraction:** Assigns a confidence score and extraction-method tag to every extracted field.
- **Human-in-the-loop review:** Supports a review queue for low-confidence records.
- **Structured, auditable output:** Uses a schema-driven design to make extraction traceable and reviewable.


## Technology and Methods

The paper identifies the following technologies and methods:

- **Python** — application implementation.
- **Vision-Language Model (VLM)** — PDF parsing and conversion to AI-ready.
- **Gemini 2.5 Flash Lite** — LLM fallback for missing metadata fields.
- **LangExtract** — LLM-based extraction workflow.
- **Deterministic rules and patterns** — rule-based metadata extraction.
- **PDF structural analysis** — additional extraction tier.
- **Schema-driven architecture** — per-field extractor registry, confidence scores, and extraction-method tags.

## Why This Approach?

Traditional rule-based extraction can be fast and inexpensive, but may fail when publishers use non-standard layouts or complex mathematical notation. LLM-only extraction can be costly and may generate information that is not present in the source document.

The proposed cascade combines these approaches:

1. Use deterministic extraction where possible.
2. Use PDF structural analysis to handle cases that rules cannot resolve.
3. Call the LLM only for fields that remain missing.
4. Reject LLM-generated values that are not directly supported by the source text.
5. Attach confidence and method information to extracted fields.
6. Route low-confidence records for human review.

This design aims to balance extraction coverage, reliability, traceability, and cost.

## Publication

This work was published in the proceedings of:

**National Conference on Intelligent and Smart Digital Library (ISDL-2026)**

- **Paper title:** Design and Implementation of an Automated Metadata Extraction System for Heterogeneous PDFs Using Vision-Language and Large Language Models
- **Authors:** Mir Owahed Ali and Dr. B. Sutradhar
- **Proceedings:** Proceedings of the National Conference on Intelligent and Smart Digital Library (ISDL-2026)
- **Publisher:** Edition
- **First published:** December 2026
- **ISBN:** 978-81-990642-1-8
- **Copyright:** © 2026 Indian Institute of Technology Kharagpur

## Keywords

Metadata Extraction · VLM Parse · Large Language Model · Digital Libraries · Structured Data · Information Retrieval · LLM-Ready Data

## Repository Status

This repository accompanies the published research paper. Implementation instructions, configuration details, sample data, and reproducibility information should be added here as the corresponding project files are made available.

## Citation

If you use or refer to this work, please cite the paper as follows:

```text
Ali, M. O., & Sutradhar, B. (2026). Design and implementation of an automated metadata extraction system for heterogeneous PDFs using vision-language and large language models. In P. K. Bhowmick, S. K. Jalal, S. Guha Roy, M. Manivannan, & H. K. Biswal (Eds.), *Proceedings of the National Conference on Intelligent and Smart Digital Library (ISDL-2026)* (pp. 150–159). Edition.
```

---

*This repository documents the research presented in the ISDL-2026 proceedings.*
