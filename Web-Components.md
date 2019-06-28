This project uses the free Material Design version of [Vaadin Components](https://vaadin.com/components). You can view Vaadin's docs [here](https://vaadin.com/components). For ease of usage, every single component has been installed and imported, regardless of whether it is used or not. 

Web components' member variables are only accessible after they have been attached to the DOM. Every single custom web component has been imported in the JavaScript entry point `src/ts/index.ts`, and are documented below.
- Reusable
  - [`add-item`](https://github.com/neelkamath/duo-ludio/wiki/ItemAdderElement)
  - [`confirm-dialog`](https://github.com/neelkamath/duo-ludio/wiki/ConfirmDialogElement)
  - [`dialog-button`](https://github.com/neelkamath/duo-ludio/wiki/DialogButtonElement)
  - [`dismiss-dialog`](https://github.com/neelkamath/duo-ludio/wiki/DismissDialogElement)
  - [`item-editor`](https://github.com/neelkamath/duo-ludio/wiki/ItemEditorElement)
  - [`tab-icon`](https://github.com/neelkamath/duo-ludio/wiki/TabIconElement)
  - [`titled-item`](https://github.com/neelkamath/duo-ludio/wiki/TitledItemElement)
  - [`track-data`](https://github.com/neelkamath/duo-ludio/wiki/TrackDataElement)
  - [`validated-adder`](https://github.com/neelkamath/duo-ludio/wiki/ValidatedAdderElement)
  - [`wave-details`](https://github.com/neelkamath/duo-ludio/wiki/WaveDetailsElement)
- Custom
  - [`category-adder`](https://github.com/neelkamath/duo-ludio/wiki/CategoryAdderElement)

# TypeDoc

When using TypeDoc to document web components, use the custom `@attribute` field to document the element's attributes.

Mandatory attribute documentation example:
```
@attribute aria-label (mandatory) ARIA label (e.g., `Confirm deleting category Meditation`)
```
Optional attribute documentation example:
```
@attribute aria-label (optional, default: `Confirm`) ARIA label (e.g., `Confirm deleting category Meditation`)
```