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

# Step 4 - Decouple modals from routes

The usage visual states states to open a modal dialog limits how a dialog is displayed on top of other unless it is a defined substate.
By using a service to allow registered components to be displayed as a push (display on top) and closed using a pop (close the last opened dialog) we can have more flexibility on modal dialog displayed.
This change make easier the migration to Angular because simplifies the Angular router module. Now we can migrate just the view routes as visual states and the modals can be migrated in another different step.

# Step 5 - Add extra user interface and localization

To make more realistic the migration we will add some extra user interface functionality

## Toolips

They will be based on the angular-ui-bootstrap tooltip directives:

```html
            <button type="button" class="btn btn-primary"
                uib-tooltip="{{ toolBarController.addDeviceTooltip }}" tooltip-placement="bottom"
                ng-click="toolBarController.addDevice()">Add New Device</button>
```

## Localization

It will be based on the angular angular-gettex module using .json files obtained from .po files using gulp-angular-gettext at the build task: 

```html
            <button type="button" class="btn btn-primary"
                uib-tooltip="{{ toolBarController.addDeviceTooltip | translate }}" tooltip-placement="bottom"
                ng-click="toolBarController.addDevice()" translate>STR_Add_New_Device</button>
```

# Step 6 - First working Angular component in AngularJS context

Now we will display a modal dialog using an Angular component downgraded to AngularJS.

## Step 6.1 Create a new Angular ComponentsModule at the separated Nq-Components folder

We will move the converted components to this module and we will delete them from the AngularJS Components one.
This module will be declared at the main Angular module.

```javascript
@NgModule({
    imports: [
        BrowserModule,
        UpgradeModule,
        ComponentsModule
    ]
})
export class AppModule {
    ...
}
```

## Step 6.2 Migrate the first component.

This first component won't have yet localization.
As far as we cannot use the AngularJS template cache by now we will put inline the template and the local styles:

```javascript
@Component({
    selector: "confirmation-dialog",
    styles: [ ".centered-header { display: flex;  width: 100%; justify-content: center; }" ],
    template: require("./confirmation-dialog.template.htm")
})
export class ConfirmationDialogComponent {
    ...
}
```

## Step 6.3 Make visible this component at AngularJS

Downgrade it using the Angular upgrade module:

```javascript
      angular.module(moduleJs)
        .factory("dataService", downgradeInjectable(DataService))
        .directive(
          getModal(EModals.Confimation),
          downgradeComponent({ component: ConfirmationDialogComponent }) as angular.IDirectiveFactory);
```

## Step 6.4 Adapt the angular-ui-bootstrap to use an Angular downgraded component.

When downgraded to AngularJS an Angular component keeps the attributes notation to tell if a param is input "[param]" or output "(param)".

So if our component was called from AngularJS before the migration as :

```html
    <confirmation-dialog 
        close="$close($value)"
        dismiss="$dismiss($value)"
        modal-instance="$uibModalInstance"
        resolve="$resolve"><confirmation-dialog>
```

After the migration we will call it as :

```html
    <confirmation-dialog 
        (close)="$close($value)"
        (dismiss)="$dismiss($value)"
        [modal-instance] ="$uibModalInstance"
        [resolve]="$resolve"><confirmation-dialog>
```
# Step 7 - Adding localization to the Angular component.

## The bad news...

Angular internationization support : https://angular.io/guide/i18n forces to have a build different for each localization, so change the language involves to reload the application with a diferent bundle.

## The good news...
ngx-translate : http://www.ngx-translate.com/ provides a similar functionality than angular-gettext so migrate the translation in a template would be like this:

### AngularJS

```html
    <button tooltip="{{ ctrl$.closeTooltip | translate }}" class="btn btn-primary" ng-click="ctrl$.onClose()" translate>STR_Yes</button>
```

### Angular

```html
    <button [tooltip]="{{ closeTooltip | translate }}" class="btn btn-primary" (click)="onClose()" [translate]>STR_Yes</button>
```

## Support for localized string format

ngx-translate allows to define a custom strings loader, the target format will be : { [key: string]: string; }
but the source target is up to the one you can get a parser (xlf, po, json  ...)

During the migration we will provide a custom loader to support json files obtained from po files using gettext.

# Step 8 - Adapt build to Angular components.

In Angular we will not preload the html templates at the template cache. Will will include them online by preprocessing the angular component ts files using the angular2-template-loader filter for webpack.
This filter will no work for the AngularJS template url's so we need to name the Angular component ts files as *.component.ng2.ts files in order to apply the template loader filter to these files only.

```javascript
            {
                test: /\.component.ng2.ts$/,
                use: [{
                    loader: 'ts-loader',
                    options: {
                        transpileOnly: true,
                        experimentalWatchApi: true
                    }
                }, 'angular2-template-loader']
            },
            {
                test: /\.ts$/,
                exclude:  /\.component.ng2.ts$/,
                use: [{
                    loader: 'ts-loader',
                    options: {
                        transpileOnly: true,
                        experimentalWatchApi: true
                    }
                }]
            }
```

The style css files for Angular components will be loaded as raw strings so we will need to name it as *.component.css in order to process them diferently from the global styles files.

```javascript
           {
                test: /\.css$/,
                exclude: /\.component.css$/,
                use: [
                    'style-loader',
                    'css-loader'
                ]
            },
            {
                test: /\.component.css$/,
                use: ['raw-loader']
            }
```

# Step 9 - Migrate components not depending on ui-lib.

Now we can migrate the components that do not use any AngularJS directive, in this prototype it means not using tooltips or modal manager.

## To take into account

    * Include CommonModule and FormsModule to make available the main Angular directives.
    * When using these migrated components as downgraded components from AngularJS use the Angular params notation:
        * [input-param]
        * (output-param)
        * [(two-way-param)]

## If using a downgraded component from the AngularJS ui router

Wrap it into a component that translates the params from the AngularJS notation to the Angular one.

### Route configuration before migration

```javascript
        const downgradedComponentState: IState = {
            component: "foo",
            name: "foo.route",
            resolve: {
                selectedId: [ "$transition$", ($transition$: ITransition) => $transition$.params().paramId]
            },
            url: "/fooUrl/{paramId}"
        };
```

### Route configuration after migration

```javascript
        const downgradedComponentState: IState = {
            component: "fooWrapper",
            name: "foo.route",
            resolve: {
                selectedId: [ "$transition$", ($transition$: ITransition) => $transition$.params().paramId]
            },
            url: "/fooUrl/{paramId}"
        };
```

### Wrapper definition

```javascript
    .component("fooWrapper", {
        bindings: {
            selectedId: "<"
        },
        template: `<foo [selected-id]="$ctrl.selectedId"></foo>`
    } as IComponentOptions)
```

# Step 10 - Migrate components depending on ui-lib.

* We follow the migration strategy of migrating the deepest dependencies first and not let any Angular component depend on an upgraded AngularJS component or service.

![Migration Graph](https://github.com/tonirturro/angularJS-to-angular/wiki/images/dom.png)

* In our example we have the myApp.components module depending on the ui-lib module but any component from the ComponentsModule cannot depend on any component, directive or service from ui-lib.
* The toolbar, the page-grid depend on the uib-tooltip tooltip directive while the main-page depend on the modalManager service from ui-lib. We will migrate the main-page later and now we will focus on toolbar and page-grid.
* To proceed to this migration we will need to have an Angular equivalent for the uib-tooltip directive for Angular, we will use [ngbTooltip from the ng-bootstarp library](https://ng-bootstrap.github.io/#/components/tooltip/examples). You can save a lot of work if you find the closest equivalent compatible with Angular for your needed component, directive of service to resolve your custom component, directive and services dependencies. If you can´t you have just to port these dependencies to Angular by yourself rather than upgrade and make them visible to any Angular code.
* We will host the equivalent ui-lib code at the new UserInterfaceLibModule and we will import it at the ComponentsModule before we port toolbar and page-grid to this module.
* While you are migrating the components you may have working an AngularJS and an Angular version of a component or directive relaying on global styles that may have visual conflicts. Keep in mind this if you observe any unspected change at the user interface when incorporation functionality at the Angular libraries and deleted the AngularJS one as soon at it is no longer needed.

# Step 11 - Use Ng-Ui-Lib from main component and remove UiLib

* At this step the only remaining AngularJS component should be the root component and the routes view.
* In this prototype we will migrate the modal management to Angular and we will use resulting downgraded service from the root component. We will base this code at the [ng-bootstrap modal](https://ng-bootstrap.github.io/#/components/modal/examples) service one.
* With the change the modals will need to be registered from the Angular components module, as far as the Angular modules do not have the run method we will proceed to registration from the module constructor.
* The new modal library has a little different way to define the contents of the modal so we will adapt the discriptioons accordingly.

From:
```javascript
const modals: IModalDefinition[] = [
    { name: EModals.Confimation, settings: { component: "confirmationDialog", size: "md", downgradedComponent: true }},
    { name: EModals.Settings, settings: { component: "settingsDialog", downgradedComponent: true }},
];
```

to

```javascript
const modals: IModalDefinition[] = [
    { name: EModals.Confimation, description: { content: ConfirmationDialogComponent, settings: { size: "lg"}}},
    { name: EModals.Settings, description: { content: SettingsDialogComponent, settings: { size: "sm"}}},
];
```

The only remains from the UiLib module will be the global styles that will be merged later.

# Step 12 - Manage routes from Angular version of ui-router

* As we are using [ui-router](https://ui-router.github.io/) we will peek the corresponding Angular2+ version.
* The new router must be configured at routes module

```javascript
    imports: [
        UIRouterModule.forRoot({
            states: STATES
        })
    ]
```

The routes will need a small refactoring and no component wrapper will be longer needed:

From:

```javascript
        const deviceEditState: IState = {
            component: "deviceEditWrapper",
            name: "device",
            resolve: {
                selectedDeviceId: [ "$transition$", ($transition$: ITransition) => $transition$.params().deviceId]
            },
            url: "/device/{deviceId}"
        };
        const pagesEditState: IState = {
            component: "pageGridWrapper",
            name: "pages",
            resolve: {
                selectedDeviceId: [ "$transition$", ($transition$: ITransition) => $transition$.params().deviceId]
            },
            url: "/pages/{deviceId}"
        };
```

to

```javascript
const deviceEditState: Ng2StateDeclaration = {
    component: DeviceEditComponent,
    name: "device",
    resolve: [{
        deps: [ Transition ],
        resolveFn: (transition: Transition) => transition.params().deviceId,
        token: "selectedDeviceId"
    }],
    url: "/device/:deviceId",
};

const pagesEditState: Ng2StateDeclaration = {
    component: PageGridComponent,
    name: "pages",
    resolve: [{
        deps: [ Transition ],
        resolveFn: (transition: Transition) => transition.params().deviceId,
        token: "selectedDeviceId"
    }],
    url: "/pages/:deviceId"
};
```
Finally as far as the view directive and the routes services will be defined in Angular we will isolate them from AngularJS by encapsulating and downgrading them:

```javascript
@Injectable()
export class StateWrapperService {
    constructor(private stateService: StateService) {}

    public go(stateName: string, stateParams?: any) {
        this.stateService.go(stateName, stateParams);
    }
}
```
```javascript
@Component({
    selector: "view-wrapper",
    template: `<ui-view></ui-view>`
})

export class ViewWrapperComponent {}
```
# Step 13 - Migrate main component.

* In this step we will move the main-page element to Angular so the AngularJS Component module will be empty.
* With the migration the ui-view directive can be used directly at the template and the Angular state service can be injected directly at the component. So the state service and ui-view wrapper won't be longer needed.
* No components or services will be downgraded to the AngularJS as far as there is no more AngularJS ui to be displayed.
* As far as the main-page is the root component this must be declared at the bootstrap at the main module.

```javascript
@NgModule({
    bootstrap: [ MainPageComponent ],
     ...
})
export class AppModule {
  ...
}
```

* As far as we hare hosting the ui routes and the visual states from the main-page component, the ui-router module needs to be imported (but not configured) from the module hosting the main-page:

```javascript
@NgModule({
    declarations: [
        ...
        MainPageComponent
    ],
    entryComponents: [
        ...
        MainPageComponent
    ],
    imports: [
        ...
        UIRouterModule.forChild(),
        ...
     ],
     ...
})
export class ComponentsModule {
  ...
}
```
# Step 14 - Remove AngularJS references.

* AngularJS is no longer needed so remove the AngularJS boot at the boot from the main module and remove the no longer needed references to the upgrade module.
* Delete the empty AngularJS nodules.
* Rename the Ng-XXXX modules, the Ng prefix won't be longer needed to distinguish between Angular and AngularJS.
* Integrate the missing styles from the former AngularJS UiLib to the current Angular one. In this particular case incorporate the resources from Bootstrap 3 not available at the Bootstrap 4 styles used for tooltips and modals.
* Remove from the unit test loader any reference to angular mocks.
* Remove from package.json any reference to AngularJS libraries and dependencies.

# Step 15 - Use the Angular CLI tool
[Pending]










