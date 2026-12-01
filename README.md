# Iceberg for Zed

Dark and light themes for [Zed](https://zed.dev), ported from [cocopon/iceberg.vim](https://github.com/cocopon/iceberg.vim).

- Iceberg Dark
- Iceberg Light

Colors and token assignments follow cocopon's official [Iceberg for VS Code](https://github.com/cocopon/vscode-iceberg-theme), adapted to Zed's theme keys.

## Install (local)

1. Clone this repository.
2. In Zed, open the Extensions page, click `Install Dev Extension`, and select the cloned directory.
3. Run `theme selector: toggle` and pick `Iceberg Dark` or `Iceberg Light`.

To follow the system appearance, add this to `settings.json`:

```json
{
  "theme": {
    "mode": "system",
    "dark": "Iceberg Dark",
    "light": "Iceberg Light"
  }
}
```

## License

MIT. The color palette is from iceberg.vim and vscode-iceberg-theme by cocopon (both MIT).
