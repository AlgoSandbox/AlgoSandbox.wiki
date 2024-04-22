# Dev Guide

This is the developer guide for AlgoSandbox. This guide assumes you have read the user guide, which outlines the concepts of AlgoSandbox. You should be familiar with terms like components and boxes.

## Getting started

AlgoSandbox uses Bun, NextJS and TailwindCSS.

If you haven't installed Bun, you may install it [here](https://bun.sh/docs/installation).

After installing Bun, you may run AlgoSandbox locally using

```sh
bun i # Install dependencies
bun dev
# AlgoSandbox now runs at localhost:3000
```

## Structure

The main folder structure for AlgoSandbox's codebase is as follows

- `app/` - Pages for the app defined using NextJS' [App Router](https://nextjs.org/docs/app)
- `components/` - React components for the UI
  - `components/ui` - High-level UI components like Select, Input, which are built from Radix UI
- `constants/` - Some constants
- `lib/algo-sandbox` - The "standalone" AlgoSandbox library
- `typings/` - Type definitions
- `utils/` - Some utils

### AlgoSandbox library

The library located at `lib/algo-sandbox` contains the core definitions/implementations supporting AlgoSandbox.

This includes:
- Type definitions of problems, algorithms, adapters, visualizers and boxes
- Concrete implementations of problems, algorithms, adapters, visualizers and boxes

Files are imported using `@algo-sandbox/*` rather than `lib/algo-sandbox/*`.

#### Structure

Core definitions:
- `@algo-sandbox/core` - Core type definitions and constructors
- `@algo-sandbox/components` - Helper type definitions for "AnyComponents"
- `@algo-sandbox/utils` - Utils

Pre-defined components:
- `@algo-sandbox/adapters`
- `@algo-sandbox/algorithms`
- `@algo-sandbox/boxes`
- `@algo-sandbox/problems`
- `@algo-sandbox/react-components` - React components to be used as visualizers
- `@algo=sandbox/states`
- `@algo-sandbox/visualizers`

#### Importing components/type definitions

Imports from the AlgoSandbox library are done as such:
```ts
import { ... } from '@algo-sandbox/core';

...

```

The reason it is structured this way is to support the potential publishing of AlgoSandbox as an npm package. Theoretically, with the AlgoSandbox library, it would be possible to recreate the AlgoSandbox experience with a different frontend implementation.


## Evaluating components

A component is represented with the following files:
- `index.ts` - the file containing the component as its default export
- `index.md` - the writeup 
- `config.ts` - the configuration for the component (currently only component tags)
- `default-box.ts` - the optional preview for the box

A component is evaluated on runtime when it's required. This is done via the following:
1. Transpiling `index.ts` to Javascript with require syntax for module imports
1. Injecting imported libraries using a fake require function
1. Evaluation of transpiled code and returning its default export

Every component is evaluated using the `evalWithAlgoSandbox` function. Under the hood, this uses Javascript's `eval` function with additional context to support absolute and relative imports.

### Evaluating with injected variables
We can run an `eval` call with predefined global variables using the helper function `evalWithContext.ts`.

```ts
// evalWithContext.ts
export default function evalWithContext(
  code: string,
  context: Record<string, unknown> = {},
) {
  return function evaluate() {
    const contextDef = Object.keys(context)
      .map((key) => `${key} = this.${key}`)
      .join(',');
    const def = contextDef ? `let ${contextDef};` : '';

    return eval(`${def}${code}`);
  }.call(context);
}
```

This allows us to do something like this:
```ts
// under the hood, this runs the following:
//   eval('let a = this.a, b = this.b; a + b')
//   "this" has the value of "context"
const output = evalWithContext('a+b', {a: 2, b: 3});

console.log(output) // prints 5
```

### Supporting library imports

Because components are evaluated on the fly and `eval` does not support module importing, we have to "hack" in imports in AlgoSandbox.

The `evalWithLibraries` function calls the `evalWithContext` function, injecting the context with the given libraries. We can pass in libraries to be injected as a key-value object mapping library name to library value.

It also transpiles the provided code from Typescript to Javascript.

```
export default function evalWithLibraries<T = any>(
  typescriptCode: string,
  options?: {
    fileContext?: {
      files: Record<string, string>;
      currentFilePath: string;
    };
    asModule?: boolean;
    libraries?: Record<string, unknown>;
  },
  // eslint-disable-next-line @typescript-eslint/no-explicit-any
) {
  //...
}
```

### Relative imports

To be as flexible as possible, AlgoSandbox also supports relative imports. Otherwise, we would have to explicitly tell users of AlgoSandbox that relative imports are not supported.

```ts
import component from './component'
``` 

To support such a syntax, `evalWithLibraries` takes in a `fileContext` of the following type:

```ts
fileContext?: {
  files: Record<string, string>;
  currentFilePath: string;
};
```

When the `fileContext` is supplied, evalWithLibraries simulates relative importing by recursively calling itself for relative imports.

For example, consider the following where we have `index.ts` and `utils.ts`.
```ts
// index.ts
import { square } from './utils';

export default function squareArray(numbers: Array<number>) {
  return numbers.map(square)
}

// utils.ts
export function square(x: number) {
  return x * x
}
```

This can be evaluated using the following:
```ts
const indexTs = `import { square } from './utils';

export default function squareArray(numbers: Array<number>) {
  return numbers.map(square)
}
`

const utilsTs = `export function square(x: number) {
  return x * x
}
`

const fileContext = {
  currentFilePath: 'index.ts'
  files: {
    'index.ts': indexTs,
    'utils.ts': utilsTs,
  }
}

const squareArray = evalWithLibraries(indexTs, { fileContext });
console.log(squareArray([4, 5])); // outputs [16, 25]
```

### Bringing it together

`evalWithAlgoSandbox` is the function that brings it all together. Under the hood, it calls `evalWithLibraries` on the given code with the libraries.

To evaluate a component, we simply call
```ts
const { files } = componentOption
const evaluatedComponent = evalWithAlgoSandbox(
  files['index.ts'],
  {
    fileContext: {
      currentFilePath: 'index.ts',
      files,
    },
  },
)
```

## Pre-packaged components

AlgoSandbox comes with pre-defined components. They are defined in:
- `@algo-sandbox/problems`
- `@algo-sandbox/algorithms`
- `@algo-sandbox/adapters`
- `@algo-sandbox/visualizers`
- `@algo-sandbox/boxes`

Each of these folders contains components grouped into nested folders. For example, for adapters:
- `/lib/algo-sandbox/adapters`
  - `/lib/algo-sandbox/adapters/environment`
    - ...
  - `/lib/algo-sandbox/adapters/sorting`
    - ...
  - `/lib/algo-sandbox/adapters/utils`
    - `/lib/algo-sandbox/adapters/utils/code`
    - `/lib/algo-sandbox/adapters/utils/get`
    - `/lib/algo-sandbox/adapters/utils/set-to-array` - This is a component
      - `/lib/algo-sandbox/adapters/utils/set-to-array/index.ts`
      - `/lib/algo-sandbox/adapters/utils/set-to-array/index.md`
      - `/lib/algo-sandbox/adapters/utils/set-to-array/config.ts`

These components are used in AlgoSandbox in two ways
- Preloaded into component catalog
- Used in boxes via _keys_

### Loading predefined components into catalog

Currently, all components are loaded in `/app/layout.tsx`.

There, the predefined components are being read on the server side by manually providing the folder-matching patterns for every group of components. Each of these folders will then be read to find the corresponding `index.ts, `index.md` and `config.ts` files for each component.

For example, the algorithm folders that are loaded are as follows:
```ts
const algorithmGroupToFolderGlob = {
  Search: 'lib/algo-sandbox/algorithms/search',
  'Decision trees': 'lib/algo-sandbox/algorithms/decision-trees',
  // 'Adversarial search': 'lib/algo-sandbox/algorithms/adversarial-search',
  Sorting: 'lib/algo-sandbox/algorithms/sorting',
};

```

Once the files are read, this will output a list of `CatalogOption`s for each component type. A `CatalogOption` represents an option in the catalog from which the user can select.

The built-in options are then passed to respective dropdowns in the UI via a `SandboxComponentsProvider`, which passes the built-in components as well as custom components from local storage to children components.

### Usage in box

A box in AlgoSandbox is composed of components. These components are referenced by their _keys_, which are currently defined as so:

- If the component is predefined, the key is in the following format:
  - 'lib/algo-sandbox/problems/category-one/problem-a' will have the key 'problem.categoryOne.problemA'
  - Note that the snake-case is transformed into camelCase.
- If the component is custom, the key is auto-generated.

When being resolved

### Caveats

Imports are highly encouraged to only be from `@algo-sandbox/*`, rather than `@algo-sandbox/*/**`.

This is because the only libraries included in the import are:
- `@algo-sandbox/adapters`
- `@algo-sandbox/algorithms`
- `@algo-sandbox/core`
- `@algo-sandbox/problems`
- `@algo-sandbox/states`
- `@algo-sandbox/utils`

These libraries are dynamically included in a hacky manner by getting their value as so:
```ts
import * as adapters from `@algo-sandbox/adapters`
```

This means that an import in a component definition of the following format might not work:
```ts
import { xyz } from '@algo-sandbox/adapters/category-a/adapter-one'
```

Under the hood, this will be transformed to
```ts
const { xyz } = require('@algo-sandbox/adapters/category-a/adapter-one')

// Because only '@algo-sandbox/adapters' is supplied as a library,
// evalWithAlgoSandbox will resolve the import by looking for it inside '@algo-sandbox/adapters':
const { xyz } = require('@algo-sandbox/adapters')['category-a']['adapter-one']

```

The above will only work if the export is re-exported in `@algo-sandbox/adapters/index.ts` like so:

```ts
/// @algo-sandbox/adapters/index.ts
import categoryA from './category-a';

export { categoryA as 'category-a', ... }


/// @algo-sandbox/adapters/category-a/index.ts
import adapterOne from './adapter-one';

export { adapterOne as 'adapter-one' }

```

Therefore, only imports from the library with the format `@algo-sandbox/*` are encouraged.

```ts
// Correct
import { a } from '@algo-sandbox/core'

// Discouraged
import { a } from '@algo-sandbox/problems/category-A/problemA'

```

## Box format

A box represents a ready-to-go configuration of components in AlgoSandbox.

Currently, it has the following format:

```ts
export type SandboxBox = Readonly<{
  problem: SandboxKeyWithParameters<SandboxProblemKey>;
  algorithm: SandboxKeyWithParameters<SandboxAlgorithmKey>;
  visualizers: Visualizers;
  config?: BoxConfig;
  componentNames?: Record<string, string | undefined>;
}>;
```

### Design

The design of the box format is made to be as modular and decoupled as possible.

- Each component is referenced to by its _key_. Swapping out a component is as simple as swapping its key in the box definition.
- Each component is given an alias in `box.config`. This allows the box config to refer to a component by its alias, rather than its actual key. This is so that if a component is swapped, the box config need not be modified, only the alias mapping does.
- Each component can be given another name on the UI by assigning a custom name to its alias in `box.componentNames`


