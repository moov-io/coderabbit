# moov-io/coderabbit

Central [CodeRabbit](https://docs.coderabbit.ai/configuration/central) configuration for the [moov-io](https://github.com/moov-io) organization.

CodeRabbit reads `.coderabbit.yaml` from a repository named `coderabbit` and applies it to every `moov-io` repository that does not have its own config file. Edit [`.coderabbit.yaml`](.coderabbit.yaml) here, then copy the same file to [`moov-io/.github`](https://github.com/moov-io/.github) so the copies stay in sync.

Org coding-agent rules still live in [`moov-io/.github/AGENTS.md`](https://github.com/moov-io/.github/blob/master/AGENTS.md). This configuration loads that file as a review guideline.

A repository that needs extra rules should add `.coderabbit.yaml` with `inheritance: true` rather than replacing this file.
