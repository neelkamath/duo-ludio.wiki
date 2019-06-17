`dialog-button` is an alternative to `vaadin-button` for dialogs, since `vaadin-button`s do not follow Material Design's spec very well. When placing multiple `dialog-button`s next to each other, list them in reverse order. Place the button text between this element's HTML tags.

# Metadata

- HTML name: `dialog-button`
- JavaScript name: `DialogButton`
- Path: `src/js/web_components/dialog_button.js`

# Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`button`|`vaadin-button`|Button|

# Example

```html
<dialog-button id="button">OK</dialog-button>
<script>
    document.querySelector('#button').button.addEventListener('click', () => console.log('Clicked'));
</script>
```