`category-adder` validates and adds categories to persistent storage.

# Metadata

- HTML name: `category-adder`
- JavaScript name: `CategoryAdderElement`
- Path: `src/js/tabs/category_adder.js`

# Events

## `add`

This is fired after a category has been added to persistent storage. The `event`'s `detail` will contain the category name.

# Example

```html
<category-adder id="adder"></category-adder>
<script>
    document.querySelector('#adder').addEventListener('add', ({detail}) => {
        console.log(`Category ${detail} added`);
    });
</script>
```