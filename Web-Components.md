This project uses the free Material Design version of [Vaadin Components](https://vaadin.com/components). For ease of usage, every single component has been installed and imported, regardless of whether it is used or not. Every single custom web component has been imported in the JavaScript entry point, `src/js/index.js`, as well. 

Each of the following headings document custom web components (corresponding "`id`s" subheadings refer to the HTML `id` of the respective element in the web component).

# `add-category`

This contains a text field for the user to enter the name of a category they'd like to add, and a button meant to add it.

## `id`s

|`id`|Explanation|
|---|---|
|`name`|The text field|
|`add`|The button|

## Example

### HTML

```html
<add-category id="new-category"></add-category>
```

### JavaScript

```js
let root = document.querySelector('#new-category').shadowRoot;
root.querySelector('#add').addEventListener('click', () => {
    let textField = root.querySelector('#name');
    console.log(textField.value);
    textField.value = '';
});
```

# `confirm-dialog`

Since Vaadin's confirm dialog component isn't free, a custom web component was created to serve the same purpose. This component is meant to be used as the root HTML of a `vaadin-dialog` when rendered.

## Attributes

|Attribute|Required|Default|Explanation|Example|
|---|---|---|---|---|
|`title`|Yes||Title text|`'Delete?'`|
|`body`|Yes||Body text|`'This will delete the category Meditation.'`|
|`cancel`|No|`'Cancel'`|Cancel button text|`'Cancel'`|
|`confirm`|No|`'Confirm'`|Confirm button text|`'Delete'`|

## `id`s

|`id`|Explanation|
|---|---|
|`title`|Dialog title|
|`body`|Dialog body|
|`cancel`|Cancel button|
|`confirm`|Confirm button|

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
            cancel="Cancel" 
            confirm="Delete" 
        ></confirm-dialog>
    `;
    dialog.opened = true;
    let root = document.querySelector('#photo-confirm-dialog').shadowRoot;
    root.querySelector('#cancel').addEventListener('click', () => dialog.opened = false);
    root.querySelector('#confirm').addEventListener('click', () => dialog.opened = false);
});
```

# `ok-dialog`

This can be used when only a dismiss message button is required for a dialog's body. It is meant to serve as the body of a `vaadin-dialog` when rendered. 

## Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`message`|Yes|Message text|`'Please enter a category name.'`|

## `id`s

|`id`|Explanation|
|---|---|
|`message`|Message body|
|`ok`|Dismiss button|

## Example

### HTML

```html
<vaadin-dialog id="my-dialog"></vaadin-dialog>
<vaadin-button id="my-button">Submit name</vaadin-button>
```

### JavaScript

```js
document.querySelector('#my-button').addEventListener('click', () => {
    let dialog = document.querySelector('#my-dialog');
    dialog.renderer = (root) => root.innerHTML = `
        <ok-dialog id="my-ok-dialog" message="Please enter your name."></ok-dialog>
    `;
    dialog.opened = true;
    let root = document.querySelector('#my-ok-dialog').shadowRoot;
    root.querySelector('#ok').addEventListener('click', () => dialog.opened = false);
});
```

# `item-editor`

This contains the name of an item, and a button to delete it.

## Attributes

|Attribute|Required|Default|Explanation|Example|
|---|---|---|---|---|
|`item`|Yes||Item text|`'Meditation'`|
|`dialog-cancel`|No|`'Cancel'`|Dialog's cancel button text|`'No'`|
|`dialog-confirm`|No|`'Confirm'`|Dialog's confirm button text|`'Delete'`|
|`dialog-title`|Yes||Dialog's title text|`'Delete?'`|
|`dialog-body`|Yes||Dialog's body text|`'This will delete the category Meditation.'`|

## `id`s

|`id`|Explanation|
|---|---|
|`dialog`|The dialog|
|`delete`|The button|
|`item`|The text|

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
let itemShadow = document.querySelector('#meditation-item').shadowRoot;
itemShadow.querySelector('#delete').addEventListener('click', () => {
    let dialog = itemShadow.querySelector('#dialog');
    let shadow = document.querySelector('#confirm-dialog').shadowRoot;
    shadow.querySelector('#cancel').addEventListener('click', () => dialog.opened = false);
    shadow.querySelector('#confirm').addEventListener('click', () => dialog.opened = false);
});
```

# `wave-details`

This contains an expandable item describing a wave (e.g., alpha wave), with the summary as `Details`. When expanded, it shows the wave's frequency range, explanation, and benefits.

## Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`min-frequency`|Yes|Minimum frequency of wave in Hz|`'8'`|
|`max-frequency`|Yes|Maximum frequency of wave in Hz|`'12'`|
|`explanation`|Yes|Text which can contain escaped HTML characters explaining what the wave does|`'This is the &quot;safest&quot; brainwave, and it increasing it can feel awesome!'`|

## `id`s

|`id`|Explanation|
|---|---|
|`details`|Expandable item|
|`min-frequency`|Contains minimum frequency|
|`max-frequency`|Contains maximum frequency|
|`explanation`|Contains the explanation|
|`benefits`|Benefits container|
|`benefits-item`|Benefits item|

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
let alphaShadow = document.querySelector('#alpha').shadowRoot;
let itemShadow = alphaShadow.querySelector('#benefits-item').shadowRoot;
itemShadow.querySelector('#body').innerHTML = `<li>Peak performance</li>`;
```

# `titled-item`

This contains strong text as a title, and an HTML body.

## Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`title`|Yes|Title text|`'Effects'`|
|`body`|Yes|Body HTML|`<ul><li>Focusing</li></ul>`|

## `id`s

|`id`|Explanation|
|---|---|
|`title`|The title|
|`body`|The body|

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