# Typescript

extract type from relay type
```
type FragmentRefs<T extends string> = T

type FeedList_query = {
    readonly posts: {
        readonly endCursorOffset: number;
        readonly startCursorOffset: number;
        readonly count: number | null;
        readonly pageInfo: {
            readonly hasNextPage: boolean;
            readonly hasPreviousPage: boolean;
            readonly startCursor: string | null;
            readonly endCursor: string | null;
        };
        readonly edges: ReadonlyArray<{
            readonly node: {
                readonly id: string;
                readonly " $fragmentRefs": FragmentRefs<"Post_post">;
            } | null;
        } | null>;
    };
    readonly me: {
        readonly " $fragmentRefs": FragmentRefs<"Post_me">;
    } | null;
    readonly " $refType": "FeedList_query";
 };


type ExtractNode<T extends {edges: any}> = NonNullable<NonNullable<T['edges'][number]>['node']>
type Post = ExtractNode<FeedList_query['posts']>
```

tsconfig.json typeroots needs to manually add node_modules/@types, like a default that is lost when you specify manually another path
```
"typeRoots": ["src/types", "node_modules/@types"]
```

https://stackoverflow.com/questions/39040108/import-class-in-definition-file-d-ts
ambinet vs local type declarations and different syntax to import in them
```
declare module 'repl.history' {
  // import some types from node
  type AddHistory = (repl: import('repl').REPLServer, file: import('fs').PathLike) => void
  declare const def: AddHistory
  export default def
}
```

```
type Primitive =
  | string
  | boolean
  | number
  | bigint
  | symbol
  | null
  | undefined;
```
type object = any non primitive.

# maybe

```
/**
 * Maybe captures the result of some operation that may fail.
 * If there is an non null error, attempting to retrieve result will throw.
 */
export class Maybe<T> {
    #result: T | null
    #error: Error | null

    // constructor(data: Data | null, error: Error | null) {
    constructor() {
        this.#result = null
        this.#error = null
    }

    /**
     * throws unless error() returns null.
     */
    result(): T {
        if (this.#error) {
            throw this.#error
        }

        if (this.#result === null) {
            throw new Error("null data")
        }

        return this.#result
    }

    /**
     * if null, result() is safe to call
     */
    error() {
        return this.#error
    }

    /**
     * error must be null for result to be read
     */
    setResult(data: T) {
        this.#result = data
    }

    /**
     * blocks result from being read
     */
    setError(message: string) {
        this.#error = new Error(message)
    }
}
```

---

# RTL relay testings

https://github.com/facebook/relay/blob/master/packages/relay-test-utils/__tests__/RelayMockEnvironmentWithComponents-test.js
https://github.com/entria/entria-fullstack/pull/109/files

## replaceAtIndex helper

```ts
export const replaceAtIndex = <Item = any>(array: Item[], index: number, item: Item): Item[] => {
  return [...array.slice(0, index), item, ...array.slice(index + 1)];
};

export const ONE_SECOND_IN_MILLISECONDS = 1000;
export const ONE_MINUTE_IN_MILLISECONDS = 60 * ONE_SECOND_IN_MILLISECONDS;
export const ONE_HOUR_IN_MILLISECONDS = 60 * ONE_MINUTE_IN_MILLISECONDS;
export const ONE_DAY_IN_MILLISECONDS = 24 * ONE_HOUR_IN_MILLISECONDS;
export const SEVEN_DAYS_IN_MILLISECONDS = 7 * ONE_DAY_IN_MILLISECONDS;
```

## links

- json to typescript type conversion: https://transform.tools/json-to-typescript
- awesome phone regex: https://regex101.com/r/MNWXbW/3
- twitter bot / google translate npm: https://github.com/vitalets/google-translate-api
