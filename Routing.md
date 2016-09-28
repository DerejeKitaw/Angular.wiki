The Basics

<base href>
Most routing applications should add a <base> element to the index.html as the first child in the <head> tag 
    ****to tell the router how to compose navigation URLs.

If the app folder is the application root, set the href value exactly 
    `<base href="/">`

Router imports
   The Angular Router is an **optional service** that **presents a particular component view for a given URL**. 
   It is not part of the Angular core. 
   It is in its own library package, @angular/router. 
   **We import what we need** from it as we would from any other Angular package.
      `import { Routes, RouterModule } from '@angular/router';`

Configuration
The application will have one router. 
When the browser's URL changes, the router looks for a corresponding Route from which it can determine the component to display.

   **A router has no routes until we configure it. **

We bootstrap our application with an array of routes that we'll provide to our `RouterModule.forRoot` function.

In the following example, we configure our application with four route definitions.

   `import { ModuleWithProviders } from '@angular/core';
    import { Routes, RouterModule } from '@angular/router';

    const appRoutes: Routes = [
      { path: 'hero/:id', component: HeroDetailComponent },
      { path: 'crisis-center', component: CrisisCenterComponent },
      {
        path: 'heroes',
        component: HeroListComponent,
        data: {
            title: 'Heroes List'
              }
      },
      { path: '', component: HomeComponent },
      { path: '**', component: PageNotFoundComponent }
      ];

      export const appRoutingProviders: any[] = [

     ];

export const routing: ModuleWithProviders = RouterModule.forRoot(appRoutes);
`



