# Frequently Asked Questions

The most complete list of issues/resolutions for popular frameworks will be in the [issues](https://github.com/getsaf/shallow-render/issues) list for the project, but this is a list of especially popular difficulties.

## Routing
> See [this example test for the full usage](https://github.com/getsaf/shallow-render/blob/master/lib/examples/component-with-routing.spec.ts)

Angular supplies the [`RouterTestingModule`](https://angular.io/api/router/testing/RouterTestingModule) as a drop-in replacement for the actual `RouterModule`. To use this in your tests, you can simply "replace" the `RouterModule` with the `RouterTestingModule` in your global test setup:

```typescript
Shallow.alwaysReplaceModule(
  RouterModule,
  RouterTestingModule.withRoutes({ path: '**', component: class DummyComponent { } })
);
```

## Hammer JS
> See [this issue](https://github.com/getsaf/shallow-render/issues/86) for all the details.

HammerJS requires a `HAMMER_GESTURE_CONFIG` to be supplied by the DI system. If your app makes use of HammerJS, you probably want to make sure that Shallow never mocks this by skipping the mock in your global test setup:

```typescript
Shallow.neverMock(HAMMER_GESTURE_CONFIG);
```