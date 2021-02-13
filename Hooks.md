typed-react-form provides 2 types of hooks: listener hooks and form hooks. Listener cause rerenders and are used on forms, form hooks create forms and do not cause rerenders.

## Listener hooks

Because this library does not rerender the whole form when a field changes, there must be a way to get notified about state changes. This is where listeners come in.

#### `useListener`
The useListener hook listens for changes on a specific form's field. Behaves like useState. Because this hooks causes a rerender, you **shouldn't** use this hook in the same component as the form it is using (causes the whole form to rerender).

****




#### `useAnyListener`
The useAnyListener hook listens for any change on a form.
