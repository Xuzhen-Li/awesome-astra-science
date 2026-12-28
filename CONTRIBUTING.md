# Contributing

This list collects projects built by AI models and coding agents that anyone can open, run or play. It has three parts:

- The main sections (Hardcore engineering, Games and interactive experiments, Useful apps and developer tools, 3D, hardware and creative visuals, Science, math and data): projects whose own README, repository description or creator's post says that an AI model or coding agent wrote them, or wrote most of them.
- Official model and lab showcases: works produced by a single model, taken from the maker's own pages and shown with a still.
- The [AI-for-Science archive](archive/ai-science.md): the 21 entries from the earlier version of this list. It is kept for reference and is not being extended.

## A project entry needs

- A `###` heading with the project name linked to its public repository or official page.
- `Model/Agent:` naming only the model, agent or tool that the primary source names. If the source only says "AI agents", say so.
- `Build mode:` a short note on how it was built, for example an autonomous agent loop, parallel agents, a single prompt, or a person directing an agent over many turns.
- One or two sentences on what the project is and what makes it interesting. Include numbers only if the source states them.
- `Demo:`, `Site:` or `Write-up:` links when they exist and open.
- The same entry in both [README.md](README.md) and [README.zh.md](README.zh.md).
- One row per page you read in [SOURCES_READ.tsv](SOURCES_READ.tsv): URL, entry, date read, and note.

A blank template is available in [templates/ENTRY.md](templates/ENTRY.md).

## A model showcase entry needs

Follow the rules in [templates/CASE.md](templates/CASE.md): the maker's own page showing where the model produced the work, a still in `media/` (new stills go in `media/<model-slug>/<work-slug>.<ext>`; the existing Astra stills sit directly in `media/`), the prompt only if it was published, and one or two lines on what the model made.

## Please do not send

- Projects where AI only assisted a human author and the source does not say the AI wrote most of it
- Tools that help people use AI, rather than projects made by AI
- Benchmark scores without an underlying project
- News articles or commentary
- Claims not supported by the source
