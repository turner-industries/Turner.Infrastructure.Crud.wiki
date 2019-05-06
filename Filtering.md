A **filter** is a component that may be added to a request profile that can produce a subset of entities (filter) from the data context's entity set. Filters are both optional and additive; that is, multiple filters can be configured for a request.  Filters are configured in a profile's [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) with the [`FilterOn`](#FilterOn), [`FilterUsing`](#FilterUsing) or [`FilterWith`](#FilterWith) methods.

# FilterOn
The `FilterOn` overloads are the most restrictive, but are arguably the simplest to use.

The following overloads exist:
#### FilterOn(Expression<Func<TRequest, TRequestProp>>, Expression<Func<TEntity, TEntityProp>>)
  * Creates a filter function that will compare the request's `TRequestProp` value with each entity's `TEntityProp` value, but only when the request's `TRequestProp` is not equal to `default(TRequestProp)`
``` C#
// For 'Request: bool? DeletedFilter' and 'User: bool IsDeleted'
FilterOn(request => request.DeletedFilter, user => user.IsDeleted)

// Is Equivalent To:
FilterWith((request, users) =>
{
    if (request.DeletedFilter.HasValue)
        return users.Where(user => request.DeletedFilter.Value == user.IsDeleted);

    return users;
})
```
----
#### FilterOn(Expression<Func<TRequest, IEnumerable<TKey>>>, Expression<Func<TEntity, TKey>>))
  * Creates a filter function that will check whether each entity's `TEntityProp` value is contained within the request's `IEnumerable<TKey>`
``` C#
// For 'Request: List<int> ItemIds' and 'User: int Id'
FilterOn(request => request.ItemIds, user => user.Id)

// Is Equivalent To:
FilterWith((request, users) =>
    users.Where(user => request.ItemIds.Contains(user.Id))
```
----
#### FilterOn(Func<TRequest, bool>, Expression<Func<TRequest, IEnumerable<TKey>>>, Expression<Func<TEntity, TKey>>))
  * Creates a filter function that will check whether each entity's `TEntityProp` value is contained within the request's `IEnumerable<TKey>`
  * The filter will only be applied when the predicate is satisfied by the request
``` C#
// For 'Request: List<int> ItemIds' and 'User: int Id'
FilterOn(
    request => request.ItemIds.Count > 0, 
    request => request.ItemIds, user => user.Id)

// Is Equivalent To:
FilterWith((request, users) =>
{
    if (request.ItemIds.Count > 0)
        return users.Where(user => request.ItemIds.Contains(user.Id));

    return users;
})
```
----
#### FilterOn(Expression<Func<TRequest, IEnumerable<TIn>>>, Expression<Func<TIn, TKey>>, Expression<Func<TEntity, TKey>>)
  * Creates a filter function that will project the `TKey` value out of every object in the request's `IEnumerable<TIn>`, and then check whether each entity's `TKey` value is contained within it
``` C#
// For 'Request: List<UserDto> Users', 'UserDto: int Id', and 'User: int Id'
FilterOn(request => request.Users, dto => dto.Id, user => user.Id)

// Is Equivalent To:
FilterWith((request, users) =>
    users.Where(user => request.Users.Select(dto => dto.Id).Contains(user.Id))
```
----
#### FilterOn(Func<TRequest, bool>, Expression<Func<TRequest, IEnumerable<TIn>>>, Expression<Func<TIn, TKey>>, Expression<Func<TEntity, TKey>>)
  * Creates a filter function that will project the `TKey` value out of every object in the request's `IEnumerable<TIn>`, and then check whether each entity's `TKey` value is contained within it
  * The filter will only be applied when the predicate is satisfied by the request
``` C#
// For 'Request: List<UserDto> Users', 'UserDto: int Id', and 'User: int Id'
FilterOn(
    request => request.Users.Count > 0, 
    request => request.Users, dto => dto.Id, user => user.Id)

// Is Equivalent To:
FilterWith((request, users) =>
{
    if (request.Users.Count > 0)
        return users.Where(user => request.Users.Select(dto => dto.Id).Contains(user.Id));

    return users;
})
```
----

# FilterUsing
The `FilterUsing` overloads can be used when the resultant filter should be a simple [`Where` clause](https://docs.microsoft.com/en-us/dotnet/api/system.linq.queryable.where?view=netframework-4.8).

The following overloads exist:

#### FilterUsing(Func<TRequest, Expression<Func<TEntity, bool>>>)
  * A filter function that can vary the entity condition by evaluating the request first

``` C#
FilterUsing(request => request.HideDeleted 
    ? (Expression<Func<User, bool>>)(user => !user.IsDeleted) 
    : (user => true)))
```
----
#### FilterUsing(Func<TRequest, bool>, Func<TRequest, Expression<Func<TEntity, bool>>>)
  * A filter function that can vary the entity condition by evaluating the request first
  * The filter will only be applied when the predicate is satisfied by the request
``` C#
FilterUsing(
    request => request.FilterByGender,
    request => request.GenderFilter == Gender.Male 
        ? (Expression<Func<User, bool>>)(user => user.Gender == Gender.Male) 
        : user => user.Gender == Gender.Female)
```
----
#### FilterUsing(Expression<Func<TRequest, TEntity, bool>>)
  * An expression that evaluates a request object and an entity and returns whether or not to _include_ the entity
``` C#
FilterUsing((request, user) => user.Name.Contains(request.NameSearch))
```
----
#### FilterUsing(Func<TRequest, bool>, Expression<Func<TRequest, TEntity, bool>>)
  * An expression that evaluates a request object and an entity and returns whether or not to _include_ the entity
  * The filter will only be applied when the predicate is satisfied by the request
``` C#
FilterUsing(
    request => !string.IsNullOrEmpty(request.NameSearch), 
    (request, user) => user.Name.Contains(request.NameSearch))
```
----
#### FilterUsing(Expression<Func<TEntity, bool>>)
  * A filter expression that isn't dependent on the request object
``` C#
FilterUsing(user => !user.IsDeleted)
```
----
#### FilterUsing(Func<TRequest, bool>, Expression<Func<TEntity, bool>>)
  * A filter expression that isn't dependent on the request object
  * The filter will only be applied when the predicate is satisfied by the request
``` C#
FilterUsing(request => request.ExcludeDeleted, user => !user.IsDeleted)
```
----

# FilterWith
The `FilterWith` overloads are the least restrictive, but require the greatest code investment from the user.  There are 3 "flavors" of overloads available: 
 * Explicit filter functions
 * `IFilter` instances
 * `IFilter` injection

### Explicit Filter Function
A filter function may be set by using the `FilterWith` overload with the following signature:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`FilterWith(TRequest, IQueryable<TEntity>, IQueryable<TEntity>)`
``` C#
// For 'Request: bool? DeletedFilter' and 'User: bool IsDeleted'
FilterOn(request => request.DeletedFilter, user => user.IsDeleted)

// Is Equivalent To:
FilterWith((request, users) =>
{
    if (request.DeletedFilter.HasValue)
        return users.Where(user => request.DeletedFilter.Value == user.IsDeleted);

    return users;
})
```

### `IFilter` Instance
`IFilter` is an interface that provides a blueprint for creating reusable filters; it requires implementing a single method:
``` C#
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

### `IFilter` Injection
If the filter must depend on some other dependency-injected object, the entity configuration builder's `FilterWith` overload with the following signature can be used:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`FilterWith<TFilter>()`<br />

The `TFilter` parameter must be set to some type that implements the `IFilter` interface described in the [previous section](#ifilter-instance).  When a handler needs to perform a filter operation, an instance of `TFilter` will be resolved using the library's `Container`.