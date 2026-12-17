# Working on Tower

How the repository is run. The same rules, in short form, are in [CONTRIBUTING.md](https://github.com/byzandome/tower/blob/main/CONTRIBUTING.md).

## Who can do what

- **Issues** are open to everyone: bugs, questions and ideas.
- **Pull requests** can be opened only by collaborators. If you want to propose a change, open an issue first.
- **Security problems** are reported privately. See [SECURITY.md](https://github.com/byzandome/tower/blob/main/SECURITY.md).
- **GitHub Projects** are not used.

## Branches and merging

- Work on a branch and open a pull request into `main`.
- `main` cannot be force-pushed or deleted, and conversations must be resolved before merging. No approval count is required, because the project has a single maintainer.
- Pull requests are merged by **squash only**. The pull request title and description become the commit on `main`, and the branch is deleted after merging.

## Commit messages

The squash commit is the pull request title, so the title is what must follow Conventional Commits:

```
type(scope): summary
```

- Types: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `build`, `ci`, `chore`, `revert`.
- Scope: the app or package, such as `api`, `web`, `admin`, `ios` or `android`.
- Add `!` after the scope for a breaking change, and explain it in the body.
- Write in English, in the imperative, under 72 characters.

Each app will be versioned independently from these commits, so the type and scope decide the next version of the app they touch. The tooling that validates titles and calculates versions is planned for phase 0; Release Please in manifest mode is the leading candidate and Changesets the alternative.

## Language

Code, API routes, commits, issues and documentation are in English. The apps are localised in Spanish and English.

## Decisions and vocabulary

- Use the terms in the glossary. If one is missing or unclear, change the glossary in the same pull request.
- A decision that is hard to reverse, surprising without context and a real trade-off gets a short ADR in `docs/adr`. A change of mind gets a new ADR that explains it.

## Repository security

The repository was configured with the GitHub Security Lab's `gh-secure` extension:

- branch protection on `main`;
- private vulnerability reporting;
- secret scanning with push protection;
- Dependabot alerts and security updates;
- CodeQL code scanning.

Run `mise run setup:gh-secure` to install the extension, then `gh secure status` to check the state. Code scanning needs source code in a supported language, so run `gh secure` again when the first apps exist.

Never commit credentials, keys or personal data.
