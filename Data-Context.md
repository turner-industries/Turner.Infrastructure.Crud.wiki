A core tenet of the Crud library is to provide customizability without imposing work on the user when the customization is not desired. One of the most important examples of this is with how the library interfaces with the data store. Because Entity Framework Core is the most likely ORM to be used alongside Crud, the data store abstraction has been designed around it. As such, many of the artifacts mentioned in this article should feel familiar to EF Core users.

### Entity Context and Entity Sets
At the root of the data store abstraction system is the **entity context**. The entity context—which is a class that implements the `IEntityContext` interface—acts as the entry point into interacting with the data store. It does this by providing request handlers with queryable access to the data store's record sets, called **entity sets** in the Crud library, and a method to commit all changes to the data store if it supports transactional units of work. The pseudo-code below highlights the important aspects of these structures:

```
interface IEntityContext
{
    EntitySet<TEntity> Set<TEntity>();
    Task<int> ApplyChangesAsync(CancellationToken token);
}

class EntitySet<TEntity> : IQueryable<TEntity>
{
    public Task<TEntity> CreateAsync(TEntity entity, CancellationToken token)
        => _dataAgent.CreateAsync(this, entity, token);

    public Task<TEntity> UpdateAsync(TEntity entity, CancellationToken token)
        => _dataAgent.UpdateAsync(this, entity, token);

    public Task<TEntity> DeleteAsync(TEntity entity, CancellationToken token)
        => _dataAgent.DeleteAsync(this, entity, token);

    public Task<TEntity[]> CreateAsync(IEnumerable<TEntity> entities, CancellationToken token)
        => _dataAgent.CreateAsync(this, entities, token);

    public Task<TEntity[]> UpdateAsync(IEnumerable<TEntity> entities, CancellationToken token)
        => _dataAgent.UpdateAsync(this, entities, token);

    public Task<TEntity[]> DeleteAsync(IEnumerable<TEntity> entities, CancellationToken token)
        => _dataAgent.DeleteAsync(this, entities, token);
}
```

The methods in `IEntityContext` should look familiar to anyone that has used an EF Core `DbContext`. Likewise, `EntitySet`s share many of the same methods (conceptually moreso than namely) as EF Core's `DbSet`. It should be observed that although entity sets provide create, update, and delete methods, they do not perform any of the work themselves, instead opting to delegate the work to a **data agent**, described below.

### Data Agent
As alluded to above, the data agent is the true worker behind the mutation of the data store's records. This abstraction allows the user to easily customize how this work is to be performed. The `IDataAgent` interface is provided below:

```
public interface IDataAgent
{
    Task<TEntity> CreateAsync<TEntity>(EntitySet<TEntity> entitySet, TEntity entity, CancellationToken token)
        where TEntity : class;

    Task<TEntity> UpdateAsync<TEntity>(EntitySet<TEntity> entitySet, TEntity entity, CancellationToken token)
        where TEntity : class;

    Task<TEntity> DeleteAsync<TEntity>(EntitySet<TEntity> entitySet, TEntity entity, CancellationToken token)
        where TEntity : class;

    Task<TEntity[]> CreateAsync<TEntity>(EntitySet<TEntity> entitySet, IEnumerable<TEntity> entities, CancellationToken token)
        where TEntity : class;

    Task<TEntity[]> UpdateAsync<TEntity>(EntitySet<TEntity> entitySet, IEnumerable<TEntity> entities, CancellationToken token)
        where TEntity : class;

    Task<TEntity[]> DeleteAsync<TEntity>(EntitySet<TEntity> entitySet, IEnumerable<TEntity> entities, CancellationToken token)
        where TEntity : class;
}
```

### Replacing the Data Context
Replacing the library's data context is as simple as adding/replacing two SimpleInjector `Container` registrations: `IEntityContext` and `IDataAgent`.

### Creating a custom Data Context
Below is an example data context. Note that this simple context is not at all production ready, but should serve to demonstrate the concepts described throughout this article. Also note that calls to async query extensions like `ToArrayAsync` would not normally succeed with a `List<T>` query provider. In order for the Crud request handlers to make use of these query extensions independently of the underlying query providers, mechanisms to automatically adapt these providers for async access have been provided. Overriding or replacing this behavior is possible if desired, but outside of the scope of this article.

The custom data context is broken into 3 parts: the context itself, the entity set, and the data agent.  All 3 parts are provided here in full:

```
public class InMemoryContext : IEntityContext
{
    // This dictionary is the entirety of our data store.
    // It will map entity types to tuples of entity sets and their accompanying data list
    private static readonly Dictionary<Type, Tuple<IInMemorySet, IList>> _sets
        = new Dictionary<Type, Tuple<IInMemorySet, IList>>();
    
    public static void Clear()
    {
        _sets.Clear();
    }

    // Transactions and entity tracking are not supported, so this method does nothing
    public Task<int> ApplyChangesAsync(CancellationToken token = default(CancellationToken))
        => Task.FromResult(0);
    
    // This method simply returns an existing entity set, or creates and caches a new one
    public EntitySet<TEntity> Set<TEntity>()
        where TEntity : class
    {
        if (!_sets.TryGetValue(typeof(TEntity), out var set))
        {
            var dataList = new List<TEntity>();

            _sets[typeof(TEntity)] = Tuple.Create<IInMemorySet, IList>(
                    new InMemorySet<TEntity>(dataList, new InMemoryDataAgent()),
                    dataList);
        }

        return _sets[typeof(TEntity)].Item1 as InMemorySet<TEntity>;
    }
}
```

```
public interface IInMemorySet
{
}

public class InMemorySet<TEntity> : EntitySet<TEntity>, IInMemorySet
    where TEntity : class
{
    public List<TEntity> Items { get; }

    public int Id { get; set; } = 1;
    
    // The set does not store the data itself, it only provides query access to the data
    public InMemorySet(InMemoryContext context, List<TEntity> items, InMemoryDataAgent dataAgent)
        : base(CreateEntityQueryable(items), dataAgent)
    {
        Items = items;
    }

    // Two things are needed to provide query access to the data:
    //   1) A query provider (in this case, we just forward the List query provider
    //   2) An expression onto which the query can be built
    private static EntityQueryable<TEntity> CreateEntityQueryable(List<TEntity> items)
    {
        var data = items.AsQueryable();
        return new EntityQueryable<TEntity>(data.Provider, Expression.Constant(data));
    }
}
```

```
// The methods in this class should all be pretty self-explanatory
public class InMemoryDataAgent : IDataAgent
{
    public Task<TEntity> CreateAsync<TEntity>(EntitySet<TEntity> entitySet,
        TEntity entity,
        CancellationToken token = default(CancellationToken))
        where TEntity : class
    {
        var set = entitySet as InMemorySet<TEntity>;

        if (entity is IEntity entityWithId)
            entityWithId.Id = set.Id++;

        set.Items.Add(entity);

        return Task.FromResult(entity);
    }

    public Task<TEntity> UpdateAsync<TEntity>(EntitySet<TEntity> entitySet,
        TEntity entity,
        CancellationToken token = default(CancellationToken))
        where TEntity : class
        => Task.FromResult(entity);

    public Task<TEntity> DeleteAsync<TEntity>(EntitySet<TEntity> entitySet,
        TEntity entity,
        CancellationToken token = default(CancellationToken))
        where TEntity : class
    {
        var set = entitySet as InMemorySet<TEntity>;

        set.Items.Remove(entity);

        return Task.FromResult(entity);
    }

    public Task<TEntity[]> CreateAsync<TEntity>(EntitySet<TEntity> entitySet,
        IEnumerable<TEntity> entities,
        CancellationToken token = default(CancellationToken))
        where TEntity : class
    {
        var set = entitySet as InMemorySet<TEntity>;
        var result = entities.ToArray();

        foreach (var entity in result)
        {
            if (entity is IEntity entityWithId)
                entityWithId.Id = set.Id++;

            set.Items.Add(entity);
        }

        return Task.FromResult(result);
    }

    public Task<TEntity[]> UpdateAsync<TEntity>(EntitySet<TEntity> entitySet,
        IEnumerable<TEntity> entities,
        CancellationToken token = default(CancellationToken))
        where TEntity : class
        => Task.FromResult(entities.ToArray());

    public Task<TEntity[]> DeleteAsync<TEntity>(EntitySet<TEntity> entitySet,
        IEnumerable<TEntity> entities,
        CancellationToken token = default(CancellationToken))
        where TEntity : class
    {
        var set = entitySet as InMemorySet<TEntity>;
        var result = entities.ToArray();

        foreach (var entity in result)
            set.Items.Remove(entity);

        return Task.FromResult(result);
    }
}
```