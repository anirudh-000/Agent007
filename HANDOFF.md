# Handoff (2027-01-01)

## Done
- `.devcontainer/devcontainer.json`: image changed to `javascript-node:24`, added the `anthropic.claude-code` extension, and a `postCreateCommand` that installs Claude Code.
- Committed and pushed to `origin/dev` as `0d228df` ("Added Settings for Claude").

## Not yet verified
- The new dev container has not been built. In the new codespace (created from `dev`), check that `node -v` shows v24 and `claude --version` works.

## Open, set aside by choice
- An error shown in the editor for `tsconfig.json`. The command-line type check (`tsc --noEmit -p .`, TypeScript 5.9.3) printed no errors. Unconfirmed guess: a `baseUrl` deprecation warning from VS Code's TypeScript. The actual message has not been seen.

## Not carried over
- Claude login and chat history live outside the repo, so a new codespace needs a fresh login.
