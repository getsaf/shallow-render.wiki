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

## Entry Components

When rendering "normal" components, Angular looks for "selectors" in the template and searches in the module-tree for a component that matches the selector. In testing, we have total control over the module so we can swap out dummy components to match up with selectors and our tests are happy.

EntryComponents bypass this and are referenced directly by their class object instead of being plucked out of the module by their selectors. This can make components that render EntryComponents hard to test. 

Here's what I mean:
```typescript
@Injectable()
class ComponentService {
   getDynamicComponent() {
     return Math.random() === 1
       ? FooComponent
       : BarComponent;
   }
}
```

```typescript
@Component({
  selector: 'foo',
  template: '<ng-container *ngComponentOutlet="componentService.getDynamicComponent()" />'
})
class MyComponent {
  constructor(public componentService: ComponentService) {}
}
```

If we want to test `MyComponent`, we have two options:
1. Use the *real* `ComponentService` and render the *real* `FooComponent` or `BarComponent`. This is typically undesirable because Foo or Bar components could be complex which would require the tests for `MyComponent` to provide setup/mocks/etc to satisfy Foo and Bar components requirements.
2. Mock the `ComponentService` and provide *dummy* entry components. 😎 


Here's an example of option 2:
```typescript
describe('option 2', () => {
  let shallow: Shallow<MyComponent>;
  @Component({selector: 'dummy', template: '<i></i>'})
  class DummyComponent {}

  beforeEach(() => {
    shallow = new Shallow(MyComponent, MyModule)
      .declare(DummyComponent)
      // We cannot mock the DummyComponent because the getDynamicComponent method below
      // will return the *REAL* component so the *actual* DummyComponent must exist in our test setup!
      .dontMock(DummyComponent)
      .mock(ComponentService, {getDynamicComponent: () => DummyComponent});
  });

  it('renders the component from the ComponentSevice', async () => {
    const {find} = await shallow.render();

    expect(find(DummyComponent)).toHaveFoundOne();
  });
});
```

This means that if we want to test an EntryComponent that is provided by an external service, we will be required to mock the service that provides the component **and** we will have to declare a suitable dummy component to render.

## Bindings on EntryComponents

EntryComponents are not rendered with an HTML Template string like a normal component. Therefore, you cannot have `@Input` properties on an EntryComponent and bind to them with shallow-render. If you need to manipulate properties on an EntryComponent in your test, you may access the `instance` directly or better-yet, refactor your component to have the values you need passed in with injection to avoid direct interaction with the `instance`.

```typescript
it('does something funky if funk is set to true', async () => {
  const {instance, fixture, find} = await shallow.render();
  instance.funk = true;
  fixture.detectChanges();

  expect(find('.funkiness')).toHaveFound(1);
});
```

```typescript
it('does something funky if the FunkService is funky', async () => {
  const {instance, fixture, find} = await shallow
    .mock(FunkService, {isFunky: true})
    .render();

  expect(find('.funkiness')).toHaveFound(1);
});
```
