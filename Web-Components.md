This project uses the free Material Design version of [Vaadin Components](https://vaadin.com/components). You can view Vaadin's docs [here](https://vaadin.com/components). For ease of usage, every single component has been installed and imported, regardless of whether it is used or not. Every single custom web component has been imported in the JavaScript entry point, `src/js/index.js`, as well. 

# `dialog-button`

This is an alternative to `vaadin-button` for dialogs, since `vaadin-button`s do not follow Material Design's spec very well. When placing multiple `dialog-button`s next to each other, list them in reverse order. Place the button text between the HTML tags.

## Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`button`|`vaadin-button`|Button|

## Example

### HTML

```html
<dialog-button id="button">OK</dialog-button>
```

### JavaScript

```js
document.querySelector('#button').button.addEventListener('click', () => console.log('Clicked'));
```

# `add-item`

This contains a text field for the user to enter the name of an item they'd like to add, and a button to add it.

## Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`field`|`vaadin-text-field`|Text field containing the item's name|
|`button`|`vaadin-button`|The button, which when clicked, signifies that the item is to be added|

## Example

### HTML

```html
<add-item id="new-item"></add-item>
```

### JavaScript

```js
let adder = document.querySelector('#new-item');
adder.button.addEventListener('click', () => {
    console.log(adder.field.value);
    adder.field.value = '';
});
```

# `confirm-dialog`

Since Vaadin's confirm dialog component isn't free, a custom web component was created to serve the same purpose. This component is meant to be used as the root HTML of a `vaadin-dialog` when rendered.

## Attributes

|Attribute|Required|Default|Explanation|Example|
|---|---|---|---|---|
|`title`|Yes||Title HTML|`'Delete?'`|
|`body`|Yes||Body HTML|`'This will delete the category Meditation.'`|
|`cancel`|No|`'Cancel'`|Cancel button HTML|`'Cancel'`|
|`confirm`|No|`'Confirm'`|Confirm button HTML|`'Delete'`|

## Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`cancel`|`vaadin-button`|Cancel button|
|`confirm`|`vaadin-button`|Confirm button|

## Example

### HTML

```html
<vaadin-dialog id="delete-photo-dialog" no-close-on-esc no-close-on-outside-click></vaadin-dialog>
<vaadin-button id="delete-photo">Delete photo</vaadin-button>
```

### JavaScript

```js
document.querySelector('#delete-photo').addEventListener('click', () => {
    let dialog = document.querySelector('#delete-photo-dialog');
    dialog.renderer = (root) => root.innerHTML = `
        <confirm-dialog 
            id="photo-confirm-dialog"
            title="Delete?" 
            body="This will permanently delete the photo."
            confirm="Delete" 
        ></confirm-dialog>
    `;
    dialog.opened = true;
    let confirmDialog = document.querySelector('#photo-confirm-dialog');
    confirmDialog.cancel.addEventListener('click', () => dialog.opened = false);
    confirmDialog.confirm.addEventListener('click', () => dialog.opened = false);
});
```

# `item-editor`

This contains the name of an item, and a button to delete it. The dialog is automatically closed when the cancel or confirm buttons are clicked.

## Attributes

|Attribute|Required|Default|Explanation|Example|
|---|---|---|---|---|
|`item`|Yes||Item HTML|`'Meditation'`|
|`dialog-cancel`|No|`'Cancel'`|Dialog's cancel button HTML|`'No'`|
|`dialog-confirm`|No|`'Confirm'`|Dialog's confirm button HTML|`'Delete'`|
|`dialog-title`|Yes||Dialog's title HTML|`'Delete?'`|
|`dialog-body`|Yes||Dialog's body HTML|`'This will delete the category Meditation.'`|

## Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`delete`|`vaadin-button`|Delete button; triggers the opening of the dialog containing the cancel and confirm buttons|
|`cancel`|`vaadin-button`|Cancel button|
|`confirm`|`vaadin-button`|Confirm button|

## Example

### HTML

```html
<item-editor
        id="meditation-item"
        item="Meditation"
        dialog-title="Delete?"
        dialog-body="This will delete the category Meditation."
        dialog-confirm="Delete"
></item-editor>
```

### JavaScript

```js
let editor = document.querySelector('#meditation-item');
editor.delete.addEventListener('click', () => {
    editor.confirm.addEventListener('click', () => localStorage.removeItem('meditation'));
});
```

# `ok-dialog`

This is for dialogs requiring only a dismiss button.

## Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`aria-label`|Yes|ARIA label|`'Invalid category name'`|

## Member Functions

### `render()`

|Parameter|Data type|Explanation|Example|
|---|---|---|---|
|`message`|`String`|Message HTML|`'Please enter a category name'`|

## Example

### HTML

```html
<ok-dialog id="dialog"></ok-dialog>
<vaadin-text-field id="field"></vaadin-text-field>
<vaadin-button id="submit">Submit</vaadin-button>
```

### JavaScript

```js
document.querySelector('#submit').addEventListener('click', () => {
    if (document.querySelector('#field').value === '') {
        document.querySelector('#dialog').render('Please enter your name');
    }
});
```

# `wave-details`

This contains an expandable item describing a wave (e.g., alpha wave), with the summary as `Details`. When expanded, it shows the wave's range, explanation, and benefits. The benefits will have to be added via JavaScript using the member `benefits`.

## Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`min-frequency`|Yes|Minimum frequency HTML of wave in Hz|`'8'`|
|`max-frequency`|Yes|Maximum frequency HTML of wave in Hz|`'12'`|
|`explanation`|Yes|HTML explaining what the wave does|`'This is the &quot;safest&quot; brainwave, and it increasing it can feel awesome!'`|

## Example

### HTML

```html
<wave-details
        explanation="This is the &quot;safest&quot; brainwave, and it increasing it can feel awesome!"
        id="alpha"
        max-frequency="12"
        min-frequency="8"
></wave-details>
```

### JavaScript

```js
document.querySelector('#alpha').benefits.innerHTML = `<li>Peak performance</li>`;
```

# `titled-item`

This contains strong text as a title, and an HTML body.

## Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`title`|Yes|Title HTML|`'Effects'`|
|`body`|Yes|Body HTML|`<ul><li>Focusing</li></ul>`|

## Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`body`|`div`|Body|

## Example

### HTML

```html
<titled-item
        title="Effects"
        body="<ul><li>Focusing</li><li>Vitality</li></ul>"
></titled-item>
```

# `tab-icon`

This is a tab icon.

## Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`alt`|Yes|Alternative text to display if the image can't be seen|`'Alpha'`|
|`src`|Yes|Image source|`'https://bit.ly/2wTc8tv'`|

## Example

### HTML

```html
<tab-icon alt="Alpha" src="https://bit.ly/2wTc8tv"></tab-icon>
```