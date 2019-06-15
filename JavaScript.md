The underscore convention is used to denote private things in `class`es (e.g., `foo() {}` is public but `_bar() {}` is private).

If you ever need to escape HTML special characters in text, you can use the `escapeHTML()` function in `src/js/utility`. This function takes a `string` of text and returns it with characters such as `&` replaced with `&amp;`.

All JavaScript files are stored in `src/js/`.

|Path|Purpose|
|---|---|
|`src/js/categories_tab/`|Implementation of the Categories tab|
|`src/js/categories_tab/categories.js`|File which exports the implementer of the Categories tab|
|`src/js/edit_tab/`|Implementation of the Edit tab|
|`src/js/edit_tab/edit.js`|File which exports the implementer of the Edit tab|
|`src/js/tracks_tab/`|Implementation of the Tracks tab|
|`src/js/tracks_tab/tracks.js`|File which exports the implementer of the Tracks tab|
|`src/js/web_components/`|Every custom web component|
|`src/js/utility.js`|Utility APIs|