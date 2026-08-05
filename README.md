# eve-claude-skills

Claude Code skills for EVE Online development.

## Skills

- **[eve-esi](eve-esi/)** — building, reviewing, or debugging code that calls
  the ESI API (`esi.evetech.net`): SSO/OAuth2 authentication, User-Agent
  requirements, rate limiting, ETag caching, pagination, and reading the live
  OpenAPI spec.
- **[eve-sde](eve-sde/)** — working with the Static Data Export (SDE): what's
  in it, the JSONL source format, which table holds what, and loading it into
  a SQL database.

## Installing

Copy (or symlink) a skill directory into your Claude Code skills folder, e.g.:

```bash
cp -r eve-esi eve-sde ~/.claude/skills/
```

## License

MIT — see [LICENSE](LICENSE).
