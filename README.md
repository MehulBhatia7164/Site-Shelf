# Site Shelf

Save websites with a name, description and category, search them, and open them with one click.

Site Shelf is a small Windows desktop app built with Electron. Your list is stored on your own computer, with no account and no server.

**Version:** 1.0.0 · **Released:** 16 December 2026 · **License:** Apache 2.0

## Features

- Save a website with a name, address, category and description
- Search by name, description, category or address, with matches highlighted
- Create, rename and delete categories
- Edit or delete saved sites
- Open sites in your default browser
- Light and dark themes that follow your system setting

<!--
## Screenshots

![Main window](docs/screenshots/main.png)
![Categories](docs/screenshots/categories.png)
![Search](docs/screenshots/search.png)
-->

## Download

Get the latest version from the [Releases page](https://github.com/mehulbhatia7164/Site-Shelf/releases/latest).

- **Setup file:** installs the app with a Start menu shortcut
- **Portable file:** runs without installing

The files are not code-signed, so Windows SmartScreen may show a warning. If you downloaded from this repository and trust it, choose **More info**, then **Run anyway**.

## Build from source

### Requirements

- Windows 10 or 11 (64-bit)
- [Node.js](https://nodejs.org) LTS, which includes npm
- [Git](https://git-scm.com) (or download the source as a ZIP)
- [Inno Setup](https://jrsoftware.org/isinfo.php) 6.3 or newer, only for the installer

### Get the code and run it

```bash
git clone https://github.com/mehulbhatia7164/Site-Shelf.git
cd Site-Shelf
npm ci
npm start
```

### Build the portable app

```bash
npm run build
```

The result is `dist\Site Shelf 1.0.0.exe`.

### Build the installer

1. Run `npm run pack`. This creates `dist\win-unpacked`.
2. Open `site-shelf.iss` in Inno Setup.
3. Press **Ctrl+F9** (Compile).

The result is `installer\SiteShelf-Setup.exe`.

## Project structure

| File | Purpose |
|---|---|
| `index.html` | Interface and app logic |
| `main.js` | Electron window and link handling |
| `package.json` | Dependencies and build settings |
| `site-shelf.iss` | Installer script |
| `build/` | App icons |

## Your data

Saved sites are kept in the app's local storage, under your Windows `%APPDATA%` folder. They are not uploaded anywhere by the app.

## License

Licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE).
