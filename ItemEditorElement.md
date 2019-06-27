`item-editor` contains an item's name which can be edited or deleted.

# Metadata

- HTML name: `item-editor`
- JavaScript name: `ItemEditorElement`
- Path: `src/ts/web_components/item_editor.ts`

# Attributes

|Attribute|Required|Default|Explanation|Example|
|---|---|---|---|---|
|`aria-label`|No|`'Edit item'`|ARIA label|`Edit category Meditation`|
|`dialog-cancel`|No|`'Cancel'`|Dialog's cancel button|`No`|
|`dialog-confirm`|No|`'Confirm'`|Dialog's confirm button|`Delete`|
|`dialog-title`|Yes||Dialog's title|`Delete?`|
|`dialog-body`|Yes||Dialog's body|`This will delete the category Meditation.`|
|`item`|Yes|Item's|`Meditation`|

# Member Functions

## `isInvalid()`

This user-supplied function will decide whether the item's new name is valid. If it's valid, `null` should be returned. Otherwise, a `String` of HTML containing the reason for its invalidity should be returned.

|Parameter|Data type|Explanation|Example|
|---|---|---|---|
|`name`|`String`|The item's new name|`'HW'`|

# Events

## `delete`

This is sent after this element is removed from the DOM (i.e., the item was deleted).

## `set`

This is fired whenever the item's name has been successfully changed (i.e., the user edited the item's name, and `isInvalid()` returned `null`).

### `detail`

|Key|Data type|Explanation|Example|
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
    editor.addEventListener('delete', () => console.log('Item should be deleted'));
    editor.isInvalid = (name) => name === '' ? 'The name cannot be empty' : null;
    editor.addEventListener('set', (event) => {
        let {oldName, newName} = event.detail;
        console.log(`${oldName} updated to ${newName}`);
    });
</script>
```