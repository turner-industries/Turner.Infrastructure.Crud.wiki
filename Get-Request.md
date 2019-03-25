# Get Request
A **Get** request is used to retrieve (read) a single entity from the data store.  This handler will be invoked on all requests that implement the `IGetRequest<TEntity, TOut>` interface.  Get requests must return a result and do not mutate the data store.

#### Request Hierarchy
* `ICrudRequest`
* `IGetRequest : ICrudRequest`
* `IGetRequest<TEntity, TOut> : IGetRequest, IRequest<TOut>`

#### Profile Features
* [Selection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/keys-and-selectors)
* [Filtering](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/filtering)
* [Default Values](#default-values)
* [`CreateResultWith`](#createentitywith) / [Projection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#request-options-configuration)
* [FailedToFindInGetIsError](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-handling)

#### Generic Implementations
* `GetByIdRequest<TEntity, TOut>`
  * `TEntity` must contain a public property or field named "Id" of type `int`
  * `TEntity` must be automappable to `TOut`
* `GetByGuidRequest<TEntity, TOut>`
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`
  * `TEntity` must be automappable to `TOut`
* `GetByNameRequest<TEntity, TOut>`
  * `TEntity` must contain a public property or field named "Name" of type `string`
  * `TEntity` must be automappable to `TOut`