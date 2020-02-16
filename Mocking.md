When writing a spec, you generally want to isolate the component as much as possible and stub/mock out everything else. This lets you really hone in on just the component and reduce the noise of things the component depends on. Mocking in Angular can be tricky, you want to mock things in the most type-safe manner possible.

Shallow will automatically provide an empty mock for injected providers, components, directives and pipes. If the component calls a method on a provider, you'll need to provide a stub and return the data the component needs to pass the test. All stubs are type-safe and _must_ match the types on the service you're mocking.

\***_NOTE: Angular's `coreModule` and `browserModule` are never mocked by this process._**

Let's say you have a component that depends on a service, that service depends on 4 other services. You don't really care about all 5 services for the test, you are only concerned with the one that gives the component data.

Here's an example of a component that uses a web service to get some data.

```typescript
@Component(...)
class MyComponent {
  chanceOfRain: number
  constructor(rainService: RainService) {
     rainService.getChanceOfRainForToday()
       .then(chance => this.chanceOfRain = chance);
  }
}
```

When testing this component, you really don't care about _how_ the `RainService` does its job, (HTTP, WebSocket, LocalStorage, etc.) you only care about what it gives you back. In this instance it's just a number.

You can mock this service when testing `MyComponent` with a single line in a test

```typescript
it("displays the chance of rain", async () => {
  const { fixture, find } = await shallow
    .mock(RainService, { getChanceOfRain: () => Promise.resolve(94.2) })
    .render();
  await fixture.whenStable(); // Waits for all promises to resolve

  expect(find("label").nativeElement.textContent).toBe(
    "There is a 94.2% chance of rain today"
  );
});
```

If there are multiple services, mocks are chain-able so you they can be stacked:

```typescript
shallow
  .mock(FooService, {
    get: () => Promise.resolve("foo"),
    post: () => Promise.reject("Fail!")
  })
  .mock(BarService, { doBar: () => Promise.resolve(true) });
```

`InjectionToken`s work the same way. Stubs are double-checked against the token's interface to make sure you're using the correct types.

If all the specs need the same mock, you can do this in the `beforeEach` block so you only need to do it once. The individual specs may override the initial mocks if they need to.

```typescript
let shallow: Shallow<MyComponent>;
beforeEach(() => {
  shallow = new Shallow(MyComponent, MyModule)
    .mock(FooService, {getFoo: () => 'mocked foo get'})
    .mock(BarService, {getBar: () => 'mocked bar get'});
})

it('displays the foo response', async () => {
  const {find} = await shallow.render();

  expect(find('label').nativeComponent).innerText)
    .toContain('mocked foo get');
});

it('can override previously defined mocks', async () => {
  const {find} = await shallow
    // Re-mock the same service just for this one spec!!
    .mock(FooService, {getFoo: () => 'custom foo'})
    .render()

  expect(find('label').nativeComponent).innerText)
    .toContain('custom foo');
});
```

### Mocking component instance properties

When a component is written using the template-hash pattern, we sometimes need to mock methods on these components when we use them. For example:

in `MyComponent` we may render something like this:

```xml
<list-container #container>
  <list-item (click)="container.collapse()">Collapse the parent!</list-item>
</list-container>
```

Shallow will provide us a mock of `list-container` and `list-item`, but if we want to write a test that ensures we hooked up the `click` handler correctly, we'll have to call the `collapse` method on the `list-container` component so we'll need to mock that method out. Shallow will apply mock properties to component instances in the same manner as we mock services or other injectables.

```typescript
const { find } = await shallow
  .mock(ListContainerComponent, { collapse: () => undefnied })
  .render();
find("list-item").triggerEventHandler("click", {});
expect(findComponent(ListContainerComponent).collapse).toHaveBeenCalled();
```

### Skip mocking with `dontMock`

Have a service/injection token/component/directive/pipe, etc. that you don't want to be mocked? Use `dontMock` to bypass automatic mocking.

```typescript
shallow.dontMock(FooService, FooComponent);
```

Configures `Shallow` to use the _real_ `FooService` and `FooComponent` in the spec.

### Skip mocking globally with `neverMock`

Some components/directives/pipes you may want to always use the real thing. You may choose to "never mock" in the global test setup for all specs.

_in the global test setup_

```javascript
Shallow.neverMock(FooService, FooPipe);
```

Configures `Shallow` to always use the _real_ `FooService` and `FooPipe` in all specs.

### Provide a mock with `provideMock`

Sometimes, you may want to use a custom mock class or factory for your tests. This can be done in a few ways:

#### With a combination of `provide` and `dontMock`

This tells Shallow, to provide this mock service-class but don't run it though Shallow's auto-mocking.

```typescript
shallow
  .provide({ provide: MyService, useClass: MyMockService })
  .dontMock(MyService);
```

--OR--

#### With a single-line `provideMock`

```typescript
shallow.provideMock({ provide: MyService, useClass: MyMockService });
```

### Global mocks with `alwaysMock`

Sometimes you will have things that you're constantly re-mocking for a spec. You can setup global mocks for these things by using `alwaysMock` in the global test setup and shallow will always provide the mock in modules that use the provider you specified. Note that doing `alwaysMock` is _NOT_ a mock-once-for-all-specs solution. Use this feature sparingly, remember specs should generally be self-contained as far as mock data goes. Using `alwaysMock` is just as bad as using global variables. TL;DR; Use sparingly or not-at-all.

_in global test setup_

```javascript
Shallow.alwaysMock(FooService, {
  getFoo: () => "foo get",
  postFoo: () => "foo post"
});
```

### Global providers with `alwaysProvide`

There are some use cases when an Angular app provides something (usually a configuration) at the top-level of the application. These instances should follow the [`forRoot`](https://angular.io/guide/singleton-services) pattern. For these cases, you may want specs to have a similar environment setup where the 'root' providers are globally provided to all specs. This can be accomplished by using `Shallow.alwaysProvide`.

_in global test setup_

```javascript
Shallow.alwaysProvide(MyGlobalService);
```

Now, all specs will receive a _REAL_ `MyGlobalService` when requested for injection.

If you use the [`forRoot`](https://angular.io/guide/singleton-services) pattern, you may provide root providers like so:

```javascript
Shallow.alwaysProvide(MyCoreModule.forRoot().providers);
```

You may also provide a mocked version by chaining `alwaysProvide` with `alwaysMock`:

```javascript
Shallow.alwaysProvide(MyGlobalService).alwaysMock(MyGlobalService, {
  getSomeValue: () => "Globally mocked value"
});
```

Now, all specs will receive a _MOCKED_ `MyGlobalService` when requested for injection.

### Mocking Pipes with `mockPipe`

Angular pipes are a little special. They are used to transform data in your templates. By default, Shallow will mock all pipes to have no output. Your specs may want to provide mocks for these transforms to allow validation that a pipe received the correct input data.

```typescript
shallow.mockPipe(MyPipe, input => `MyPipe: ${input}`);
```

Configures `Shallow` to have the `MyPipe` always perform the following action on input data. This lets you inspect your templates and controls for your Pipe's side-effects.

### Replace a module with a test module

Angular has a pattern in which they provide full-module replacements specifically designed for testing (see: [HttpClientTestingModule](https://angular.io/api/common/http/testing/HttpClientTestingModule)). These testing modules can be used in `Shallow` tests by replacing the original module with the test module.

```typescript
shallow.replaceModule(HttpClientModule, HttpClientTestingModule);
```

This can also be done globally, you can use `alwaysReplaceModule` in your global test setup.

```typescript
Shallow.alwaysReplaceModule(HttpClientModule, HttpClientTestingModule);
```

## Static Function Mocks

```typescript
class MyClass {
  static reverse(thing: string) {
    return thing.split("").reverse();
  }
}
```

can be mocked with:

```typescript
shallow.mockStatic(MyClass, { reverse: () => "mock reverse" });
```

Regular objects can be mocked in this manner too:

```typescript
const FOO = {
  bar: () => "bar"
};
```

Can be mocked with:

```typescript
shallow.mockStatic(FOO, { bar: () => "mocked bar" });
```

Due to Jasmine spy limitations, **only methods are supported**. If you try to mock a non-method property, an error is thrown. When we begin supporting other test frameworks this limitation may go away (or only exist when using Jasmine).

```typescript
class MyClass {
  static foo = "FOO";
}
```

If you try to mock non-method property `MyClass.foo` will throw an error:

```typescript
shallow.mockStatic(MyClass, { foo: "MOCK FOO" }); // throws: InvalidStaticPropertyMockError
```
