Structural directive mocks are not rendered by default. You may configure this setting globally with:

## Rendering

### Enable ALL structural directives to be rendered globally

```typescript
Shallow.alwaysRenderStructuralDirectives();
```

### Enable _certain_ structural directives to be rendered globally

```typescript
Shallow.withStructuralDirective(FooDirective).withStructuralDirective(
  BarDirective
);
```

### Enable ALL structural directives except certain ones

```typescript
Shallow.alwaysRenderStructuralDirectives().withStructuralDirective(
  FooDirective,
  false
);
```

You may also address this per-test. There are two ways to handle structural directives in a test:

### During the shallow configuration (before the render)

You may instruct shallow to always render a particular directive with `withStructuralDirective`.

> This will render _ALL_ instances of the directive.

```typescript
it("can render structural directives", async () => {
  const { find } = await shallow.withStructuralDirective(FooDirective).render();

  expect(find(".myThing")).toHaveFoundOne();
});
```

### After the render (fine grained control)

Here, we render all of the `FooDirective` instances:

```typescript
it("can render structural directives", async () => {
  const { renderStructuralDirective, find } = await shallow.render();
  renderStructuralDirective(FooDirective);

  expect(find(".myThing")).toHaveFoundOne();
});
```

If you have multiple instances, and you wish to render just one of them, you may query for a specific one and render it directly:

```typescript
it("can render structural directives", async () => {
  const {
    findStructuralDirective,
    renderStructuralDirective,
    find
  } = await shallow.render();

  // Find one that has a particular input property assigned to 'first-foo'
  const firstFoo = findStructuralDirective(
    FooDirective,
    d => d.inputOnDirective === "first-foo"
  );
  renderStructuralDirective(firstFoo);

  // Or, just render the n-th one
  const fooDirecives = findStructuralDirective(FooDirective);
  renderStructuralDirective(fooDirectives[0]);

  expect(find(".myThing")).toHaveFoundOne();
});
```

## Querying

Structural directives that are not rendered will NOT be available in the DOM. You can still query for them using shallow-render:

```typescript
it("can find structural directives", async () => {
  const { findStructuralDirective } = await shallow.render();

  expect(findStructuralDirective(FooDirective)).toHaveFoundOne();
});
```

If you are dealing with multiple instances of the same directive, your search may yield multiple results. You can narrow them down with a predicate as the second argument to `findStructuralDirective`:

Say, your template looks like this:

```html
<div>
  <label *whenEven="age" class="age">
    Age is an even value {{age}}
  </label>
  <label *whenEven="streetNumber" class="street">
    Street number is an even value {{street}}
  </label>
</div>
```

Let's test only the age label

```typescript
it("can find structural directives", async () => {
  const {
    find,
    findStructuralDirective,
    renderStructuralDirective
  } = await shallow.render({ bind: { age: 37, streetNumber: 50 } });
  const ageDirective = findStructuralDirective(
    WhenEvenDirective,
    d => d.whenEven === 37
  );
  renderStructuralDirective(ageDirective);

  expect(find(".age")).toHaveFoundOne();
  expect(find(".street")).not.toHaveFoundOne();
});
```

> Note that this is a totally contrived example, in reality, the `WhenEvenDirective` is pure and we can likely just use the actual directive with `shallow.dontMock(WhenEvenDirective)`.
