A paged get all request will retrieve a subset (page) of entities of a single type from the data store.  This handler will be invoked on all requests that implement the `IPagedGetAllRequest<TEntity, TOut>` interface.

#### Request Hierarchy
* `ICrudRequest`
* `IPagedRequest : ICrudRequest`
* `IPagedGetAllRequest: IPagedRequest, IGetAllRequest`
* `IPagedGetAllRequest<TEntity, TOut> : IPagedGetAllRequest, IRequest<PagedGetAllResult<TOut>>`

#### `IPagedRequest`
``` c#
public interface IPagedRequest : ICrudRequest
{
    int PageNumber { get; set; }
    int PageSize { get; set; }
}
```

#### `PagedGetAllResult`
This request handler will **not** return a `TOut` object, but rather a `PagedGetAllResult<TOut>` object:

``` c#
public class PagedGetAllResult<TOut> : IResultCollection<TOut>
{
	public List<TOut> Items { get; set; }
	public int PageNumber { get; }
	public int PageSize { get; }
	public int PageCount { get; }
	public int TotalItemCount { get; }
}
```

#### Profile Features
* [Filtering](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/filtering)
* [Sorting](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/sorting)
* [Default Values](#default-values)
* [`CreateResultWith`](#createresultwith) / [Projection](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/profile#request-options-configuration)
* [FailedToFindInGetAllIsError](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/error-handling)

#### Generic Implementations
* `PagedGetAllRequest<TEntity, TOut>`
  * `TEntity` must be automappable to `TOut`