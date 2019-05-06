A **hook** is a component that may be added to a request profile in order to observe, modify, or enhance a request handler's function.  Hooks are both optional and additive; that is, multiple hooks of any type may be added to a request, and they will be called in hierarchical order.  Hooks, depending on the type, are configured either in the request profile directly or in an [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) with the `AddRequestHook`, `AddResultHook`, `AddEntityHook`, and `AddItemHook` methods.

# Request Hook
Request hooks are among the first actions to be performed in request handlers.  They allow for a request to be modified before any entities are queried, created, or updated.  Request hooks may be registered as one-off functions, `IRequestHook` instances, or Container-resolved `IRequestHook` types.

> The request argument may be safely mutated by the hook.

### Hook Function
Hook functions are registered using the profile's `AddRequestHook` overload with one of the following signatures:
* `AddRequestHook(Func<TRequest, CancellationToken, Task> hook)`
* `AddRequestHook(Func<TRequest, Task> hook)`
* `AddRequestHook(Action<TRequest> hook)`

### `IRequestHook` Instance
`IRequestHook` is an interface that provides a blueprint for creating reusable **request hooks**; it requires implementing a single method:
``` C#
public interface IRequestHook<in TRequest>
{
    Task Run(TRequest request, CancellationToken token = default(CancellationToken));
}
```

Instances of custom `IRequestHook`s can be set using the profile's `AddRequestHook` overload with the following signature:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`AddRequestHook<TBaseRequest>(IRequestHook<TBaseRequest> hook)`<br />
Note that variance is supported for the `TBaseRequest` parameter.  That is, the `IRequestHook`'s `TRequest` parameter can be any _parent_ type of the profile's request type.

> This is the preferred method for adding reusable request hooks that don't depend on Dependency Injection.

### `IRequestHook` Type Injection
If the hook must depend on some other dependency-injected object, then the profile's `AddRequestHook` overload with the following signature can be used:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`AddRequestHook<THook>()`<br />

The `THook` parameter must be set to some type that implements the `IRequestHook` interface described in the [previous section](#irequesthook-instance).  When a handler runs its request hooks, an instance of `THook` will be resolved using the library's `Container`.

# Result Hook
Result hooks are among the last actions to be performed in request handlers.  They allow for the final result of the request to be modified/re-created before it is returned from the handler.  Result hooks may be registered as one-off functions, `IResultHook` instances, or Container-resolved `IResultHook` types.

> Since the result type is not necessarily a reference type, 
> the modified result is returned rather than edited in-place.
> The current result is passed as an argument to the hook.

> The type of `TResult` must be compatible with the request handler's result type

### Hook Function
Hook functions are registered using the profile's `AddResultHook` overload with one of the following signatures:
* `AddResultHook<TResult>(Func<TRequest, TResult, CancellationToken, Task<TResult>> hook)`
* `AddResultHook<TResult>(Func<TRequest, TResult, Task<TResult>> hook)`
* `AddResultHook<TResult>(Func<TRequest, TResult, TResult> hook)`

### `IResultHook` Instance
`IResultHook` is an interface that provides a blueprint for creating reusable **result hooks**; it requires implementing a single method:
``` C#
public interface IResultHook<in TRequest, TResult>
{
    Task<TResult> Run(TRequest request, TResult result, CancellationToken token = default(CancellationToken));
}
```

Instances of custom `IResultHook`s can be set using the profile's `AddResultHook` overload with the following signature:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`AddResultHook<TBaseRequest, TResult>(IResultHook<TBaseRequest, TResult> hook)`<br />
Note that variance is supported for the `TBaseRequest` parameter.  That is, the `IResultHook`'s `TRequest` parameter can be any _parent_ type of the profile's request type.

> This is the preferred method for adding reusable result hooks that don't depend on Dependency Injection.

### `IResultHook` Type Injection
If the hook must depend on some other dependency-injected object, then the profile's `AddResultHook` overload with the following signature can be used:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`AddResultHook<THook, TResult>()`<br />

The `THook` parameter must be set to some type that implements the `IResultHook` interface described in the [previous section](#iresulthook-instance).  When a handler runs its result hooks, an instance of `THook` will be resolved using the library's `Container`.


# Entity Hook
Entity hooks are run after an entity has been queried, created, or updated by the request handler, but prior to persisting the changes to the [data context](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/data-context-interface).  They allow for an entity to be further modified before it gets added to or updated in the data store.  Entity hooks may be registered as one-off functions, `IEntityHook` instances, or Container-resolved `IEntityHook` types.

> The entity argument may be safely mutated by the hook.

### Hook Function
Hook functions are registered using the [Entity Configuration Builder's](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) `AddEntityHook` overload with one of the following signatures:
* `AddEntityHook(Func<TRequest, TEntity, CancellationToken, Task> hook)`
* `AddEntityHook(Func<TRequest, TEntity, Task> hook)`
* `AddEntityHook(Action<TRequest, TEntity> hook)`

### `IEntityHook` Instance
`IEntityHook` is an interface that provides a blueprint for creating reusable **entity hooks**; it requires implementing a single method:
``` C#
public interface IEntityHook<in TRequest, in TEntity>
    where TEntity : class
{
    Task Run(TRequest request, TEntity entity, CancellationToken token = default(CancellationToken));
}
```

Instances of custom `IEntityHook`s can be set using the [Entity Configuration Builder's](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) `AddEntityHook` overload with the following signature:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`AddEntityHook<TBaseRequest, TBaseEntity>(IEntityHook<TBaseRequest, TBaseEntity> hook)`<br />
Note that variance is supported for the `TBaseRequest` and `TBaseEntity` parameters.  That is, the `IEntityHook`'s `TRequest` parameter can be any _parent_ type of the profile's request type, and/or the `IEntityHook`'s `TEntity` parameter can be any _parent_ type of the profile's entity type.

> This is the preferred method for adding reusable entity hooks that don't depend on Dependency Injection.

### `IEntityHook` Type Injection
If the hook must depend on some other dependency-injected object, then the [Entity Configuration Builder's](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) `AddEntityHook` overload with the following signature can be used:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`AddEntityHook<THook>()`<br />

The `THook` parameter must be set to some type that implements the `IEntityHook` interface described in the [previous section](#ientityhook-instance).  When a handler runs its entity hooks, an instance of `THook` will be resolved using the library's `Container`.

# Item Hook
Item hooks are very similar to, and are run shortly after, [request hooks](#request-hook).  They may only be registered to [bulk requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/bulk-requests).  Since bulk requests act on multiple items—the request has a list of items—it may prove difficult to construct reusable hooks for preprocessing the request's items.  Item hooks allow for each item in a bulk request to be modified before any entities are queried, created, or updated.  Item hooks may be registered as one-off functions, `IItemHook` instances, or Container-resolved `IItemHook` types.

> Since the item type is not necessarily a reference type, 
> the modified item is returned rather than edited in-place.
> The current item is passed as an argument to the hook.

### Hook Function
Hook functions are registered using the [Entity Configuration Builder's](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) `AddItemHook` overload with one of the following signatures:
* `AddItemHook(Func<TRequest, TItem, CancellationToken, Task<TItem>> hook)`
* `AddItemHook(Func<TRequest, TItem, Task<TItem>> hook)`
* `AddItemHook(Func<TRequest, TItem, TItem> hook)`

### `IItemHook` Instance
`IItemHook` is an interface that provides a blueprint for creating reusable **item hooks**; it requires implementing a single method:
``` C#
public interface IItemHook<in TRequest, TItem>
{
    Task<TItem> Run(TRequest request, TItem item, CancellationToken token = default(CancellationToken));
}
```

Instances of custom `IItemHook`s can be set using the [Entity Configuration Builder's](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) `AddItemHook` overload with the following signature:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`AddItemHook<TBaseRequest>(IItemHook<TBaseRequest, TItem> hook)`<br />
Note that variance is supported for the `TBaseRequest` parameter.  That is, the `IItemHook`'s `TRequest` parameter can be any _parent_ type of the profile's request type.

> This is the preferred method for adding reusable item hooks that don't depend on Dependency Injection.

### `IItemHook` Type Injection
If the hook must depend on some other dependency-injected object, then the [Entity Configuration Builder's](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) `AddItemHook` overload with the following signature can be used:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`AddItemHook<THook>()`<br />

The `THook` parameter must be set to some type that implements the `IItemHook` interface described in the [previous section](#iitemhook-instance).  When a handler runs its item hooks, an instance of `THook` will be resolved using the library's `Container`.