# Why not just use TestBed?

In a nutshell, I wanted to make component isolation easy for Angular component tests. I thought it was too difficult with the out-of-the-box solution. Even the Angular docs don't solve for type-safety and component isolation without adding duplication.

I want a few things from my unit tests that fall into two categories:

#### How trustworthy is the test

- It should fail when:
  - If a type changes and my component _directly_ misuses that type, I want my tests to fail for that component.
  - If my test uses a mock that does not match the contract of the service it is mocking.
  - If I mistype a component tag.
  - If I use a component that is not accessible from my module.
  - If I mistype an input/output on a child-component.

#### How brittle is the test

- It should _not_ fail when:
  - A child component adds a private dependency but the public contract does not change.
  - A child component's dependency changes but the public contract does not change.
  - A service/injectable's dependency changes but the public contract does not change.
  - A child component's internal DOM structure changes.

TestBed alone struggles with a lot of things on this list. I'll run through the standard options, all of which can be found in various places in the Angular docs.

## My Components

Say you have a component you want to test:

```typescript
@Component({
  selector: "dashboard",
  template: `
    <hello [person]="person"></hello>
    <person-details [person]="person"></person-details>
  `
})
class DashboardComponent {
  @Input() person: Person;
}
```

And my child components look like this:

```typescript
@Component({
  selector: "hello",
  template: `
    <h1>Hello {{ person.name }}</h1>
    <last-login [person]="person"></last-login>
  `
})
class HelloComponent {
  @Input() person: Person;
}
```

The last-login child component which uses a service...

```typescript
@Component({
  selector: "last-login",
  template: `
    <div *ngIf="loaded">Your last login was {{ lastLogin | date }}</div>
  `
})
class LastLoginComponent extends NgOnInit {
  @Input() person: Person;
  lastLogin: Date;
  constructor(private loginDetailsService: LoginDetailsService) {}
  async onInit() {
    this.lastLogin = await this.loginDetailsService.getLastLoginFor(
      this.person
    );
  }
}
```

The person-details component which also uses a service...

```typescript
@Component({
  selector: "person-details",
  template: `
    <ul *ngIf="details">
      <li *ngFor="let detail of details">
        {{ detail.name }}: {{ detail.value }}
      </li>
    </ul>
  `
})
class PersonDetailsComponent implements NgOnInit {
  @Input() person: Person;
  constructor(private personDetailsService: PersonDetailsService) {}
  async onInit() {
    this.details = await this.personDetailsService.getDetailsFor(this.person);
  }
}
```

## The testing options

Ok, now we want to write a unit test for the `DashboardComponent`. With TestBed alone, this becomes pretty difficult to do while maintaining type-safety and template-safety. Here are our options.

### Import the whole module

```typescript
describe("DashboardComponent", () => {
  let fixture: ComponentFixture<DashboardComponent>;
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [DashboardModule] // Take the whole thing
    }).compileComponents();

    fixture = TestBed.createComponent(DashboardComponent);
    fixture.detectChanges();
  });
  /* tests...*/
});
```

The problem here is that we're only intending to render the `DashboardComponent` but since we pulled in the actual module, it rendered the _real_ `HelloComponent` and the _real_ `PersonDetailsComponent` which depend on external services. When those child components `onInit` methods fire, they'll blow up on the network calls. I don't want any actual network calls to go out in my `DashboardComponent` test because my `DashboardComponent` doesn't directly depend on those services, they're implementation details of the child components (which would be covered in the child component's specs).

### Import the whole module and mock child/grandchild dependencies

I _could_ keep going with my TestBed setup here and mock those services out:

```typescript
describe('DashboardComponent', () => {
  let fixture: ComponentFixture<DashboardComponent>;
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [DashboardModule],
      provide: [
        // There is no type-safety with this mock.
        {provide: PersonDetailsService, useValue: {getDetailsFor: () => Promise.resolve({address: '123 Foo St'})}
        // No type-safety here either.
        {provide: LastLoginService, useValue: {getLastLoginFor: () => Promise.resolve(new Date())}
    }).compileComponents();

    fixture = TestBed.createComponent(DashboardComponent);
    fixture.detectChanges();
  });
  /* tests...*/
});
```

Now, my `DashboardComponent` spec has all these mock services in its spec just to satisfy the child component's dependencies. This tightly couples the `DashboardComponent`'s spec to the private implementation of its dependencies. Bad, right? Our spec doesn't even appear to use these services and if I look in the `DashboardComponent` it's difficult to understand why they were even added to this spec in the first place.

Imagine the TestBed setup for a component that renders a thing that renders another thing that renders the Dashboard component. The higher up the chain you go the more mocking boilerplate you have to provide for the dependencies all-the-way down. This also makes it very difficult to change the `PersonDetailsComponent`'s internals down the road. Ideally, if the contract for the `PersonDetailsService` needed a change in the future, you only need to change the `PersonDetailsComponent` to update your app but if you're writing tests like this, you'd be on the hook for changing ALL the specs for all the components that render the `PersonDetailsComponent` AND all specs for things that render parents of things that render the `PersonDetailsComponent` even though the only component that actually needed changing was the `PersonDetailsComponent`. In a large project, this could mean hundreds of specs change for a single component's change.

### Manual Component Mocks

You can combat the dependency-hell by manually breaking down your test module and manually creating mock components with TestBed but even that has drawbacks because you're duplicating your child components' interfaces and you now have to keep them in sync and maintain a ton of those mock components.

Here's a small taste of that approach:

```typescript
@Component({ selector: "hello", template: "" })
class MockHelloComponent {
  @Input() person: Person;
}

@Component({ selector: "person-details", template: "person-details" })
class MockPersonDetailsComponent {
  @Input() person: Person;
}

describe("DashboardComponent", () => {
  let fixture: ComponentFixture<DashboardComponent>;
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [
        DashboardComponent,
        MockHelloComponent,
        MockPersonDetailsComponent
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(DashboardComponent);
    fixture.detectChanges();
  });
  /* tests...*/
});
```

Not bad, but if you have hundreds of components, you have hundreds of mock components that you gotta keep in sync. The compiler won't help you much here either, you can very easily mess up a mock component and make a test pass when it shouldn't.

### What about `NO_ERRORS_SCHEMA` or `CUSTOM_ELEMENTS_SCHEMA`?

See the [`NO_ERRORS_SCHEMA` docs](https://angular.io/api/core/NO_ERRORS_SCHEMA) or the [`CUSTOM_ELEMENTS_SCHEMA` docs](https://angular.io/api/core/CUSTOM_ELEMENTS_SCHEMA) and you'll see that adding these to your tests explicitly _allows errors_. I'm not sure why Angular created this hack. It'll definitely make your tests pass but they pass because errors are not reported, not cool.

```typescript
describe("DashboardComponent", () => {
  let fixture: ComponentFixture<DashboardComponent>;
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [DashboardComponent],
      schemas: [NO_ERRORS_SCHEMA]
    }).compileComponents();

    fixture = TestBed.createComponent(DashboardComponent);
    fixture.detectChanges();
  });
  /* tests...*/
});
```

Unfortunately, this allows your component to be riddled with template errors while your unit tests still pass.

### The Shallow rendering alternative

Alternatively, with `shallow-render`, your test module setup and isolation is easy.

```typescript
let shallow: Shallow<DashboardComponent>;
beforeEach(() => {
  shallow = new Shallow(DashboardComponent, DashboardModule);
});
/* tests... */
```

All the child components/directives are automatically mocked with the appropriate in/outputs. Your `DashboardComponent` is completely isolated from the git-go. When you render, _ONLY_ the `DashboardComponent` is rendered but your template is _still checked for errors_ and any child components you use in your component are verified to exist in your module. This means if you forgot to import something in your component's module, your test fails so not only is your component tested, your module is verified!

### Add in type-safe mocks

If we wanted to write a test for the `PersonDetailsComponent`, which uses a service directly, it's pretty easy to mock the service.

```typescript
let shallow: Shallow<DashboardComponent>;
beforeEach(() => {
  shallow = new Shallow(PersonDetailsComponent, DashboardModule)
    // the mock below is type-checked so the result of getDetailsFor must match the signature of the PersonDetailsService
    .mock(PersonDetailsService, {
      getDetailsFor: () => Promise.resolve({ address: "123 Foo St" })
    });
});
/* tests... */
```

Your mock is _fully type-safe_ so if you try to return a mismatching type, the compiler complains.
