## FormInput

A typed version of the default `input` element. It also provides props to set error and dirty styles/classNames.

The input transforms input values based on the `type` prop, is currently supports the following types:

```jsx
const form = useForm({
    name: "codestix",
    age: 19,
    birthDate: new Date(),
    birthDateTimestamp: new Date().getTime(),
    likePasta: false,
    gender: "male",
    favoriteDrinks: ["coffee"]
});

// String field
<FormInput form={form} type="text" name="name" />

// Number field
<FormInput form={form} type="number" name="age" />

// Date field
<FormInput form={form} type="date" name="birthDate" />

// Number field which represents timestamp
<FormInput form={form} type="date" name="birthDateTimestamp" dateAsNumber />

// Boolean field
<FormInput form={form} type="checkbox" name="likePasta" />

```

### Radio buttons

Radio buttons must be given a value, and can be used for fields of different types.

```jsx

// Enum field
<FormInput form={form} type="radio" name="gender" value="male" />
<FormInput form={form} type="radio" name="gender" value="female" />

// Boolean field
<FormInput form={form} type="radio" name="likePasta" value={true} />
<FormInput form={form} type="radio" name="likePasta" value={false} />
```

### Checkboxes

Checkboxes behave like a boolean field by default, but when given a value, it behaves as a primitive array field (like a select with multiple = true). They can also set values on check/uncheck, this is useful for toggling fields.

```jsx
// Boolean field
<FormInput form={form} type="checkbox" name="likePasta" />

// Primitive array field (primitive meaning non-object)
<FormInput form={form} type="checkbox" name="favoriteDrinks" value="coffee" />
<FormInput form={form} type="checkbox" name="favoriteDrinks" value="fanta" />
<FormInput form={form} type="checkbox" name="favoriteDrinks" value="beer" />

// Toggling other field, notice setNullOnUncheck and value=""
<FormInput form={form} type="checkbox" name="description" setNullOnUncheck value="" />
// Listens to changes on the description field, and hides the textarea when the value is null
<Listener form={form} name="description" render={({ value }) => value !== null && <FormTextArea form={form} name="description" />} />
```

#### Checkbox prop: `setNullOnUncheck/setUndefinedOnUncheck`

When using one of these props, the form will set null/undefined on the field when unchecked. This prop is only valid for checkboxes. (Can mimic the same behaviour with radio buttons using value prop).

Make sure you pass along a `value` too, this is the value that will be set when it gets checked again. Not doing so, will cause a console warning.

## Props

### `form` (required)
The form or child form that contains the field so bind to this input.

### `name` (required)
The name of the field in the form that will be bound to this input.

### `value` (only radio/checkbox)
- The value of the radio button when using multi-value fields.
- The value of the checkbox when using primitive arrays.
- The on-check value of the checkbox when using the `setNullOnUncheck/setUndefinedOnUncheck` prop.




