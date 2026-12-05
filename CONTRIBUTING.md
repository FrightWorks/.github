# Contributing to FrightWorks

Thanks for helping. These rules apply to every FrightWorks repository. A repository can add its own
`CONTRIBUTING.md` with build steps and extra rules; where it says more, it wins.

## Before you start

- For anything bigger than a small fix, open an issue, start a
  [discussion](https://github.com/orgs/FrightWorks/discussions) or ask on the
  [FrightWorks Discord](https://discord.gg/DnE5QcpNUF) first, so two people don't build the same thing and so the
  change fits where the project is going.
- Read the repository's README and its build docs. Using an AI agent? Have it read the repository's
  `.agents/REPO.md` first, where there is one.

## Game data: never

FrightWorks ports contain no game code or assets: the game's data is read from each player's own copy. Keep it that way.
Never commit, attach or link to:

- disc images or anything extracted or dumped from a game;
- textures, models, audio or pictures made from the game's files;
- save files.

We can't help anyone obtain a game. Requests for game files are closed.

## Pull requests

- Work in your own fork, on a branch per topic, and open the pull request from there.
- Everything reaches `main` through a pull request. Don't force-push a branch someone else is reviewing.
- Open it as a draft until it's ready, and keep it to one topic.
- Say plainly what you tested, how, and what you didn't test.
- Screenshots help. Keep personal paths, names and addresses out of them.
- Keep logs, recordings, one-off scripts and local files out of the commit.

## Code and dependencies

- No telemetry anywhere: not in builds, tools, launchers, games or dependencies. Check new dependencies for it.
- A new download in the build or tools: say what it fetches and from where, and pin a version and hash where the
  source allows it. Anything that runs an installer or changes security settings needs a maintainer's OK first.
- Don't tell players to bypass antivirus or OS warnings.

## Security issues

Don't report security problems in public. See [SECURITY.md](SECURITY.md).

## License and credit

By contributing, you agree that your work is released under the license of the repository you contribute to.
Contributors are credited in the project's README and credits.

## Conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
