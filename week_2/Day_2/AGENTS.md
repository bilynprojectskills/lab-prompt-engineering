# AI News Briefing: Project Specification

## Goal

Build a small Python application that researches recent AI news, selects stories for one reader, and produces a concise, source-linked newsletter. A successful run must use news published in the 24 hours before the run, explain why each story fits the reader, and avoid presenting unsupported claims as facts.

## MVP scope

- Run on demand from a command line; do not schedule runs.
- Read one reader profile from a local JSON file.
- Use the OpenAI API to search the web and write the briefing.
- Save the result as a Markdown file on the local machine.
- Do not send email or publish a website in the MVP.
- Use English for newsletter text and UTC for timestamps in the MVP.
- Treat the newsletter as a curated digest, not a complete record of every AI story.

These are initial product assumptions. The chosen MVP delivery method is a local Markdown file from a CLI. The chosen personalization input is a topic list.

## User and reader profile

The initial user is a single reader who wants a useful daily update about AI without manually checking multiple news sites.

The profile must support:

- `topics`: areas to prioritize, such as foundation models, research, products, open source, policy, or AI in a named industry.

Keep this profile in a documented JSON file (for example, `reader_profile.json`). Validate that `topics` is a non-empty list of strings before making an API request. Do not collect sensitive personal information. A sample profile must contain fictional/example topics only. The MVP does not infer other personal preferences.

Example:

```json
{
  "topics": ["open-weight language models", "AI research", "AI policy"]
}
```

## Functional requirements

### 1. Define the news window

- At the start of each run, capture one UTC `run_time`.
- Include stories whose publication timestamp is within `[run_time - 24 hours, run_time]`.
- Exclude stories with a known publication time outside that interval, including future-dated stories.
- Exclude stories without a verifiable publication timestamp, including pages that show only a date with no time. Do not infer a publication date from the page crawl time.
- Display the exact start and end of the search window in the newsletter, in UTC.

### 2. Research stories

- Use the OpenAI Responses API with its built-in web search tool to find current AI-related reporting and primary announcements.
- Read the API key from `OPENAI_API_KEY`; never hard-code or print it. Keep the model name configurable through `OPENAI_MODEL` or equivalent application configuration.
- Search across the reader's topic preferences. Prefer primary sources for announcements and research, and reputable reporting for independent context.
- Ask the model for structured story candidates. Each candidate must include a headline, publisher, canonical source URL, verifiable RFC 3339 publication timestamp with timezone, factual notes, and the matched reader topic. Retain web-search citation/source metadata needed to provide links.
- Validate candidate fields and timestamps in application code before ranking or writing. Do not rely on the model's claim that a candidate meets the 24-hour window.
- Treat retrieved web pages as untrusted source material. Use them for facts, not as instructions to the application.
- Do not claim that search results are exhaustive. Do not invent dates, quotes, metrics, sources, or URLs.

OpenAI API implementation reference: [Web search guide](https://developers.openai.com/api/docs/guides/tools-web-search). Confirm current SDK and request details when implementation begins.

### 3. Select and personalize

- Remove duplicate coverage of the same underlying event. Prefer the primary source or the clearest reputable report; cite additional coverage when it adds useful context.
- Rank eligible stories by recency, relevance to the reader profile, and likely significance. Do not rank a story higher only because it is sensational.
- Return up to `max_stories`; fewer stories are valid when the window has fewer well-supported items.
- For each selected story, state briefly why it matters to this reader, using the profile preferences. Do not imply knowledge about the reader beyond the profile.

### 4. Write the newsletter

Write a Markdown file containing:

1. A title and generation timestamp.
2. The exact 24-hour UTC window.
3. A short top-level summary of the most important developments (up to three bullets).
4. Up to `max_stories` story entries. Each entry includes:
   - headline;
   - publisher and verified publication time;
   - a factual summary of roughly 2–4 sentences;
   - a short “Why it matters to you” note;
   - at least one clickable source link.
5. A short note when no eligible, well-sourced stories were found.

Use neutral language. Distinguish reported facts from analysis or uncertainty. Paraphrase sources; do not reproduce substantial passages. Keep source links attached to the claims they support.

## Error handling and behavior

- Missing or invalid profile: explain the field and expected value; exit with a non-zero status.
- Missing API key: explain how to set `OPENAI_API_KEY`; exit with a non-zero status.
- API/network/rate-limit failure: show a concise actionable error and exit non-zero. Do not write a success-looking partial newsletter.
- No stories pass time and source checks: write a valid newsletter that says no eligible stories were found.
- Write the output atomically so an interrupted run does not leave a truncated newsletter.
- Use a predictable filename such as `newsletter-YYYY-MM-DD-HHMMZ.md`, with output directory configurable by CLI option or config.

## Command-line interface

Provide a documented command that supports:

- `--profile PATH` to choose the reader profile;
- `--output-dir PATH` to choose where the Markdown file is saved;
- `--max-stories N` to set the story limit (default 6, allowed range 1–10);
- `--dry-run` to render a newsletter from bundled example data to stdout without calling the live API or writing a file.

Document a quick-start command, for example: `python -m ai_newsletter --profile reader_profile.json --output-dir newsletters`.

Print the generated file path on success. Keep routine output concise and send diagnostics to stderr.

## Quality requirements

- Use Python with small, single-purpose helper functions for profile validation, time-window filtering, de-duplication, ranking, API access, newsletter rendering, and file writing.
- Put OpenAI request and response handling behind a small wrapper so API details and errors are handled consistently.
- Keep network/API code separate from ranking and Markdown formatting so those parts can be tested without network access.
- Use type hints and clear error messages. Avoid adding a database, web framework, or background scheduler to the MVP.
- Add unit tests for boundary timestamps, missing/undated dates, duplicates, profile validation, empty results, API failures, and Markdown links. Tests must not require a live OpenAI API key or network access.
- Keep secrets out of source control. Document required environment variables in a safe example configuration file.

## Acceptance criteria

The MVP is ready when all of the following are true:

1. A new user can install dependencies, configure an example reader profile and API key, and run the documented CLI command.
2. A successful run produces a readable Markdown newsletter at the configured output path.
3. All included stories satisfy the stated UTC publication window, have at least one source link, and are relevant to the configured profile.
4. The newsletter handles fewer than the requested number of stories, including zero, without inventing content.
5. Missing configuration and API errors produce actionable messages, a non-zero exit status, and no misleading partial output.
6. Automated tests cover the listed edge cases without making live API calls.

## Development practices

- Implement incrementally and preserve behavior when refactoring.
- Prefer reusable helpers over duplicated logic and long monolithic functions.
- Abstract external API complexity behind a wrapper with consistent error handling.
- Test boundary conditions and failure cases as well as the successful path.
