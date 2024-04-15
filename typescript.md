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