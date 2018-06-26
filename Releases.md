# 6.0.6 - 2018-06-26

### Static Function Mocks!!

```typescript
class MyClass {
  static reverse(thing: string) {
    return thing.split('').reverse();
  }
}
```

can be mocked with:
```typescript
shallow.mockStatic(MyClass, {reverse: () => 'mock reverse'});
```

Regular objects can be mocked in this manner too:
```typescript
const FOO = {
  bar: () => 'bar'
};
```
Can be mocked with:
```typescript
shallow.mockStatic(FOO, {bar: () => 'mocked bar'});
```

Due to Jasmine spy limitations, **only methods are supported**. If you try to mock a non-method property, an error is thrown. When we begin supporting other test frameworks this limitation may go away (or only exist when using Jasmine).

```typescript
class MyClass {
  static foo = 'FOO'
}
```

If you try to mock non-method property `MyClass.foo` will throw an error:
```typescript
shallow.mockStatic(MyClass, {foo: 'MOCK FOO'}); // throws: InvalidStaticPropertyMockError
```

### Support ModuleWithProviders in Shallow constructor
Sometimes, you may want to test your component's module uses the `forRoot` pattern. Previously, you would have to manually `.provide()` any service dependencies when your module used the `forRoot` pattern but with this fix, you can use the `forRoot` output directly in the `Shallow` constructor:

#### Module
```typescript
@NgModule({
  declarations: [MyComponent]
})
class MyModule {
  static forRoot(): ModuleWithProviders {
    return {
      ngModule: MyModule,
      providers: [MyService],
  }
}
```
### Before
```typescript
shallow = new Shallow(MyComponent, MyModule)
  .provide(MyService);
```

### After
```typescript
shallow = new Shallow(MyComponent, MyModule.forRoot());
```

### fix: Make dontMock work provider arrays
There was a bug that would prevent `dontMock` and `neverMock` from skipping mocks for providers in a `forRoot` array unless you used the exact same array reference in your `dontMock` call.

For example:
```typescript
@NgModule()
class MyModule {
  static forRoot(): NgModuleWithProviders {
    return {
     ngModule: MyModule,
     providers: [FooService, BarService]
  }
}
```

Mocking the `forRoot` providers like this, would not work because each call to `forRoot` yields a new array reference.
```typescript
shallow.dontMock(MyModule.forRoot().providers);
```

This fixes that bug so it works now.

***

# 6.0.5 - 2018-06-15
Two new features here:
* Allows rendering without specifying the HTML template while also binding directly to the component properties. Thanks for the idea @ike18t!
* Automatically spy on `@Output` `EventEmitters`

Example:
```typescript
@Component({
  selector: 'my-component',
  template: '<span (click)="clickName.emit(name)">{{name}}</span>'
})
class MyComponent {
  @Input() name: string;
  @Output() clickName = new EventEmitter<string>();
}
```
```typescript
it('can bind directly to inputs', async () => {
  const {find} = await shallow.render({bind: {name: 'FOO'}});

  expect(find('label').nativeElement.textContent).toBe('FOO');
});

it('automatically spys on @Outputs', async () => {
  const {find, instance} = await shallow.render({bind: {name: 'BAR'}});
  find('label').click();

  expect(instance.clickName.emit).toHaveBeenCalledWith('BAR');
});
```