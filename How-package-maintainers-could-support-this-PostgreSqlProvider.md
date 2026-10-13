

Umbracos persistence layer already provides methods to fix these different requirements. These methods are defined by the `ISqlSyntaxProvider` interface. There are for example the methods `string GetQuotedTableName(string? tableName)`, `string GetQuotedColumnName(string? columnName)` and , `string GetQuotedName(string? name)`.
Here is one example for how you could use these methods within raw sql statements:
```
var database = ScopeAccessor.AmbientScope!.Database;
var syntax = database.SqlContext.SqlSyntax;
var rawSql = $"SELECT {syntax.GetQuotedColumnName("uniqueId")} FROM {syntax.GetQuotedTableName("umbracoNode")}";
var uids = database.Execute(rawSql);
```