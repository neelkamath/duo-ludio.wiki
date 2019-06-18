![Demo](https://im2.ezgif.com/tmp/ezgif-2-fa912916b86d.gif)

`ok-dialog` is for dialogs requiring only a dismiss button.

# Metadata

- HTML name: `ok-dialog`
- JavaScript name: `OKDialog`
- Path: `src/js/web_components/ok_dialog.js`

# Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`aria-label`|No|ARIA label|`'Invalid category name'`|

# Member Functions

## `render()`

This renders the dialog.

|Parameter|Data type|Explanation|Example|
|---|---|---|---|
|`message`|`String`|Message HTML|`'Please enter a category name'`|

# Example

```html
<ok-dialog id="dialog"></ok-dialog>
<vaadin-button id="submit">Submit</vaadin-button>
<script>
    document.querySelector('#submit').addEventListener('click', () => {
        document.querySelector('#dialog').render('Please enter your name.');
    });
</script>
```