Why you ask? In a nutshell, I wanted to make component isolation easy for Angular component tests. I thought it was too difficult with the out-of-the-box solution. Even the Angular docs don't solve for type-safety and component isolation without adding duplication.

Here's my thought process:

Say you have a component you want to test:
```typescript
@Component({
  selector: 'dashboard',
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
  selector: 'hello',
  template: `
    <h1>Hello {{person.name}}</h1>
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
  selector: 'last-login',
  template: `
    <div *ngIf="loaded">Your last login was {{lastLogin | date}}</div>
  `
})
class LastLoginComponent extends NgOnInit {
  @Input() person: Person;
  lastLogin: Date;
  constructor(private loginDetailsService: LoginDetailsService) {}
  async onInit() {
    this.lastLogin = await this.loginDetailsService.getLastLoginFor(this.person);
  }
}
```
The person-details component which also uses a service...
```typescript
@Component({
  selector: 'person-details',
  template: `
    <ul *ngIf="details">
      <li *ngFor="let detail of details">{{detail.name}}: {{detail.value}}</li>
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

Ok, now we want to write a unit test for the `DashboardComponent`. With TestBed alone, this becomes pretty difficult to do while maintaining type-safety and template-safety.

We *could* import the whole module per /u/thisisafullsentence's suggestion:
```typescript
describe('DashboardComponent', () => {
  let fixture: ComponentFixture<DashboardComponent>;
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [DashboardModule]
    }).compileComponents();

    fixture = TestBed.createComponent(DashboardComponent);
    fixture.detectChanges();
  });
  /* tests...*/
});
```

The problem here is that we're only intending to render the `DashboardComponent` but since we pulled in the actual module, it rendered the *real* `HelloComponent` and the *real* `PersonDetailsComponent` which depend on external services. When those child components `onInit` methods fire, they'll blow up on the network calls. I don't want any actual network calls to go out in my `DashboardComponent` test because my `DashboardComponent` doesn't directly depend on those services, they're implementation details of the child components (which would be covered in the child component's specs).

I *could* keep going with my TestBed setup here and mock those services out:
```typescript
    await TestBed.configureTestingModule({
      imports: [DashboardModule],
      provide: [
        {provide: PersonDetailsService, useValue: {getDetailsFor: () => Promise.resolve({address: '123 Foo St'})} // You lose type-safety in this mock
        {provide: LastLoginService, useValue: {getLastLoginFor: () => Promise.resolve(new Date())} // No type-safety here either
    }).compileComponents();
```

Now, my `DashboardComponent` spec has all these mock services in its spec for things that shouldn't be its concern just to satisfy the child component's dependencies. This tightly couples the `DashboardComponent`'s spec to the private implementation of its dependencies. Bad, right?

Imagine the TestBed setup for a component that renders a thing that renders another thing that renders the Dashboard component. The higher up the chain you go the more mocking boilerplate you have to provide for the dependencies all-the-way down. This also makes it very difficult to change the `PersonDetailsComponent`'s internals down the road. Ideally, if the contract for the `PersonDetailsService` needed a change in the future, you only need to change the `PersonDetailsComponent` to update your app but if you're writing tests like this, you'd be on the hook for changing ALL the specs for all the components that render the `PersonDetailsComponent` AND all specs for things that render parents of things that render the `PersonDetailsComponent` even though the only component that actually needed changing was the `PersonDetailsComponent`. In a large project, this could mean hundreds of specs change for a single component's change.

You can combat this by manually breaking down your test module and manually creating mock components with TestBed but even that has drawbacks because you're duplicating your child components' interfaces and you now have to keep them in sync and maintain a ton of those mock components.

Here's a small taste of that approach:

```typescript
describe('DashboardComponent', () => {
  let fixture: ComponentFixture<DashboardComponent>;
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [
        DashboardComponent,
        MockHelloComponent,
        MockPersonDetailsComponent,
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(DashboardComponent);
    fixture.detectChanges();
  });
  /* tests...*/
});

@Component({selector: 'hello', template: ''})
class MockHelloComponent {
  @Input() person: Person;
}

@Component({selector: 'person-details', template: 'person-details'})
class MockPersonDetailsComponent {
  @Input() person: Person;
}
```
Not bad, but if you have hundreds of components, you have hundreds of mock components that you gotta keep in sync. The compiler won't help you much here either, you can very easily mess up a mock component and make a test pass when it shouldn't.

Alternatively, with `shallow`, your test module setup and isolation is easy.

```typescript
let shallow: Shallow<DashboardComponent>;
beforeEach(() => {
  shallow = new Shallow(DashboardComponent, DashboardModule);
});
/* tests... */
```

All the child components/directives are automatically mocked with the appropriate in/outputs. Your `DashboardComponent` is completely isolated from the git-go. When you render, *ONLY* the `DashboardComponent` is rendered.

If we wanted to write a test for the `person-details` component, which uses a service`, it's pretty easy to mock the service.

```typescript
let shallow: Shallow<DashboardComponent>;
beforeEach(() => {
  shallow = new Shallow(PersonDetailsComponent, DashboardModule)
    .mock(PersonDetailsService, {getDetailsFor: () => Promise.resolve({address: '123 Foo St'})};
});
/* tests... */
```

Your mock is *fully type-safe* so if you try to return a mismatching type, the compiler complains.