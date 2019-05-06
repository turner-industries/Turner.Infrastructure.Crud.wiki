A create all request is used to add (create) one or more entities to the data store.  This handler will be invoked on all requests that implement either the `ICreateAllRequest<TEntity>` or `ICreateAllRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `IBulkRequest : ICrudRequest`
* `ICreateAllRequest : IBulkRequest`
* `ICreateAllRequest<TEntity> : ICreateAllRequest, IRequest`
* `ICreateAllRequest<TEntity, TOut> : ICreateAllRequest, IRequest<CreateAllResult<TOut>>`

#### `CreateAllResult`
This request handler will **not** return a `TOut` object, but rather a `CreateAllResult<TOut>` object:

``` C#
public class CreateAllResult<TOut> : IResultCollection<TOut>
{
    public List<TOut> Items { get; set; }
}
```

#### Profile Features
* [`CreateEntityWith`](#createentitywith)
* [`CreateResultWith`](#createresultwith)

#### Generic Implementations
* `CreateAllRequest<TEntity, TIn>`
  * A `List<TIn>` is provided to the constructor 
  * `TIn` must be automappable to `TEntity`

* `CreateAllRequest<TEntity, TIn, TOut>`
  * A `List<TIn>` is provided to the constructor
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`