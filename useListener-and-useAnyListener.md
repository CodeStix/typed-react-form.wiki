**typed-react-form** provides 2 types of hooks: listener and form hooks. Listener hooks cause rerenders and are used on forms, form hooks create forms and do not cause rerenders.

## Listener hooks

Because this library does not rerender the whole form when a field changes, there must be a way to get notified about state changes. This is where listeners come in.

#### `useListener`
The useListener hook listens for changes on a specific form's field. Behaves like useState. Because this hooks causes a rerender, you **shouldn't** use this hook in the same component as the form it is using (causes the whole form to rerender). You **should** always create a new component which contains the hook and use that.

**Use the [Listener component](https://github.com/) if you want to use these hooks without creating a new component/rerendering the form each time.**

**✔️ Right usage**
```jsx
interface Bread {
    color: string;
    size: number;
}

// Always create a new component when using typed-react-form hooks
function BreadSizeVisualizer(props: { form: FormState<Bread> }) {
    // Listen for changes on the size field, behaves exactly like useState
    const { value } = useListener(props.form, "size");
    // State change only rerenders this component, not parent
    return <span>{value > 50 ? "long" : "short"}</span>;
}

function BreadForm() {
    const form = useForm<Bread>({ color: "brown", size: 58 }, { isSubmitting: false });
    return (
        <form>
            <FormInput form={form} type="text" name="color" />
            <FormInput form={form} type="number" name="size" />
            <BreadSizeVisualizer form={form} />
        </form>
    );
}
```

**❌ Wrong usage (causes form rerender)**
```jsx
function BreadForm() {
    const form = useForm<Bread>({ color: "brown", size: 58 }, { isSubmitting: false });
    // Causes whole form to rerender! Is not ok!
    const { value } = useListener(form, "size");
    return (
        <form>
            <FormInput form={form} type="text" name="color" />
            <FormInput form={form} type="number" name="size" />
            <span>{value > 50 ? "long" : "short"}</span>
        </form>
    );
}
```

**✔️ Right usage using `Listener` instead of `useListener`**
```jsx
function BreadForm() {
    const form = useForm<Bread>({ color: "brown", size: 58 }, { isSubmitting: false });
    return (
        <form>
            <FormInput form={form} type="text" name="color" />
            <FormInput form={form} type="number" name="size" />
            {/* Use the Listener component, which wraps the useListener hook in a component. Does NOT cause a form rerender! */}
            <Listener form={form} name="size" render={({ value }) => <span>{value > 50 ? "long" : "short"}</span>} />
        </form>
    );
}
```

****

#### `useAnyListener`
The useAnyListener hook listens for any change on a form. Behaves a lot like `useListener` but does not take a `name` parameter.

**The same usage rules as `useListener` are applied.**
**Use the [AnyListener component](https://github.com/) if you want to use these hooks without creating a new component/rerendering the form each time.**

**✔️ Right usage**
```jsx
// Create seperate component
function FormStringify<T>(props: { form: FormState<T> }) {
    const { values } = useAnyListener(props.form);
    // Rerenders each time a field on 'form' changes, does not rerender parent component.
    return <pre>{JSON.stringify(values, null, 2)}</pre>;
}

function BreadForm() {
    const form = useForm<Bread>({ color: "brown", size: 58 }, { isSubmitting: false });
    return (
        <form>
            <FormInput form={form} type="text" name="color" />
            <FormInput form={form} type="number" name="size" />
            <Listener form={form} name="size" render={({ value }) => <span>{value > 50 ? "long" : "short"}</span>} />
            <FormStringify form={form} />
        </form>
    );
}
```

**❌ Wrong usage (causes form rerender)**
```jsx
function BreadForm() {
    const form = useForm<Bread>({ color: "brown", size: 58 }, { isSubmitting: false });
    const { values } = useAnyListener(form); // Causes a rerender each time something changes, WRONG!!
    return (
        <form>
            <FormInput form={form} type="text" name="color" />
            <FormInput form={form} type="number" name="size" />
            <Listener form={form} name="size" render={({ value }) => <span>{value > 50 ? "long" : "short"}</span>} />
            <pre>{JSON.stringify(values, null, 2)}</pre>;
        </form>
    );
}
```

**✔️ Right usage using `AnyListener` instead of `useAnyListener`**
```jsx
function BreadForm() {
    const form = useForm<Bread>({ color: "brown", size: 58 }, { isSubmitting: false });
    return (
        <form>
            <FormInput form={form} type="text" name="color" />
            <FormInput form={form} type="number" name="size" />
            <Listener form={form} name="size" render={({ value }) => <span>{value > 50 ? "long" : "short"}</span>} />
            {/* Rerenders each time any value on the form changes, shows a live JSON representation of the form. Does not rerender whole form. */}
            <AnyListener form={form} render={({ values }) => <pre>{JSON.stringify(values, null, 2)}</pre>} />
        </form>
    );
}
```