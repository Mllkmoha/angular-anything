# Contributing

Thanks for helping improve Angular Anything. This guide covers the local setup, checks, and the two common ways to extend the project. For command behaviour and case semantics, use the [reference](docs/reference.md).

## Set up

Use Node.js 24 or newer and pnpm.

```sh
pnpm install
pnpm exec playwright install chromium
pnpm aa doctor
```

The Blazor fixture additionally needs the .NET 11 SDK. You do not need .NET to work on the rest of the project.

## Run checks before a pull request

```sh
pnpm typecheck
pnpm test
```

The full test suite drives Chromium and takes several minutes. The project reports 649 tests taking about 6.5 minutes on a Mac; allow enough time for the run to finish.

To run one test file:

```sh
node --test test/case.test.ts
```

Replace `case.test.ts` with the test file you want to run.

## Teach the tool a framework mark

A framework mark is removed from the canonical DOM only when the framework is proven for that element. Do not remove a mark based only on a tag name or an assumption.

- Prove the framework on the page using the evidence available to the DOM inspection.
- Drop the framework mark only on the element where that proof exists.
- Add a framework flavor case and a “kept without the framework” case to `test/dom.test.ts`.
- Update the framework-mark list in the “The canonical DOM” section of `docs/reference.md` when the supported behavior changes.

Keep the tests focused on both sides: a proven framework mark is normalized, and the same mark is retained when the framework is not proven.

## Add a fixture

A fixture is a sample application used to exercise recording and gating against a real framework or runtime.

- Add the fixture as a package under `fixtures/` and give it the scripts and dependencies it needs.
- Register its port in `fixtures/server.ts`.
- Add the package to `pnpm-workspace.yaml`.
- Build and start the fixture using the existing fixture scripts where applicable.
- Record its cases with `pnpm aa record fixture --source <name> --url <original-url>`.
- Run the Angular fixture through `gate` against the recorded source. Use the command shape documented in [Setting up the Angular port](docs/reference.md#setting-up-the-angular-port), supplying the suite, source, port URL, and original URL.
- Do not edit `recordings/` by hand. Generate recordings with the CLI so the recorded data matches the tool's format and checks.

The Blazor fixture is the exception that needs the .NET 11 SDK. Its build command is `pnpm fixtures:build:blazor`; other workspace fixtures are built with `pnpm fixtures:build`.

## Documentation

Use plain sentences and describe observable behavior exactly. Avoid promising behavior that the implementation and tests do not establish.

When a change affects behavior, update `docs/reference.md`. Update `llms.txt` and the README as well when the changed behavior affects the agent workflow, installation, commands, or user-facing overview.

## Where to start

Look for issues labelled [good first issue](https://github.com/erkamyaman/angular-anything/labels/good%20first%20issue). Before starting a larger change, comment on the issue so maintainers can confirm that the approach fits the project.

## Pull requests

Keep changes focused, explain the behavior being changed, and include the relevant tests and documentation. Run the checks above before opening a pull request.
