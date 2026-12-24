<div align="center">
  <img src=".github/icon.svg" width="90" alt="">
  <h1>Petkit Card</h1>
  <p>A Home Assistant card for Petkit litter boxes, feeders and water fountains.</p>
  <p><a href="https://github.com/afnizarnur/petkit-card/issues">Issues</a></p>
</div>

## Install

1. Build the card. You need Node.js:

```bash
git clone https://github.com/afnizarnur/petkit-card.git
cd petkit-card
npm install
npm run build
```

2. Copy `dist/petkit-card.js` into your `config/www` folder.
3. Add it to `configuration.yaml`:

```yaml
frontend:
  extra_module_url:
    - /local/petkit-card.js
```

4. Restart Home Assistant.

## Use

Add the card to your dashboard:

```yaml
type: custom:petkit-card
device_type: litter_box
device_prefix: litter_box
title: My Litter Box
```

| Option | Default | What it does |
| :-- | :-- | :-- |
| `device_type` | Required | `litter_box`, `feeder` or `water_fountain` |
| `device_prefix` | Required | The start of your Petkit entity names, such as `litter_box` |
| `title` | Petkit Device | The title on the card |

## What it shows

**Litter box**

- Device status, litter level, usage statistics and deodorant status
- Controls for power, auto-clean and light
- Buttons to scoop and deodorize by hand
- Warnings for a full waste bin, low litter and low deodorizer

**Coming soon**

- **Feeder:** status, food level, feeding schedule, manual feed and power
- **Water fountain:** status, water level, filter life, pump speed and power

## Develop

```bash
npm install
npm run watch
```

This serves the card at `http://localhost:5001/petkit-card.js`. Add that address in Home Assistant under Edit Dashboard → Manage Resources → Add Resource, as a JavaScript Module. In YAML mode, add it to `ui-lovelace.yaml`:

```yaml
resources:
  - url: http://localhost:5001/petkit-card.js
    type: module
```

Issues and pull requests are welcome.

## License

[MIT](LICENSE) © [Afnizar Nur Ghifari](https://afnizarnur.com)
