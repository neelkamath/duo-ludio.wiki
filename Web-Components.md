This project uses the free Material Design version of [Vaadin Components](https://vaadin.com/components). You can view Vaadin's docs [here](https://vaadin.com/components). For ease of usage, every single component has been installed and imported, regardless of whether it is used or not. Every single custom web component has been imported in the JavaScript entry point, `src/js/index.js`, as well. 
- [`dialog-button`](https://github.com/neelkamath/duo-ludio/wiki/Dialog-Button)
- [`add-item`](https://github.com/neelkamath/duo-ludio/wiki/Add-Item)
- [`confirm-dialog`](https://github.com/neelkamath/duo-ludio/wiki/Confirm-Dialog)
- [`item-editor`](https://github.com/neelkamath/duo-ludio/wiki/Item-Editor)

# `ok-dialog`

This is for dialogs requiring only a dismiss button.

## Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`aria-label`|No|ARIA label|`'Invalid category name'`|

## Member Functions

### `render()`

This renders the dialog.

|Parameter|Data type|Explanation|Example|
|---|---|---|---|
|`message`|`String`|Message HTML|`'Please enter a category name'`|

## Example

```html
<ok-dialog id="dialog"></ok-dialog>
<vaadin-text-field id="field"></vaadin-text-field>
<vaadin-button id="submit">Submit</vaadin-button>
<script>
    document.querySelector('#submit').addEventListener('click', () => {
        if (document.querySelector('#field').value === '') {
            document.querySelector('#dialog').render('Please enter your name');
        }
    });
</script>
```

# `wave-details`

This contains an expandable item describing a wave (e.g., alpha wave), with the summary as `Details`. When expanded, it shows the wave's range, explanation, and benefits. Place the benefits HTML between this element's HTML tags.

## Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`min`|Yes|Minimum frequency HTML of wave in Hz|`'8'`|
|`max`|Yes|Maximum frequency HTML of wave in Hz|`'12'`|
|`explanation`|Yes|HTML explaining what the wave does|`'This is the &quot;safest&quot; brainwave, and it increasing it can feel awesome!'`|

## Example

```html
<wave-details
        explanation="This is the &quot;safest&quot; brainwave, and it increasing it can feel awesome!"
        id="alpha"
        max="12"
        min="8"
>
    <ul><li>Peak performance</li></ul>
</wave-details>
```

# `titled-item`

This contains strong text as a title, and an HTML body. The body's HTML should be placed in between this HTML element's tags.

## Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`title`|Yes|Title HTML|`'Effects'`|

## Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`body`|`div`|Body|

## Example

```html
<titled-item title="Effects">
    <ul><li>Focusing</li></ul>
</titled-item>
```

# `tab-icon`

This is a tab icon.

## Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`alt`|Yes|Alternative text to display if the image can't be seen|`'Alpha'`|
|`src`|Yes|Image source|`'https://bit.ly/2wTc8tv'`|

## Example

```html
<tab-icon alt="Alpha" src="https://bit.ly/2wTc8tv"></tab-icon>
```