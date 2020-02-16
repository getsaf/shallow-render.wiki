To help with test readability, `Shallow` comes pre-packaged with some custom matchers for Jasmine and Jest.

`toHaveFound(count: number)` - Expect a query to have found an exact number of items.

```typescript
expect(find("h1")).toHaveFound(3);
```

`toHaveFoundOne()` - Expect a query to have found exactly one items.

```typescript
expect(find("h1")).toHaveFoundOne();
```

`toHaveFoundMoreThan(count: number)` - Expect a query to have found more than x items.

```typescript
expect(find("h1")).toHaveFoundMoreThan(0); // 1 or more
```

`toHaveFoundLessThan(count: number)` - Expect a query to have found fewer than x items.

```typescript
expect(find("h1")).toHaveFoundLessThan(3); // 2 or fewer
```
