## Welcome to the PostgreSQL Provider Package for Umbraco CMS Wiki!

I'll answer your questions here to make them available for everyone.

### Will Umbraco Forms work with this?

No, not out of the box. Umbraco Forms uses internally several raw sql statements without leveraging the core `ISqlSyntaxProvider` interface.
And other than Umbraco CMS it is not open sourced. So I could not contribute to fix these.
But I build another package that should work for you while Umbraco Forms gets fixed - if ever...

[Our.Umbraco.PostgreSql.Umbraco.Forms-Package](https://github.com/idseefeld/PostgreSqlForUmbraco/wiki/Our.Umbraco.PostgreSql.Umbraco.Forms-Package)

### Can I add support for 3rd party package?

Yes, you can. I describe the how to on page [How you can add your own package to fix other Packages](https://github.com/idseefeld/PostgreSqlForUmbraco/wiki/How-you-can-add-your-own-package-to-fix-other-Packages)

### How package maintainers could support this PostgreSqlProvider?

I have summarised what a package maintain could do to support this PostgreSqlProvider on page 
[How package maintainers could support this PostgreSqlProvider](https://github.com/idseefeld/PostgreSqlForUmbraco/wiki/How-package-maintainers-could-support-this-PostgreSqlProvider)
