Creates a form based on another form's field. Use this with nested objects.

`useChildForm(parentForm, name)`

- `parentForm` **(required)**: The parent form that contains the field to create a child form for.
- `name` **(required)**: The name of the field in the parent form to create a child form for.

## Returns

A `ChildFormState` object.

## Usage

```jsx
interface Person {
    name: string;
    info: PersonInfo;
}

interface PersonInfo {
    email: string;
    age: number;
}

function PersonForm() {
    // Create the root form
    const form = useForm<Person>({ name: "John", info: { email: "john@example.com", age: 20 } }, { isSubmitting: false });
    return (
        <form
            onSubmit={(ev) => {
                ev.preventDefault();
                console.log("submit", form.values);
            }}
        >
            <FormInput form={form} type="text" name="name" />
            {/* Pass form */}
            <PersonInfoForm parent={form} />
            <button>Submit</button>
        </form>
    );
}

function PersonInfoForm(props: { parent: FormState<Person> }) {
    // Create a new child form from the info field
    const form = useChildForm(props.parent, "info");
    return (
        <>
            <FormInput form={form} type="text" name="email" />
            <FormInput form={form} type="number" name="age" />
        </>
    );
}
```
