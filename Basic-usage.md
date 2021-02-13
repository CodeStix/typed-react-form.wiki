# Basic usage

`typed-react-form` created the following form elements for you:
- Input: `<FormInput />`
- Select: `<FormSelect />`
- Textarea: `<FormTextArea />`
- Error message: `<FormError />`

## FormInput

A typed version of the default `input` element. It also provides props to set error and dirty styles/classNames.

The input transforms input values based on the `type` prop, is currently supports the following types:

```jsx
const form = useForm({
    name: "codestix",
    age: 20,
    birthDate: new Date(),
    birthDateTimestamp: new Date().getTime(),
    likePasta: true,
    gender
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

```tsx

// Enum field
<FormInput form={form} type="radio" name="gender" value="male" />
<FormInput form={form} type="radio" name="gender" value="female" />

// Boolean field
<FormInput form={form} type="radio" name="likePasta" value={true} />
<FormInput form={form} type="radio" name="likePasta" value={false} />
```

### Checkboxes

Checkboxes behave like a boolean field by default, but when given a value, it behaves as a primitive array field (like a select with multiple = true).

