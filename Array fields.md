To create dynamic array fields, you should use the `ArrayForm` component or `useArrayForm` hook. These are wrappers around `useChildForm` which provide useful functions and optimizations for arrays.

- [ArrayForm](https://github.com/CodeStix/typed-react-form/wiki/ArrayForm)
- [useArrayForm](https://github.com/CodeStix/typed-react-form/wiki/useArrayForm)

## Examples


✔️ **Object array field using `ArrayForm`**
```jsx
function ShoppingListForm() {
    const form = useForm({
        title: "My shopping list",
        items: [{ name: "Coffee", amount: 1 }]
    });

    return (
        <form
            onSubmit={(ev) => {
                ev.preventDefault();
                console.log("submit", form.values);
            }}
        >
            <h2>Title</h2>
            <FormInput form={form} type="text" name="title" />

            <h2>Items</h2>
            <ArrayForm // Create an array child form for the 'items' field
                parent={form}
                name="items"
                render={({ form, values, append, remove }) => (
                    <>
                        {/* This only rerenders when the whole array changes. */}

                        {values.map((_, i) => (
                            <ChildForm // Create a child form for each item in the array, because each array item is an object.
                                key={i} // You should use other key instead of index
                                parent={form} // Pass the parent form
                                name={i} // Pass the current index as the name
                                render={(form) => (
                                    <div>
                                        {/* Everything here is type-checked! */}
                                        <FormInput form={form} type="text" name="name" />
                                        <FormInput form={form} type="number" name="amount" />
                                        <button type="button" onClick={() => remove(i)}>
                                            Remove
                                        </button>
                                    </div>
                                )}
                            />
                        ))}

                        {/* Use the append helper function to add an item to the array */}
                        <button type="button" onClick={() => append({ name: "", amount: 1 })}>
                            Add item
                        </button>
                    </>
                )}
            />
            <button>Submit</button>
        </form>
    );
}
```

✔️ **Object array field with seperate component for each child form and `useArrayForm` usage**
```jsx
interface ShoppingListItem {
    name: string;
    amount: number;
}
interface ShoppingList {
    title: string;
    items: ShoppingListItem[];
}

function ShoppingListForm() {
    const form = useForm<ShoppingList>({
        title: "My shopping list",
        items: [{ name: "Coffee", amount: 1 }]
    });
    return (
        <form
            onSubmit={(ev) => {
                ev.preventDefault();
                console.log("submit", form.values);
            }}
        >
            <h2>Title</h2>
            <FormInput form={form} type="text" name="title" />
            <h2>Items</h2>
            <ShoppingListItemsForm parent={form} />
            <button>Submit</button>
        </form>
    );
}

function ShoppingListItemsForm(props: { parent: FormState<ShoppingList> }) {
    const { form, values, append, remove } = useArrayForm(props.parent, "items");
    // This component only rerenders when the whole array changes.
    return (
        <>
            {values.map((_, i) => (
                <ShoppingListItemForm parent={form} index={i} key={i} remove={remove} />
            ))}
            <button type="button" onClick={() => append({ name: "", amount: 1 })}>
                Add item
            </button>
        </>
    );
}

function ShoppingListItemForm(props: { parent: FormState<ShoppingListItem[]>; index: number; remove: (i: number) => void }) {
    const form = useChildForm(props.parent, props.index);
    return (
        <div>
            <FormInput form={form} type="text" name="name" />
            <FormInput form={form} type="number" name="amount" />
            <button type="button" onClick={() => props.remove(props.index)}>
                Remove
            </button>
        </div>
    );
}
```