# homebrew-tap

Homebrew formulae for Pocket Network tools.

```sh
brew tap pokt-network/tap
brew install pokt-network/tap/<formula>
```

The tap works on **macOS and Linux** — Homebrew runs on both.

## About this repository

Formulae in `Formula/` are **generated and pushed automatically** by each
project's release tooling. Do not hand-edit them: the next release overwrites
whatever is here, and an edit made by hand is an edit that silently disappears.

To change what a formula contains, change the release configuration in the
project it belongs to and cut a release.

`brew tap` resolves `pokt-network/tap` to this repository — the `homebrew-`
prefix is how Homebrew finds it, which is why the repository is not named `tap`.

## License

MIT. See `LICENSE`. Each formula installs software under its own license.
