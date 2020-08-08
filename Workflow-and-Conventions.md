# Workflow

## Branches

There are two main branches, `master` and `develop`.

The `master` branch is always stable and can be used for CD.
The `develop` branch is continuously deployed to a test instance at [velcom.aaaaaaah.de](https://velcom.aaaaaaah.de/).
When the `develop` branch appears to be stable enough, the `master` branch is fast-forwarded to its current state.

The `develop` branch is used for development roughly following GitHub flow:
- Feature branches originate in the `develop` branch and are merged back into it via PRs.
- It should be stable, but exceptions can be made in certain situations.

## PRs

PRs should originate from and merge back into the `develop` branch.
They should stay open for at least one working day (Mon-Fri) so that everyone has a chance to see it.
Before a PR is merged, it should be reviewed by at least one or two people, depending on the topic.
Usually, a PR is merged by the initial author.

## Documentation

Whenever possible, document things in this wiki.
Otherwise place the documentation in the `docs/` directory in the main repo.
This might be necessary with files like the openapi specification.

# Conventions

## Labels

Labels should always be used in lowercase.
The following labels can be used, if applicable:
- `frontend` (concerns the frontend)
- `backend` (concerns the backend)
- `runner` (concerns the runner)
- `shared` (concerns the shared package)
- `meta` (concerns dependencies and other build tool config files)
- `docs` (improvements or additions to documentation)

Commits should be labeled by prefixing the commit summary with one or more labels, for example:
- `[runner] Always delete received benchrepo tar`
- `[backend,runner] Do not set results when runner is reset on connect`

Issues and PRs should not contain labels in the title like commits. Instead, they are labeled via GitHub.

## Code style

This is an attempt at providing instructions for reproducible code autoformatting in intellij.

1. Import the [google style](https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml) as project style
2. Editor > General
    1. Enable `Ensure an empty line at the end of a file on Save`
3. Editor > Code editing
    1. Enable `Imports optimization`
4. Editor > Code style > Java > Tabs and Indents
    1. Enable tabs and smart tabs
    2. Set the continuation indentation to 2
5. Editor > Code style > Java > JavaDoc
    1. Disable `Align parameter descriptions` and `Align thrown exception descriptions`
    2. Enable `Indent continuation lines`