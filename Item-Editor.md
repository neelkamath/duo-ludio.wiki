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

This user-supplied function will decide whether the item's new name is valid. If it's valid, `null` should be returned. Otherwise, a `String` containing the reason for its invalidity should be returned.

|Parameter|Data type|Explanation|Example|
|---|---|---|---|
|`name`|`String`|The item's new name|`'HW'`|

## `setItem()`

This user-supplied function will be called whenever the item's name has been successfully changed (i.e., the user edited the item's name, and `isInvalid()` returned `null`).

|Parameter|Data type|Explanation|Example|
|---|---|---|---|
|`oldName`|`String`|Item's original name|`'Meditation'`|
|`newName`|`String`|Item's new name|`'HW'`|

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
        editor.confirm.addEventListener('click', () => console.log('Item should be deleted'));
    });
    editor.isInvalid = (name) => name === '' ? 'The name cannot be empty' : null;
    editor.setItem = (oldName, newName) => console.log(`${oldName} should be changed to ${newName}`);
</script>
```