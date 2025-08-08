# `arrayObservable<T>` — Reactive Observable Array Interface

## Overview

`arrayObservable<T>` represents a **reactive, observable array** type that extends native JavaScript array capabilities by integrating **fine-grained change notifications**, **proxy-based access interception**, and advanced reactive features. It is designed for use in reactive programming contexts where precise tracking and management of array mutations is essential.

This interface wraps a native array with a Proxy to provide:

* Transparent index and length property proxying
* Emission of detailed mutation events describing insertions, removals, replacements, reversals, sorts, and reorderings
* Support for optimistic updates that allow automatic rollback on asynchronous failure
* Read-only mapped projections that remain synchronized with the source observable array
* Compatibility with a base observable pattern (inherited from `baseObservable`)

---

## Type Parameters

| Parameter | Description                                            |
| --------- | ------------------------------------------------------ |
| `T`       | The type of elements contained in the observable array |

---

## Related Types

### `ArrayChange<T>`

Represents the detailed payload of a mutation event emitted by `arrayObservable`. It models all possible mutation types, enabling subscribers to respond appropriately to:

* Element insertions, removals, and replacements at specific indices
* Array reversals
* Sorting operations with optional custom comparator functions
* Mappings from sorted indices to original indices

#### Structure

```ts
type ArrayChange<T> = 
  | { index: number; newItems?: T[]; oldItems?: T[] }
  | { reversed: true }
  | { sortFn: ((a: T, b: T) => number) | null }
  | { sortedIndices: number[] };
```

#### Usage Examples

```ts
// Insert items at index 2
const insertion: ArrayChange<string> = {
  index: 2,
  newItems: ["hello", "world"]
};

// Reverse entire array
const reversal: ArrayChange<number> = { reversed: true };

// Sort array with comparator
const sortChange: ArrayChange<number> = {
  sortFn: (a, b) => a - b
};

// Provide sorted indices mapping (newIndex → oldIndex)
const sortedIndicesChange: ArrayChange<number> = {
  sortedIndices: [2, 0, 1]
};
```

---

## Properties & Methods

### Event Notifications

The `arrayObservable` supports event-driven notifications for mutations, allowing subscribers to monitor, validate, and react to changes.

| Method                                          | Description                                                                                                                 | Returns                                       |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| `notifyBefore(change: ArrayChange<T>): boolean` | Dispatches a cancellable `valuechanging` event **before** applying a mutation. Subscribers can veto by canceling the event. | `true` if change allowed; `false` if canceled |
| `notify(change: ArrayChange<T>): void`          | Dispatches a `valuechanged` event **after** a mutation has been applied, describing the exact changes made.                 | `void`                                        |

---

### Mutation Management

| Method                                                                                       | Description                                                                                            | Returns                                            |
| -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------- |
| `tryChange<TResult>(fn: () => TResult, change: ArrayChange<T>): TResult \| undefined`        | Attempts to apply a mutation atomically, notifying listeners before and after. Mutation can be vetoed. | Result of `fn` if applied; `undefined` if canceled |
| `optimistic<R>(updater: (cur: arrayObservable<T>) => void, promise: Promise<R>): Promise<R>` | Applies synchronous optimistic update, with rollback support on async failure of `promise`.            | The original `promise`                             |

---

### Reactive Bindings

The interface exposes an enhanced `bind` property inherited from `baseObservable<T[]>`, including:

| Member                | Description                                                                                                                                                                  |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bind.map<U>(mapper)` | Creates a **read-only mapped projection** observable array whose items are mapped from the source. This mapped array automatically stays synchronized with source mutations. |

---

## Examples

### Basic Observable Array Creation

```ts
import { arrayObservable } from 'your-observable-library';

const numbers = arrayObservable([1, 2, 3]);

numbers.addEventListener('valuechanged', (e) => {
  console.log('Array changed:', e.detail);
});

numbers.push(4); // Emits change event: { index: 3, newItems: [4] }
```

### Subscribing to and Canceling Changes

```ts
numbers.addEventListener('valuechanging', (e) => {
  if (numbers.length >= 10) {
    e.preventDefault(); // Prevent further additions if length limit exceeded
  }
});

const allowed = numbers.notifyBefore({ index: 0, newItems: [99] });
if (allowed) {
  numbers.unshift(99); // Change is applied only if allowed
}
```

### Optimistic Updates with Rollback

```ts
const savePromise = fetch('/api/save', { method: 'POST', body: JSON.stringify(numbers) });

numbers.optimistic(
  arr => arr.push(5), // Optimistic local mutation
  savePromise         // Async operation backing this update
).catch(() => {
  console.error('Save failed; changes reverted');
});
```

### Creating a Mapped Projection

```ts
const squares = numbers.bind.map(x => x * x);

squares.addEventListener('valuechanged', e => {
  console.log('Squares updated:', e.detail);
});

numbers.push(6);
// squares automatically updates to include 36
```

---

## Interface Declaration Summary

```ts
interface arrayObservable<T = any> extends baseObservable<T[]>, Array<T> {
  notifyBefore(change: ArrayChange<T>): boolean;
  notify(change: ArrayChange<T>): void;
  tryChange<TResult>(fn: () => TResult, change: ArrayChange<T>): TResult | undefined;
  optimistic<R>(updater: (cur: arrayObservable<T>) => void, promise: Promise<R>): Promise<R>;
  bind: baseObservable<T[]>['bind'] & {
    __observable__: arrayObservable<T>;
    map<U>(mapper: (item: T, index: number, array: arrayObservable<T>) => U): arrayObservable<U>;
  };
}
```

---

## Constructor

The factory function `arrayObservable` can create new instances from:

* Iterable collections (arrays, sets, etc.)
* Array-like objects (e.g., `NodeList`, `arguments`)
* Numeric length to create an empty array of that length

```ts
const obs = arrayObservable([1, 2, 3]);
const obsFromNodeList = arrayObservable(document.querySelectorAll('div'));
const emptyObs = arrayObservable(10);
```

---

## Notes & Recommendations

* Mutation events provide fine-grained info, allowing efficient UI updates and synchronization.
* Optimistic updates are vital for responsive apps interacting with asynchronous APIs.
* Mapped projections offer declarative, immutable views over observable arrays.
* This interface assumes integration with a compatible `baseObservable` foundation.
