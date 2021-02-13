Creates a form based on another form's field. Use this with nested objects. This hook does never cause a rerender.

`useChildForm(parentForm, name)`

- `parentForm` **(required)**: The parent form that contains the field to create a child form for.
- `name` **(required)**: The name of the field in the parent form to create a child form for.

## Returns

A `ChildFormState` object.

## Usage

**✔️ With seperate component**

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

**✔️ Without seperate component**

```jsx
function PersonForm() {
    // Create root form
    const form = useForm({ name: "John", info: { email: "john@example.com", age: 20 } }, { isSubmitting: false });
    // Create child form
    const personInfoForm = useChildForm(form, "info");
    return (
        <form
            onSubmit={(ev) => {
                ev.preventDefault();
                console.log("submit", form.values);
            }}
        >
            {/* Use root form */}
            <FormInput form={form} type="text" name="name" />
            {/* Use child form */}
            <FormInput form={personInfoForm} type="number" name="age" />
            <FormInput form={personInfoForm} type="text" name="email" />
            <button>Submit</button>
        </form>
    );
}
```

**✔️ You can keep nesting children in children in children ....**

```jsx
function PersonForm() {
    // Create root form
    const form = useForm(
        {
            name: "John",
            info: {
                email: "john@example.com",
                moreInfo: {
                    age: 20,
                    moreMoreInfo: {
                        birthDate: new Date()
                    }
                }
            }
        },
        { isSubmitting: false }
    );
    // Create child form
    const personInfoForm = useChildForm(form, "info");
    // Create child form on child form
    const personMoreInfoForm = useChildForm(personInfoForm, "moreInfo");
    // Create child form on child form
    const personMoreMoreInfoForm = useChildForm(personMoreInfoForm, "moreMoreInfo"); // This is all type-checked!!
    return (
        <form
            onSubmit={(ev) => {
                ev.preventDefault();
                console.log("submit", form.values);
            }}
        >
            <FormInput form={form} type="text" name="name" />
            <FormInput form={personInfoForm} type="text" name="email" />
            <FormInput form={personMoreInfoForm} type="number" name="age" />
            <FormInput form={personMoreMoreInfoForm} type="date" name="birthDate" />
            <button>Submit</button>
        </form>
    );
}
```
