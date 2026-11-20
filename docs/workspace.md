# PaperClean document review workspace

Start AgentBridge, then launch the local workspace:

```bash
uv run --frozen paperclean-lab --port auto
# Optionally preload a document:
uv run --frozen paperclean-lab --port auto --import-document document.pdf
```

Upload a PDF, PNG, or JPEG, then restore the document. Navigate its pages to
compare the original and current restoration side by side. Numbered issue markers
show review descriptions on hover; click a marker for paired crops. **Accept issue**
includes a finding in the next repair; **Dismiss** marks a false alarm. Add comments
per finding or page instructions. Feedback saves automatically when leaving a
field or page, and can also be saved explicitly.

**Refine this page** repairs the selected page; **Refine marked pages** repairs
reviewed pages with accepted findings or comments. Each refinement uses the
latest page pixels, original evidence, and a frozen feedback snapshot, then
receives a new independent review. It creates a new document version while
retaining unchanged pages. Browse and download previous versions; refine from
the latest version. You can repeat this process without a fixed iteration limit.

Each generated or repaired page makes one native Codex imagegen request and one
structured review request to **GPT-6.1 Sol with High reasoning**. AgentBridge accepts
one image reference for generation, so repairs pack the original and prior
restoration into one labeled reference. The imagegen orchestrator field chooses
the Codex model calling the image tool; the underlying image model is not exposed.
Prompts remain editable. No OpenRouter key is used.

**Download full PDF** is available throughout processing. It includes every page,
using current candidate pixels, the prior restoration during an unfinished repair,
and original pixels where no restoration exists. Review markers are excluded.
Searchable text in source PDFs is preserved and active content is stripped.
The UI shows processing, failed, and partially restored versions explicitly.
Downloads are review candidates, not automatically accepted cleaned documents.

Originals, page versions, prompts, reviews, feedback, timing, and observable usage
persist in `tmp/paperclean-lab/` (ignored by Git); change this with `--data-dir`.
