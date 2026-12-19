# GitHub Actions Pins

> [!NOTE]
> This repository is no longer maintained. The published pins are no longer updated,
> and requests for new pins are no longer processed.
> Use [**`gh actions-lock`**](https://github.com/github/gh-actions-lock) to generate and verify a lockfile for the GitHub Actions your workflows use.

A repository for tracking pinned GitHub Actions metadata.

The source list lives in `actions.csv`. Each row contains two columns:
`action,ref_override`, leaving `ref_override` empty when no override is needed.

Action subpaths remain part of the pin key, while metadata resolves against the
root `owner/repo`. Full commit SHA references do not need pin-list entries.

The published `pins.json` file is deployed to
[`https://unfun.co/pins.json`](https://unfun.co/pins.json).

## License

© 2026 [Daniel Morris]\
Made available under the terms of the [MIT License].

[daniel morris]: https://unfun.co
[mit license]: LICENSE.md
