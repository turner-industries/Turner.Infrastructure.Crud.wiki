An update all request will attempt to retrieve one or more entities from the data store, replace some or all of their data, and then persist the updated entities back into the store.  This handler will be invoked on all requests that implement either the `IUpdateAllRequest<TEntity>` or `IUpdateAllRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `IBulkRequest : ICrudRequest`
* `IUpdateAllRequest : IBulkRequest`
* `IUpdateAllRequest<TEntity> : IUpdateAllRequest, IRequest`
* `IUpdateAllRequest<TEntity, TOut> : IUpdateAllRequest, IRequest<UpdateAllResult<TOut>>`

#### `UpdateAllResult`
This request handler will **not** return a `TOut` object, but rather an `UpdateAllResult<TOut>` object:

``` C#
public class UpdateAllResult<TOut> : IResultCollection<TOut>
{
    public List<TOut> Items { get; set; }
}
```

#### Profile Features
* [Selection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/keys-and-selectors)
* [Filtering](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/filtering)
* [`UpdateEntityWith`](#updateentitywith)
* [`CreateResultWith`](#createresultwith)

#### Generic Implementations
* `UpdateAllByIdRequest<TEntity, TIn>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Id" of type `int`
  * `TIn` must be automappable to `TEntity`

* `UpdateAllByIdRequest<TEntity, TIn, TOut>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Id" of type `int`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`

* `UpdateAllByGuidRequest<TEntity, TIn>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`
  * `TIn` must be automappable to `TEntity`

* `UpdateAllByGuidRequest<TEntity, TIn, TOut>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`

* `UpdateAllByNameRequest<TEntity, TIn>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Name" of type `string`
  * `TIn` must be automappable to `TEntity`

* `UpdateAllByNameRequest<TEntity, TIn, TOut>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Name" of type `string`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`