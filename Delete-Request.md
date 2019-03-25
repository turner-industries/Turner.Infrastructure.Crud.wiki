A **Delete** request will attempt to locate an entity in the data store and remove (delete) it.  This handler will be invoked on all requests that implement either the `IDeleteRequest<TEntity>` or `IDeleteRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `IDeleteRequest: ICrudRequest`
* `IDeleteRequest<TEntity> : IDeleteRequest, IRequest`
* `IDeleteRequest<TEntity, TOut> : IDeleteRequest, IRequest<TOut>`

#### Profile Features
* [Selection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/keys-and-selectors)
* [`CreateResultWith`](#createresultwith)
* [FailedToFindInDeleteIsError](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-handling)

#### Generic Implementations
* `DeleteByIdRequest<TEntity>`
  * `TEntity` must contain a public property or field named "Id" of type `int`

* `DeleteByIdRequest<TEntity, TOut>`
  * `TEntity` must contain a public property or field named "Id" of type `int`
  * `TEntity` must be automappable to `TOut`

* `DeleteByGuidRequest<TEntity>`
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`

* `DeleteByGuidRequest<TEntity, TOut>`
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`
  * `TEntity` must be automappable to `TOut`

* `DeleteByNameRequest<TEntity>`
  * `TEntity` must contain a public property or field named "Name" of type `string`

* `DeleteByNameRequest<TEntity, TOut>`
  * `TEntity` must contain a public property or field named "Name" of type `string`
  * `TEntity` must be automappable to `TOut`