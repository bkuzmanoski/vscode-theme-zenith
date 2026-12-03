<div align="center">
  <img src="assets/icon-transparent.png" alt="Zenith Icon" width="128">
  <h1>Zenith Theme for VS Code</h1>
  <p>
    <strong>A refined dark theme with cohesive colors and complete UI coverage.</strong>
    <br>
    Comes in 💙 blue-tinted and 🩶 neutral variants.
    <br>
    Check out the 🌝 light theme here: <a href="https://marketplace.visualstudio.com/items?itemName=britown.vscode-theme-meridian">Meridian Theme for VS Code</a>.
  </p>
  <br>
</div>

![Zenith Screenshot](assets/screenshot.png)

> [!NOTE]
> Updated for VS Code [Modern UI](https://code.visualstudio.com/blogs/2026/10/15/modern-ui). The updated themes are backward compatible, but you can switch to "Zenith (Legacy)" or "Zenith Neutral (Legacy)" if you prefer the old style.

## Installation

1. Install theme from the VS Code Marketplace ([direct link](https://marketplace.visualstudio.com/items?itemName=britown.vscode-theme-zenith))
2. Set your `Color Theme` to `Zenith`
3. Set your `File Icon Theme` to `Zenith` for file icons that match the theme colors
4. (Optional) Apply the suggested settings below

## Suggested settings

**Tabs**

VS Code supports **connected** (default) and **pill** tabs via `workbench.experimental.modernUIEditorTabStyle`. Add the color overrides for your tab style:

- **Connected tabs (default):** Hides the hover background on inactive editor tabs. VS Code ignores a theme's hover color for connected editor tabs, so it needs to be set in your settings.

  ```json
  "workbench.colorCustomizations": {
    "[Zenith]": {
      "modernEditorTab.hoverBackground": "#00000000"
    },
    "[Zenith Neutral]": {
      "modernEditorTab.hoverBackground": "#00000000"
    }
  }
  ```

- **Pill tabs:** Highlights the active editor tab (the theme matches it to the editor for connected tabs), adjusts tab colors, and adds a bottom border (omitted from the theme so it doesn't cross the active connected tab).

  ```json
  "workbench.colorCustomizations": {
    "[Zenith]": {
      "modernEditorTab.activeBackground": "#d7efff18",
      "modernEditorTab.activeHoverBackground": "#d7efff1a",
      "editorGroupHeader.border": "#32393e",
      "tab.inactiveForeground": "#99a3ab",
      "tab.unfocusedInactiveForeground": "#99a3ab",
      "panelTitle.inactiveForeground": "#99a3ab",
      "activityBarTop.inactiveForeground": "#99a3ab",
      "modernTab.hoverBackground": "#d7efff11"
    },
    "[Zenith Neutral]": {
      "modernEditorTab.activeBackground": "#ffffff16",
      "modernEditorTab.activeHoverBackground": "#ffffff18",
      "editorGroupHeader.border": "#383838",
      "tab.inactiveForeground": "#a2a2a2",
      "tab.unfocusedInactiveForeground": "#a2a2a2",
      "panelTitle.inactiveForeground": "#a2a2a2",
      "activityBarTop.inactiveForeground": "#a2a2a2",
      "modernTab.hoverBackground": "#ffffff10"
    }
  }
  ```

**Secondary side bar tabs (optional)**

With text labels, the active tab in the secondary side bar sits 1px lower than the divider below it (a VS Code bug; other tab bars are fine). To avoid it, show icons instead of labels:

```json
"workbench.activityBar.location": "top",
"workbench.panel.showLabels": false,
```

**Font**

The font in the screenshot is [JetBrains Mono](https://www.jetbrains.com/lp/mono/) with these settings:

```json
"editor.fontFamily": "JetBrains Mono",
"editor.fontLigatures": true, // If you want ligatures.
"editor.fontSize": 13,

"terminal.integrated.fontFamily": "JetBrains Mono",
"terminal.integrated.fontLigatures": true, // If you want ligatures.
"terminal.integrated.fontSize": 13,
"terminal.integrated.lineHeight": 1.1,
```

**UI elements**

```json
// Tone down the use of colors in Explorer and Editor.
"explorer.decorations.colors": false,
"outline.problems.colors": false,
"workbench.editor.decorations.colors": false,
"editor.bracketPairColorization.enabled": false,

// Extend Editor line highlight into gutter, adjust Scrollbar and resize indicator (Sash) sizes, and align Explorer file icons.
"editor.renderLineHighlight": "all",
"editor.scrollbar.horizontalScrollbarSize": 10,
"editor.scrollbar.verticalScrollbarSize": 10,
"workbench.tree.indent": 18,
"workbench.tree.renderIndentGuides": "none",
"workbench.sash.size": 2,
```

**Extensions**

Apply these if you use the following extensions:

```json
"errorLens.borderRadius": "4px",
"errorLens.margin": "6ch",
"errorLens.messageBackgroundMode": "message",
"errorLens.padding": "1px 4px",

"gitlens.currentLine.fontStyle": "italic",
```

**Other**

[suggested-settings.json](https://github.com/bkuzmanoski/vscode-theme-zenith/blob/main/suggested-settings.json) contains these and other theme- and layout-related settings for easy copy-and-pasting.

## Acknowledgments

The syntax highlighting colors were inspired by the "zenwritten_dark" Ghostty theme ([mbadolato/iTerm2-Color-Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes)) which was in turn taken from [mcchrish/zenbones.nvim](https://github.com/mcchrish/zenbones.nvim).

The file icon theme uses the Seti UI icons ([jesseweed/seti-ui](https://github.com/jesseweed/seti-ui)).

---

Found a bug or have a request? Please [open an issue](https://github.com/bkuzmanoski/vscode-theme-zenith/issues).
