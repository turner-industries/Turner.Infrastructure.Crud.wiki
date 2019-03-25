An **Update** request will attempt to retrieve an entity from the data store, replace some or all of its data, and then persist the updated entity back into the store.  This handler will be invoked on all requests that implement either the `IUpdateRequest<TEntity>` or `IUpdateRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `IUpdateRequest: ICrudRequest`
* `IUpdateRequest<TEntity> : IUpdateRequest, IRequest`
* `IUpdateRequest<TEntity, TOut> : IUpdateRequest, IRequest<TOut>`

#### Profile Features
* [Selection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/keys-and-selectors)
* [`UpdateEntityWith`](#updateentitywith)
* [`CreateResultWith`](#createresultwith)
* [FailedToFindInUpdateIsError](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-handling)

#### Generic Implementations
* `UpdateByIdRequest<TEntity, TIn, TOut>`
  * `TEntity` must contain a public property or field named "Id" of type `int`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`

* `UpdateByGuidRequest<TEntity, TIn, TOut>`
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`

* `UpdateByNameRequest<TEntity, TIn, TOut>`
  * `TEntity` must contain a public property or field named "Name" of type `string`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`