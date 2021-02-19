# Getting started

Welcome to the **typed-react-form** documentation!

## Step 1: Install

Begin by installing the package into your React project:

```
npm install --save typed-react-form
yarn add typed-react-form
```

## Step 2: Basic form setup

A form always starts with the `useForm` hook call, this function returns a form, which you must then give to all your inputs (this is required for type-checking). 

All of the form hook (`useForm`, `useChildForm` ...) must be called, unconditionally, at the start of your component, just like the normal React hooks.

```jsx
import { useForm } from "typed-react-form";

function MyForm() {
    const form = useForm();
}
```

Example of a simple type-checked form consisting of 2 fields, `firstName` and `lastName`. 

```jsx
import { useForm, FormInput } from "typed-react-form";

function BasicFormExample() {
    // Use the useForm hook to create a new form state mananger. First parameter contains the default values.
    const form = useForm({ firstName: "", lastName: "" });
    return (
        // Use normal form element
        <form
            onSubmit={(ev) => {
                // Prevent the form from reloading the page
                ev.preventDefault();
                // form.values contains the form values
                console.log("submit", form.values);
            }}
        >
            {/* Use FormInput to create a type-checked and stateful <input />, make sure you pass form as a prop */}
            {/* The name prop is type-checked! */}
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
- [Inputs](https://github.com/CodeStix/typed-react-form/wiki/FormInput)
    - [Using FormInput, checkboxes, radio buttons](https://github.com/CodeStix/typed-react-form/wiki/FormInput)
    - [Using FormTextArea](https://github.com/CodeStix/typed-react-form/wiki/FormTextArea)
    - [Using FormSelect](https://github.com/CodeStix/typed-react-form/wiki/FormSelect)
    - [Using FormError](https://github.com/CodeStix/typed-react-form/wiki/FormError)
    - [Toggling a field using checkbox](https://github.com/CodeStix/typed-react-form/wiki/Toggling-a-field)
    - [Example: creating custom inputs like FormInput, FormSelect ...](https://github.com/CodeStix/typed-react-form/wiki/Custom-inputs#example-custom-input)
- [Using Object fields](https://github.com/CodeStix/typed-react-form/wiki/Object-fields)
- [Using Array fields](https://github.com/CodeStix/typed-react-form/wiki/Array-fields) 
- [Using validators](https://github.com/CodeStix/typed-react-form/wiki/Validation)
    - [Using yup](https://github.com/CodeStix/typed-react-form/wiki/yup)
- [Example: creating a submit button that disables when unmodified/error](https://github.com/CodeStix/typed-react-form/wiki/Custom-inputs#example-form-json-component)
- [Example: creating a component which shows the current form values in JSON](https://github.com/CodeStix/typed-react-form/wiki/Custom-inputs#example-form-json-component)
- [Usage with styled-components](https://github.com/CodeStix/typed-react-form/wiki/Problem-with-styled-components)
- [isSubmitting and custom form state](https://github.com/CodeStix/typed-react-form/wiki/useForm#defaultstate-optional-issubmitting-false)


## Reference

- Classes
    - [FormState](https://github.com/CodeStix/typed-react-form/wiki/FormState)
    - [ChildFormState](https://github.com/CodeStix/typed-react-form/wiki/FormState#childformstate)
- Hooks
    - [useForm](https://github.com/CodeStix/typed-react-form/wiki/useForm)
    - [useChildForm](https://github.com/CodeStix/typed-react-form/wiki/useChildForm)
    - [useListener](https://github.com/CodeStix/typed-react-form/wiki/useListener)
    - [useAnyListener](https://github.com/CodeStix/typed-react-form/wiki/useAnyListener)
    - [useArrayForm](https://github.com/CodeStix/typed-react-form/wiki/useArrayForm)
- Components
    - [ChildForm](https://github.com/CodeStix/typed-react-form/wiki/ChildForm)
    - [Listener](https://github.com/CodeStix/typed-react-form/wiki/Listener)
    - [AnyListener](https://github.com/CodeStix/typed-react-form/wiki/AnyListener)
    - [ArrayForm](https://github.com/CodeStix/typed-react-form/wiki/ArrayForm)
- Form element components
    - [FormInput](https://github.com/CodeStix/typed-react-form/wiki/FormInput)
    - [FormSelect](https://github.com/CodeStix/typed-react-form/wiki/FormSelect)
    - [FormTextArea](https://github.com/CodeStix/typed-react-form/wiki/FormTextArea)
    - [FormError](https://github.com/CodeStix/typed-react-form/wiki/FormError)