<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/paperclean-cli/main/logo.png" alt="PaperClean" width="300" />
  <br />
  <!-- repo-tagline:start -->
  <strong>🧹 Turn rough document photos into conservative, scanner-like files 🧹</strong>
  <!-- repo-tagline:end -->
</p>

PaperClean turns rough document photos and scans into cleaner PDFs or images.
It checks the generated pages for changes to the source content and keeps the
original page when a replacement fails verification.

## Quickstart

Install with uv and Python 3.11 or later:

```bash
uv tool install paperclean-cli
```

Start [AgentBridge](https://github.com/tsilva/agentbridge) with the desired model
provider configured. PaperClean sends complete page images through the gateway
for generation and review. Process only documents you can send to that service.

```bash
paperclean document.pdf
```

Review the preflight before confirming. The command writes
`document.clean.pdf` and `document.clean.pdf.report.json`. The report records
which pages passed and where the original was kept.

- [CLI guide](https://github.com/tsilva/paperclean-cli/blob/main/docs/guide.md)
  covers supported inputs, model and gateway configuration, verification, and
  development.
- [Document review workspace](https://github.com/tsilva/paperclean-cli/blob/main/docs/workspace.md)
  covers comparing pages, marking issues, and refining a restored document.

## License

[MIT License](https://github.com/tsilva/paperclean-cli/blob/main/LICENSE).
