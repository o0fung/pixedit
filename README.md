# PixEdit

PixEdit is a layered desktop image editor. Install it, then launch the window with `pix`.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
pix
```

`pix photo.png` opens a file. `python -m pixedit` is the same entry point. `pix --version` prints the version.

The window opens on a start page. New, Open, or a dropped file starts a document. The version sits on the right of the status bar. Help → About PixEdit (the PixEdit menu on macOS) covers file types, Save versus Export, the output folder, plugins, and startup logs. Help → Keyboard shortcuts lists the keys. Each tool button shows its letter, such as Brush (B).

## Editing

Open PNG, JPEG, WebP, TIFF, BMP, GIF, and PDF. A still image is one page. Multi-frame GIF, animated WebP, and TIFF become one page per frame, under one tag. A PDF is one page per sheet, at 72, 144, or 216 DPI.

Paint with the brush, eraser, fill, and shapes. Add text, grade color, crop, and mask (pixelate, blur, solid color, and the other Mask effects). Transform moves, scales, and rotates the selected layers. A selection keeps paint, fill, shapes, and filters inside it.

A page is one canvas. A tag’s layers are drawn on every page that carries that tag, after the page’s own layers, so a header can be shared. The column on the right lists Pages and Tags. Shift-click selects a range of layers in one list.

Save (`Ctrl+S`) writes a `.pix` project. Opening a PNG leaves that file unchanged. Export (`Ctrl+E`) writes a flattened PNG, JPEG, WebP, TIFF, BMP, or GIF of the page on screen, or a PDF of every page. File → Export animated GIF… writes the frames. Those dialogs start in Documents/output/PixEdit until File → Choose output folder… picks another folder.

## Plugins

`register(api)` is the only hook. PixEdit loads the `pixedit.plugins` entry-point group, the shipped example when that entry point is absent, and every `*.py` file in `~/.pixedit/plugins/`. The example adds Filter → Vignette and the Marker tool (`pixedit/plugins/examples/basic.py`). Plugins → Reload plugins picks up a new file. Change the document through `session.commit(...)` so undo works. A plugin that fails to load is skipped.

```toml
[project.entry-points."pixedit.plugins"]
my_plugin = "my_package.module:register"
```

## Code

`pixedit/model.py` holds the document, separate from Qt. `pixedit/session/` applies undoable commands. `pixedit/composite.py` flattens layers, masks, and tags. Tools in `pixedit/tools/` and the window in `pixedit/ui/` call the session.

## Tests

```bash
pytest
pix --check
```

`pytest` covers compositing, layers, pages, tags, paint, and project files. `pix --check` builds the window offscreen and exits. `pix` needs a display (`DISPLAY` or `WAYLAND_DISPLAY` on Linux). Startup failures are written to `~/.pixedit/logs/` (`~/Library/Logs/pixedit` on macOS).

Python 3.10 or newer. PyQt6, Pillow, numpy, pypdfium2, and pytest are listed in both `requirements.txt` and `pyproject.toml`. Change a dependency in both files.
