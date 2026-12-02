# Living ASCII Portrait

A creative coding project that transforms a photograph into a monochrome ASCII-style portrait and displays it as a full-screen animated canvas experience.

## Preview

Upload a screenshot or GIF of your running project to an `assets` folder in this repository, then update this path:

![Living ASCII Portrait preview](assets/preview.gif)

## Features

- Photograph represented as a grid of ASCII characters.
- Monochrome characters rendered on a black canvas.
- Animated portrait reveal and cinematic camera movement.
- Interactive cursor effects from the original animation engine.
- Responsive, full-screen canvas layout.

> Note: `portrait-data.js` contains generated data based on the selected photograph. The original animation engine is retained. Region-specific eye and hair effects may require manual region mapping for a newly generated portrait.

## Built With

- HTML
- CSS
- JavaScript
- HTML Canvas API

## Project Structure

```text
Living-ASCII-Portrait/
├── index.html
├── styles.css
├── portrait-data.js
├── wallpaper.js
└── README.md
```

## Run Locally

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Install the **Live Server** extension, if needed.
4. Right-click `index.html`.
5. Select **Open with Live Server**.

Keep the scripts in this order in `index.html`:

```html
<script src="portrait-data.js"></script>
<script src="wallpaper.js"></script>
```

## Customize the Portrait

`portrait-data.js` contains the generated character grid used by the animation engine. To use another photograph, generate a compatible portrait data file and replace `portrait-data.js`. Keep its data structure compatible with the values expected by `wallpaper.js`.

## License

No license has been specified. Add a license file if you want to define how others may use, modify, or distribute this project.

## Credits

Created as a creative coding experiment exploring the intersection of programming and digital art.
