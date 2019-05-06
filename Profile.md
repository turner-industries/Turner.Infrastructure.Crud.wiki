Understanding what profiles are and how they work is important to using the Crud library.  Crud aims to provide default request handlers for common operations, but it must do so without assuming the client's architecture.  In order to satisfy these requirements, every request needs to let the handler know how to perform its work.  The structure that is used to provide these configurations is the **request profile**.  Obviously, having to write a profile for every request is both cumbersome and error prone, so profiles have been designed to [act on entire families of requests and entities](#global-profiles) if desired.

There are two types of profiles, `CrudRequestProfile<TRequest>` and `CrudBulkRequestProfile<TRequest, TItem>`, the latter for configuring requests which may act on multiple entities at a time (see [Bulk Requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/bulk-requests) for details).  Similarly to how AutoMapper profiles work, Crud profiles work through inheritance.  To configure a request or family of requests, a profile class should be written that inherits from the Crud profile class.  Inherited configuration methods should then be called within the class's constructor.

For examples of writing profiles, see the [Requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/requests) and [Bulk Requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/bulk-requests) pages.

### `CrudRequestProfile<TRequest>`
All request profiles for non-bulk requests will inherit from this type.  The `TRequest` parameter must be a type that directly or indirectly implements the `ICrudRequest` type.  All library-defined requests implement `ICrudRequest`.  Any configuration done in the profile will be applied to requests of type `TRequest` _or any derived type of `TRequest`_.  Additionally, there is no requirement for `TRequest` to be a concrete (or even closed-generic) type.

For example, a common interface amongst multiple requests could be defined and then used for `TRequest`; that profile would then be used whenever a profile is needed for any requests that implement the interface:
``` C#
public interface IHasId { public int Id { get; set; } }
public class FooRequest : ..., IHasId { ... }
public class BarRequest : ..., IHasId { ... }

// Whenever a FooRequest or BarRequest is made, the handler will use this profile
public class IHasIdProfile : CrudRequestProfile<IHasId> { ... }
```

Likewise, a profile can be an open-generic type so long as its `TRequest` type accepts **all** of the profile's parameters.  The order of the parameters need not match the order of `TRequest`'s parameters, and the profile _may_ have  a lower number of parameters than the `TRequest` type:
``` C#
// Whenever a GetRequest is made on the User entity, regardless of what the return dto is, the handler will use this profile.
public class OpenGenericProfile<TAnyReturnDto> 
    : CrudRequestProfile<GetRequest<User, TAnyReturnDto>>
{ ... }
```

Because of these features, it's also possible to have profiles that overlap with one another.  How these profiles interact is generally intuitive: a profile for `ChildRequestType` will overwrite the configuration options set in a profile for `ParentRequestType` for all-or-nothing options, such as updators, but will combine for additive options, such as hooks.  All of this should help to reduce the amount of redundant code that has to be written when using the library.

### `CrudBulkRequestProfile<TRequest, TItem>`

Bulk request profiles behave the same way, but they require an additional parameter, `TItem`.  Since bulk operations require a range of items to exist on the request, the profile will need to know the type of the items and how to access the collection.  The easiest way to configure the latter is through the profile's base constructor, which accepts an expression to access the collection from a request:

``` C#
public class SomeBulkRequest : ...
{
    public List<SomeDto> Items { get; set; }
}

public class SomeBulkRequestProfile
    : CrudBulkRequestProfile<SomeBulkRequest, SomeDto>
{
    public SomeBulkRequestProfile() : base(request => request.Items) { ... }
}
```

In the rare circumstance that the request has multiple lists of items and the list to use varies by the request's entity, the `WithRequestItems` method on an [entity configuration builder](#bulk-profiles-only) can be used instead.

# Profile Options
All profiles have the following inherited methods that, if desired, should be called in the profile's constructor:
* `ConfigureOptions(Action<CrudRequestOptionsConfig>)` - Accepts an `Action` that will configure the given `CrudRequestOptionsConfig` object.  See the [Request Options Configuration](#request-options-configuration) section below for details.
* `ConfigureErrors(Action<CrudRequestErrorConfig>)` - Accepts an `Action` that will configure the given `CrudRequestErrorConfig` object.  See the [Request Error Configuration](#request-error-configuration) section below for details.
* `AddRequestHook` - See the [Hooks](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/hooks) page for overloads and details.
* `AddResultHook` - See the [Hooks](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/hooks) page for overloads and details.
* `ForEntity<TEntity>()` - Constructs and returns an entity configuration builder for per-entity configuration.  See the [Entity Configuration Builder](#entity-configuration-builder) section below for details.

### Request Options Configuration
Request options are general options that will configure, enable, or disable actions in the request handler.  The following options exist on the `CrudRequestOptionsConfig` object:
* `UseProjection` - Enables, disables, or defaults the request handler's use of AutoMapper's projection feature.  The default value is `true`.

### Request Error Configuration
The `CrudRequestErrorConfig` object contains options concerning errors and error handling for a request.

The following options exist:
* `FailedToFindInGetIsError` - Enables, disables, or defaults whether failing to find an entity in **get** requests should be treated as an error.  The default value is `true`.
* `FailedToFindInGetAllIsError` - Enables, disables, or defaults whether failing to find an entity in **get all** requests should be treated as an error.  The default value is `false`.
* `FailedToFindInFindIsError` - Enables, disables, or defaults whether failing to find an entity in **find** requests should be treated as an error.  The default value is `true`.
* `FailedToFindInUpdateIsError` - Enables, disables, or defaults whether failing to find an entity in **update** requests should be treated as an error.  The default value is `true`.
* `FailedToFindInDeleteIsError` - Enables, disables, or defaults whether failing to find an entity in **delete** requests should be treated as an error.  The default value is `false`.
* `ErrorHandlerFactory` - A factory function that will, when invoked, create the error handler that should be used for the request.  The default value is an internally-defined factory function.  See the [Error Handling](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-handling) page for more information.

# Entity Configuration Builder
Most of a profile's configuration lies within its entity configurations.  In a similar fashion to how profiles handle overlapping request configuration, entity configuration can be "inherited" as well.  This inheritance is not restricted to a single profile, either.  For example, suppose there is an entity type named `User` that implements the interface `IEntity`.  If two separate profiles are created _for overlapping requests_, where one of the profiles configures the `User` entity (using `ForEntity<User>()`) and the other configures `IEntity` (with `ForEntity<IEntity>()`), the `User` configuration will "inherit" its configuration from the `IEntity` configuration.  This behavior, again, should serve to reduce redundancy in profiles.  Lastly, although the method used to create the entity configuration builder is the same for bulk and non-bulk profiles, there are some slight differences between the builders.  The following methods are available on the builders:

#### Shared Methods (Both Profile Types)
* `ConfigureOptions(Action<CrudRequestOptionsConfig>)` - Accepts an `Action` that will configure the given `CrudRequestOptionsConfig` object.  Any options configured here will override options set by the profile.  See the [Request Options Configuration](#request-options-configuration) section above for additional details.
* `UseErrorHandlerFactory(Func<ICrudErrorHandler>)` - Accepts a factory function that will, when invoked, create the error handler that should be used for the request.  The factory configured here will override the profile's.  The default value is an internally-defined factory function.  See the [Error Handling](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-handling) page for more information.
* `AddEntityHook` - See the [Hooks](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/hooks) page for overloads and details.
* `UseEntityKey` - Sets the **key** property for the entity.  See the [Keys and Selectors](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/keys-and-selectors) page for overloads and details.
* `WithDefault(TEntity)` - If a request handler fails to find an entity, and this hasn't been configured to be an error, the handler will "find" the provided default instead.
* `SelectWith` - Sets the **selector** for the request/entity.  See the [Keys and Selectors](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/keys-and-selectors) page for overloads and details.
* `FilterWith`/`FilterUsing` - Adds a **filter** to the request.  See the [Filtering](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/filtering) page for overloads and details.
* `SortWith`/`SortUsing` - Sets the **sorter** for the request/entity.  See the [Sorting](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/sorting) page for overloads and details.
* `CreateResultWith<TResult>` - Accepts a function that is capable of transforming a `TEntity` object into a `TResult` object.  The default value is to use AutoMapper's `Mapper.Map` functionality.  See the [Requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/requests) page for more information about how this function is used.

#### Non-bulk Profiles Only
* `UseRequestKey` - Sets the **key** property for the request.  See the [Keys and Selectors](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/keys-and-selectors) page for overloads and details.
* `CreateEntityWith` - Accepts a function that is capable of transforming a `TRequest` object into a `TEntity` object.  The default value is to use AutoMapper's `Mapper.Map` functionality.  See the [Requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/requests) page for more information about how this function is used.
* `UpdateEntityWith` - Accepts a function that is capable of transferring the data on a `TRequest` object onto an existing `TEntity` object.  The default value is to use AutoMapper's `Mapper.Map` functionality.  See the [Requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/requests) page for more information about how this function is used.

#### Bulk Profiles Only
* `WithRequestItems(Expression<Func<TRequest, IEnumerable<TItem>>>)` - Accepts an expression that will tell the request handler how to access the collection of items on the request.  See the [Bulk Requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/bulk-requests) page for more information.
* `AddItemHook` - See the [Hooks](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/hooks) page for overloads and details.
* `UseRequestItemKey` - Sets the **key** property for a request item.  See the [Keys and Selectors](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/keys-and-selectors) page for overloads and details.
* `CreateEntityWith` - Accepts a function that is capable of transforming a `TItem` object into a `TEntity` object.  The default value is to use AutoMapper's `Mapper.Map` functionality.  See the [Bulk Requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/bulk-requests) page for more information about how this function is used.
* `UpdateEntityWith` - Accepts a function that is capable of transferring the data on a `TItem` object onto an existing `TEntity` object.  The default value is to use AutoMapper's `Mapper.Map` functionality.  See the [Bulk Requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/bulk-requests) page for more information about how this function is used.

# "Global" Profiles
Writing a profile for every request, especially when setting the same options over and over again, is tedious, unmaintainable, and error prone.  Because of this, the Crud library has been designed to take advantage of hierarchies in entities and requests by allowing the user to write profiles for a base class or interface that are automatically inherited for their children/implementors.

### Entity Inheritance
For example, let's say that you have created a couple of common interfaces for your entities which dictate that all implementors must have an `int Id` or `string Id` property on them:

``` C#
public interface IIntEntity
{
    int Id { get; set; }
}

public interface IStringEntity
{
    string Id { get; set; }
}  
```

Additionally, you have created the following request, cleverly acting as generic [get requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/Get-Request):

``` C#
public class CleverGetRequest<TEntity, TId, TOut> : IGetRequest<TEntity, TOut>
    where TEntity : class
{
    public TId Id { get; set; }
}
```

You could then write the following profile to make every instantiation of your `CleverGetRequest` [select entities](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/keys-and-selectors) by the correct `Id` property:

``` C#
public class CleverGetProfile<TId, TEntity, TOut> 
	: CrudRequestProfile<CleverGetRequest<TEntity, TId, TOut>>
	where TEntity : class
{
    public CleverGetProfile()
    {
        ConfigureErrors(config => config.FailedToFindInGetIsError = false);

        ForEntity<IIntEntity>()
            .UseKeys(request => request.Id, entity => entity.Id);

        ForEntity<IStringEntity>()
            .UseKeys(request => request.Id, entity => entity.Id)
            .AddEntityHook((request, entity) => entity.Id = entity.Id.ToUpper());
    }
}
```

#### Note the following:
  - The profile is an open generic type, but since all of its arguments _could_ be supplied by the request (if fully instantiated), Crud will successfully bind the profile to the request type.  It also does not matter that the arguments are specified in differing orders between the request and the profile; Crud will still bind them appropriately.
  - If the request is run on an entity type that implements `IStringEntity`, it will also run an entity hook that will capitalize its characters for, what I am positive, is a very clever reason.
  - If the request is run on an entity type that implements `IIntEntity`, however, no entity hook will run (assuming no other profile has added any).
  - If the request is run on an entity type that implements neither of these, only the `ConfigureErrors` option will have been set, and the request will likely fail since no keys or selectors are defined.
  - You could now run a `CleverGetRequest<Foo, FooDto>`, `CleverGetRequest<Bar, BarDto>`, or any other instantiation, and it will share this profile implicitly.

### Request Inheritance
Profile inheritance does not work only on entities; it works on requests as well.  For example, creating a profile on `ICrudRequest` will affect every request in the library.  Subclasses of requests, such as `IGetRequest` and `IBulkRequest`, may also be used.

Visit the [request page](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/requests) for any Crud request type to see its full hierarchy.