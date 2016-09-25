[angular-modularity](https://angular.io/docs/ts/latest/guide/ngmodule.html#!#angular-modularity)
https://angular.io/docs/ts/latest/guide/ngmodule.html#!#angular-modularity
Modules are a great way to: 
   1. organize the application.
   2. extend it with capabilities from external libraries.
   3. add services to the application. 
      * Such services might be internally-developed such as the application logger. 
      * They can come from outside sources such as the Angular router and Http client.
   4. loaded when the application starts.
      * They can also be lazy loaded asynchronously by the router.

Many Angular libraries are modules (e.g, FormsModule, HttpModule, RouterModule). Many third party libraries are available as Angular modules (e.g., Material Design, Ionic, AngularFire2).

Angular modules consolidate components, directives and pipes into cohesive blocks of functionality, each focused on a feature area, application business domain, workflow, or common collection of utilities.

An Angular module is a class decorated with @NgModule metadata. 

The metadata: declare which 
    components, 
    directives and 
    pipes belong to the module.
make some of those classes public so that other component templates can use them.
import other modules with the components, directives and pipes needed by the components in this module.
provide services at the application level that any application component can use.

* Every Angular app has at least one module class, the root module. We bootstrap **that** module to launch the application.

The root module is all we need in a simple application with a few components. As the app grows, we refactor the root module into feature modules that represent collections of related functionality. We then import these modules into the root module.

We'll see how later in the page. Let's start with the root module.