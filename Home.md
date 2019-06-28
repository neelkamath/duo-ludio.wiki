This wiki hosts the project's developer docs.

# Binaural Beats

The binaural beats used are from the [v2.0.2](https://github.com/neelkamath/binaural-beats-dataset/releases/tag/v2.0.2) release of the Binaural Beats Dataset. The `src` directory from the dataset is saved as `src/binaural_beats` in this repo.

# Continuous Deployment

Continuous delivery has been setup using [Netlify](https://www.netlify.com), which automatically deploys all commits to the `master` branch.

# CSS

The Material Design spec is not to be followed strictly, but as a guideline. 

Since this project is based off of Material Design, dialog buttons should be modelled after their [specs](https://www.material.io/design/components/dialogs.html). However, Vaadin Components do no follow this, and hence custom styling must be applied. You should use the CSS class `.dialog-button` present in `src/style.css` when creating dialogs containing buttons. For custom web components which require such styling inlined as their performance would suffer otherwise, the class's styling may be inlined by copy-paste-modifying this ready-made class's CSS.

# Favicon

[favicon.io](https://favicon.io/favicon-generator/) is used to generate the favicon. When styling the favicon on their site, follow [Vaadin's Material Design specs](https://cdn.vaadin.com/vaadin-material-styles/1.2.0/demo/index.html). This means using the Roboto font family, `#6200ee` text color, and `#fff` background color. After downloading the favicon set from their site, delete all but the Apple Touch icon (`apple-touch-icon`), rename it to `favicon.png`, and save it in the `src` directory.

- [Storage](https://github.com/neelkamath/duo-ludio/wiki/Storage)
- [Web Components](https://github.com/neelkamath/duo-ludio/wiki/Web-Components)