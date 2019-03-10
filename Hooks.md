A **hook** is a component that may be added to a request profile in order to observe, modify, or enhance a request handler's function.  Hooks are both optional and additive; that is, multiple hooks of any type may be added to a request, and they will be called in hierarchical order.  Hooks, depending on the type, are configured either in the request profile directly or in an [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) with the `AddRequestHook`, `AddResultHook`, `AddEntityHook`, and `AddItemHook` methods.

## Request Hook
> (Under Construction)

### `IRequestHook` Instance
`IRequestHook` is an interface that provides a blueprint for creating reusable **request hooks**; it requires implementing a single method:
```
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

## Result Hook
> (Under Construction)

### `IResultHook` Instance
`IResultHook` is an interface that provides a blueprint for creating reusable **result hooks**; it requires implementing a single method:
```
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


## Entity Hook
> (Under Construction)

### `IEntityHook` Instance
`IEntityHook` is an interface that provides a blueprint for creating reusable **entity hooks**; it requires implementing a single method:
```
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

## Item Hook
> (Under Construction)

### `IItemHook` Instance
`IItemHook` is an interface that provides a blueprint for creating reusable **item hooks**; it requires implementing a single method:
```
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