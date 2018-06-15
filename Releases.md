# 6.0.5 - 2018-06-15
Two new features here:
* Allows rendering without specifying the HTML template while also binding directly to the component properties. Thanks for the idea @ike18t!
* Automatically spy on `@Output` `EventEmitters`

Example:
```typescript
@Component({
  selector: 'my-component',
  template: '<span (click)="clickName.emit(name)">{{name}}</span>'
})
class MyComponent {
  @Input() name: string;
  @Output() clickName = new EventEmitter<string>();
}
```
```typescript
it('can bind directly to inputs', async () => {
  const {find} = await shallow.render({bind: {name: 'FOO'}});

  expect(find('label').nativeElement.textContent).toBe('FOO');
});

it('automatically spys on @Outputs', async () => {
  const {find, instance} = await shallow.render({bind: {name: 'BAR'}});
  find('label').click();

  expect(instance.clickName.emit).toHaveBeenCalledWith('BAR');
});
```