Rendering in Shallow is pretty straight-forward.

#### With an HTML template

The most basic way is with an HTML template:

```typescript
const rendering = await shallow.render(
  '<my-component label="foo" [my-flag]="true"></my-component>'
);
```

#### HTML template and bindings

You may pass in bindings like so:

```typescript
const rendering = await shallow.render(
  '<my-component [myLabel]="label" [myFlag]="flag" (myOutput)="output"></my-component>',
  {
    bind: {
      label: "Foo",
      flag: true,
      output: () => console.log("output fired")
    }
  }
);
```

#### No template or bindings

If you're not interested in using HTML templates, you may skip the template altogether:

```typescript
const rendering = await shallow.render();
```

This will render your component with no properties set. You may set your own and call `rendering.fixture.detectChanges()` as you would in any other TestBed test.

#### Only Bindings (simplest)

Finally, you may skip the template and bind _directly_ to your component (the least wordy method):
If you're not interested in using HTML templates, you may skip the template altogether:

```typescript
const rendering = await shallow.render({ myLabel: "Foo", myFlag: true });
```

Two rules must follow here:

- The properties you send in _must_ be marked with the `@Input` decorator.
- You don't need to pass in outputs, they are automatically mocked!

### Component Lifecycle (change detection)

On every render, your component will go through the normal component lifecycle (eg: `ngOnInit`, `ngOnChange`, etc.) via a call to `fixture.detectChanges()`. You may disable automatic change-detection on render via a render option.

```typescript
const { fixture } = await shallow.render({ detectChanges: false }); // Skip automatic change-detection
// Do some setup...
fixture.detectChanges(); // Call it manually
```

---

No matter which way you choose render, the result is a `Rendering` class instance ([_source_](https://github.com/getsaf/shallow-render/blob/master/lib/models/rendering.ts)).

### Rendering Class

| Property                                     | Description                                        | type or return type                            |
| -------------------------------------------- | -------------------------------------------------- | ---------------------------------------------- |
| `instance`                                   | Instance of the rendered `TestComponent`           |                                                |
| `element`                                    | The `DebugElement` of the rendered `TestComponent` |                                                |
| `TestBed`                                    | Easy access to `TestBed`                           |                                                |
| `fixture`                                    | The `TestBed` fixture from rendering the component |                                                |
| `bindings`                                   | The bindings object used in your render (if any)   |                                                |
| [`find(CSS/Directive/Component)`](#find)     | Finds elements by CSS or Directive/Component       | [`QueryMatch<DebugElement>`](QueryMatch-Class) |
| [`findComponent(Component)`](#findcomponent) | Finds and returns all matches for a Component      | [`QueryMatch<TComponent>`](QueryMatch-Class)   |
| [`findDirective(Directive)`](#finddirective) | Finds and returns all matches for a Directive      | [`QueryMatch<TDirective>`](QueryMatch-Class)   |
| [`inject(Token/Provider)`](#inject)          | Identical to `TestBed.inject`                      | `TProvider`                                    |
| [`get(Token/Provider)`](#get)                | Deprecated (use `inject` instead)                  | `TProvider`                                    |

### destructuring properties off of a rendering

Note that ALL of these methods and properties can be destructured from the rendering which allows for some syntactic flexibility when rendering.

For example:

```typescript
const rendering = await shallow.render();
const label = rendering.find("label");
```

#### `find`

```typescript
find(CSSSelector | Directive | Component) => QueryMatch<DebugElement>
```

Accepts a CSS selector, Component class or Directive class and returns all the resulting `DebugElements` wrapped in a [`QueryMatch`](#querymatch-objects) object.

```typescript
const { find } = await shallow.render(
  '<my-component name="foo"></my-component'
);
const result = find("my-component"); // Find all elements that match this css selector

// Expect a single result like so:
expect(result.length).toBe(1);
// or
expect(result).toHaveFound(1);
// For single results, you can use it like any flat DebugElement
expect(result.componentInstance.name).toBe("foo");
```

You may also pass in the Component class of the thing you are querying for:

```typescript
find(MyComponent); // Finds all instances of MyComponent
```

#### `findComponent`

```typescript
findComponent(Component) => QueryMatch<TComponent>
```

`findComponent` differs from `find` in that it will return the _instances_ of the component, not the `DebugElement` returned by `find`. The returned instance(s) are wrapped in a [`QueryMatch`](#querymatch-objects) object.

```typescript
const { findComponent } = await shallow.render(
  '<my-component name="foo"></my-component>'
);
const result = findComponent(MyComponent);

expect(result.name).is("foo");
```

#### `findDirective`

```typescript
findDirective(Directive) => QueryMatch<TDirective>
```

`findDirective` is similar to `findComponent` except it returns directive instances wrapped in a [`QueryMatch`](#querymatch-objects) object.

```typescript
const { findDirective } = await shallow.render('<div myDirective="foo"/>');
const result = findDirective(MyDirective);

expect(result.myDirective).is("foo");
```

#### `get`

> This function has been deprecated and will be removed in the next release. Please use [`inject`](#inject) instead

```typescript
get(ProvidedClass | InjectionToken) => QueryMatch<TProvider>
```

This is a type-safe version of `TestBed.get()`.

#### `inject`

```typescript
inject<T>(token: Type<T> | InjectionToken<T> | AbstractType<T>, notFoundValue: null, flags?: InjectFlags): T | null
```

This is a short-hand for Angular's [`TestBed.inject`](https://angular.io/api/core/testing/TestBed#inject)

```typescript
const { inject } = await shallow.render();
const service = get(MyService); // Returns an instance of MyService (or the mock if it's mocked) from the injector

expect(service.getFoo).toHaveBeenCalled();
```

You may also use `inject` to pull service instances and add more mocks/spys on them _AFTER_ rendering. (This is usually done _before_ rendering by using `shallow.mock()` but sometimes you need to alter mocks after the initial rendering. I recommend a type-safe mocking library like [ts-mocks](https://www.npmjs.com/package/ts-mocks) to do your mocking.

```typescript
const { inject, find } = await shallow
  .mock(MyService, { getFoo: () => "FIRST FOO" })
  .render();
const service = inject(MyService);
new Mock(service).extend({ getFoo: () => "SECOND FOO" }); // <-- Using ts-mocks here to re-mock a method
find("button").triggerEventHandler("click", {});
const responseLabel = find("label");

expect(responseLabel.nativeElement.innerText).toBe("SECOND FOO");
```
