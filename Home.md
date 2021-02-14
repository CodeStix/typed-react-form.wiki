# Getting started

## Step 1: Install

```
npm install --save typed-react-form
yarn add typed-react-form
```

## Step 2: Basic form setup

Example of a simple type-safe form consisting of 2 fields, `firstName` and `lastName`. Logs resulting object to the console on submit.

**When using `FormInput` it is required to pass the form, this is needed for type-checking.**

```jsx
function BasicFormExample() {
    // Use the useForm hook to create a new form state mananger. First parameter are the default values.
    const form = useForm({ firstName: "", lastName: "" });
    return (
        <form
            onSubmit={(ev) => {
                // Prevent the form from reloading the page
                ev.preventDefault();
                // form.values contains the form values
                console.log("submit", form.values);
            }}
        >
            {/* Use FormInput to create a type-safe and stateful <input />, it is required to pass form */}
            <FormInput form={form} type="text" name="firstName" />
            <FormInput form={form} type="text" name="lastName" />

            {/* Triggers onSubmit when clicked */}
            <button>Submit</button>
        </form>
    );
}
```

## Step 3: It's your turn

Tweak the basic example to your desire!
Find your next step here:
- [Using FormInput, checkboxes, radio buttons](https://github.com/CodeStix/typed-react-form/wiki/FormInput)
- [Using FormTextArea](https://github.com/CodeStix/typed-react-form/wiki/FormTextArea)
- [Using FormSelect](https://github.com/CodeStix/typed-react-form/wiki/FormSelect)
- [Using FormError](https://github.com/CodeStix/typed-react-form/wiki/FormError)
- [Using validators](https://github.com/CodeStix/typed-react-form/wiki/Validators)
- [Using Object field](https://github.com/CodeStix/typed-react-form/wiki/ChildForm)
- [Using Array field]()
- [Toggling a object field using checkbox]()
- [Using with styled-components](https://github.com/CodeStix/typed-react-form/wiki/Problem-with-styled-components)
- [isSubmitting and custom state](https://github.com/CodeStix/typed-react-form/wiki/useForm#defaultstate-optional-issubmitting-false)
- [Creating custom inputs like FormInput]()
- [Creating live updating JSON component]()






