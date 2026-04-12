# ClaimPhonic

ClaimPhonic is a lightweight browser-based tool that converts BCBS claim numbers into telephone keypad phonetics so they are easier to read aloud during support calls with a live representative.

## Why this exists

Some claim numbers contain letters that can be difficult to communicate clearly over the phone. This app converts those letters into a keypad-style format:

- `Q` becomes `*72`
- `X` becomes `*92`
- digits stay unchanged

That makes alphanumeric claim numbers easier to repeat, verify, and document during a call.

## Features

- Converts mixed claim IDs and alphanumeric strings in real time
- Preserves digits exactly as entered
- Optionally keeps separators such as spaces, hyphens, and slashes
- Runs fully in the browser with no build step and no backend
- Includes a one-click copy button for the converted output

## Example

Input:

```text
503450638Q60X
```

Output:

```text
503450638*7260*92
```

## Run locally

Because this is a static app, you can run it in either of these ways:

1. Open [index.html](./index.html) directly in a browser.
2. Or serve the folder with any static file server.

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. In the repository settings, open **Pages**.
3. Set the source to deploy from the main branch root.
4. GitHub Pages will publish `index.html` automatically.

## Project structure

```text
.
|-- index.html
|-- README.md
|-- LICENSE
|-- .gitignore
```

## Disclaimer

This project is an independent utility and is not affiliated with, endorsed by, or operated by Blue Cross Blue Shield. It does not place phone calls or connect users automatically; it only formats text to make phone communication easier.

## License

This project is available under the MIT License. See [LICENSE](./LICENSE).
