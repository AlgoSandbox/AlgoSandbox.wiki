# Box config

The configuration of a box is stored in a single `<box-name>/index.ts` file.

Currently, the predefined box configurations that come with AlgoSandbox are stored in `lib/algo-sandbox/boxes`.

The config format is designed with the considerations that it should:
* Resolve to:
  * Component references + file name mappings
  * Problem
  * Algorithm
  * Visualizer
  * Adapter references and component-adapter-component links
* Be adaptable to both flat and tree-based adapter composition
* Be easy to change as the adapter composition changes
  * Changing/updating component
  * Adding/removing/changing adapters
  * Adding/removing/changing adapter connections
  * Converting adapter composition from flat to tree structure

## Format

### SandboxKey

A component's key with type `SandboxKey` is a string that uniquely identifies it across all methods of component storage (i.e. local storage, cloud, library definition). It will be used in a resolver to fetch the files for the component.

#### Component resolution

Components are resolved via their keys in the resolver defined in `utils/getSandboxObjectWithKeyImpl.ts`

Currently, there are two sources a component can be resolved from:
- Built-in components
- Custom components stored in local storage

The resolver can be updated to support other kinds of component sources like loading a component from a remote URL, for example. 

### Box config format

The following code shows an example box config with the following fields:

- `problem` - The `SandboxKey` which identifies the problem component
- `algorithm` - The `SandboxKey` which identifies the algorithm component
- `visualizers` - Provides visualizer components.
  - 'aliases' - A mapping from "alias" to visualizer keys
  - 

```ts
const box: SandboxBox = {
  problem: problemKey,
  algorithm: algorithmKey,
  visualizers: {
    aliases: {
      'visualizer-0': visualizer0Key,
      'visualizer-1': visualizer1Key,
    },
    order: ['visualizer-0', 'visualizer-1'],
  },
  config: {
    adapters: [
      adapter1Id: adapter1Key,
      adapter2Id: adapter2Key,
    ],
    // Choice 1: tree adapter composition
    composition: {
      type: 'tree',
      connections: [
        {
          fromKey: adapter1Key,
          fromSlot: adapter1Output1Id,
          toKey: adapter2Key,
          toSlot: adapter2Output1Id,
        },
        {
          fromKey: adapter1Key,
          fromSlot: adapter1Output1Id,
          toKey: adapter2Key,
          toSlot: adapter2Output1Id,
        },
      ],
    },
    // Choice 2: flat adapter composition
    composition: {
      type: 'flat',
      order: [
        adapter1Key,
        adapter2Key,
        adapter3Key,
      ],
    },
    componentNames: {
      'visualizer-0': 'First visualizer',
      'visualizer-1: 'Second visualizer',
    },
  },
};

export default box;
```

## Resolved box

The box is evaluated into a `SandboxBoxEvaluated` object, where each component key in `SandboxBox` is mapped to a `ComponentWithParameters` of the following shape:

```ts
type ComponentWithParameters<T> = {
  component: T;
  parameters: Record<string, unknown> | null;
};
```