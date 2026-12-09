# moov-io/coderabbit

Central [CodeRabbit](https://docs.coderabbit.ai/configuration/central) configuration for the [moov-io](https://github.com/moov-io) organization.

CodeRabbit reads `.coderabbit.yaml` from `moov-io/coderabbit` and applies it to every `moov-io` repository that does not have its own configuration file. Change [`.coderabbit.yaml`](.coderabbit.yaml) only in this repository. [`moov-io/.github`](https://github.com/moov-io/.github) has a copy of `.coderabbit.yaml`, but CodeRabbit does not read that copy.

## Code guidelines

A repository that uses the central configuration also takes its [code guidelines](https://docs.coderabbit.ai/knowledge-base/code-guidelines) from `moov-io/coderabbit`. CodeRabbit does not read the guideline files in the reviewed repository, for example a repository-local `AGENTS.md`.

This configuration loads the org rules in [`moov-io/.github/AGENTS.md`](https://github.com/moov-io/.github/blob/master/AGENTS.md) as a review guideline. The org `AGENTS.md` says that, on conflict, a repository-local `AGENTS.md` has priority. CodeRabbit does not apply that local file while the repository uses only the central configuration.

If a repository has local rules, add a `.coderabbit.yaml` to that repository:

```yaml
inheritance: true
```

When a repository has its own `.coderabbit.yaml`, CodeRabbit reads the guideline files in that repository. `inheritance: true` keeps the central settings.

## Verify the configuration

1. Make sure that the CodeRabbit app is installed on the repository.
2. Open a pull request in the repository.
3. Post `@coderabbitai configuration` as a comment.

The reply shows the resolved configuration and the source of each value. For a repository that uses the central configuration, the source line names the file in `moov-io/coderabbit`.
