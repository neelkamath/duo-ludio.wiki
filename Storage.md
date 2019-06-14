`localStorage` is used to persist data. Each of the following headings are items present in `localStorage`.

## `categories`

This is a JSON object serialized as a `String`. Each key is the name of a category, and each value is an `array` of `string`s. Each `string` in the `array` denotes the name of a track present in `src/binaural_beats/tracks`.

### Example

```json
{
  "meditation": [
    "Theta_6_Hz_Isochronic_Pulses.mp3"
  ]
}
```