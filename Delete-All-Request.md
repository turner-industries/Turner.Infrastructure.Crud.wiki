A delete all request will remove (delete) all entities in the data store that pass its filters.  This handler will be invoked on all requests that implement either the `IDeleteAllRequest<TEntity>` or `IDeleteAllRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `IDeleteAllRequest: ICrudRequest`
* `IDeleteAllRequest<TEntity> : IDeleteAllRequest, IRequest`
* `IDeleteAllRequest<TEntity, TOut> : IDeleteAllRequest, IRequest<DeleteAllResult<TOut>>`

#### `DeleteAllResult`
This request handler will *not* return a `TOut` object, but rather a `DeleteAllResult<TOut>` object:
``` C#
public class DeleteAllResult<TOut> : IResultCollection<TOut>
{
    public List<TOut> Items { get; set; }
}
```

#### Profile Features
* [Filtering](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/filtering)
* [`CreateResultWith`](#createresultwith)

#### Generic Implementations
* `DeleteAllByIdRequest<TEntity>`
  * A `List<int>` (Ids) to delete is provided to the constructor
  * `TEntity` must contain a public property or field named "Id" of type `int`

* `DeleteAllByIdRequest<TEntity, TOut>`
  * A `List<int>` (Ids) to delete is provided to the constructor
  * `TEntity` must contain a public property or field named "Id" of type `int`
  * `TEntity` must be automappable to `TOut`

* `DeleteAllByGuidRequest<TEntity>`
  * A `List<System.Guid>` to delete is provided to the constructor
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`

* `DeleteAllByGuidRequest<TEntity, TOut>`
  * A `List<System.Guid>` to delete is provided to the constructor
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`
  * `TEntity` must be automappable to `TOut`

* `DeleteAllByNameRequest<TEntity>`
  * A `List<string>` (names) to delete is provided to the constructor
  * `TEntity` must contain a public property or field named "Name" of type `string`

* `DeleteAllByNameRequest<TEntity, TOut>`
  * A `List<string>` (names) to delete is provided to the constructor
  * `TEntity` must contain a public property or field named "Name" of type `string`
  * `TEntity` must be automappable to `TOut`