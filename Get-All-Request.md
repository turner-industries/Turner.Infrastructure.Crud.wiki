A get all request will retrieve all entities of a single type from the data store.  This handler will be invoked on all requests that implement the `IGetAllRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `IGetAllRequest: ICrudRequest`
* `IGetAllRequest<TEntity, TOut> : IGetAllRequest, IRequest<GetAllResult<TOut>>`

#### `GetAllResult`
This request handler will **not** return a `TOut` object, but rather a `GetAllResult<TOut>` object:

``` C#
public class GetAllResult<TOut> : IResultCollection<TOut>
{
    public List<TOut> Items { get; set; }
}
```

#### Profile Features
* [Filtering](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/filtering)
* [Sorting](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/sorting)
* [Default Values](#default-values)
* [`CreateResultWith`](#createresultwith) / [Projection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#request-options-configuration)
* [FailedToFindInGetAllIsError](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-handling)

#### Generic Implementations
* `GetAllRequest<TEntity, TOut>`
  * `TEntity` must be automappable to `TOut`