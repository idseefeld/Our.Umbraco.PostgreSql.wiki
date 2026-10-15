This `PostgreSqlProvider` package defines an interface which you can use to fix sql statement before they are executed.
The `IPostgreSqlFixService` interface defines two methods. `GetParameterConverter` to convert parameters and `InterceptCommandExecuting` to intercept database commands e.g fix sql statements.

## Here are the steps you have to do:
1. Create an Umbraco Project and install the package you like to fix, the package "Our.Umbraco.PostgreSql" and in case the package uses Umbraco.License install "Our.Umbraco.PostgreSql.Umbraco.License".
1. Add a "Razor Class Library" project for you package fix with name [YOUR_PACKAGE_NAME]. (Please consider a contribution to this repo. If so please follow my naming convention: "Our.Umbraco.PostgreSql.[NAME_OF_PACKAGE_TO_FIX]" e.g. "Our.Umbraco.PostgreSql.Umbraco.License".
1. Add a project reference to "Umbraco" website project.
1. Add a reference to "Our.Umbraco.PostgreSql".
1. Add a class derived from `PostgreSqlFixServiceBase` and override `InterceptCommandExecuting` and eventually `GetParameterConverter`. Both methods have a `DbCommand` parameter which give you access to `CommandText`, `DbParameterCollection` and other properties. You can alter the sql in the `CommandText` e.g. by escaping table or column names.
1. Finally you need a a `Composer` class implementing the `IComposer` interface to register your fix class.
1. But how do you get the wrong sql statement? My way is to clone the [NPoco source code](https://github.com/schotime/NPoco), add project `src\NPoco` to the solution and add a project reference to "Umbraco" website project. This allows you to set breakpoints `catch` clauses in two files of the NPoco project: `AsyncDatabase.cs` and `Database.cs`

## Polishing
All fixing is executing on the server without any UI. So you may ask why not simply using a `Class Library`. Because "Razor Class Library" project makes quite easy to add an `umbraco-package.json` file in `wwwroot\App_Plugins\[YOUR_PACKAGE_NAME]`. The `umbraco-package.json` file contains only few details about the package like name and version. If it is available the backoffice show these details in the Package section under Installed pacakges.

## Packging 
Visual Studio makes it really easy to create Nuget packages by a simple Pack command in the context menu of a project. But when you want to provide your package on [Umbracos Marketplace](https://marketplace.umbraco.com/) you should add some more information about your package in a `readme.md` and a `umbraco-marketplace.json` file. For the details read Umbracos documentation.

