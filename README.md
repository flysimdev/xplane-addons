# FlySimDev X-Plane add-ons

The list of FlySimDev's X-Plane 12 plugins and liveries that [OrthoStreamXP](https://github.com/flysimdev/OrthoStreamXP) shows on its **Add-ons** page, with a picture for each card.

OrthoStreamXP reads `catalog.json` from this repository's `main` branch at most once an hour. A change here reaches users without a new OrthoStreamXP version.

## Adding an add-on

1. Publish the add-on as a GitHub release of its own repository, with **one `.zip` asset**. OrthoStreamXP installs the zip of the newest full release (no pre-releases or drafts), and the release's tag is the version it shows.
2. Put a picture for its card in `images/`: 1240 × 576, the shape of the card's 408 × 190 frame. For a plugin, make a preview (see [Card previews](#card-previews)). For a livery, its 800 × 450 `*_icon11.png` works too: the card crops a little off its top and bottom.
3. Add an entry to `catalog.json`.

```json
{
  "id": "trimspeedxp",
  "kind": "plugin",
  "name": "TrimSpeedXP",
  "summary": "One or two sentences for the card.",
  "repository": "flysimdev/TrimSpeedXP",
  "folder": "TrimSpeedXP",
  "picture": "images/trimspeedxp-preview.png"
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
| `acf` | Liveries only, optional: the aircraft's `.acf` file name, for example `Cessna_172SP.acf`. OrthoStreamXP then also finds copies of the aircraft in other folders (such as the copy SimCoders' REP makes, `REP - Cessna 172 SP`). The card gets a list for choosing which one the livery goes into, and each copy is installed and updated on its own. |
| `picture` | Optional: a path in this repository (`images/...`) or an `https://` address. OrthoStreamXP keeps each picture it downloads by its address, so **a changed picture needs a new file name**: overwriting the file leaves users with the old one. |

An entry OrthoStreamXP cannot use is skipped and noted in its log. This includes a folder that is a path, a missing `aircraft` for a livery, or a picture that is not HTTPS.

## Card previews

Each plugin's card picture is made from an HTML page in `previews/`, in the same style as FlySimDev's Reddit previews: the plugin's icon and name, its headline, and its real window on a tilted panel. The card shows the picture at about a third of its size, so it carries only large text: no feature lists. The `previews/` folder is kept out of git (`.gitignore`): only the rendered pictures in `images/` are published.

- `previews/preview.css` is the shared style. `previews/<id>.html` is one plugin's page, and `previews/<id>-window.png` its window screenshot (from the plugin's `docs/images`).
- `.\previews\render.ps1` renders every page to `images/<id>-preview.png` with headless Edge. `.\previews\render.ps1 trimspeedxp` renders one.
- A new plugin: copy one of the pages, change its icon, name, headline, subtitle and screenshot, then render it.
- A changed preview: render it under a new name, for example `trimspeedxp-preview-2.png`, and point `picture` at it.

## What the zips must hold

- **Plugin:** the plugin's folder with its `.xpl` files (`TrimSpeedXP/64/win.xpl`, `mac.xpl`, `lin.xpl`, or `win_x64/...`). Loose files at the zip's top, such as the user guide PDF, go into the plugin's folder too.
- **Livery:** the livery's one folder (`Blue/objects/...`), or the livery's files at the zip's top.

## How OrthoStreamXP installs

- The new version is unpacked beside the old folder and then swapped in, so X-Plane never sees half an add-on.
- On a plugin update, files the user made in the plugin's folder (its settings) are kept. The old `.xpl` files are not.
- A plugin X-Plane has loaded can't be replaced or removed while X-Plane runs. The card says so and asks the user to close X-Plane.
- A file `orthostreamxp-addon.json` in the installed folder records the installed version.
