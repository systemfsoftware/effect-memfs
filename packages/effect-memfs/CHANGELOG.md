# @systemfsoftware/effect-memfs

## 7.0.0

### Major Changes

- Require Node.js 26 or later. The package now declares `engines.node` as `>=26.0.0`, the line the workspace tests on.

## 6.0.11

### Patch Changes

- The README says that a `null` entry in `MemoryFileSystem.make` creates an empty directory.

## 6.0.10

### Patch Changes

- The README says what `withCwd` changes: where relative starting files go and where `glob` searches. Later calls take
  absolute paths.

## 6.0.9

### Patch Changes

- `readLink` on a path that is not a link now fails with reason `Unknown`, as Node's file system does, instead of `InvalidData`. This keeps `glob` working under `effect` 4.2.

- The README shows how to provide an in-memory `FileSystem` with `MemoryFileSystem.make`.

## 6.0.8

### Patch Changes

- The package description names Effect, which provides `FileSystem`, instead of `@effect/platform`.

## 6.0.7

### Patch Changes

- Releases are versioned by pnpm from this version on. The published code is unchanged.

## 6.0.6

### Patch Changes

- Requires Effect ^4.1.2.

  Works with effect 4.1.4.

## 6.0.5

### Patch Changes

- First release tagged from this repository and published to npm through trusted publishing.
