# Crud Requests
The primary goal of the Crud library is to provide automatically generated request handlers for commonly-used requests.  The library provides several request handlers for the user, including the CRUD requests: create, read, update, delete.  The following [(non-bulk)](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/bulk-requests) request types available in the library are:

* [Get](#get-request) - Retrieve (Read) a single entity from the data store
* [Create](#create-request) - Add a single entity to the data store
* [Update](#update-request) - Replace data for a single entity in the data store
* [Delete](#delete-request) - Remove a single entity from the data store
* [Save](#save-request) - Creates an entity if it does not exist or updates it if it does
* [GetAll](#get-all-request) - Retrieve (Read) all entities of the same type from the data store
* [PagedGetAll](#paged-get-all-request) - Retrieve (Read) a subset of entities of the same type from the data store
* [PagedFind](#paged-find-request) - Find and retrieve an entity along with its page information
* [PagedGet](#paged-get-request) - Find and retrieve an entity along with its entire page of entities

#### Default Values
Many requests are tasked with retrieving one or more entities from the data store.  When these requests fail to find the requested entity, they can either [return an error](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#request-error-configuration), or they can use a default value instead. 
 See the [Entity Configuration Builder's](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) `WithDefault` option to set a default value.

#### `CreateEntityWith`
Whenever a request handler needs to create an entity, this function will be invoked to perform the mapping.  The default function simply automaps the request object to a new entity type.  The `CreateEntityWith` function may be changed from an [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder).

> When the `UseProjection` [request option](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#request-options-configuration) is set to `true`, the `CreateEntityWith` function will **not** be used.

#### `UpdateEntityWith`
Whenever a request handler needs to update an entity, this function will be invoked to perform the mapping.  The default function simply automaps the request object onto the entity object.  The `UpdateEntityWith` function may be changed from an [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder).

#### `CreateResultWith`
Whenever a request handler needs to construct a return object, this function will be invoked to perform the mapping.  The default function simply automaps an entity to a new result type.  The `CreateResultWith` function maybe be changed from an [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder).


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


# Create Request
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

# Update Request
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


# Delete Request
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


# Save Request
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


# Get All Request
A **Get All** request will retrieve all entities of a single type from the data store.  This handler will be invoked on all requests that implement the `IGetAllRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `IGetAllRequest: ICrudRequest`
* `IGetAllRequest<TEntity, TOut> : IGetAllRequest, IRequest<GetAllResult<TOut>>`

#### `GetAllResult`
This request handler will **not** return a `TOut` object, but rather a `GetAllResult<TOut>` object:

```
public class GetAllResult<TOut>
{
    public List<TOut> Items { get; }
}
```

#### Profile Features
* [Filtering](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/filtering)
* [Sorting](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/sorting)
* [Default Values](#default-values)
* [`CreateResultWith`](#createresultwith) / [Projection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#request-options-configuration)
* [FailedToFindInGetAllIsError](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-handling)

#### Generic Implementations
* `GetAllRequest<TEntity, TOut>`
  * `TEntity` must be automappable to `TOut`


# Paged Get All Request
A **Paged Get All** request will retrieve a subset (page) of entities of a single type from the data store.  This handler will be invoked on all requests that implement the `IPagedGetAllRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `IPagedRequest : ICrudRequest`
* `IPagedGetAllRequest: IPagedRequest, IGetAllRequest`
* `IPagedGetAllRequest<TEntity, TOut> : IPagedGetAllRequest, IRequest<PagedGetAllResult<TOut>>`

#### `IPagedRequest`
public interface IPagedRequest : ICrudRequest
{
    int PageNumber { get; set; }
    int PageSize { get; set; }
}

#### `PagedGetAllResult`
This request handler will **not** return a `TOut` object, but rather a `PagedGetAllResult<TOut>` object:

```
public class PagedGetAllResult<TOut>
{
	public List<TOut> Items { get; }
	public int PageNumber { get; }
	public int PageSize { get; }
	public int PageCount { get; }
	public int TotalItemCount { get; }
}
```

#### Profile Features
* [Filtering](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/filtering)
* [Sorting](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/sorting)
* [Default Values](#default-values)
* [`CreateResultWith`](#createresultwith) / [Projection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#request-options-configuration)
* [FailedToFindInGetAllIsError](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-handling)

#### Generic Implementations
* `PagedGetAllRequest<TEntity, TOut>`
  * `TEntity` must be automappable to `TOut`


# Paged Find Request
(Under Construction)
* [Filtering](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/filtering)
* [Sorting](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/sorting)
* [Default Values](#default-values)
* [`CreateResultWith`](#createresultwith) / [Projection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#request-options-configuration)
* [FailedToFindInFindAllIsError](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-handling)

> **This request should probably not be used until positional queries are supported!**


# Paged Get Request
(Under Construction)
* [Filtering](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/filtering)
* [Sorting](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/sorting)
* [Default Values](#default-values)
* [`CreateResultWith`](#createresultwith) / [Projection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#request-options-configuration)
* [FailedToFindInFindAllIsError](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-handling)

> **This request should probably not be used until positional queries are supported!**

