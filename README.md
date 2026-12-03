# Simple Image Uploader

A responsive, client-side image uploader built to match the supplied desktop and mobile designs. Select an image from your device or drag it into the upload area to preview, download, or share it.

## Features

- Responsive layout for desktop and mobile.
- Image selection through the file picker or drag and drop.
- Image preview, download, and sharing.
- Light and dark themes.
- File validation for JPEG, PNG, and GIF images up to 2 MB.
- No dependencies, build step, or server-side image storage.

## Getting started

The project is static HTML, CSS, and JavaScript. No installation or build step is required.

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

To serve it locally instead, run a static HTTP server from the project directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`. On Windows, `py -m http.server 8000` can be used if the `python` command is unavailable.

## Using the uploader

1. Choose **browse files** or drop an image into the upload area.
2. Review the image preview.
3. Use **Download** to save the selected image, or **Share** to share it.
4. Choose **Choose another** to select a different image.

Images are processed locally in the browser; they are not sent to a server or saved by this application. Sharing uses the browser's native file-sharing feature when available. Otherwise, the app copies a data URL for the image to the clipboard. Clipboard access may require running the app from `localhost` or a secure HTTPS origin.

## Project structure

```text
.
├── index.html
├── resources/
│   ├── Link.svg
│   ├── Moon_fill.svg
│   ├── Sun_fill.svg
│   ├── download.svg
│   ├── exit.svg
│   ├── favicon.ico
│   ├── logo-small.svg
│   └── logo.svg
└── design/
    ├── Desktop_1350px.jpg
    └── Mobile_412px.jpg
```

## Built with

- Semantic HTML
- CSS
- Vanilla JavaScript
- Browser File, Blob, Clipboard, and Web Share APIs

## Challenge

This project is a solution to the [Simple Image Uploader challenge](https://devchallenges.io/challenge/image-upload-app) from [devChallenges.io](https://devchallenges.io/).
