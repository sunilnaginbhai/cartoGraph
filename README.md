# CartoGraph

CartoGraph maps dependencies in public JavaScript and TypeScript repositories. Start with a file, trace its imports and inspect the modules it depends on. The parser reports unresolved imports so you can see where the map is incomplete.

## Try the parser locally

Use Node.js 24 and pnpm 11.24.0. From the repository root, run the bundled example.

```sh
pnpm install --frozen-lockfile
pnpm parse parser/fixtures/kinds --out result.json
```

Open [index.ts](./parser/fixtures/kinds/index.ts). It imports a value, re-exports it and loads the same module dynamically. All three statements point to [target.ts](./parser/fixtures/kinds/target.ts). Compare the import report with the dependency edges in `result.json`.

## Reading the result

A resolved import points to a file in the repository. An external package, an excluded path and an import the parser could not resolve are counted separately. The [CLI](./parser/cli.ts) prints the source file, specifier and reason for each unresolved import.

## How the map works

1. The [analysis pipeline](./lib/analysis/pipeline.ts) fetches a public repository and selects the source files.
2. The [parser](./parser/parser.ts) uses ts-morph to inspect JavaScript and TypeScript imports. It skips generated directories such as `dist` and `node_modules`.
3. The [graph builder](./parser/graph.ts) removes duplicate edges and computes graph metrics.
4. The [map view](./app/components/dependency-map.tsx) draws the results in the Next.js workspace.

The local parser example runs separately from the hosted workspace. The web app uses Clerk and Supabase. A static import map describes relationships in the source code. It cannot tell you which code paths run for a particular request.

See the [project design](./docs/project-doc.md) for the reasoning behind the map. The [phase specifications](./docs/specs/) describe the planned behavior and acceptance checks.
