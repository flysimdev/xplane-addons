# FlySimDev X-Plane add-ons

The list of FlySimDev's X-Plane 12 plugins and liveries that [OrthoStreamXP](https://github.com/flysimdev/OrthoStreamXP) shows on its **Add-ons** page, with a picture for each card.

OrthoStreamXP reads `catalog.json` from this repository's `main` branch at most once an hour. A change here reaches users without a new OrthoStreamXP version.

## Adding an add-on

1. Publish the add-on as a GitHub release of its own repository, with **one `.zip` asset**. OrthoStreamXP installs the zip of the newest full release (no pre-releases or drafts), and the release's tag is the version it shows.
2. Put a picture for its card in `images/`. A wide screenshot, about 800 px wide, works best. The card shows the top of it in a 408 × 190 frame.
3. Add an entry to `catalog.json`.

```json
{
  "id": "trimspeedxp",
  "kind": "plugin",
  "name": "TrimSpeedXP",
  "summary": "One or two sentences for the card.",
  "repository": "flysimdev/TrimSpeedXP",
  "folder": "TrimSpeedXP",
  "picture": "images/trimspeedxp.png"
}
```

| Field | What it is |
|---|---|
| `id` | A unique name for the entry: lower case letters, digits, `-`, `_` and `.`. Never change it once it is published. |
| `kind` | `plugin` or `livery`. |
| `name` | The card's title. |
| `summary` | The card's text. |
| `repository` | `owner/name` of the GitHub repository whose releases hold the zip. |
| `folder` | The folder the add-on is installed as: a plugin in `X-Plane 12\Resources\plugins\<folder>`, a livery in `<aircraft>\liveries\<folder>`. |
| `aircraft` | Liveries only: the aircraft's folder under `X-Plane 12\Aircraft`, for example `Laminar Research/Cessna 172 SP`. The card asks for the aircraft when it is not installed. |
| `picture` | Optional: a path in this repository (`images/...`) or an `https://` address. |

An entry OrthoStreamXP cannot use is skipped and noted in its log. This includes a folder that is a path, a missing `aircraft` for a livery, or a picture that is not HTTPS.

## What the zips must hold

- **Plugin:** the plugin's folder with its `.xpl` files (`TrimSpeedXP/64/win.xpl`, `mac.xpl`, `lin.xpl`, or `win_x64/...`). Loose files at the zip's top, such as the user guide PDF, go into the plugin's folder too.
- **Livery:** the livery's one folder (`Blue/objects/...`), or the livery's files at the zip's top.

## How OrthoStreamXP installs

- The new version is unpacked beside the old folder and then swapped in, so X-Plane never sees half an add-on.
- On a plugin update, files the user made in the plugin's folder (its settings) are kept. The old `.xpl` files are not.
- A plugin X-Plane has loaded can't be replaced or removed while X-Plane runs. The card says so and asks the user to close X-Plane.
- A file `orthostreamxp-addon.json` in the installed folder records the installed version.
