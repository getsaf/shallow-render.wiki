# Frequently Asked Questions

The most complete list of issues/resolutions for popular frameworks will be in the [issues](https://github.com/getsaf/shallow-render/issues) list for the project, but this is a list of especially popular difficulties.

## Hammer JS
> See [this issue](https://github.com/getsaf/shallow-render/issues/86) for all the details.

HammerJS requires a `HAMMER_GESTURE_CONFIG` to be supplied by the DI system. If your app makes use of HammerJS, you probably want to make sure that Shallow never mocks this by skipping the mock in your global test setup:

```typescript
Shallow.neverMock(HAMMER_GESTURE_CONFIG);
```