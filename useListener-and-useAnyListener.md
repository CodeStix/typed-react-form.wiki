## Listener hooks

Because this library does not rerender the whole form when a field changes, there must be a way to get notified about state changes. This is where listeners come in. 

The [listener components](https://github.com/) are wrappers around these hooks

## `useListener` hook
The useListener hook listens for changes on a specific form's field. Behaves like useState. Because this hooks causes a rerender, you **shouldn't** use this hook in the same component as the form it is using (causes the whole form to rerender). You **should** always create a new component which contains the hook and use that.

**Use the [Listener component](https://github.com/) if you want to use these hooks without creating a new component each time.**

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
### Parameters

`useListener(form, name, onlyOnSetValues = false)`
- `form` **(required)**: the form which contains the field to listen to.
- `name` **(required)**: the name of the field to listen for. 
- `onlyOnSetValues` **(optional, false)**: true if you only want to rerender when all the form values got updated at once.

### Return value

Returns a object containing the following fields, which you can destruct:
```jsx
{
    value, // Current value of the listened field
    defaultValue, // Default value of the listened field
    setValue, // Function to update the value
    dirty, // True if the field is modified (if not default value anymore)
    error, // The error on this field
    state, // The state of the form (contains isSubmitting)
    form // The form this field belongs to
}

// Example usage
const { value, setValue } = useListener(form, "fieldname");
```

****

## `useAnyListener` hook
The useAnyListener hook listens for any change on a form. Behaves a lot like `useListener` but does not take a `name` parameter.

**The same usage rules as `useListener` are applied.**
**Use the [AnyListener component](https://github.com/) if you want to use these hooks without creating a new component each time.**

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

### Parameters

`useListener(form, name, onlyOnSetValues = false)`
- `form` **(required)**: the form to listen for.
- `onlyOnSetValues` **(optional, false)**: true if you only want to rerender when all the form values got updated at once.

### Return value

Returns the form that got passed as parameter, you can destructure it. 

```jsx
// Example usage
const { values, defaultValues } = useAnyListener(form);
// Same as form.values, form.defaultValues
```