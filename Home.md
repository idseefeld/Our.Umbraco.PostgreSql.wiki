## Welcome to the PostgreSQL Provider Package for Umbraco CMS Wiki!

I'll answer your questions here to make them available for everyone.

### Will Umbraco Forms work with this?

No, not out of the box. Umbraco Forms uses internally several raw sql statements without leveraging the core `ISqlSyntaxProvider` interface.
And other than Umbraco CMS it is not open sourced. So I could not contribute to fix these.
But I build another package that should work for you while Umbraco Forms gets fixed - if ever...

[Our.Umbraco.PostgreSql.Umbraco.Forms-Package](https://github.com/idseefeld/PostgreSqlForUmbraco/wiki/Our.Umbraco.PostgreSql.Umbraco.Forms-Package)

### What are the main issues with PostgreSQL?

The main issues are caused by raw SQL statements which are hard coded for SQL Server / SQLite. PostgreSQL e.g. is case sensitive (due to NPocos default implementation) and table, column and alias names needs to be escaped by quotes like "Id", "umbracoNode", etc. Another issue is SQL Server escapes these names by square brackets like [Id], [umbracoNode], etc. what is not needed at all for Umbracos default schema. You need to escape these names e.g. when you like to have spaces like [My special table].

There are two options to fix a package which uses its own tables or uses raw sql statements instead of APIs (which is the recommended way).

#### 1. For package maintainers - the preferred approach 

I have summarised what package maintainers could do to support this `PostgreSqlProvider` on page

[How package maintainers could support this PostgreSqlProvider](https://github.com/idseefeld/PostgreSqlForUmbraco/wiki/How-package-maintainers-could-support-this-PostgreSqlProvider)


#### 2. Can I add support for 3rd party package?

Yes, you can add support for 3rd party package. I describe how on page 

[How you can add your own package to fix other Packages](https://github.com/idseefeld/PostgreSqlForUmbraco/wiki/How-you-can-add-your-own-package-to-fix-other-Packages)
