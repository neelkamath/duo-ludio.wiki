`wave-details` contains an expandable item describing a wave (e.g., alpha wave), with the summary as `Details`. When expanded, it shows the wave's range, explanation, and benefits. Place the benefits HTML between this element's HTML tags.

# Metadata

- HTML name: `wave-details`
- JavaScript name: `WaveDetails`
- Path: `src/js/web_components/wave_details.js`

# Attributes

|Attribute|Required|Explanation|Example|
|---|---|---|---|
|`min`|Yes|Minimum frequency HTML of wave in Hz|`'8'`|
|`max`|Yes|Maximum frequency HTML of wave in Hz|`'12'`|
|`explanation`|Yes|HTML explaining what the wave does|`'This is the &quot;safest&quot; brainwave, and it increasing it can feel awesome!'`|

# Example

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