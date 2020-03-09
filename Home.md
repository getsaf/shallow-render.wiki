# Our Docs Are Moving!

See: https://getsaf.github.io/shallow-render

---


## Getting Started

First, install `shallow-render`:

`npm install -D shallow-render`

That's it, you're be ready to write a test!

---

### Your first test

Start by identifying the component you want to test, and the Angular module that component lives in.

For this example, we have `FooComponent` which lives in the `FooModule` like so:

> foo.component.ts

```typescript
@Component({
  selector: "foo",
  template: "<h1>{{label}}</h1>"
})
export class FooComponent {
  @Input() label = "FOO!!";
}
```

> foo.module.ts

```typescript
@NgModule({
  declarations: [FooComponent],
  exports: [FooComponent]
})
export class FooModule {}
```

We want to write tests to cover the functionality of the `FooComponent` to make sure it renders the right thing.

> foo.component.spec.ts

```typescript
import { Shallow } from "shallow-render";
import { FooComponent } from "./foo.component";
import { FooModule } from "./foo.module";

describe("FooComponent", () => {
  let shallow: Shallow<FooComponent>;

  beforeEach(() => {
    shallow = new Shallow(FooComponent, FooModule);
  });

  it("displays a default when no label is set", async () => {
    const { find } = await shallow.render(`<foo></foo>`);

    expect(find("h1").nativeElement.textContent).toBe("FOO!!");
  });

  it("displays provided label", async () => {
    const { find } = await shallow.render(`<foo label="My Label"></foo>`);

    expect(find("h1").nativeElement.textContent).toBe("My Label");
  });
});
```

Let's break this down starting with the `shallow` variable:

```typescript
let shallow: Shallow<FooComponent>;
```

This creates a [closure](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures) that allows all of our specs access the shallow renderer.

Next, our `beforeEach` fires before each test and sets up a fresh shallow renderer for every test. This means every script gets a clean renderer with fresh mocks.

```typescript
beforeEach(() => {
  shallow = new Shallow(FooComponent, FooModule);
});
```

Notice, we pass two items into the `Shallow` constructor, first, the component we wish to test, in this case the `FooComponent`. Next, we pass in the module that our test component lives in (the `NgModule` we `declare` our component to be a part of). We pass in the module because our Angular module should provide all the dependencies our component needs to render itself including providers, pipes, directives and other components that our component may need. `Shallow` will mock any child providers and components so they stay out of our way while testing the `FooComponent`.

Now let's look at one of the tests, take note of a few things:

```typescript
it("displays provided label", async () => {
  const { find } = await shallow.render(`<foo label="My Label"></foo>`);

  expect(find("h1").nativeElement.textContent).toBe("My Label");
});
```

We use [`async`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) functions.

```typescript
async () => {
```

When we render with `Shallow`, part of the process involves compiling templates with `TestBed`. This is an asynchronous process, so we use the `async` keyword to allow us to use the easier-to-read syntax when dealing with promises.

Then we render our component:

```typescript
const { find } = await shallow.render(`<foo label="My Label"></foo>`);
```

When we render with `Shallow`, we use the **exact same template HTML style** that we would use when we write Angular HTML. You can even [bind variables and events](https://github.com/getsaf/shallow-render/blob/master/lib/examples/component-with-bindings.spec.ts) if you want. Notice we're setting the `label` input to `My Label` in the test.

If the `const {find}` looks weird, it's another bit of ES6 syntactic sugar called [destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment). It's not necessary to destructure, but I like it so you can do it with `Shallow`.

Once we're done rendering, we make our assertion:

```typescript
expect(find("h1").nativeElement.textContent).toBe("My Label");
```

This is a pretty standard expectation, just make sure that our `FooComponent` accepted and rendered our label value properly.

That's it! There are lots of [examples](https://github.com/getsaf/shallow-render/blob/master/lib/examples) for all kinds of scenarios.

## Pro Tips

### Optional Templates

You aren't _required_ to use template HTML to render your components if you don't want to!

For example, the sample above:

```typescript
const { find } = await shallow.render(`<foo label="My Label"></foo>`);
```

could be simplified as:

```typescript
const { find } = await shallow.render({ bind: { label: "My Label" } });
```

In this case, `Shallow` will force the `bind` properties to match the names and types of the inputs for your component. If you want to use HTML templates, that's cool too. This is just a type-safe alternative.

### RecursivePartial mocks

Shallow allows you to provide partials of many arguments. For example:

```typescript
type Car = {
  year: number;
  vin: string;
  engine: {
    cylinders: number;
    displacement: number;
  };
};
```

When testing a component that accepts a `Car` type, you're not required to send in **all** the properties of a car all-the-way down. You can supply only what your component needs for your test.

```typescript
class CarComponent {
  @Input() car: Car;
}
// can be rendered with just the stuff you want to provide in your test
shallow.render({ bind: { car: { year: 2000, engine: { cylinders: 6 } } } });
```

This type is exported so you may also use it in other ways in your test:

```typescript
describe("CarComponent", () => {
  let testCar: RecursivePartial<Car>;
  beforeEach(() => {
    testCar = { year: 2000, engine: { cylinders: 6 } };
  });

  it("displays the year", async () => {
    const { find } = await shallow.render({ bind: { car: testCar } });

    expect(find("h1").nativeElement.textContent).toContain("2000");
  });
});
```
