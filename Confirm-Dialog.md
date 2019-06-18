![Demo](https://im2.ezgif.com/tmp/ezgif-2-81e8b0a66046.gif)

Since Vaadin's confirm dialog component isn't free, `confirm-dialog` was created to serve the same purpose. Place the body HTML between this element's HTML tags.

# Metadata

- HTML name: `confirm-dialog`
- JavaScript name: `ConfirmDialog`
- Path: `src/js/web_components/confirm_dialog.js`

# Attributes

|Attribute|Required|Default|Explanation|Example|
|---|---|---|---|---|
|`aria-label`|No|`'Confirm'`|ARIA label|`'Confirm deleting category Meditation'`|
|`title`|Yes||Title HTML|`'Delete?'`|
|`cancel`|No|`'Cancel'`|Cancel button HTML|`'Cancel'`|
|`confirm`|No|`'Confirm'`|Confirm button HTML|`'Delete'`|

# Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`confirm`|`vaadin-button`|Confirm button|

# Member Functions

## `render()`

This renders the dialog.

# Example

```html
<confirm-dialog
        confirm="Delete"
        id="dialog"
        title="Delete?"
>
    This will permanently delete the photo.
</confirm-dialog>
<vaadin-button id="delete">Delete photo</vaadin-button>
<script>
    document.querySelector('#delete').addEventListener('click', () => {
        let dialog = document.querySelector('#dialog');
        dialog.render();
        dialog.confirm.addEventListener('click', () => console.log('Confirmed'));
    });
</script>
```