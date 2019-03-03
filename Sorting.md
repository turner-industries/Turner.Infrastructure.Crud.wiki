A **sorter** is a component that may be added to a request profile that will cause the handler to order (sort) its results before returning. Sorters are optional.  There is no default sorter; the handler will simply skip sorting if no sorter is configured for it.  Sorters are configured in a profile's [Entity Configuration Builder](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#entity-configuration-builder) with the `SortUsing` or `SortWith` methods.

## SortUsing
The simpler of the two configuration methods is `SortUsing`.  All overloads of `SortUsing` accept a single argument, a `Func` that accepts a `TRequest` and an `IQueryable<TEntity>` and returns an `IOrderedQueryable<TEntity>`.  Put simply, these overloads take a function that will be called to sort the entities directly.  For example, the function `(request, users) => users.OrderBy(user => user.Name)` could be used for a request on a user entity.  Also note that variance is supported for the `TRequest` parameter.  That is, a non-lambda function that expects a _parent_ type of the request would also be accepted.

## SortWith
Although the `SortWith` methods are more complicated to use, they are also far more powerful and flexible.  There are 3 flavors of `SortWith` overloads available: using a **Sort Builder**, passing an `ISorter` instance, and `ISorter` type injection.

### Sort Builder
A **SortBuilder** can be created by using the `SortWith` overload with the following signature:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`SortWith(Action<SortBuilder<TRequest, TEntity>>)`

This is the preferred method for one-off or complicated sorters.  The builder can aid with several different sorting schemes including traditional sorting (with directionality and predicates), "switch" sorting (defining several sort plans and deciding which to use based on request parameters), and "table" sorting (useful for sorting based on front-end preferences).

#### Traditional Sorting
Traditional sorting is configured with the `SortBy` builder method.  From there, the sort can be expanded to include more complex options as necessary by following the fluid syntax.  An example of a complex traditional sort follows:
```
.SortWith(builder => builder
    .SortBy(user => user.IsDeleted).Ascending()   // 'Ascending' is optional here since it's the default
        .ThenBy(user => user.Name).Descending()   // Additional 'ThenBy' clauses could be added here
        .When(request => request.IncludeDeleted)  // This is a predicate that will cause this sort to be skipped if false
    .SortBy(user => user.Name)                    // This sort is used when IncludeDeleted is false
        .Otherwise());                            // 'Otherwise' creates a predicate that always evaluates to true
```

#### Switch Sorting
Switch sorting is configured with the `AsSwitch<TSwitch>` builder method.  Switch sorting is very similar to traditional sorting, except that it does not allow for explicit predicates.  Instead, every sort "case" is set up to only be selected when the request's `TSwitch` value is equal to its case value; it behaves a lot like a C# `switch` statement:
```
.SortWith(builder => builder
    .AsSwitch(request => request.Sort)          // The string property 'request.Sort' will be used to select a case
    .ForCase("Name")
        .SortBy(user => user.Name).Descending()   // Additional 'ThenBy' clauses could be added here
    .ForCase("IsDeleted")
        .SortBy(user => user.IsDeleted)
        .ThenBy(user => user.Name).Ascending()    // 'Ascending' is optional here since it's the default
    .ForDefault()
        .SortBy(user => user.Name));
```

#### Table Sorting
Table sorting is configured with the `AsTable<TControl>` builder method.  Table sorting is a concept more difficult to describe than to actually use.  It's most useful in situations where a request is returning multiple results that will be displayed in a tabular format.  It facilitates the end-user being able to choose which column(s) of the table to sort, and in which direction(s).  To achieve this, the request will have to define a number of properties, which must then be configured as **controls**.

##### Controls
Controls are properties on the _request_ that specify which **column** to sort by, or by what direction (ascending or descending) to sort.  At least one column control must be configured, which behaves like a `SortBy` clause would in a traditional sort.  Additional column controls behave like `ThenBy` clauses.  Controls are configured with the `WithControl` builder method, which accepts a function that returns the `TControl` value for a provided request and either a constant `SortDirection` enum value or a function that returns one.

##### Columns
Columns are properties on the _entity_ by which the results can be sorted.  They can be configured with the `OnProperty` builder method, which accepts a `TControl` value and a `TEntity` property expression; when the provided control value matches one of the request's control values, the results are sorted by the provided `TEntity` property.

##### Auto-Columns
If `TControl` is `string` or `int`, then the `OnAnyProperty` builder method can be used to configure the columns.  For `string` controls, this method will configure all public properties on the entity as columns with the property's name as the `TControl` value.  For `int` controls, this method will use the property's index as the `TControl` value instead.

##### Example
```
public class GetAllUsers : IGetAllRequest<User, UserDto>
{
    public string PrimarySort { get; set; }
    public string SecondarySort { get; set; }
    public int PrimaryDirection { get; set; }
}
    
public class GetAllUsersRequestProfile
    : CrudRequestProfile<GetAllUsers>
{
    public GetAllUsersRequestProfile()
    {
        ForEntity<User>()
            .SortWith(builder => builder
                .AsTable<string>()
                .WithControl(
                    request => request.PrimarySort, 
                    request => request.PrimaryDirection == 0 
                        ? SortDirection.Ascending
                        : SortDirection.Descending)
                .WithControl(request => request.SecondarySort, SortDirection.Ascending)
                .OnProperty("Id", user => user.Id)
                .OnProperty("Name", user => user.Name));
    }
}
```

### `ISorter` Instance
`ISorter` is an interface that provides a blueprint for creating reusable sorters; it requires the implementation of only a single method:
```
public interface ISorter<in TRequest, TEntity>
    where TEntity : class
{
    IOrderedQueryable<TEntity> Sort(TRequest request, IQueryable<TEntity> queryable);
}
```

Instances of custom `ISorter`s can be set using the entity configuration builder's `SortWith` overload with the following signature:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`SortWith<TBaseRequest>(ISorter<TBaseRequest, TEntity> sorter)`<br />
Note that variance is supported for the `TRequest` parameter.  That is, the `ISorter`'s `TRequest` parameter can be any _parent_ type of the profile's request type.

This is the preferred method for adding reusable sorters that don't depend on Dependency Injection.

### `ISorter` Type Injection
In the rare circumstance that the sort configuration must depend on some dependency-injected object, the entity configuration builder's `SortWith` overload with the following signature can be used:<br />
&nbsp;&nbsp;&nbsp;&nbsp;`SortWith<TSorter>()`<br />

The `TSorter` parameter must be set to some type that implements the `ISorter` interface described in the [previous section](#isorter-instance).  When a handler needs to perform a sort operation, an instance of `TSorter` will be resolved using the library's `Container`.