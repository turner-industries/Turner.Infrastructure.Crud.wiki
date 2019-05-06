A merge request will attempt to retrieve one or more entities from the data store, replace some or all of their data, and then persist the updated entities back into the store.  Any entity that is not found in the data store will be created instead. 
 This handler will be invoked on all requests that implement either the `IMergeRequest<TEntity>` or `IMergeRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `IBulkRequest : ICrudRequest`
* `IMergeRequest : IBulkRequest`
* `IMergeRequest<TEntity> : IMergeRequest, IRequest`
* `IMergeRequest<TEntity, TOut> : IMergeRequest, IRequest<MergeResult<TOut>>`

#### `MergeResult`
This request handler will **not** return a `TOut` object, but rather an `MergeResult<TOut>` object:

``` C#
public class MergeResult<TOut> : IResultCollection<TOut>
{
    public List<TOut> Items { get; set; }
}
```

#### Profile Features
* [Selection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/keys-and-selectors)
* [Filtering](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/filtering)
* [`CreateEntityWith`](#createentitywith)
* [`UpdateEntityWith`](#updateentitywith)
* [`CreateResultWith`](#createresultwith)

#### Generic Implementations
* `MergeByIdRequest<TEntity, TIn>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Id" of type `int`
  * `TIn` must be automappable to `TEntity`

* `MergeByIdRequest<TEntity, TIn, TOut>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Id" of type `int`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`

* `MergeByGuidRequest<TEntity, TIn>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`
  * `TIn` must be automappable to `TEntity`

* `MergeByGuidRequest<TEntity, TIn, TOut>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`

* `MergeByNameRequest<TEntity, TIn>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Name" of type `string`
  * `TIn` must be automappable to `TEntity`

* `MergeByNameRequest<TEntity, TIn, TOut>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Name" of type `string`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`