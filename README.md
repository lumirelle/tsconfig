# Lumirelle's TypeScript Config

[![npm version][npm-version-src]][npm-version-href]
[![npm downloads][npm-downloads-src]][npm-downloads-href]
[![bundle][bundle-src]][bundle-href]
[![JSDocs][jsdocs-src]][jsdocs-href]
[![Codecov][codecov-src]][codecov-href]
[![License][license-src]][license-href]

> [!IMPORTANT]
>
> This package has been merged into [`@lumirelle/code-style`](https://github.com/lumirelle/code-style) and is no longer maintained. See [Migrating to `@lumirelle/code-style`](#migrating-to-lumirellecode-style).

> [!Caution]
>
> Since `0.1.0`, this package only supports _TypeScript_ 6.0 and above, if you are using older versions of _TypeScript_, please use `0.0.x` versions.

Lumirelle's opinionated _TypeScript_ config.

## Migrating to `@lumirelle/code-style`

The standalone `@lumirelle/tsconfig` package has been merged into [`@lumirelle/code-style`](https://github.com/lumirelle/code-style), which is the single entry point for TypeScript configs. There is no compatibility layer or codemod, so update your dependency and `extends` paths together.

Replace the dependency:

```bash
nub remove -D @lumirelle/tsconfig
nub add -D @lumirelle/code-style
```

If you use pnpm, run `pnpm remove` and `pnpm add` with the same package names. For npm, use `npm uninstall` and `npm install`.

Then update each `extends` field:

| Previous                    | Replace With                  |
| --------------------------- | ----------------------------- |
| `@lumirelle/tsconfig/ts`    | `@lumirelle/code-style/ts`    |
| `@lumirelle/tsconfig/vue`   | `@lumirelle/code-style/vue`   |
| `@lumirelle/tsconfig/react` | `@lumirelle/code-style/react` |

Keep the rest of each `tsconfig.json`, such as `compilerOptions`, `include`, `exclude` and project references. See the [TypeScript Config guide](https://lumirelle.github.io/code-style/guide/typescript#migrating-from-lumirelle-tsconfig) for the full instructions.

## Motivation

The `tsconfig.json` is the configuration file for _TypeScript_ based tools — transilpers (babel, swc, oxc, …), type checkers (tsc, tsrs, …), bundlers (webpack, rollup, rolldown, …), LSP server (tsserver, …), etc. It's used to tell the tool **what files should be included, and how they should be processed**.

In order to get better DX (development experience) and UX (user experience), we need a good `tsconfig.json` setup, so that we can build libaries / applications with correct types and better quality.

## Configuration

### [`@lumirelle/tsconfig/ts`](tsconfig.ts.json)

For _TypeScript_ projects.

### [`@lumirelle/tsconfig/vue`](tsconfig.vue.json)

For _Vue_ projects.

Specially, this config assumes you are using [Vite](https://vitejs.dev/) to build _Vue_ applications, so it limits the language level to **ES2022**, [to align with the default build target of Vite](https://github.com/vuejs/tsconfig/blob/main/tsconfig.dom.json#L11).

### [`@lumirelle/tsconfig/react`](tsconfig.react.json)

For _React_ projects.

Specially, this config assumes you are using [Vite](https://vitejs.dev/) to build _React_ applications, so it limits the language level to **ES2022**, [to align with the default build target of Vite](https://github.com/vuejs/tsconfig/blob/main/tsconfig.dom.json#L11).

## Usage

1. Install this package (also install the referenced types you may need):

   ```bash
   # nub, https://nubjs.com/
   nub add -D @lumirelle/tsconfig
   # pnpm
   pnpm add -D @lumirelle/tsconfig
   # npm
   npm install -D @lumirelle/tsconfig
   # ...

   # Referenced types
   # For example, if you are building a Node.js package:
   nub add -D @types/node
   # ...Or else
   ```

2. Chose the right [example](./examples) for your case:

   - [lib](./examples/lib): TypeScript library.
     - [basic](./examples/lib/basic)
     - [monorepo](./examples/lib/monorepo)
   - [app](./examples/app): Application.
     - [vue](./examples/app/vue)
     - [react](./examples/app/react)

## Real-world Examples

To see the real-world examples:

- TypeScript library project: [lumirelle/starter-ts](https://github.com/lumirelle/starter-ts)
- TypeScript monorepo library project: [lumirelle/starter-ts-monorepo](https://github.com/lumirelle/starter-ts-monorepo)
- Vue application project: [lyrachanter/lumirelle.me](https://github.com/lyrachanter/lumirelle.me/commit/0568b2cd90bba89ca3ae0af1306f9705a298b4d4)

## Sponsors

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/lumirelle/static/sponsors.svg">
    <img src='https://cdn.jsdelivr.net/gh/lumirelle/static/sponsors.svg' alt='Sponsors'/>
  </a>
</p>

## License

[MIT](./LICENSE.md) License © [Lumirelle](https://github.com/Lumirelle)

<!-- Badges -->

[npm-version-src]: https://img.shields.io/npm/v/@lumirelle/tsconfig?style=flat&colorA=18181B&colorB=F0DB4F
[npm-version-href]: https://npmjs.com/package/@lumirelle/tsconfig
[npm-downloads-src]: https://img.shields.io/npm/dm/@lumirelle/tsconfig?style=flat&colorA=18181B&colorB=F0DB4F
[npm-downloads-href]: https://npmjs.com/package/@lumirelle/tsconfig
[bundle-src]: https://img.shields.io/bundlephobia/minzip/@lumirelle/tsconfig?style=flat&colorA=18181B&colorB=F0DB4F&label=minzip
[bundle-href]: https://bundlephobia.com/result?p=@lumirelle/tsconfig
[jsdocs-src]: https://img.shields.io/badge/jsdocs-reference-080f12?style=flat&colorA=18181B&colorB=F0DB4F
[jsdocs-href]: https://www.jsdocs.io/package/@lumirelle/tsconfig
[codecov-src]: https://img.shields.io/codecov/c/gh/lumirelle/tsconfig/main?style=flat&colorA=18181B&colorB=F0DB4F
[codecov-href]: https://codecov.io/gh/lumirelle/tsconfig
[license-src]: https://img.shields.io/github/license/lumirelle/tsconfig.svg?style=flat&colorA=18181B&colorB=F0DB4F
[license-href]: https://github.com/lumirelle/tsconfig/blob/main/LICENSE.md
