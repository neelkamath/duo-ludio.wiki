`titled-item` contains strong text as a title, and an HTML body. The body's HTML should be placed in between this HTML element's tags.

# Metadata

- HTML name: `titled-item`
- JavaScript name: `TitledItem`
- Path: `src/js/web_components/titled_item.js`

# Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`title`|Yes|Title HTML|`'Effects'`|

# Member Variables

|Name|Data type|Explanation|
|---|---|---|
|`body`|`div`|Body|

# Example

```html
<titled-item title="Effects">
    <ul><li>Focusing</li></ul>
</titled-item>
```