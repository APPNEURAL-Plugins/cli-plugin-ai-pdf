# @appneural/cli-plugin-ai-pdf

## Project Overview

This plugin provides AI-powered PDF processing tools for the Appneural platform. It enables users to extract, summarize, and manipulate PDF documents using intelligent commands and automation.

## Benefits

- Extract text and data from PDFs
- Summarize PDF content automatically
- Split, merge, and manipulate PDF files
- Integrate with other plugins for document workflows

## Installation

```bash
npm add @appneural/cli-plugin-ai-pdf
```

## Available Commands (using anx tools)

| Command | Description |
| --- | --- |
| plugin-ai-pdf extract <pdf> | Extract text and data from a PDF file |
| plugin-ai-pdf summarize <pdf> | Summarize the content of a PDF |
| plugin-ai-pdf split <pdf> <pages> | Split a PDF into separate pages |
| plugin-ai-pdf merge <pdfs> | Merge multiple PDF files |
| plugin-ai-pdf info <pdf> | Get metadata and info about a PDF |

## Example Usage

```sh
# Extract text from PDF
an tools plugin-ai-pdf extract document.pdf

# Summarize PDF
an tools plugin-ai-pdf summarize document.pdf

# Split PDF
an tools plugin-ai-pdf split document.pdf 1-3

# Merge PDFs
an tools plugin-ai-pdf merge doc1.pdf doc2.pdf

# Get PDF info
an tools plugin-ai-pdf info document.pdf
```

---
For more details, see the documentation or contact the maintainer.
