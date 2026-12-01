# Swift Agent Skills

Focused agent skills for Swift and The Composable Architecture (TCA) refactors, for Codex and Claude Code. Run these commands from the project where you want to use the skills. Each install selects only the named skill and installs it for both agents; drop either `--agent` flag to install for just one. The update command refreshes that project's copy.

## Model Swift domain state

[m23-model-swift-domain-state](m23-model-swift-domain-state/SKILL.md) helps replace related booleans and optionals with an enum when they describe mutually exclusive states of one operation. It keeps genuinely independent state separate and calls out transition, cancellation, and stale-response behavior to preserve during a refactor.

Install:

```sh
npx --yes skills add https://github.com/demianturner/swift-skills --skill m23-model-swift-domain-state --agent codex --agent claude-code --yes
```

Update:

```sh
npx --yes skills update m23-model-swift-domain-state --project --yes
```

## Organise TCA modules

[m23-organise-tca-modules](m23-organise-tca-modules/SKILL.md) groups a feature module's files by responsibility: client, domain, model, resources, and view. It keeps tests in the module's test target and avoids adding empty folders or moving shared types into a feature merely to match a template.

Install:

```sh
npx --yes skills add https://github.com/demianturner/swift-skills --skill m23-organise-tca-modules --agent codex --agent claude-code --yes
```

Update:

```sh
npx --yes skills update m23-organise-tca-modules --project --yes
```

## Extract a Swift module

[m23-extract-swift-module](m23-extract-swift-module/SKILL.md) decides whether a new target or package earns its permanent cost, then covers cohesion, coupling, dependency direction, public API, static versus dynamic linking, testability, and build time. It also names the over-modularisation symptoms to fix, keeps types under about 50 lines grouped with their relatives instead of alone in files or modules, and requires the temporary `@_exported` imports and `typealias` bridges used during a move to be deleted once the extraction is complete. Its extraction procedure closes Xcode before manifest edits, resolves dependencies once, then reopens the workspace on the developer's original scheme so package changes do not leave the developer facing "modified by another application" or "open in another Xcode process" dialogs.

Install:

```sh
npx --yes skills add https://github.com/demianturner/swift-skills --skill m23-extract-swift-module --agent codex --agent claude-code --yes
```

Update:

```sh
npx --yes skills update m23-extract-swift-module --global --yes
```

## Avoid unnecessary detached tasks

[m23-avoid-task-detached](m23-avoid-task-detached/SKILL.md) guides refactors where a TCA effect uses `Task.detached` only to move CPU-intensive work off the main actor. It favors an async dependency operation with explicit isolation, while preserving cancellation and leaving intentionally independent tasks alone.

Install:

```sh
npx --yes skills add https://github.com/demianturner/swift-skills --skill m23-avoid-task-detached --agent codex --agent claude-code --yes
```

Update:

```sh
npx --yes skills update m23-avoid-task-detached --project --yes
```

## Resolve Xcode package state

[m23-resolve-xcode-package-state](m23-resolve-xcode-package-state/SKILL.md) diagnoses package declarations, destinations and permission failures before escalating. It rules out stale tooling state first, such as duplicate Xcode windows on one workspace or a partial build product left by an interrupted build, and reconciles workspace resolution drift with a single resolve. It resolves dependencies when needed, verifies the smallest affected target and avoids routine resets, cleans and full app builds.

Install:

```sh
npx --yes skills add https://github.com/demianturner/swift-skills --skill m23-resolve-xcode-package-state --agent codex --agent claude-code --yes
```

Update:

```sh
npx --yes skills update m23-resolve-xcode-package-state --project --yes
```
