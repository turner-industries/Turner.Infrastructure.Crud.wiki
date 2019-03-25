A **Save** request will attempt to retrieve an entity from the data store, replace some or all of its data, and then persist the updated entity back into the store.  If the entity is not found in the data store, it will be created instead. 
 This handler will be invoked on all requests that implement either the `ISaveRequest<TEntity>` or `ISaveRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `ISaveRequest: ICrudRequest`
* `ISaveRequest<TEntity> : ISaveRequest, IRequest`
* `ISaveRequest<TEntity, TOut> : ISaveRequest, IRequest<TOut>`

#### Profile Features
* [Selection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/keys-and-selectors)
* [`CreateEntityWith`](#createentitywith)
* [`UpdateEntityWith`](#updateentitywith)
* [`CreateResultWith`](#createresultwith)

#### Generic Implementations
* `SaveByIdRequest<TEntity, TIn, TOut>`
  * `TEntity` must contain a public property or field named "Id" of type `int`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`

* `SaveByGuidRequest<TEntity, TIn, TOut>`
  * `TEntity` must contain a public property or field named "Guid" of type `System.Guid`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`

* `SaveByNameRequest<TEntity, TIn, TOut>`
  * `TEntity` must contain a public property or field named "Name" of type `string`
  * `TIn` must be automappable to `TEntity`
  * `TEntity` must be automappable to `TOut`