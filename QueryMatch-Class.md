#### `QueryMatch` Class

Queries return a special `QueryMatch` object. When a query returns a single item, you may just use the result as a that item. However, if your query yielded multiple items, the result acts like an array and can be used in a `forEach`, `map`, etc just like any other array.

This lets us use the same object semantically in our tests.

### Single Result

If you expect a single item in your response just use it like a single item:

```xml
<foo class="bold">Bold Foo!</foo>
```

```typescript
const match = find("foo.bold");
expect(match.nativeElement.innerText).toBe("Bold Foo!");
```

### Multiple Results

If you expect multiple items, use `Array` methods on the matches:

```xml
<foo>One</foo>
<foo>Two</foo>
<foo>Three</foo>
```

```typescript
const matches = find("foo");
expect(matches.map(match => match.nativeElement.innerText)).toEqual([
  "One",
  "Two",
  "Three"
]);
```

#### Notes

If your query found multiple items, and you try to use the match as if it were a single item, **Shallow will throw an error** letting you know multiple items were found when you expected only one. This extra check makes your tests more reliable and more readable.
