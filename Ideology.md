# Table of contents

- Basic usage
- Components
- Nested objects
- Primitive arrays
- Object arrays
- Listener and Form hooks
- Listener and Form components
- Workings under the hood

## Listeners

Because this library does not rerender the whole form when a field changes, there must be a way to get notified about state changes. This is where listeners come in. 

## Ideology

**typed-react-form** was created from the group up to work with typescript. There had to be a way to nest objects and arrays, but that wasn't trivial, there is no type-safe way to split field name props, this is how non-typed form management libraries do it. The solution is child forms.

### Visual representation

![visual representation](https://github.com/CodeStix/typed-react-form/raw/master/example/public/workings2.png)

