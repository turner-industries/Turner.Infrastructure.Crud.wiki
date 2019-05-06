At their core, **selectors** are basically just [filters](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/filtering), but with a more specific intent: to find entities that are congruent to an input request.  Any request that will need to perform an action on a specific entity will need to have a selector configured.<br /> 

For most requests, the desired entity will be the one that matches the request by some **key**.  For these requests, it is sufficient to configure the keys for the request and entity type; Crud will build a selector from the keys automatically.  If more complicated selection is required, the user will need to configure a **selector**.

# Configuring Keys
Keys are configured by using the `UseRequestKey`/`UseRequestItemKey`, `UseEntityKey`, or `UseKeys` [profile builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile) methods.  These methods are available from within any [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder):

``` C#
public class GetUserByKeyRequestProfile 
    : CrudRequestProfile<GetUserByKeyRequest>
{
    public GetUserByKeyRequestProfile()
    {
        ForEntity<User>()
            .UseKeys(request => request.Id, user => user.Id);
    }
}
```

There are also overloads available which accept the key properties by name, but they should be reserved for instances where the key property cannot be accessed directly since they are not type safe:

``` C#
public class GetEntityByIdRequestProfile<TEntity> 
    : CrudRequestProfile<GetEntityByIdRequest<TEntity>>
{
    public GetEntityByIdRequestProfile()
    {
        ForEntity<TEntity>()
            .UseRequestKey(request => request.Id)
            .UseEntityKey("Id");  // Here we are assuming that TEntity has an "Id" property
    }
}
```

# Configuring Selectors
Selectors are configured by using the `SelectWith` or `SelectUsing` [profile builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile) methods.  These methods are available from within any entity builder.

Note that if no selector is configured for the request, one will be built implicitly from the configured keys.

### SelectUsing
The `SelectUsing` methods are simply convenience methods that bypass having to use the `SelectWith` builder.

### SelectWith
The `SelectWith` method accepts a function which uses a provided builder to return a selector.  This builder provides several options for building the selector, but there are basically only two types, **single** and **collection**.  A **single** selector is capable of finding a single entity that the request handler will act upon.  **Collection** selectors are able to locate several entities, constrained to a collection on the request.  These selector types are used for bulk requests.  Examples of configuring selectors are below.

``` C#
.SelectUsing((request, entity) => request.Id == entity.Id)
```
``` C#
.SelectWith(builder => builder.Single(
    (request, entity) => string.Equals(request.Name, entity.Name, StringComparison.InvariantCultureIgnoreCase)))
```
``` C#
.SelectWith(builder => builder.Collection(
    request => request.Items,
    item => item.Id,
    entity => entity.Id))
```