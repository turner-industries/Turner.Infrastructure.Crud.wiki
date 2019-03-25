A **Create** request is used to add (create) a single entity to the data store.  This handler will be invoked on all requests that implement either the `ICreateRequest<TEntity>` or `ICreateRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `ICreateRequest : ICrudRequest`
* `ICreateRequest<TEntity> : ICreateRequest, IRequest`
* `ICreateRequest<TEntity, TOut> : ICreateRequest, IRequest<TOut>`

#### Profile Features
* [`CreateEntityWith`](#createentitywith)
* [`CreateResultWith`](#createresultwith)

#### Generic Implementations
* `CreateRequest<TEntity, TIn>`
  * `TIn` must be automappable to `TEntity`

* `CreateRequest<TEntity, TIn, TOut>`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`