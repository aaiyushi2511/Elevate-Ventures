# Elevate Ventures — Event Management Website

A responsive front-end website for **Elevate Ventures**, featuring an interactive login and signup experience with a 3D card-flip animation between the two forms.

## Features

- 🔄 Animated flip transition between **Login** and **Sign Up** panels
- 📝 Client-side login form with email/password checks and redirect
- 📱 Responsive layout built with Flexbox and media queries
- 🎨 Styled background and card design using custom CSS
- 🧩 Modular structure: separate HTML, CSS, and JavaScript files

## Tech Stack

| Layer | Technology |
| --- | --- |
| Structure | HTML5 |
| Styling | CSS3 |
| Interactivity | Vanilla JavaScript |

## Project Structure

```text
.
├── index.html          # Login & signup markup
├── login-signup.css    # Layout, animation, and responsive styles
├── login-signup.js     # Flip toggle and form submit handling
├── bg.jpg              # Background image
└── LICENSE             # MIT License
```

## Getting Started

No build tools or dependencies are required.

```bash
git clone https://github.com/aaiyushi2511/Elevate-Ventures.git
cd Elevate-Ventures
```

Open `index.html` directly in your browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

> **Note:** Authentication is currently a front-end demo. Firebase auth code is included as commented reference in `login-signup.js` and is not wired up yet.

## Related Project

Looking for the event booking flow? Check out [Elevate-Ventures-Form](https://github.com/aaiyushi2511/Elevate-Ventures-Form).

## License

Distributed under the [MIT License](LICENSE).

## Author

[Aayushi Shah](https://github.com/aaiyushi2511)
