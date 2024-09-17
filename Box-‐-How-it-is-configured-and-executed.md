# Format

The following code shows an example box config:

```ts
const box: SandboxBox = {
  problem: problemKey,                   // problem: The `SandboxKey` which identifies the problem component
  algorithm: algorithmKey,               // algorithm :The `SandboxKey` which identifies the algorithm component
  visualizers: {                         // visualizers: Visualizer components and their aliases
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


## SandboxKey

A component's key with type `SandboxKey` is a string that uniquely identifies it across all methods of component storage (i.e. local storage, cloud, library definition). It will be used in a resolver to fetch the files for the component.

# How a box is evaluated

A box is evaluated using the following steps: 

1. For a particular `SandboxBox`, resolve each component key into a component instance.
    1. For each component key, find its code using `getSandboxObjectWithKeyImpl.ts`. For now, it can be either a built-in component or a custom component stored in `localStorage`. In the future, the resolver can be updated to support other kinds of component sources like loading a component from a remote URL, for example. 
    2. Evaluate the code using `evalWithAlgoSandbox`, an enhanced version of JavaScript's `eval` function that contains additional context to support imports. The code will define the output object as its default export. This yields an evaluated JavaScript object that represents an instance of the desired component.
    3. Each component instance can either be _parameterized_ or not. A parameterized component's behavior be configured using parameters, so it will have a set of `defaultParameters` associated with it. Non-parameterized components do not have parameters, so they will have `defaultParameters = {}`.
    4. Return a `ComponentWithParameters` object containing the component and its default parameters:
    ```ts
    type ComponentWithParameters<T> = {
      component: T;
      parameters: Record<string, unknown> | null;
    };
    ```
    5. Repeat the above steps for every component.
2. Replace each component key in box with a `ComponentWithParameters` (i.e. a component instance + default parameters). This outputs a new object with the type `SandboxBoxEvaluated`:

  ```ts
  // Note: each problem, algorithm, visualizer and adapter has been replaced with an object containing component and parameters.
  
  const boxEvaluated: SandboxBoxEvaluated = {
    problem: {
      component: { ... },
      parameters: { ... }
    },
    algorithm: {
      component: { ... },
      parameters: { ... }
    },
    visualizers: {
      aliases: {
        'visualizer-0': {
          component: { ... },
          parameters: { ... }
        },
        'visualizer-1': {
          component: { ... },
          parameters: { ... }
        },
      },
      order: ['visualizer-0', 'visualizer-1'],
    },
    config: {
      adapters: [
        adapter1Id: {
          component: { ... },
          parameters: { ... }
        },
        adapter2Id: {
          component: { ... },
          parameters: { ... }
        },
      ],
      // Choice 1: tree adapter composition
      composition: ... // unchanged
      componentNames: ... // unchanged
    },
  };
  ```
3. Now each evaluated box of type `SandboxBoxEvaluated` is ready to be selected for execution. It contains component instances, as well as their required parameters. 
4. Note: Whenever a box is modified by changing the parameters of a component, the component will be saved in the following new format, rather than as a `SandboxKey` alone. In other words, a `problem`, `algorithm`, `visualizer` or `adapter` can either be a `SandboxKey`, or an object of the shape `{ component: SandboxKey, paramters: Record<string, unknown> } `.
  ```ts
  const box: SandboxBox = {
    problem: {
      component: componentKey,
      parameters: {
        // Example parameter values:
        count: 5,
        // other parameter values
      },
  };
  ```

# Executing an evaluated box

After selecting an evaluated box, the user is able to execute it step by step. This is done by doing the following:

1. For every parameterized component, create an instance of it with the currently set parameters by doing `parameterizedComponent.create(parameters)`. If it is an non-parameterized component, it is already a component instance.
2. At this stage, every component has been resolved into a component instance. The box is now ready for execution.
3. To prevent execution from blocking the main thread, AlgoSandbox employs a web worker to run the algorithm.
4. Due to a limitation with web workers, only serialized data can be transferred in and out of a worker. As such, the entire raw box config is passed to the web worker.
5. Another limitation of web workers is that they don't have browser-specific APIs like `document`. As a result, trying to evaluate a `visualizer` within the web worker that uses browser-only libraries (like SVG processing libraries) will cause it to crash. **For this reason, it is assumed that every component evaluated in the web worker is either a `problem` or an `adapter`.** Also, this is the reason for having a `evalWithAlgoSandboxServerSide`, which is the server-side-safe version of `evalWithAlgoSandbox`
5. From this step onwards, execution happens within the web worker.
6. Before execution, the overall "flowchart" of the box has to be evaluated. Each component is like a node, and a box is like a directed acyclic graph. Each component can output values and wire them as inputs into another component.
    1. The box config contains a `composition` value at `box.config.composition`. This describes the connections in and out of components in the box. The directed acyclic graph is formed using these connections.
7. Topological sort is performed on the resultant graph. Only components (nodes) and connections (edges) that contribute to the algorithm's input will be evaluated. The irrelevant components and connections are removed in an augmented graph.
8. Using the augmented graph, the algorithm's input values are evaluated using BFS in the util function `solveFlowchart`. These could require the evaluation of up to several problems and several adapters, depending on the box configuration.
9. We now obtain the initial state for the algorithm, as determined by algorithm's input connections as defined in the box configuration.
10. Earlier, the UI sent the web worker the desired number of steps to run. This is determined by the UI, via the play button or the "next step" button. For example, we desire 10 steps of execution.
11. When initialized with a box, the web worker creates an instance of `SandboxAlgorithmExecutor` as defined in [lib/algo-sandbox/core/execution/execution.ts](https://github.com/AlgoSandbox/AlgoSandbox/blob/main/lib/algo-sandbox/core/execution/execution.ts), It calls `executor.execute({ untilCount, maxExecutionStepCount, updateCount })`.
    1. `untilCount` is the number of steps in total that should be executed. For example, we want to execute the first 100 steps of an algorithm. This would mean `untilCount = 100`.
    2. `maxExecutionStepCount` is the maximum number of newly executed steps that should be performed in this attempt. This is a configurable limit that is used when the "Skip to end" button is used, to prevent the case of infinite execution in the event of non-terminating algorithms.
    3. `updateCount` is the number of steps that should be evaluated before updating the UI layer. It was introduced to reduce the number of UI re-renders for performance reasons.
12. `SandboxAlgorithmExecutor.execute` is a generator function that yields steps from an algorithm instance's `runAlgorithm` function. Every algorithm instance is defined using a `runAlgorithm` function.
13. When the desired first n steps is executed, it is cached inside the web worker. This is so that no single step is executed twice later on.
14. The web worker returns the n steps as a serialized array of steps back to the UI thread.
15. The UI thread receives the n steps and caches them. From here onwards, execution happens on the UI thread.
16. The current step data is retrieved by indexing the steps array with the current step index.
17. On the UI thread, the box composition graph is augmented by substituting the output of the algorithm node with the data for the current step. The augmented graph is now evaluated using the same `solveFlowchart` function as in the web worker. However, it now uses `evalWithAlgoSandbox`, which support client-only UI libraries imports as well. 
18. After the above evaluation step, the inputs for all visualizers have been determined.
19. Finally, the visualizers are rendered within their respective windows. They render their output using `visualizer.visualize(...)`.

# Design considerations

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