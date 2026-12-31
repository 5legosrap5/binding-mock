# Copilot repository instructions

## Project

This repository is `@serialport/binding-mock`, a TypeScript implementation of mock
serial port bindings for Node.js.

## Working conventions

- Keep source and tests in `lib/`.
- Write code in TypeScript and follow the existing 2-space, single-quote style.
- Do not add semicolons.
- Preserve public API compatibility unless the change explicitly requires an update.
- Use existing Node, TypeScript, and testing patterns rather than introducing a
  framework or dependency for a small change.
- Keep changes focused and add or update the smallest relevant test.

## Validation

Run the smallest relevant test first:

- `npm test`
- `npm run lint`
- `npm run build`

For most source changes, run `npm test` and `npm run lint`.
