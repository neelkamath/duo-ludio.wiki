`track-data` displays a track's frequencies and effects, with a button meant to save the track. If the track has effects to display, add the effects HTML between this element's HTML tags.

# Metadata

- HTML name: `track-data`
- JavaScript name: `TrackDataElement`
- Path: `src/ts/web_components/track_data.ts`

# Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`track-type`|Yes|Either `'pure'`, `'isochronic'`, or `'solfeggio'`|`solfeggio`|
|`hz`|If the attribute `track-type` has the value `'pure'`|Track's frequency in Hz|`8`|
|`binaural-hz`|If the attribute `track-type` has the value `'solfeggio'`|Frequency in Hz of the binaural beats|`12`|
|`solfeggio-hz`|If the attribute `track-type` has the value `'solfeggio'`|Frequency in Hz of the solfeggio|`396`|

# Events

## `add`

This is fired when the button is clicked.

# Example

```html
<track-data track-type="pure" hz="8"></track-data>
```