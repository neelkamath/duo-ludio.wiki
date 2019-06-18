![Demo](https://im2.ezgif.com/tmp/ezgif-2-a04aaa8ecf41.gif)

`add-item` contains a text field for the user to enter the name of an item they'd like to add, and a button to add it.

# Metadata

- HTML name: `add-item`
- JavaScript name: `ItemAdder`
- Path: `src/js/web_components/add_item.js`

# Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`field`|`vaadin-text-field`|Text field containing the item's name|
|`button`|`vaadin-button`|The button, which when clicked, signifies that the item is to be added|

# Example

```html
<add-item id="new-item"></add-item>
<script>
    let adder = document.querySelector('#new-item');
    adder.button.addEventListener('click', () => {
        console.log(adder.field.value);
        adder.field.value = '';
    });
</script>
```