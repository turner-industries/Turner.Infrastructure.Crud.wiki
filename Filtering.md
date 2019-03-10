A **filter** is a component that may be added to a request profile that can produce a subset of entities (filter) from the data context's entity set. Filters are both optional and additive; that is, multiple filters can be configured for a request.  Filters are configured in a profile's [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) with the `FilterUsing` or `FilterWith` methods.

## FilterUsing
All overloads of `FilterUsing` accept a single argument, which is either a function or an expression defining the filter.  Overloads with the following arguments exist:

* `Expression<Func<TRequest, TEntity, bool>>`
  * An expression that evaluates a request object and an entity and returns whether or not to _include_ the entity
  * Ex: `(request, user) => user.Name.Contains(request.NameSearch)`

* `Func<TRequest, Expression<Func<TEntity, bool>>>`
  * A filter function that can vary the entity condition by evaluating the request first
  * Ex: `request => request.HideDeleted ? (Expression<Func<User, bool>>)(user => !user.IsDeleted) : (user => true))`

* `Expression<Func<TEntity, bool>>`
  * A filter expression that isn't dependent on the request object
  * Ex: `user => !user.IsDeleted`

* `Func<TRequest, IQueryable<TEntity>, IQueryable<TEntity>>`
  * A filter function for creating custom filters 
  * Ex: `(request, queryable) => queryable.Where(user => !user.IsDeleted)`

* `Func<TBaseRequest, IQueryable<TEntity>, IQueryable<TEntity>>`<br />
  * A filter function for creating custom filters
  * `TBaseRequest` may be any request type that is a parent type to `TRequest`
  * Ex: `(request, queryable) => queryable.Where(user => !user.IsDeleted)`

## FilterWith
There are 3 flavors of `FilterWith` overloads available: using a **Filter Builder**, passing an `IFilter` instance, and `IFilter` type injection.

### Filter Builder
A **FilterBuilder** can be created by using the `FilterWith` overload with the following signature:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`FilterWith(Action<FilterBuilder<TRequest, TEntity>>)`

The builder can aid with several different filtering schemes including simple filtering (including entities based on request parameters), date filtering, and string filtering.

#### Simple Filtering
Simple filtering is configured with the `Using` or `On` builder methods.  The `Using` methods all operate in the same manner as the `FilterUsing` methods described above, with the added benefit of optionally accepting a predicate function that will run on the request object and skip running the filter function if the predicate evaluates to `false`.  To attach a predicate function, simply call the `When` method on the builder returned from the `Using` method call:

```
.FilterWith(builder => builder
    .Using((request, user) => request.TypeFilter.Value == user.Type)
    .When(request => request.TypeFilter.HasValue));
```

The `On` builder methods allow for filtering from a collection of request values and may also have a predicate function:

```
.FilterWith(builder => builder
    .On(request => request.Types, user => user.Type)
    .When(request => request.Types.Any()));
```

#### Date Filtering
Date filtering is configured by passing an expression to a `DateTime` **entity** property/field to the `Include` or `Exclude` builder methods.  The `Include` method will accept entities that satisfy the filtering condition, and the `Exclude` method will reject entities that satisfy the filtering condition.  After creating the date filter builder, the following methods are used to further configure it:

* `Before` - Accepts an expression to a `DateTime` **request** property or a constant `DateTime`.  Entities whose `DateTime` value is _less than_ this value will satisfy the filter function.

* `After` - Accepts an expression to a `DateTime` **request** property or a constant `DateTime`.  Entities whose `DateTime` value is _greater than_ this value will satisfy the filter function.

* `On` - Accepts an expression to a `DateTime` **request** property or a constant `DateTime`.  Entities whose `DateTime` value is _equal to_ this value will satisfy the filter function.

* `Within` - Accepts a pair of expressions to `DateTime` **request** properties and/or constant `DateTime`s.  Entities whose `DateTime` value is _within_ these values will satisfy the filter function.

##### Notes
* A predicate function may be attached to these builders using the `When` method (see the [Simple Filtering](#simple-filtering) section above)
* By using the `Exclude` method, additional filter functions can be achieved:
  * "before or on" = `Exclude(...).After(...)`
  * "after or on" = `Exclude(...).Before(...)`
  * "not on" = `Exclude(...).On(...)`
  * "not within" = `Exclude(...).Within(...)`

```
.FilterWith(builder => builder
    .Include(user => user.CreatedDate.Date)
    .Before(request => request.CutoffDate)
    .When(request => request.ExcludeNewUsers));
```

#### String Filtering
String filtering is configured by passing an expression to a `string` **entity** property/field to the `Include` or `Exclude` builder methods.  The `Include` method will accept entities that satisfy the filtering condition, and the `Exclude` method will reject entities that satisfy the filtering condition.  After creating the string filter builder, the following methods are used to further configure it:

* `StartingWith` - Accepts an expression to a `string` **request** property or a constant `string`.  Entities whose `string` value _starts with_ this value will satisfy the filter function.

* `EndingWith` - Accepts an expression to a `string` **request** property or a constant `string`.  Entities whose `string` value _ends with_ this value will satisfy the filter function.

* `Containing` - Accepts an expression to a `string` **request** property or a constant `string`.  Entities whose `string` value _contains_ this value will satisfy the filter function.

##### Notes
* A predicate function may be attached to these builders using the `When` method (see the [Simple Filtering](#simple-filtering) section above)
* By using the `Exclude` method, additional filter functions can be achieved:
  * "does not start with" = `Exclude(...).StartingWith(...)`
  * "does not end with" = `Exclude(...).EndingWith(...)`
  * "does not contain" = `Exclude(...).Containing(...)`

```
.FilterWith(builder => builder
    .Exclude(user => user.Name)
    .Containing("Fred"));
```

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

> This is the preferred method for adding reusable filters that don't depend on Dependency Injection.

### `IFilter` Type Injection
If the filter must depend on some other dependency-injected object, the entity configuration builder's `FilterWith` overload with the following signature can be used:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`FilterWith<TFilter>()`<br />

The `TFilter` parameter must be set to some type that implements the `IFilter` interface described in the [previous section](#ifilter-instance).  When a handler needs to perform a filter operation, an instance of `TFilter` will be resolved using the library's `Container`.