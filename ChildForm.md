Use the `ChildForm` component if you want to use type-safe object fields. This is a wrapper around `useChildForm`.

## Props 



## Usage

```jsx
function PersonForm() {
    const form = useForm({ name: "John", info: { email: "john@example.com", age: 20 } }, { isSubmitting: false });
    return (
        <form
            onSubmit={(ev) => {
                ev.preventDefault();
                console.log("submit", form.values);
            }}
        >
            {/* Input on root form */}
            <FormInput form={form} type="text" name="name" />
            <ChildForm
                parent={form}
                name="info"
                render={(form) => (
                    <>
                        {/* Inputs on child form, use the newly passed form */}
                        <FormInput form={form} type="text" name="email" />
                        <FormInput form={form} type="number" name="age" />
                    </>
                )}
            />
            <button>Submit</button>
        </form>
    );
}
```