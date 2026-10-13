The main issues are caused by raw SQL statements which are hard coded for SQL Server / SQLite.
PostgreSQL e.g. is case sensitive (due to NPocos default implementation) and table, column and alias names needs to be escaped by quotes like "Id", "umbracoNode", etc.
Another issue is SQL Server escapes these names by square brackets like [Id], [umbracoNode], etc. what is not needed at all for Umbracos default schema. You need to escape these names e.g. when you like to have spaces like [My special table].

