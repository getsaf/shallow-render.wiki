### Global Configuration

In your karma test init, you may setup mocks, providers, etc. globally. These settings will automatically apply to _all_ shallow-render tests. Any mocks you provide directly in your spec will override the global mocks so you still have total control over your mocks.

```typescript
Shallow.alwaysMock(WeatherService, {
  willItRain: async () => true
}).alwaysReplaceModule(HttpClientModule, HttpClientTestingModule);
```

### Per-spec Configuration

Most of the time, you will configure shallow specs via your `beforeEach` block. These settings will only apply to the tests in your `describe` block. Any mocks you provide directly in your spec will override the mocks from your `beforeEach` setup so you still have total control.

## `Shallow` class

### Static Properties

Shallow has some global configuration options. These can be applied in your top-level test setup (the same place where TestBed is initialized).

| Property                                         | Description                            |
| ------------------------------------------------ | -------------------------------------- |
| alwaysMock(provider, stubs)                      | Mocks a provider for all tests         |
| neverMock(provider/component/directive/pipe)     | Prevents mocking a thing for all tests |
| alwaysProvide(provider)                          | Provides an `Injectable` for all tests |
| alwaysReplaceModule(ngModule, replacementModule) | Replaces a module in all tests         |
| alwaysImport(ngModule)                           | Imports a module in all tests          |

### Instance Properties

Setup mocks and other options for your test. Usually used in your `beforeEach` or directly in your test.

| Property                                   | Description                                                              | Returns                             |
| ------------------------------------------ | ------------------------------------------------------------------------ | ----------------------------------- |
| render(template?, options?)                | Renders your `TestComponent`                                             | `Promise<Rendering<TestComponent>>` |
| mock(provider, stubs)                      | Sets up mock properties/functions for providers to your test component   | self (chainable)                    |
| mockPipe(pipe, transformStub)              | Mocks a pipe transform to a custom function                              | self (chainable)                    |
| dontMock(...provider/component/pipe)       | Prevents a provider from being mocked (uses the real thing in your test) | self (chainable)                    |
| provide(...providers)                      | Adds a provider to your test module (this provider is not mocked)        | self (chainable)                    |
| provideMock(...providers)                  | Adds an empty mock for a provider to your test module                    | self (chainable)                    |
| replaceModule(ngModule, replacementModule) | Replaces an imported module with a replacement                           | self (chainable)                    |
| import(...ngModules)                       | Imports an additional module into your test module                       | self (chainable)                    |
| declare(...components)                     | Adds components to the test module's declarations and entryComponents    | self (chainable)                    |
