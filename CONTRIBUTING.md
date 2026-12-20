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

For example, with the label `bug` (the problem is made up, only to show the format):

```markdown
Dialog: the footer overflows on narrow screens
```

```markdown
On a screen narrower than 360px, the buttons in the footer of a dialog run past its right edge. They should wrap onto a second line inside the dialog.

## Steps

1. Render a `Dialog` with a `Dialog.Footer` that holds two buttons.
2. Narrow the window below 360px.

## Where

`Dialog.Footer`

margo-ui 10.0.1.
```

## The rules

Every repository follows the same rules, written once in [tools](https://github.com/robertoattanasio/tools). They ship with it: after `npm install` they are in `node_modules/@robertoattanasio/tools/docs/`.

- [Code](https://github.com/robertoattanasio/tools/blob/master/docs/code.md): how the code is written
- [Package](https://github.com/robertoattanasio/tools/blob/master/docs/package.md): how a package is made
- [Release](https://github.com/robertoattanasio/tools/blob/master/docs/release.md): how a package is released

Read them before you start. The `CLAUDE.md` of each repository loads them for Claude.

## Submitting a pull request

Every change goes through an issue and a pull request, the maintainer's own included.

1. Open an issue, or pick an open one.
2. Create a branch from `master`, named after the issue: in a fork, or in the repository itself with write access.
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

7. Open the pull request to `master`, and link the issue.

## Releasing

Releases are published from GitHub with [Changesets](https://github.com/changesets/changesets). Each merged pull request adds its changeset, and an action keeps a "Version Packages" pull request open with the next version and its changelog. The maintainer merges it when it is time to release, and the package is published to npm. See [Release](https://github.com/robertoattanasio/tools/blob/master/docs/release.md).
