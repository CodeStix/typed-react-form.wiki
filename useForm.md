Creates a new form state manager. This hook does never cause a rerender.

`useForm(defaultValues, defaultState, validator?, validateOnChange = true)`

- `defaultValues` **(required)**: The initial values of the form. When this parameter changes (ex: when using with useState), the form's default values are updated too.
- `defaultState` **(required)**: The default state of the form. Form state contains variables like isSubmitting, isLoading etc.
- `validator` **(optional)**: The validator of this form.
- `validateOnChange` **(optional, true)**: True if you want to validate each time a value changes, when false, you have to call `form.validate()` yourself.

## Returns

A `FormState` object.
