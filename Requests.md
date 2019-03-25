The primary goal of the Crud library is to provide automatically generated request handlers for commonly-used requests.  The library provides several request handlers for the user, including the CRUD requests: create, read, update, delete.  The following [(non-bulk)](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/bulk-requests) request types available in the library are:

* [Get](#get-request) - Retrieve (Read) a single entity from the data store
* [Create](#create-request) - Add a single entity to the data store
* [Update](#update-request) - Replace data for a single entity in the data store
* [Delete](#delete-request) - Remove a single entity from the data store
* [Save](#save-request) - Creates an entity if it does not exist or updates it if it does
* [GetAll](#get-all-request) - Retrieve (Read) all entities of the same type from the data store
* [PagedGetAll](#paged-get-all-request) - Retrieve (Read) a subset of entities of the same type from the data store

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
