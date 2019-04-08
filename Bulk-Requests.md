In addition to the [(simple requests)](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/requests) that the Crud library offers, several bulk requests are also provided:

* [CreateAll](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/Create-All-Request) - Add one or more entities to the data store
* [UpdateAll](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/Update-All-Request) - Replace data for one or more entities in the data store
* [DeleteAll](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/Delete-All-Request) - Remove one or more entities from the data store
* [Merge](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/Merge-Request) - Create one or more entities if they do not exist or update them if they do
* [Synchronize](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/Synchronize-Request) - Delete existing entities that are not found in the request, and merge entities that are found in the request.

### `CreateEntityWith`
Whenever a request handler needs to create an entity, this function will be invoked to perform the mapping.  The default function simply automaps the items in the request object to new entity types.  The `CreateEntityWith` function may be changed from an [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder).

### `UpdateEntityWith`
Whenever a request handler needs to update an entity, this function will be invoked to perform the mapping.  The default function simply automaps the items in the request object onto the entity objects.  The `UpdateEntityWith` function may be changed from an [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder).

### `CreateResultWith`
Whenever a request handler needs to construct a return object, this function will be invoked to perform the mapping.  The default function simply automaps an entity to a new result type.  The `CreateResultWith` function maybe be changed from an [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder).
