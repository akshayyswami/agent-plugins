# agent-plugins

Claude Code plugins from [akshayyswami](https://github.com/akshayyswami). Each one has its own repo, a measured number and planted faults that CI runs on every push.

```
/plugin marketplace add akshayyswami/agent-plugins
/plugin install ats-resume-tailor@agent-plugins
/plugin install agent-capability-scanner@agent-plugins
/plugin install aws-diagram-generator@agent-plugins
```

| Plugin | What it does | Repo |
|---|---|---|
| ats-resume-tailor | A resume tailor that can't make things up: every line traces to evidence you verified. | [ats-resume-tailor](https://github.com/akshayyswami/ats-resume-tailor) |
| agent-capability-scanner | Map what an AI agent can actually do when it reads something malicious. | [agent-capability-scanner](https://github.com/akshayyswami/agent-capability-scanner) |
| aws-diagram-generator | Architecture diagrams compiled from your infrastructure code, not imagined by a model. | [aws-diagram-generator](https://github.com/akshayyswami/aws-diagram-generator) |

Each entry is pinned to a release tag. A new release of a plugin reaches this list when its tag is moved in `.claude-plugin/marketplace.json`.

postgres-schema-mcp is an MCP server, not a plugin. It installs from PyPI and the MCP Registry, see its [repo](https://github.com/akshayyswami/postgres-schema-mcp).

## License

MIT, see [LICENSE](LICENSE).
