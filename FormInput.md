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

```jsx

// Enum field
<FormInput form={form} type="radio" name="gender" value="male" />
<FormInput form={form} type="radio" name="gender" value="female" />

// Boolean field, multiple inputs can reference the same field
<FormInput form={form} type="radio" name="likePasta" value={true} />
<FormInput form={form} type="radio" name="likePasta" value={false} />
```

### Checkboxes

Checkboxes behave like a boolean field by default, but when given a value, it behaves as a primitive array field (like a select with multiple = true). They can also set values on check/uncheck, this is useful for toggling object fields.

```jsx
// Boolean field
<FormInput form={form} type="checkbox" name="likePasta" />

// Primitive array field (primitive meaning non-object)
<FormInput form={form} type="checkbox" name="favoriteDrinks" value="coffee" />
<FormInput form={form} type="checkbox" name="favoriteDrinks" value="fanta" />
<FormInput form={form} type="checkbox" name="favoriteDrinks" value="beer" />

```
