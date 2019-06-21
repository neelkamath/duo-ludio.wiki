`item-editor` contains an item's name which can be edited or deleted.

# Metadata

- HTML name: `item-editor`
- JavaScript name: `ItemEditor`
- Path: `src/js/web_components/item_editor.js`

# Attributes

|Attribute|Required|Default|Explanation|Example|
|---|---|---|---|---|
|`aria-label`|No|`'Edit item'`|ARIA label|`Edit category Meditation`|
|`dialog-cancel`|No|`'Cancel'`|Dialog's cancel button HTML|`No`|
|`dialog-confirm`|No|`'Confirm'`|Dialog's confirm button HTML|`Delete`|
|`dialog-title`|Yes||Dialog's title HTML|`Delete?`|
|`dialog-body`|Yes||Dialog's body HTML|`This will delete the category Meditation.`|
|`item`|Yes|Item's HTML|`Meditation`|

# Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`delete`|`vaadin-button`|Delete button; triggers the opening of the dialog containing the cancel and confirm buttons|
|`confirm`|`vaadin-button`|Confirm button|

# Member Functions

## `isInvalid()`

This user-supplied function will decide whether the item's name is valid. If the item

|Parameter|Data type|Explanation|Example|
|---|---|---|---|
|`name`|`String`|

# Example

```html
<item-editor
        dialog-body="This will delete the category Meditation."
        dialog-confirm="Delete"
        dialog-title="Delete?"
        id="editor"
        item="Meditation"
></item-editor>
<script>
    let editor = document.querySelector('#editor');
    editor.delete.addEventListener('click', () => {
        editor.confirm.addEventListener('click', () => console.log('Confirmed'));
    });
</script>
```