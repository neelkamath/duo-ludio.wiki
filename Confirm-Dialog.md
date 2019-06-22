Since Vaadin's confirm dialog component isn't free, `confirm-dialog` was created to serve the same purpose. Place the body HTML between this element's HTML tags.

# Metadata

- HTML name: `confirm-dialog`
- JavaScript name: `ConfirmDialog`
- Path: `src/js/web_components/confirm_dialog.js`

# Attributes

|Attribute|Required|Default|Explanation|Example|
|---|---|---|---|---|
|`aria-label`|No|`'Confirm'`|ARIA label|`Confirm deleting category Meditation`|
|`title`|Yes||Title|`Delete?`|
|`cancel`|No|`'Cancel'`|Cancel button|`Cancel`|
|`confirm`|No|`'Confirm'`|Confirm button|`Delete`|

# Member Functions

## `render()`

This renders the dialog.

# Events

## `confirm`

This is fired when the confirm button is clicked.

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
        dialog.addEventListener('confirm', () => console.log('Confirmed'));
    });
</script>
```