# Getting started

## Step 1: Install

```
npm install --save typed-react-form
yarn add typed-react-form
```

## Step 2: Basic form setup

Example of a simple type-checked form consisting of 2 fields, `firstName` and `lastName`. 

**When using `FormInput`, it is required to pass the form as a prop, this is needed for type-checking.**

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

It is important to know that you shouldn't use `useState` together with **typed-react-form** hooks and large forms, because a state change will rerender the whole form. This library is build upon the fact that only the things that change should rerender. This is what makes it very fast.

If you want custom state in a large form, you should take a look at [custom form state](https://github.com/CodeStix/typed-react-form/wiki/useForm#defaultstate-optional-issubmitting-false).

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