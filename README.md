# PixEdit

Layered desktop image editor.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
pix
```

| Command | Result |
| --- | --- |
| `pix` | Open the editor. The window starts empty. |
| `pix photo.png` | Open that file. Dropping a file does the same. |
| `python -m pixedit` | Same as `pix`. |
| `pix --version` | Print the version. It also sits on the right of the status bar. |
| `pix --check` | Build the window offscreen and exit. |
| `pytest` | Run the tests. |

Help → About PixEdit (the PixEdit menu on macOS) and Help → Keyboard shortcuts hold the longer notes. A tool button shows its letter, such as Brush (B).

## Open and save

| Action | Result |
| --- | --- |
| Open a still image | One page. PNG, JPEG, WebP, TIFF, BMP, or GIF. |
| Open a multi-frame GIF, animated WebP, or TIFF | One page per frame, under one tag. |
| Open a PDF | One page per sheet, at 72, 144, or 216 DPI. |
| Save (`Ctrl+S`) | A `.pix` project. |
| Export (`Ctrl+E`) | A flattened PNG, JPEG, WebP, TIFF, BMP, or GIF of the page on screen, or a PDF of every page. |
| Export animated GIF | One frame per page. |

Open, Place, Save, and Export start in `Documents/output/PixEdit`. File → Choose output folder… changes that folder.

## Editing

| Term | Meaning |
| --- | --- |
| Page | One canvas, listed under Pages. |
| Tag | Layers drawn on every page that carries the tag, after that page's own layers. A shared header is a tag. |
| Tools | Hand, Transform, Zoom, Select, brush, eraser, fill, shape, text, color, crop, mask. |
| Selection | Keeps paint, fill, shapes, and filters inside it. Shift-click selects a range of layers in one page or one tag. |

## Plugins

A plugin exposes `register(api)`.

| Source | What loads |
| --- | --- |
| `pixedit.plugins` entry points | Installed plugins. |
| `pixedit/plugins/examples/basic.py` | Shipped example, when that entry point is missing. Adds Filter → Vignette and Marker. |
| `~/.pixedit/plugins/*.py` | Your plugins. |

Plugins → Reload plugins picks up a new file. Call `session.commit(...)` so undo works.

```toml
[project.entry-points."pixedit.plugins"]
my_plugin = "my_package.module:register"
```

## Code

| Path | Role |
| --- | --- |
| `pixedit/model.py` | The document, independent of Qt. |
| `pixedit/session/` | Undoable edits. |
| `pixedit/composite.py` | Flattens layers, masks, and tags. |
| `pixedit/tools/`, `pixedit/ui/` | Tools and the window. They call the session. |

`pix` needs a display (`DISPLAY` or `WAYLAND_DISPLAY` on Linux). Startup logs go to `~/.pixedit/logs/` (`~/Library/Logs/pixedit` on macOS). Python 3.10 or newer. Dependencies are listed in both `requirements.txt` and `pyproject.toml`; change one in both files.
