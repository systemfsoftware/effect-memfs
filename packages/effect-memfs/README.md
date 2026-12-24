# @systemfsoftware/effect-memfs

In-memory FileSystem for Effect.

## Install

```sh
pnpm add @systemfsoftware/effect-memfs effect
```

Its peer dependencies, `effect@^4` and `typescript@>=5.0.0`, come from your project: this package declares them but
does not install them, so one copy is shared with the rest of your project.

## Usage

`MemoryFileSystem.make` takes the files the filesystem starts with; its `layer` provides `FileSystem`. A string or
`Uint8Array` is a file's content, and `null` creates an empty directory.

```ts
import { MemoryFileSystem } from '@systemfsoftware/effect-memfs'
import { Effect, FileSystem } from 'effect'

const memory = MemoryFileSystem.make({ '/notes/hello.txt': 'hello' })

const program = Effect.gen(function*() {
  const fs = yield* FileSystem.FileSystem
  return yield* fs.readFileString('/notes/hello.txt')
})

Effect.runPromise(program.pipe(Effect.provide(memory.layer))).then(console.log) // hello
```

`MemoryFileSystem.make(files).withCwd('/home')` places starting files named without a leading slash under `/home`, and
`glob` searches there by default. Later calls on the filesystem take absolute paths.

## Entry points

- `@systemfsoftware/effect-memfs`

## API

The public surface is generated from the source and versioned with the package: [`etc/effect-memfs.api.md`](./etc/effect-memfs.api.md).

## License

Apache-2.0. Part of [systemfsoftware](https://github.com/systemfsoftware/effect-memfs/tree/main/packages/effect-memfs#readme).
