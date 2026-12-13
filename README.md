# Solitaire Studio

**Project abandoned — please fork and continue development.**

> This project is intentionally unmaintained. The original developer has neither the time nor the interest to maintain it further. No support, bug fixes, feature requests, updates or pull request reviews are planned. If you like the game, fork it and develop your own version. No permission is required.

A lightweight, standalone, English-language browser solitaire game with Klondike, Spider and FreeCell. No installation, accounts, advertisements, dependencies or build tools.

## Play

- **Online:** If GitHub Pages is enabled, use the website link in the repository's About section.
- **Offline:** Download `index.html` from this repository (or choose **Code → Download ZIP**, extract the archive), then open `index.html` in a modern browser.

## Features

- Klondike (draw one or three), Spider (one, two or four suits), and FreeCell.
- Drag and drop, undo, optional hints, and automatic placement where applicable.
- Custom SVG cards, large-print deck, themes, animations and optional synthesized sound effects.
- Local game saves and settings, responsive layout, score, timer and move counter.

## Development and forking

The complete game is contained in `index.html` (HTML, CSS and JavaScript). Open it in a text editor to modify it. No build step or external packages are required. The source was created with AI assistance.

Fork the repository to make changes. You can publish your fork using GitHub Pages from the `main` branch and root folder. This repository is a final snapshot, not an actively maintained upstream project.

## Limitations

Random deals are not guaranteed to be solvable. Hints are based on visible information and do not constitute a complete solver. Scoring is a simplified implementation. Browser compatibility, accessibility and correctness have not been exhaustively tested.

## License

This project is dedicated to the public domain to the fullest extent possible under law using **CC0 1.0 Universal**. You may use, copy, modify, distribute or sell it without attribution or permission, to the extent permitted by applicable law. See [LICENSE](LICENSE). The software is provided as is, without warranties. Third-party rights, including trademarks and patents, are not waived.

This is an independent project and is not affiliated with, endorsed by or sponsored by Microsoft.

## Privacy

The game itself has no analytics, accounts, advertising or external resource requests. Game state and preferences are stored locally in the browser using `localStorage`. To remove these, clear the site's stored data in your browser. If hosted on GitHub Pages, GitHub logs visitor IP addresses for security purposes; see the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). This note is not a comprehensive legal privacy notice for every deployment.
