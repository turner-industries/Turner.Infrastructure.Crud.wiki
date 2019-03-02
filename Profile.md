## Request Profile
Understanding what profiles are and how they work is important to using the Crud library.  Crud aims to provide default request handlers for common operations, but it must do so without assuming the client's architecture.  In order to satisfy these requirements, every request needs to let the handler know how to perform its tasks.  The structure that is used to provide these configurations is the **request profile**.  Obviously, having to write a profile for every request is both cumbersome and error prone, so profiles have been designed to act on entire families of requests and entities if desired.

There are two types of profiles, `CrudRequestProfile<TRequest>` and `CrudBulkRequestProfile<TRequest, TItem>`, the latter for configuring requests which may act on multiple entities at a time (see [Bulk Requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/bulk-requests) for details).  Similarly to how AutoMapper profiles work, Crud profiles work through inheritance.  To configure a request or family of requests, a profile class is written that inherits from the Crud profile class.

### CrudRequestProfile<TRequest>
All request profiles for non-bulk requests will inherit from this type.  The `TRequest` parameter must be a type that directly or indirectly implements the `ICrudRequest` type.  All library-defined requests implement `ICrudRequest`.  Any configuration done in the profile will be applied to requests of type `TRequest` _or any child type of TRequest_.  Additionally, there is no requirement for `TRequest` to be a concrete (or even closed-generic) type.

For example, a common interface amongst multiple requests could be defined and then used for `TRequest`; that profile would then be used whenever a profile is needed for any of the implementing requests:
```
public interface IHasId { public int Id { get; set; } }
public class FooRequest : ..., IHasId { ... }
public class BarRequest : ..., IHasId { ... }

// Whenever a FooRequest or BarRequest is made, the handler will use this profile
public class IHasIdProfile : CrudRequestProfile<IHasId> { ... }
```

Likewise, the profile could be an open-generic type itself as long as `TRequest` accepts ALL of the profile's parameters:
```
// Whenever a GetRequest is made on the User entity, regardless of what the return dto is, the handler will use this profile.
public class OpenGenericProfile<TAnyReturnDto> 
    : CrudRequestProfile<GetRequest<User, TAnyReturnDto>>
{ ... }
```

Because of these features, it's also possible to have profiles that overlap with one another.  How these profiles interact is generally intuitive: a profile for `ChildRequestType` will overwrite the configuration options set in a profile for `ParentRequestType` for all-or-nothing options, such as updators, but will combine for additive options, such as hooks.  All of this should help to reduce the amount of redundant code that has to be written when using the library.

### CrudBulkRequestProfile<TRequest, TItem>

Bulk request profiles behave the same way their non-bulk counterparts do, but they require an additional parameter, `TItem`.  Since bulk operations require a range of items to exist on the request, the profile will need to know the type of the items and how to access the collection.  The easiest way to configure the latter is through the profile's base constructor, which accepts an expression to access the collection from a request:

```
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

In the rare circumstance that the request has multiple lists of items and the list to use varies by the request's entity, the `WithRequestItems` method on an entity builder can be used instead.

## Profile Options
All profiles have the following inherited methods that, if desired, should be called in the profile's constructor:
* `ConfigureOptions(Action<CrudRequestOptionsConfig>)` - Accepts an `Action` that will configure the given `CrudRequestOptionsConfig` object.  See the **Request Options Config** section below for details.
* `ConfigureErrors(Action<CrudRequestErrorConfig>)` - Accepts an `Action` that will configure the given `CrudRequestErrorConfig` object.  See the **Request Errors Config** section below for details.
* `AddRequestHook` - See the [Hooks](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/hooks) page for overloads and details.
* `AddResultHook` - See the [Hooks](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/hooks) page for overloads and details.
* `ForEntity<TEntity>()` - Constructs and returns an entity builder for per-entity configuration.  See the **Entity Builder** section below for details.

### Request Options Config
Request options are general options that will configure, enable, or disable actions in the request handler.  The following options exist on the `CrudRequestOptionsConfig` object:
* `UseProjection` - Enables, disables, or defaults the request handler's use of AutoMapper's projection feature.  The default value is `true`.

### Request Errors Config
The `CrudRequestErrorConfig` object contains options concerning errors and error handling for a request.
See the [error configuration](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-configuration) and [error handling](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-handling) pages for more information.

### Request and Result Hooks
See the [hooks](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/hooks) page for more information about hooks.

## Entity Builder
