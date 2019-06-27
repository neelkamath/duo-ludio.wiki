`add-item` contains a text field for the user to enter the name of an item they'd like to add, and a button to add it. When the button is clicked, the text field is cleared.

# Metadata

- HTML name: `add-item`
- JavaScript name: `ItemAdderElement`
- Path: `src/ts/web_components/add_item.js`

# Events

## `add`

This is fired when an item is to be added. The event's `detail` key contains the field's value.

# Example

```html
<add-item id="new-item"></add-item>
<script>
    let adder = document.querySelector('#new-item');
    adder.addEventListener('add', (event) => console.log(event.detail.trim()));
</script>
```