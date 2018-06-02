### `Shallow` class:
This class is used to setup your test module. It's constructor accepts two arguments:
* `testComponent` - the component you wish to test
* `testModule`  - the Angular module that the `testComponent` belongs to

Behind the scenes, it breaks down the `testModule` into its' bare elements and mocks everything along the way. All your components, directives and pipes are run through [`ng-mocks`](https://github.com/ike18t/ng-mocks). All your providers are mocked with a simple object `{}`.
