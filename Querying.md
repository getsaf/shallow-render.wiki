#### `find`

```typescript
find(CSSSelector | Directive | Component) => QueryMatch<DebugElement>
```

Accepts a CSS selector, Component class or Directive class and returns all the resulting `DebugElements` wrapped in a [`QueryMatch`](#querymatch-objects) object.

```typescript
const {find} = await shallow.render('<my-component name="foo"></my-component');
const result = find('my-component'); // Find all elements that match this css selector

// Expect a single result like so:
expect(result.length).toBe(1);
// or
expect(result).toHaveFound(1);
// For single results, you can use it like any flat DebugElement
expect(result.componentInstance.name).toBe('foo');
```

You may also pass in the Component class of the thing you are querying for:
```typescript
find(MyComponent); // Finds all instances of MyComponent
```
-------------------------
#### `findComponent`

```typescript
findComponent(Component) => QueryMatch<TComponent>
```

`findComponent` differs from `find` in that it will return the *instances* of the component, not the `DebugElement` returned by `find`. The returned instance(s) are wrapped in a [`QueryMatch`](#querymatch-objects) object.

```typescript
const {findComponent} = await shallow.render('<my-component name="foo"></my-component>');
const result = findComponent(MyComponent);

expect(result.name).is('foo');
```
-------------------------
#### `findDirective`

```typescript
findDirective(Directive) => QueryMatch<TDirective>
```

`findDirective` is similar to `findComponent` except it returns directive instances wrapped in a [`QueryMatch`](#querymatch-objects) object.

```typescript
const {findDirective} = await shallow.render('<div myDirective="foo"/>');
const result = findDirective(MyDirective);

expect(result.myDirective).is('foo');
```
