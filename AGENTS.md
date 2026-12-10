# AGENTS.md

Operating notes for AI coding agents working in this repository. Everything here comes from the files in the tree, so trust it over guesses and update it when the facts change.

## What this repository is

hoodkit is a TypeScript toolkit for Robinhood Chain (chain ID 4663) built on the `hoodchain` SDK (repo `robinhood-chain-sdk`). Published on npm as `hoodkit`. Every module takes a `HoodClient` from `hoodchain`.

- Docs site: https://nirholas.github.io/robinhood-chain-kit/ (static files in `docs/`, GitHub Pages from `main` and `/docs`)
- License: proprietary, see `LICENSE`

## Layout

- `src/index.ts`: public exports of the default entry point. `src/react/index.ts`: the `hoodkit/react` entry point. A new public export goes in one of these.
- `src/stream/`: `Stream<T>` (`stream.ts`), `runLogCursor` gap-fill engine (`log-cursor.ts`), `streamPrices`, `streamSwaps`, `streamLaunches`, `streamPortfolio` (`index.ts`), Uniswap v3 pool helpers (`uniswap.ts`).
- `src/cache/`: `createHoodCache`, `MemoryLruStore`, request coalescing.
- `src/batch/`: `plan` and `createBatcher` over Multicall3.
- `src/indexer/`: `createIndexer` (SQLite via the optional `better-sqlite3` peer) and `candles.ts`.
- `src/strategy/`: `Position` (PnL), `SpendCap`, `createPriceTriggers`, `createTwapExecutor` (dry run unless the client has a wallet).
- `tests/unit/`: offline tests, one file per module. `tests/live/mainnet.test.ts`: reads the public mainnet RPC.
- `examples/`: four scripts that import the built package, and `examples/react-demo` (its own Vite project).
- `plugins/hoodkit/`, `.claude-plugin/`: Claude Code plugin packaging.

## Commands

| Task | Command |
|---|---|
| install | `npm install` |
| build (tsup) | `npm run build` |
| unit tests | `npm test` |
| live tests | `npm run test:live` |
| typecheck | `npm run typecheck` |
| API reference | `npm run docs:api` |

Node must satisfy `^22.20.0 || >=24.5.0` (`engines`). Run typecheck, tests and build before a PR.

## Rules

- `hoodchain` and `viem` are peer dependencies and are never bundled. `react`, `better-sqlite3` and `ws` are optional peers: code that needs one must throw a message naming the package to install.
- Each new public export gets a unit test in `tests/unit` and an entry in the README API reference.
- Strategy code that can send funds stays dry-run by default and honors `SpendCap`.
- Never commit keys. `.env` is gitignored.
- Keep `README.md` accurate in the same commit as any change to behavior, commands or exports.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/robinhood-chain-kit/issues
- Security issues: private report at https://github.com/nirholas/robinhood-chain-kit/security/advisories/new
