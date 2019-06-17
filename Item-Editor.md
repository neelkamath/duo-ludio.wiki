`item-editor` contains the name of an item, and a button to delete it. The dialog is automatically closed when the cancel or confirm buttons are clicked. The item's HTML is to be placed between this element's HTML tags.

# Metadata

- HTML name: `item-editor`
- JavaScript name: `ItemEditor`
- Path: `src/js/web_components/item_editor.js`

# Attributes

|Attribute|Required|Default|Explanation|Example|
|---|---|---|---|---|
|`aria-label`|No|`'Edit item'`|ARIA label|`'Edit category Meditation'`|
|`dialog-cancel`|No|`'Cancel'`|Dialog's cancel button HTML|`'No'`|
|`dialog-confirm`|No|`'Confirm'`|Dialog's confirm button HTML|`'Delete'`|
|`dialog-title`|Yes||Dialog's title HTML|`'Delete?'`|
|`dialog-body`|Yes||Dialog's body HTML|`'This will delete the category Meditation.'`|

# Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`delete`|`vaadin-button`|Delete button; triggers the opening of the dialog containing the cancel and confirm buttons|
|`confirm`|`vaadin-button`|Confirm button|

# Example

```html
<item-editor
        id="meditation-item"
        dialog-title="Delete?"
        dialog-body="This will delete the category Meditation."
        dialog-confirm="Delete"
>
    Meditation
</item-editor>
<script>
    let editor = document.querySelector('#meditation-item');
    editor.delete.addEventListener('click', () => {
        editor.confirm.addEventListener('click', () => localStorage.removeItem('meditation'));
    });
</script>
```