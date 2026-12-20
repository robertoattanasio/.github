# Contributing

Thanks for taking the time to contribute.

## Reporting a bug

Open an issue in the repository of the package. Include:

- what you expected and what happened instead;
- the steps to reproduce it, or a minimal example;
- the version of the package.

## Suggesting a feature

Open an issue that describes the problem you want to solve and how you would like it to work.

## Writing an issue

One problem, one issue, in English and plain words.

The title names the component or area, then what happens: `<Component or area>: <what happens>`. The type goes in the label, not in the title:

- `bug`: something does not work as it should
- `enhancement`: a new feature or an improvement
- `documentation`: the README or the docs to write or correct
- `other`: anything else, such as structure, cleanup, scripts or releases

The body says what happens and what should happen instead, how to see it, where it happens, and the version of the package on the last line. Leave out `## Steps` when there is nothing to reproduce, and `## Where` when you don't know it: never guess a file.

Each label has its [template](https://github.com/robertoattanasio/.github/tree/master/.github/ISSUE_TEMPLATE): pick it when you open the issue, and it sets the label and the sections to fill in.

## The rules

Every repository follows the same rules, written once in [tools](https://github.com/robertoattanasio/tools). They ship with it: after `npm install` they are in `node_modules/@robertoattanasio/tools/docs/`.

- [Code](https://github.com/robertoattanasio/tools/blob/master/docs/code.md): how the code is written
- [Package](https://github.com/robertoattanasio/tools/blob/master/docs/package.md): how a package is made
- [Release](https://github.com/robertoattanasio/tools/blob/master/docs/release.md): how a package is released

Read them before you start. The `AGENTS.md` of each repository points to them, and its `CLAUDE.md` loads them for Claude.

## Submitting a pull request

Every change goes through an issue and a pull request, the maintainer's own included.

1. Open an issue, or pick an open one.
2. Create a branch from `master`, named `issues/<issue number>` and linked to the issue: in a fork, or in the repository itself with write access. One issue, one branch.

   ```sh
   gh issue develop 12 --name issues/12 --base master --checkout
   ```

3. Install the dependencies.

   ```sh
   npm install
   ```

4. Make your change, and update the documentation if it changes how the package is used.
5. Check the package.

   ```sh
   npm run prettier:check
   npm run lint
   npm run ts:check --if-present
   npm run build --if-present
   ```

6. Add a changeset that describes the change.

   ```sh
   npx changeset
   ```

7. Open the pull request to `master`, and link the issue with `Closes #<issue number>` in its description: merging it closes the issue.

## Releasing

A package is released from GitHub with [Changesets](https://github.com/changesets/changesets). From the issue to npm:

1. The issue gets its branch, `issues/<issue number>`.
2. The change is committed on that branch together with its changeset: the bump (patch, minor, major) and a summary, in a file under `.changeset/`.
3. The pull request is merged into `master` and closes the issue.
4. An action opens a pull request named "Version Packages" and keeps it up to date: it holds the next version in `package.json` and the summaries in `CHANGELOG.md`.
5. The maintainer merges "Version Packages" when it is time to release. That merge publishes the version to npm, tags it and writes the release on GitHub.

Nothing is published until "Version Packages" is merged, and a change without a changeset is never released. The details are in [Release](https://github.com/robertoattanasio/tools/blob/master/docs/release.md).
