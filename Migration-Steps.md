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

# Step 2 - Isolate state services from services using visual components

We will start the migration from the services that communicate with the backend using HTTP or IPC (Electron). Services related with Routes or Modal view will be migrated in another step.

# Step 3 - Migrate the services

## Migrate the service

### Convert classes used in .services declaration into Angular injectables.

Before:

```javascript
    export class MyService {
        ...
    }
```

After:

```javascript
    @Injectable()
    export class MyService {
        ...
    }
```

### Move the service declaration from the AngularJS module to the Angular one and make it visible to AngularJS.

Before:

```javascript
    angular.module("myNg1Module")
        ...
        .service("serviceName", MyService)
        ...
```

After:

```javascript
    @NgModule({
        ...
        providers: [ 
            ...
            DataService,
            ...
        ]
        ...
    })
    export class MyServiceModule {
    }

    @NgModule({
        ...
        imports: [
            ...
            MyServiceModule
            ...
        ]
        ...
    })
    export class AppModule {
        ...
        ...
        public ngDoBootstrap() {
            // Downgrades
            angular.module(moduleJs)
                .factory("serviceName", downgradeInjectable(MyService));

            this.upgrade.bootstrap(document.body, [moduleJs], { strictDi: true };
        }
    }
```

## Enable Angular Testing

### Set the stack trace limit to infinite
```javascript
    Error.stackTraceLimit = Infinity;
```
### Add the needed test dependencies to to test bundle

    * core-js/es7/reflect
    * zone.js/dist/zone
    * zone.js/dist/long-stack-trace-zone
    * zone.js/dist/proxy
    * zone.js/dist/sync-test
    * zone.js/dist/jasmine-patch
    * zone.js/dist/async-test
    * zone.js/dist/fake-async-test

### Boot Angular test environment after the test are loaded

```javascript
    var testing = require('@angular/core/testing');
    var browser = require('@angular/platform-browser-dynamic/testing');

    testing.TestBed
        .initTestEnvironment(
            browser.BrowserDynamicTestingModule,
            browser.platformBrowserDynamicTesting());
```

## Migrate the test

### Adapt dependency injection

Before:
```javascript
        beforeEach(angular.mock.module("myServiceModule"));

        ...

        beforeEach(inject((
                ....
                serviceName: MyService,
                ...) => {
                }));
```

After:
```javascript
    beforeEach(() => {
        TestBed.configureTestingModule({
            imports: [
                 ...
                 MyServiceModule
                 ...
            ]
        });
    });

    beforeEach(inject(
        [
            ...
            MyService, 
            ...
        ], (
            ...
            myModule: MyService,
            ...) => {
        }
    ));
```

### Use the Angular testing tools to mock Http calls

* [Http calls mock](https://angular.io/api/common/http/testing/HttpTestingController)

### Inject the migrated service at the AngularJS components using it

Before:
```javascript
    beforeEach(angular.mock.module("myComponentsModule"));
```
After:
```javascript
    beforeEach(() => {
        TestBed.configureTestingModule({
            imports: [ MyServiceModule ]
        });
    });

    beforeEach(angular.mock.module("myComponentsModule", 
        ($provide: IProvideService) => {
            $provide.value("serviceName", TestBed.get(MyService));
        }));
```



