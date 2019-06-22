`ok-dialog` is for dialogs requiring no buttons.

# Metadata

- HTML name: `dismiss-dialog`
- JavaScript name: `DismissDialog`
- Path: `src/js/web_components/dismiss_dialog.js`

# Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`aria-label`|No|ARIA label|`Invalid category name`|

# Member Functions

## `render()`

This renders the dialog.

|Parameter|Data type|Explanation|Example|
|---|---|---|---|
|`message`|`String`|Message HTML|`'Please enter a <b>category name</b>'`|

# Example

```html
<ok-dialog id="dialog"></ok-dialog>
<vaadin-button id="submit">Submit</vaadin-button>
<script>
    document.querySelector('#submit').addEventListener('click', () => {
        document.querySelector('#dialog').render('Please enter your <b>name</b>.');
    });
</script>
```