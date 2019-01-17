# Step 0 - Starting point from an AngularJS application.

## Checklist before the migration

* The application is bundled using Webpack and this bundle is loaded from the deployed HTML main page.
* The application is coded in Typescript.
* All directives apply to attributes.
* All the custom HTML tags are defined as components and no directive restricted to element is defined.
* No controller or template is declared outside a component definition
    * Routes and modal views must be defined as components.
    * The main page uses no controller, just the application component.
* Boot the application after define the main module, do not use the ng-app tag at the main HTM page:
```javascript
    angular.element(document).ready(() => {
        angular.bootstrap(document.body, ['myApp']);
    });
```
* Unit tests and application are bundled together into a bundle before to be loaded by karma.

## Recommendations

Read this documentation before proceed :

[Upgrading from AngularJS to Angular](https://angular.io/guide/upgrade)

# Step 1 - Dual boot your application

You will need to load the Angular framework and the boot the Angular main module then you will boot the AngularJS module using the Upgrade library.

## Load angular before boot

Include the following modules at the begin of your webpack bundle.

1 - Add the Angular [polyfills](https://en.wikipedia.org/wiki/Polyfill_(programming))

    * core-js/es7/reflect
    * core-js/client/shim
    * zone.js/dist/zone

2 - Add the Angular libraries.

    * @angular/platform-browser
    * @angular/platform-browser-dynamic
    * @angular/core
    * @angular/common
    * @angular/http
    * @angular/router
    * @angular/forms

3 - Add the upgrade library.

    * @angular/upgrade/static

## Boot the Angular main module

```javascript
    setAngularLib(angular);
    platformBrowserDynamic().bootstrapModule(AppModule);
```

## Inside the ngDoBootstrap method of the main Angular module, boot AngularJS main module

```javascript
    public ngDoBootstrap() {
      this.upgrade.bootstrap(document.body, [moduleJs], { strictDi: true });
    }
```

