
[![Downloads](https://img.shields.io/nuget/dt/Our.Umbraco.PostgreSql.Umbraco.Forms?color=cc9900)](https://www.nuget.org/packages/Our.Umbraco.PostgreSql.Umbraco.Forms/)
[![NuGet](https://img.shields.io/nuget/vpre/Our.Umbraco.PostgreSql.Umbraco.Forms?color=0273B3)](https://www.nuget.org/packages/Our.Umbraco.PostgreSql.Umbraco.Forms)
[![GitHub license](https://img.shields.io/github/license/idseefeld/PostgreSqlForUmbraco?color=8AB803)](../LICENSE)



## Umbraco.Forms

The official Umbraco.Forms package does not use core features consistently e.g. raw sql statements do not use the `ISqlSyntaxProvider` methods to escape table, column or alias names.

Until the core team fixes these issues - if ever - you can install an additional package [Our.Umbraco.PostgreSql.Umbraco.Forms](https://www.nuget.org/packages/Our.Umbraco.PostgreSql.Umbraco.Forms/) to fix PostgreSQL issues within the **_Umbraco.Forms_** package.

### Known Limitations

Currently not all features are supported. These are:
- DataSources (may come when I have figured out how this was intended to work)
- Legacy Workflows e.g.: Post to Url, Save as Umbraco node, etc.
- Slack
- HealthCheck - database integrity checks (may come)

### Issues & Contributions

Before you report an issue here, please check that the same feature works with SQLite or Sql Server.

I'll be happy about any contribution!
😊