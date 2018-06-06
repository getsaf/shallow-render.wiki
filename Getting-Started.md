First, install `shallow-render`:
`npm install -D shallow-render`

That's it, you should be ready to write a test!

Start by identifying the component you want to test, and the Angular module that component lives in.

For this example, let's say we have `FooComponent` it lives in the `FooModule` like so:

foo.component.ts
```typescript
@Component({
  selector: 'foo',
  template: '<h1>{labelText}</h1>'
})
export class FooComponent {
  @Input() label = 'FOO!!';
}
```

foo.module.ts
```typescript
@NgModule({
  declarations: [FooComponent],
  exports: [FooComponent]
})
export class FooModule {}
```

We want to write tests to cover the functionality of the `FooComponent` to make sure it uses the `FooService` correctly and renders the right thing.

foo.component.spec.ts
```typescript
import { Shallow } from 'shallow-render';
import { FooComponent } from './foo.component';
import { FooModule } from './foo.module';

describe('FooComponent', () => {
  let shallow: Shallow<FooComponent>;

  beforeEach(() => {
     shallow = new Shallow(FooComponent, FooModule);
  });

  it('displays a default when no label is set', async () => {
    const {find} = await shallow.render(`<foo></foo>`);

    expect(find('h1').nativeElement.textContent).toBe('FOO!!');
  })

  it('displays provided label', async () => {
    const {find} = await shallow.render(`<foo label="My Label"></foo>`);

    expect(find('h1').nativeElement.textContent).toBe('My Label');
  })
});
```

Let's break this down starting with the `shallow` variable:
```typescript
  let shallow: Shallow<FooComponent>;
```

This creates a [closure](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures) that allows all of our specs access the shallow renderer.

Next, our `beforeEach` fires before each test and sets up our renderer:
```typescript
```

TODO: Continue writing this page