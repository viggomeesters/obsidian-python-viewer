# Local install

Build the plugin and install only the runtime files:

```bash
npm install
npm run build
mkdir -p "<vault>/.obsidian/plugins/python-viewer"
cp main.js manifest.json styles.css "<vault>/.obsidian/plugins/python-viewer/"
```

Replace `<vault>` with the path to your vault. Then enable `python-viewer` in `.obsidian/community-plugins.json` or through the Community plugins settings screen.
