# Navigation Builder

The navigation builder allows you to define your overall routes for your application. Although the navigation builder allows you to create hierarchical menus, it will always be flattened out when in order to define a set of routes that correspond to all screens in a given navigation.

![Template Builder](images/navigation-builder.png)

Let's first go over all of the components of the navigation builder. The navigation builder has the following properties:

- Name - this is the name of the navigation. If you plan on exporting an application using the navigation builder, then this is going to be the name of the .zip file downloaded
- Description - this is the description of the navigation
- Title - this is the title used in the `configureRouter` function to set the title of the application
- Shell - this allows you to pick a top level container. Typically, this is a screen that container a `router-view` custom element
- Routes - this hierarchy allows you to define routes as well as labels so that you can use this for you main menu as well as defining all of the routes in the `configureRouter` function

You have the following actions that you can perform on a navigation:

- Export - after you have all of your screens ready and a navigation with corresponding routes, you can export the application to your local file system. Please refer to the [ Application Export ](application-export) document for guidance on running your application locally
- New - this allows you to create a new navigation. The mnemonic to execute this button is `Ctrl|Cmd + Plus`
- Save - this allows you to save your current navigation. The mnemonic to execute this button is `Ctrl|Cmd + S`
- Load - this allows you to load an existing navigation
- Delete - this allow you to delete an existing navigation
- Add new route - this allows you to add a new route at the level where the button is clicked
- Delete route - this allows you to remove a route and all children at the level where the button is clicked

Let's now 

[ <- Previous ](entity-builder) | [ Home ](home) | [ Next -> ](application-export)
