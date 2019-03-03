A **filter** is a component that may be added to a request profile that can reduce (filter) entities from the data context's entity set. Filters are both optional and additive; that is, multiple filters can be configured for a request.  Filters are configured in a profile's [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) with the `FilterUsing` or `FilterWith` methods.

## FilterUsing
(Under construction)

## FilterWith
There are 3 flavors of `FilterWith` overloads available: using a **Filter Builder**, passing an `IFilter` instance, and `IFilter` type injection.

### Filter Builder
A **FilterBuilder** can be created by using the `FilterWith` overload with the following signature:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`FilterWith(Action<FilterBuilder<TRequest, TEntity>>)`

The builder can aid with several different filtering schemes including traditional filtering (excluding entities based on request parameters), date filtering, and string filtering.

#### Traditional Filtering
(Under construction)

#### Date Filtering
(Under construction)

#### String Filtering
(Under construction)

### `IFilter` Instance
`IFilter` is an interface that provides a blueprint for creating reusable filters; it requires implementing a single method:
```
public interface IFilter<in TRequest, TEntity>
    where TEntity : class
{
    IQueryable<TEntity> Filter(TRequest request, IQueryable<TEntity> queryable);
}
```

Instances of custom `IFilter`s can be set using the entity configuration builder's `FilterWith` overload with the following signature:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`FilterWith<TBaseRequest, TBaseEntity>(IFilter<TBaseRequest, TBaseEntity> filter)`<br />
Note that variance is supported for the `TBaseRequest` and `TBaseEntity` parameters.  That is, the `IFilter`'s `TRequest` parameter can be any _parent_ type of the profile's request type, and/or the `TEntity` parameter can be any _parent_ type of the profile's entity type.

This is the preferred method for adding reusable filters that don't depend on Dependency Injection.

### `IFilter` Type Injection
If the filter must depend on some other dependency-injected object, the entity configuration builder's `FilterWith` overload with the following signature can be used:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`FilterWith<TFilter>()`<br />

The `TFilter` parameter must be set to some type that implements the `IFilter` interface described in the [previous section](#ifilter-instance).  When a handler needs to perform a filter operation, an instance of `TFilter` will be resolved using the library's `Container`.