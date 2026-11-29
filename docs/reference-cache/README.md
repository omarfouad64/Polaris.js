# Reference PDF cache

This directory mirrors the PDF paths under [ref/](../../ref/). Nutrient PDF to Markdown 1.4.3 converted the course brief locally in Standard mode. Use the Markdown for search and check the original PDF for page layout or assessment tables.

| PDF under `ref/` | Cached Markdown | Source SHA-256 | Conversion notes |
| --- | --- | --- | --- |
| [MS1 and MS2 project description](../../ref/MS1/MS1%20%2B%20MS2%20Project%20Description.pdf) | [MS1 + MS2 Project Description.md](MS1/MS1%20%2B%20MS2%20Project%20Description.md) | `dc1dee5adc3d2861c62b4bf168df695d2e426120f7c210e837702bc4c6c60ed3` | Standard. Image export produced zero separate files. Some lists wrap differently in the conversion. |

When a source changes, compute its SHA-256 with `Get-FileHash -Algorithm SHA256` on Windows or `sha256sum` on Linux. Reconvert changed or missing PDFs using the [documentation workflow](../documentation-workflow.md), verify the output, and update the hash and notes. Keep private source records and any derived Markdown or images local.
