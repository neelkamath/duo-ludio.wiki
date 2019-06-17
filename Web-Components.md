This project uses the free Material Design version of [Vaadin Components](https://vaadin.com/components). You can view Vaadin's docs [here](https://vaadin.com/components). For ease of usage, every single component has been installed and imported, regardless of whether it is used or not. Every single custom web component has been imported in the JavaScript entry point, `src/js/index.js`, as well. 
- [`dialog-button`](https://github.com/neelkamath/duo-ludio/wiki/Dialog-Button)
- [`add-item`](https://github.com/neelkamath/duo-ludio/wiki/Add-Item)
- [`confirm-dialog`](https://github.com/neelkamath/duo-ludio/wiki/Confirm-Dialog)
- [`item-editor`](https://github.com/neelkamath/duo-ludio/wiki/Item-Editor)
- [`ok-dialog`](https://github.com/neelkamath/duo-ludio/wiki/OK-Dialog)
- [`wave-details`](https://github.com/neelkamath/duo-ludio/wiki/Wave-Details)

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