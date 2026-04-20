## Welcome to the PostgreSQL Provider Package for Umbraco CMS Wiki!

I'll answer your questions here to make them available for everyone.

### Will Umbraco Forms work with this?

No, not out of the box. Umbraco Forms uses internally several raw sql statements without leveraging the core `ISqlSyntaxProvider` interface.
And other than Umbraco CMS it is not open sourced. So I could not contribute to fix these.
But I build another package that should work for you while Umbraco Forms gets fixed - if ever...

[Our.Umbraco.PostgreSql.Umbraco.Forms-Package](https://github.com/idseefeld/PostgreSqlForUmbraco/wiki/Our.Umbraco.PostgreSql.Umbraco.Forms-Package)
