## Introduction

AlgoSandbox is a highly customizable, generic algorithm visualizer. It comes with a crafted selection of algorithms, problems and visualizers, which when used together form a useful visualization scene.

It aims to be easy to use, yet highly flexible.

To achieve this, AlgoSandbox is built on a few layers of abstraction. To understand the organization of AlgoSandbox, it will be useful to go through some basic concepts.

## Concepts

Fundamentally, AlgoSandbox is composed of three elements: algorithms, problems and visualizers. Problems represent the environments that algorithms are run on. Algorithms take in an initial problem states, and is executed to produce intermediate states. A visualizer shows a given problem state as a 2D/3D visualization.

- Algorithm: A piece of code that is executed on a certain problem (e.g., Breadth-first search)
- Problem: A problem environment; the starting state that an algorithm runs on (e.g., an undirected node graph with 5 nodes and 2 edges)
- Visualization: A visual representation of a particular problem state (e.g., a 2D image of a certain node graph)
- Visualizer: A renderer that outputs a visualization, given a problem or algorithm's state (e.g. a 2D node graph renderer, which outputs a 2D image, given a node graph)

Once you have understood the basic concepts, we can move on to the different abstraction layers of AlgoSandbox.

### Layer 1: Presets

AlgoSandbox comes with a selection of pre-defined presets for algorithms, problems and visualizers.

A preset is pre-configured and works out of the box.

### Layer 2: Parameter customization

Presets can be customized by changing their parameters using user-friendly input fields. Parameters change the behavior of algorithms and visualizers, and the structure of problems. They provide easy and convenient behavioral customization, accessible to all users.

### Layer 3: Code editing

Beyond parameter customization is direct editing of the implementation code. For power users who wish to do deeper levels of customization, they can opt to edit the implementation code for any algorithm, problem, or visualizer directly.

## AlgoSandbox code implementation

Now that we have gone over the three layers of abstraction, we can move on to how they are implemented in AlgoSandbox.

### Layer 3: Executing an algorithm on a problem

A problem is a plain Javascript object containing some values. It is the initial state passed in to an algorithm.

An algorithm is an object implementing two functions: `getInitialState(problem)` and `*runAlgorithm(context)`.
- `getInitialState(problem)` returns the initial state of an algorithm, given an input problem. Most algorithms require some auxiliary variables like counters or hash-maps; this is where they are initialized and returned.
- `*runAlgorithm(context)` performs the algorithm, given the initial state and other useful context values. It begins with a `*` because it is a _generator_ function, which allows support for lazy execution.

An algorithm also contains a `pseudocode` string, which is simply the code's pseudocode in plain text.

#### Keeping track of algorithm state

One of the core functionalities of AlgoSandbox is to step through an algorithm's execution. During the execution of the algorithm in `runAlgorithm`, snapshots of the algorithm state will be regularly taken by calling a special `line` function. This is akin to adding breakpoints in debuggers.

The `line(lineNumber, [endLineNumber])` function is called to do two things:
1. Take a snapshot of the current algorithm state
2. Set the highlighted pseudocode to between the specified line numbers for that snapshot. If only one number is provided, only that line is highlighted.

#### Executing algorithms

`SandboxAlgorithmExecutor` implements an executor for algorithms. It accepts an algorithm and problem, and produces the execution trace for it. The execution trace is the list of snapshots, which have been produced by calls to the `line` function detailed above during the execution of the algorithm. The executor can evaluate an algorithm lazily, up to a certain number of steps.

#### Visualizers

Visualizers are objects which return a visualisation, given a state object. This state object is usually the algorithm state object, as we typically wish to render an algorithm's state as we step through its execution.

Under the hood, visualizers are implemented using [d3.js](https://d3js.org/), a highly flexible data visualization library.

#### Example code

```ts
type ExampleState = {
  counter: number;
};

export const exampleProblem: SandboxProblem<ExampleState> = {
  name: 'Example problem',
  initialState: {
    counter: 0,
  },
};

export const exampleAlgorithm: SandboxAlgorithm<ExampleState, ExampleState> = {
  name: 'Example algorithm',
  pseudocode: 'set counter to 0\nwhile counter < 10:\n  increment counter\nend',
  getInitialState: (problem) => problem,
  *runAlgorithm({ line, state }) {
    yield line(1);
    while (true) {
      yield line(2);
      if (state.counter >= 10) {
        break;
      }
      state.counter += 1;
      yield line(3);
    }
    yield line(4);
    return true;
  },
};
```


### Layer 2: Parametered algorithms, problems and visualizers

Now that we understand how algorithms are executed and how visualizers work, we can talk about their parametered counterparts.

A parametered algorithm/problem/visualizer contains a `Parameters` object, and a `create` function. The `create` function accepts a set of `ParsedParameters`, and returns an algorithm/problem/visualizer instance. These parameters will be rendered as user-friendly controls in the app UI.

#### Example code

```ts
export const exampleParameteredProblem = createParameteredProblem({
  parameters: {
    initialCounterValue: SandboxParam.integer('Initial counter value', 0),
  },
  getInitialState: (parameters) => {
    return {
      counter: parameters.initialCounterValue,
    };
  },
  getName: ({ initialCounterValue }) => {
    return `Example problem with initial value = ${initialCounterValue}`;
  },
});

export const exampleParameteredAlgorithm = createParameteredAlgorithm({
  name: 'Example parametered algorithm',
  accepts: z.object({
    counter: z.number(),
  }),
  parameters: {
    increment: SandboxParam.integer('Increment value', 1),
    counterLimit: SandboxParam.integer('Counter limit', 10),
  },
  getInitialState: (problem) => problem,
  getPseudocode: ({ increment, counterLimit }) => {
    return `while counter < ${counterLimit}:\n  increment counter by ${increment}\nend`;
  },
  *runAlgorithm({ line, state, parameters: { increment, counterLimit } }) {
    while (true) {
      yield line(1);
      if (state.counter >= counterLimit) {
        break;
      }
      state.counter += increment;
      yield line(2);
    }
    yield line(3);
    return true;
  },
});
```