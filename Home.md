# Anamnesia wiki

Documentation for Anamnesia: local-first long-term memory for Claude Code.

The [README](https://github.com/Flohs/anamnesia/blob/main/README.md) tells you what this is and gets it running.
These pages are what comes after that.

## Start here

| I want to | Read |
|---|---|
| Install it and get a first session working | [Getting started](getting-started) |
| Understand a setting, or where a value came from | [Configuring](configuration), then [config reference](reference-config) |
| Know what it keeps and what it throws away | [Memory model](memory-model) |
| Know when it writes and what it sends | [Hooks](hooks) |
| Know how it decides what is worth keeping | [Extraction](extraction) |
| Know how it finds things again | [Retrieval](retrieval) |
| Fix something that is broken | [Troubleshooting](troubleshooting) |
| Work on the code | [Architecture](architecture) |

## Reference

Complete listings, one page each:

- [Configuration](reference-config), all 55 settings with defaults and environment variables
- [CLI](reference-cli), every command and subcommand
- [MCP tools](reference-mcp-tools), the 24 tools Claude can call
- [HTTP API](reference-http-api), the 28 routes the server serves

## The short version

One Go binary is the CLI, the Claude Code hooks and the memory server, so
those three can never be on different versions. It manages one Postgres
container through the `docker` CLI. There is no compose file and no Anamnesia
image.

Seven hooks watch a Claude Code session. Checkpoints land as rows in
`sources`. A background extractor reads them, runs a surprise gate, asks a
model what is worth keeping, and writes typed memory. The default answer is
`NOOP`, because most conversation is noise. Raw content expires after seven
days.

Retrieval fuses vector similarity, full-text search and a graph walk, and
hands the result back at the start of your next session.

Nothing leaves your machine except the model calls you configure.

## Related documents

- [SECURITY.md](https://github.com/Flohs/anamnesia/blob/main/SECURITY.md), what is stored and what leaves the machine
- [CONTRIBUTING.md](https://github.com/Flohs/anamnesia/blob/main/CONTRIBUTING.md), working against a throwaway install
- [The LongMemEval baseline](https://github.com/Flohs/anamnesia/blob/main/docs/longmemeval-retrieval-baseline.md), the full measurement record
