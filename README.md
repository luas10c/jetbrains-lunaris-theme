# Lunaris Theme for GoLand

A dark theme for GoLand inspired by the [Lunaris VSCode theme](https://marketplace.visualstudio.com/search?term=lunaris&target=VSCode). Features a deep bunker-gray background with pelorous cyan accents and carefully crafted syntax highlighting for Go.

<!-- TODO: Add a screenshot of the theme in action -->
<!-- ![Lunaris Theme Preview](./screenshots/preview.png) -->

## Color Palette

| Role | Color | Hex |
|------|-------|-----|
| Background | ![#1A1A1E](https://img.shields.io/badge/-%231A1A1E?style=flat-square&color=1A1A1E) | `#1A1A1E` |
| Surface | ![#222226](https://img.shields.io/badge/-%23222226?style=flat-square&color=222226) | `#222226` |
| Border | ![#3C3C44](https://img.shields.io/badge/-%233C3C44?style=flat-square&color=3C3C44) | `#3C3C44` |
| Accent | ![#2ecfe2](https://img.shields.io/badge/-%232ecfe2?style=flat-square&color=2ecfe2) | `#2ecfe2` |
| Foreground | ![#d4d4d4](https://img.shields.io/badge/-%23d4d4d4?style=flat-square&color=d4d4d4) | `#d4d4d4` |

### Syntax Highlighting

| Token | Color | Hex |
|-------|-------|-----|
| Keywords | ![#70e5f0](https://img.shields.io/badge/-%2370e5f0?style=flat-square&color=70e5f0) | `#70e5f0` |
| Functions | ![#96e88f](https://img.shields.io/badge/-%2396e88f?style=flat-square&color=96e88f) | `#96e88f` |
| Strings | ![#bdd994](https://img.shields.io/badge/-%23bdd994?style=flat-square&color=bdd994) | `#bdd994` |
| Types | ![#5194d6](https://img.shields.io/badge/-%235194d6?style=flat-square&color=5194d6) | `#5194d6` |
| Constants | ![#e6bb6a](https://img.shields.io/badge/-%23e6bb6a?style=flat-square&color=e6bb6a) | `#e6bb6a` |
| Parameters | ![#ffab70](https://img.shields.io/badge/-%23ffab70?style=flat-square&color=ffab70) | `#ffab70` |
| Numbers | ![#d56fb2](https://img.shields.io/badge/-%23d56fb2?style=flat-square&color=d56fb2) | `#d56fb2` |
| Comments | ![#5c6566](https://img.shields.io/badge/-%235c6566?style=flat-square&color=5c6566) | `#5c6566` |

## Installation

### From JetBrains Marketplace

<!-- TODO: Uncomment after publishing -->
<!-- 1. Open **Settings > Plugins > Marketplace** -->
<!-- 2. Search for **Lunaris Theme** -->
<!-- 3. Click **Install** and restart GoLand -->

### From Disk

1. Download the latest release from the [Releases](../../releases) page
2. Open GoLand and go to **Settings > Plugins**
3. Click the gear icon and select **Install Plugin from Disk...**
4. Select the downloaded `.zip` file
5. Restart GoLand

### Activating the Theme

1. Go to **Settings > Appearance & Behavior > Appearance**
2. Select **Lunaris** from the **Theme** dropdown
3. Click **Apply**

## Building from Source

### Prerequisites

- **JDK 21** or later
- No need to install Gradle — the project includes a Gradle Wrapper

### Build

```bash
# Windows
.\gradlew.bat buildPlugin

# Linux / macOS
./gradlew buildPlugin
```

The distributable will be generated at `build/distributions/lunaris-theme-go-land-1.0.0.zip`.

### Run in Sandbox

Launch a sandboxed GoLand instance with the theme pre-installed:

```bash
# Windows
.\gradlew.bat runIde

# Linux / macOS
./gradlew runIde
```

## Compatibility

| IDE | Version |
|-----|---------|
| GoLand | 2024.3 — 2025.3.x |

> The theme targets GoLand specifically, but may work with other JetBrains IDEs (IntelliJ IDEA, WebStorm, etc.) since it depends only on `com.intellij.modules.platform`.

## Project Structure

```
src/main/resources/
├── META-INF/
│   └── plugin.xml              # Plugin descriptor
└── themes/
    ├── lunaris.theme.json      # UI theme (tabs, panels, buttons, etc.)
    └── lunaris.xml             # Editor color scheme (syntax highlighting)
```

## Supported Languages

While designed primarily for **Go**, the theme also provides syntax highlighting for:

- JSON
- YAML
- TOML
- HTML / XML
- Markdown

## Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** this repository
2. Create a **feature branch** (`git checkout -b feature/my-change`)
3. **Commit** your changes (`git commit -m "Add: description of change"`)
4. **Push** to the branch (`git push origin feature/my-change`)
5. Open a **Pull Request**

### Reporting Issues

If you find a color that looks off or a UI element that doesn't match the theme, please [open an issue](../../issues) with:

- A screenshot of the problem
- The GoLand version you're using
- Steps to reproduce

## License

This project is licensed under the [MIT License](LICENSE).

## Acknowledgments

- Inspired by the Lunaris theme for VSCode
- Built with the [IntelliJ Platform SDK](https://plugins.jetbrains.com/docs/intellij/welcome.html)
- Color palette inspired by the deep ocean (bunker grays) and tropical waters (pelorous cyans)