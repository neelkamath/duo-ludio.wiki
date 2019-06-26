Instead of updating `localStorage` directly, use `src/js/storage.js`.

`localStorage` is used to persist data. It contains a single item, `categories`, which contains the user's binaural beats collection. Each key is the name of a category (e.g., `Meditation`). Each value is an `array` of `string`s denoting the names of tracks. Track names correspond to tracks in the directory `src/binaural_beats/tracks`. An example is shown below.
```json
{
  "Meditation": [
    "Theta_6_Hz_Isochronic_Pulses.mp3"
  ]
}
```