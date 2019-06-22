`add-item` contains a text field for the user to enter the name of an item they'd like to add, and a button to add it.

# Metadata

- HTML name: `add-item`
- JavaScript name: `ItemAdder`
- Path: `src/js/web_components/add_item.js`

# Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`field`|`vaadin-text-field`|Text field containing the item's name|

# Events

## `add`

This is fired when an item is to be added.

# Example

```html
<add-item id="new-item"></add-item>
<script>
    let adder = document.querySelector('#new-item');
    adder.addEventListener('add', () => {
        console.log(adder.field.value);
        adder.field.value = '';
    });
</script>
```