# Box requirements

Entire config should be in a single object/file

Can be resolved to:

* File environment with problem, algorithm, visualizer, adapter folders
* Component references + file name mappings
* Problem
* Algorithm
* Visualizer
* Adapter references and component-adapter-component links
* Should be adaptable to both flat and tree-based adapter composition
* Should be easy to change as the adapter composition changes

# Design considerations

The format should be designed such that it can support the component-swapping nature of AlgoSandbox easily without much amendment.

* Changing/updating component
* Problem, algorithm, visualizer
* Adding/removing/changing adapters
* Adding/removing/changing adapter connections
* Converting adapter composition from flat to tree structure

# Box config design

A component's key is a string that uniquely identifies it across all methods of storage (i.e. local storage, cloud, library definition). It will be used in a resolver to fetch its underlying files. In a sense, this is analogous to a package name + version in a node package.json file

```ts
const box: Box = {
  key: boxKey,
  components: {
    problem: problemKey,
    algorithm: algorithmKey,
    visualizer: visualizerKey,
    problemAlgorithm: {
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
    },
    algorithmVisualizer: {
      // Same as above
    }
  },
}

export default box;
```

# Box's generated file structure

A box object is fully contained, and the following file structure can be fully generated from it.

* `index.ts` - Described above
* `index.md` - Markdown describing the file
* `algorithm/` - Folder containing algorithm code; has index.md, index.ts, etc.
* `visualizer/` - Folder containing visualizer code; has index.md, index.ts, etc.
* `problem/` - Folder containing problem code; has index.md, index.ts, etc.
* `algorithmVisualizer/` - Folder containing algorithm-visualizer adapter configuration
* `problemAlgorithm/` - Folder containing problem-algorithm adapter configuration

# Key design

A key is a unique identifier for a saved component. It is used in box definitions, as well as within the code of each component which relies on another file.

## Valid formats

* @algo-sandbox/adapters, @algo-sandbox/algorithms, etc - AlgoSandbox library component
* @@local/my-algorithm - Locally saved component. my-algorithm is a key that is unique across all components on the local device. The key is set by the user when the component is first created and can be modified at any time to any non-conflicting value.
* @@db/my-cloud-algorithm , @@/my-cloud-algorithm[@^]0.0.1 - Cloud-saved algorithm. Can include an optional version number. Otherwise, resolves to the latest version.
* npm-package, npm-package[@^]1.3.0 - Normal npm package
* current- Resolves to the current key for this component. Used in default-box.ts.

# Component resolution

A box can have components that share the same dependencies, and each component dependency can have more dependencies.

## Resolving component versions

1. When a box loads, component dependencies for each component are iterated through and collated in a package-to-version-range map with the following form:

1. { "my-package": [minVersion, maxVersion], ... }
    1. Component keys with no versions are resolved to have the max version = latest version.
1. Each component dependency's own dependencies is retrieved upon parsing:
    1. deps.ts - its component dependencies
1. Its dependencies are added to the map.
1. Existing dependencies will reuse the currently available version if possible
1. Conflicting dependency versions will be added again in a nested fashion.
1. Component dependencies are retrieved using BFS.
1. The result is a flat list of dependencies that can contain multiple versions of the same component dependency.

# Installing component versions

1. Every component version corresponding to the version list is downloaded in full (i.e. its files are retrieved)
1. These are stored in a global key -> files map (i.e. { "my-package@1.0.0": { "index.ts": ... } })
1. Future component requests can be redirected to this cache.

# Creating a box's file directory
1. After all of a box's dependencies have been downloaded, the file directory will be created.
1. The relevant files will simply be copied into the following folders from the global key -> files map.
    1. algorithm/ - Folder containing algorithm code; has index.md, index.ts, etc.
    1. visualizer/ - Folder containing visualizer code; has index.md, index.ts, etc.
    1. problem/ - Folder containing problem code; has index.md, index.ts, etc.
    1. algorithmVisualizer/- Folder containing algorithm-visualizer adapter configuration
    1. problemAlgorithm/ - Folder containing problem-algorithm adapter configuration