# Shield: Advanced AdBlock Chrome Extension

Shield is a lightweight, efficient ad-blocking extension for Chrome built with **TypeScript** and **Webpack**. It utilizes modern Chrome extension APIs to provide a cleaner browsing experience.

## Features

- **Declarative Net Request (DNR) Blocking**: Uses high-performance native browser APIs to block common ad-serving domains (Doubleclick, Google Syndication, etc.) before they even load.
- **Custom Content Script Filtering**: Dynamic DOM manipulation to hide ad-related elements on popular news sites like *The New York Times*.
- **TypeScript Core**: Built with strict type safety for reliability and maintainability.
- **Modern Build Pipeline**: Optimized with Webpack for minimal bundle size and fast execution.

## 🛠 Tech Stack

- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Build Tool**: [Webpack 5](https://webpack.js.org/)
- **API**: Chrome Extensions Manifest V3
- **CSS**: Vanilla CSS

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16+ recommended)
- [npm](https://www.npmjs.com/)

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/dev-marian-vybyranyi/add-blocker-chrome-extension.git
   cd add-blocker-chrome-extension
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Build the extension**:
   ```bash
   npm run build
   ```

4. **Load into Chrome**:
   - Open Chrome and navigate to `chrome://extensions/`.
   - Enable **Developer mode** (top right).
   - Click **Load unpacked** and select the `dist` folder in this project directory.

## Project Structure

- `src/static/manifest.json`: Extension configuration and permissions.
- `src/static/rules.json`: Declarative blocking rules for ad domains.
- `src/contentScript/contentScript.ts`: Logic for DOM-based ad removal.
- `webpack.common.js`: Core build configuration.
