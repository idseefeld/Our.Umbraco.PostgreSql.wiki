The main issues are caused by raw SQL statements which are hard coded for SQL Server / SQLite. PostgreSQL e.g. is case sensitive (due to NPocos default implementation) and table, column and alias names needs to be escaped by quotes like "Id", "umbracoNode", etc. Another issue is SQL Server escapes these names by square brackets like [Id], [umbracoNode], etc. what is not needed at all for Umbracos default schema. You need to escape these names e.g. when you like to have spaces like [My special table].

Umbracos persistence layer already provides methods to fix these different requirements. These methods are defined by the `ISqlSyntaxProvider` interface. There are for example the methods `string GetQuotedTableName(string? tableName)`, `string GetQuotedColumnName(string? columnName)` and , `string GetQuotedName(string? name)`.
Here is one example for how you could use these methods within raw sql statements:
```
IEnumerable<GUID> GetNodesByIds(int[] ids)
{
  var database = ScopeAccessor.AmbientScope!.Database;
  var syntax = database.SqlContext.SqlSyntax;
  var rawSql = $"SELECT {syntax.GetQuotedColumnName("uniqueId")} FROM {syntax.GetQuotedTableName("umbracoNode")} WHERE id in ({string.Join(',', ids)})"; // hint: id column name needs no escaping because it is all lowercase, but you can escape it too for a consistent pattern.
  var uids = database.Execute(rawSql);
  return uids;
}
```

Even better is the typed approach. The raw sql from above could be replaced by following code:
```
IEnumerable<GUID> GetNodesByIds(int[] ids)
{
  var database = ScopeAccessor.AmbientScope!.Database;
  Sql<ISqlContext> sql = database.SqlContext.Sql()
    .Select<NodeDto>(x => x.UniqueId)
    .From<NodeDto>();
    .WhereIn<NodeDto>(x => x.Id, ids)
  var uids = database.Execute(sql);
  return uids;
}
```

Take a look into the [Umbraco CMS](https://github.com/umbraco/Umbraco-CMS) repo. 
You find a lot of examples in the repositories of namespace `Umbraco.Cms.Infrastructure.Persistence.Repositories.Implement` (folder path: `[YOUR LOCAL FOLDER]\src\Umbraco.Infrastructure\Persistence\Repositories\Implement\`)