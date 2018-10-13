## `Shallow` class
### Static Properties

Shallow has some global configuration options. These can be applied in your top-level test setup (the same place where TestBed is initialized).

| Property                                         | Description                             |
| ------------------------------------------------ | --------------------------------------- |
| alwaysMock(provider, stubs)                      | Mocks a provider for all tests          |
| neverMock(provider/component/directive/pipe)     | Prevents mocking a thing for all tests  |
| alwaysProvide(provider)                          | Provides an `Injectable`  for all tests |
| alwaysReplaceModule(ngModule, replacementModule) | Replaces a module in all tests          |
| alwaysImport(ngModule)                           | Imports a module in all tests           |

### Instance Properties
Setup mocks and other options for your test. Usually used in your `beforeEach` or directly in your test.

| Property                                   | Description                                                              | Returns                                           |
| ------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------- |
| render(template?, options?)                | Renders your `TestComponent`                                             | `Promise<Rendering<TestComponent>>` |
| mock(provider, stubs)                      | Sets up mock properties/functions for providers to your test component   | self (chainable)                                  |
| mockPipe(pipe, transformStub)              | Mocks a pipe transform to a custom function                              | self (chainable)                                   |
| dontMock(provider/component/pipe)          | Prevents a provider from being mocked (uses the real thing in your test) | self (chainable)                                   |
| provide(provider)                          | Provides an additional provider to your test module                      | self (chainable)                                   |
| replaceModule(ngModule, replacementModule) | Replaces an imported module with a replacement                           | self (chainable)                                   |
| import(ngModule)                           | Imports an additional module into your test module                           | self (chainable)                                   |
