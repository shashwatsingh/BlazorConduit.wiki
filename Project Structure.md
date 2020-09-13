The application source code is divided into 4 core areas:

1. Pages
1. Components
1. Services
1. Store
    1. State
    1. Features
    1. Actions
    1. Effects
    1. Reducers

For your reference, here's the project structure as shown in Visual Studio:

![Project Structure](./images/proj_structure.png)

## Pages

Each page in the application has its own dedicated `.razor` file, is found in `Pages` folder. For example, when a user visits the home page, `Pages\Index.razor` is navigated.

### Navigation

The navigation is handled by the built `Microsoft.AspNetCore.Components.Routing.Router` [component](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.components.routing.router?view=aspnetcore-3.1). It [scans](https://github.com/dotnet/aspnetcore/blob/master/src/Components/Components/src/Routing/RouteTableFactory.cs#L31) for `Microsoft.AspNetCore.Components.IComponent` instances in the specified assemblies.

Each of these component instances, in turn, specify the URL they should be attached to using the `@page` directive.

For example, `Pages\Index.razor` has `@page "/"` which is why the router loads it on the home page.

## Components

Components are the primary building blocks. When we consider the `Index.razor` page, each numbered region below is a component with following names:

    1. NavMenu (in `Shared\NavMenu.razor`)
    2. NavLink (built-in)
    3. IndexPage (in `Pages\Index.razor`)
    4. ArticleList (in `Pages\Article\ArticleList.razor`)

![Index Page](./images/index_components.png)

Looking at the same page from the lense of component tree (or how Blazor will look at this page):

![Index Page - Components View](./images/index_component_tree.png)

## Services
...

## Store
...
