# Lawyer 2D Game Asset Pack

6 character expressions, 6 items, 6 effects. All PNGs are RGBA with transparent backgrounds. Paths are relative to this directory.

Characters use a 1024×1024 canvas, nominal body anchor (512, 940), eye line y=490. Render every expression with the same CSS width and height; do not trim PNGs in your build pipeline. The original art has minor pose/silhouette differences. Items and effects use 512×512 canvases and centered visual bounds.

Example: `<img src="assets/characters/lawyer_default.png" width="256" height="256" alt="">`

Load `assets.json` to enumerate paths, Japanese names and usage. Serve the directory over HTTP for fetch().

Source: user-supplied design sheet; individual sprites extracted, background removed, resized and aligned. Neutral expression reconstructed from the surprised pose with a new mouth. Small effects were smoothly redrawn to remove adjacent artwork and preserve transparency. Original mug/newspaper artwork retains its printed lettering.
