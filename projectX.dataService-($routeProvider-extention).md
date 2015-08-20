The `projectX.dataService` service provides support for loading dataPackage files automatically by specifying a `datapackageUrl` property in a route definition (defined using ngRoute $routeProvider).  For example, the following configuration will load the data package at `components/examples/datapackage.json`

```
function configRoutes($routeProvider) {

  $routeProvider
  .when('/examples', {
    templateUrl: 'components/examples/index.html',
    controller: 'ExamplesCtrl',
    datapackageUrl: 'components/examples/datapackage.json'
  });

}

angular
  .module('examples', ['projectX.dataService'])
  .config(['$routeProvider', configRoutes]);
```

The dataPackage is processed using the `DataService` service (see [projectX.dataService.loadPackage](projectX.dataService.loadPackage) ) and passed as a dependency injected into the controller (using $routeProvider route resolve).