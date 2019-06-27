`validated-adder` contains a field to add an item which can be validated.

# Metadata

- HTML name: `validated-adder`
- JavaScript name: `VadlidatedAdderElement`
- Path: `src/ts/web_components/validated_adder.js`

# Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`aria-label`|No|If the item name being added is invalid, a dialog having this ARIA label will display explaining why it's invalid.|`Invalid category name`|

# Member Functions

## `getInvalidMessage()`

This user-supplied function returns `null` if `name` is valid, and a text `String` explaining why it's invalid otherwise.

|Parameter|Data type|Explanation|Example|
|---|---|---|---|
|`name`|`String`|Item name to be added|`'Meditation'`|

# Events

## `add`

This is fired when a valid item name has been added. The event's `detail` contains the name to be added.

# Example

```html
<validated-adder id="new-category" aria-label="Invalid category name"></validated-adder>
<script>
    let adder = document.querySelector('#new-category');
    adder.getInvalidMessage = (name) => name === '' ? 'Please enter a name' : null;
    adder.handleAdd = (name) => localStorage.setItem(name, true);
</script>
```