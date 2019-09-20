#### `find`

```typescript
find(CSSSelector | Type<Directive> | Type<Component>) => QueryMatch<DebugElement>
```

Accepts a CSS selector, Component class or Directive class and returns all the resulting `DebugElements` wrapped in a [`QueryMatch`](QueryMatch-Class) object.

#### Example
```typescript
@Component({
  selector: 'my-component',
  template: `
    <h1 *ngIf="big" class="large">{{label}}</h1>
    <label *ngIf="!big">{{label}}</label>
  `
})
class MyComponent {
  @Input() label: string;
  @Input() big = false;
}
```

```typescript
it('renders an H1 when big is true', async () => {
  const {find} = await shallow.render('<my-component label="foo" [big]="true"></my-component');
  const result = find('h1.large'); // result is a single H1 DebugElement

  expect(result.componentInstance.label).toBe('foo');
  expect(find('label')).toHaveFound(0);
});
```

You may also pass in the Component class of the thing you are querying for:
```typescript
find(MyComponent); // Returns DebugElements for all occurrences of MyComponent
```

-------------------------

#### `findComponent`

```typescript
findComponent(Type<Component>) => QueryMatch<TComponent>
```

`findComponent` differs from `find` in that it will return the *instances* of the component, not the `DebugElement` returned by `find`. The returned instance(s) are wrapped in a [`QueryMatch`](QueryMatch-Class) object.

```typescript
class Person {
  constructor(public name: string) {}
}

@Component({
  selector: 'person',
  template: '<li>{{person.name}}</li>'
})
class PersonComponent {
  @Input() person: Person;
}

@Component({
  selector: 'people',
  template: `
    <person *ngFor="let p of people" [person]="p"></person>
  `
})
class PeopleComponent {
  @Input() people: Person[];
}
```

```typescript
it('renders one item per person', async () => {
  const {findComponent} = await shallow.render(
    '<people [people]="testPeople"></people>',
    {bind: {testPeople: [new Person('Foo'), new Person('Bar')}}
  );
  const results = findComponent(PersonComponent); // results is an array of PersonComponent

  expect(results).toHaveFound(2);
  expect(results.map(p => p.name)).toEqual('Foo', 'Bar');
});
```

-------------------------

#### `findDirective`

```typescript
findDirective(Type<Directive>) => QueryMatch<TDirective>
```

`findDirective` is similar to `findComponent` except it returns directive instances wrapped in a [`QueryMatch`](QueryMatch-Class) object.

##### Example
```typescript
@Directive({selector: 'size'})
class SizeDirective {
  @Input() size: 'sm' | 'md' | 'lg';
  ...
}

@Component({
  selector: 'my-component',
  template: '<div size="lg"/>'
})
class MyComponent {}
```

```typescript
it('is large', async () => {
  const {findDirective} = await shallow.render();
  const result = findDirective(SizeDirective); // result is an instance of SizeDirective

  expect(result.size).is('lg');
})
```

-------------------------

#### `findStructuralDirective`

See [Structural Directives](Structural-Directives#querying)