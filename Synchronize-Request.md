A synchronize request will delete existing data store entities that pass its filters, but are not found in the request, and [merge](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/Merge-Request) all entities that are found in the request.  This handler will be invoked on all requests that implement either the `ISynchronizeRequest<TEntity>` or `ISynchronizeRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `IBulkRequest : ICrudRequest`
* `ISynchronizeRequest: IBulkRequest`
* `ISynchronizeRequest<TEntity> : ISynchronizeRequest, IRequest`
* `ISynchronizeRequest<TEntity, TOut> : ISynchronizeRequest, IRequest<SynchronizeResult<TOut>>`

#### `SynchronizeResult`
This request handler will **not** return a `TOut` object, but rather an `SynchronizeResult<TOut>` object:

``` C#
public class SynchronizeResult<TOut> : IResultCollection<TOut>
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
* `SynchronizeByIdRequest<TEntity, TIn>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Id" of type `int`
  * `TIn` must be automappable to `TEntity`

* `SynchronizeByIdRequest<TEntity, TIn, TOut>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Id" of type `int`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`

* `SynchronizeByGuidRequest<TEntity, TIn>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`
  * `TIn` must be automappable to `TEntity`

* `SynchronizeByGuidRequest<TEntity, TIn, TOut>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`

* `SynchronizeByNameRequest<TEntity, TIn>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Name" of type `string`
  * `TIn` must be automappable to `TEntity`

* `SynchronizeByNameRequest<TEntity, TIn, TOut>`
  * A `List<TIn>` is provided to the constructor
  * `TEntity` must contain a public property or field named "Name" of type `string`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`