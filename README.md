# Homebrew tap for ssoxy and mmate

```sh
brew tap felipecrs/tap https://github.com/felipecrs/tap
brew install felipecrs/tap/ssoxy
brew install felipecrs/tap/mmate
```

- [ssoxy](https://ssoxy.felipecrs.com) gives CLIs, MCP servers and scrapers your browser session, never the cookie.
- [mmate](https://mmate.felipecrs.com) is one local router that lets Claude Code, Codex, GitHub Copilot CLI and VS Code use any model.

Installing by the full name also trusts that one formula, which Homebrew asks for with any tap that isn't its own ([Tap Trust](https://docs.brew.sh/Tap-Trust)). `brew upgrade ssoxy` and `brew upgrade mmate` update them. The release workflow of each project writes its formula for every release: [felipecrs/ssoxy](https://github.com/felipecrs/ssoxy) and [felipecrs/mmate](https://github.com/felipecrs/mmate). Edit the template in that repository, not the formula here.
