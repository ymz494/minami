# 南田南のクジラ法律事務所

打开 [index.html](index.html) 即可离线运行。题库的编辑与导入方式见 [使用说明](使用说明.txt)。

```text
index.html  游戏入口
src/        游戏逻辑和样式
data/       默认题库（questions.js）和导入样例（questions.json）
assets/     角色、道具、特效和素材清单
```

## Lawyer 2D Game Asset Pack

6 character expressions, 6 items, 6 effects. All PNGs are RGBA with transparent backgrounds. Paths in the manifest are relative to the project root.

Characters use a 1024×1024 canvas, nominal body anchor (512, 940), eye line y=490. Render every expression with the same CSS width and height; do not trim PNGs in your build pipeline. The original art has minor pose/silhouette differences. Items and effects use 512×512 canvases and centered visual bounds.

Example: `<img src="assets/characters/lawyer_default.png" width="256" height="256" alt="">`

See `assets/assets.json` for paths, Japanese names and usage.

Source: user-supplied design sheet; individual sprites extracted, background removed, resized and aligned. Neutral expression reconstructed from the surprised pose with a new mouth. Small effects were smoothly redrawn to remove adjacent artwork and preserve transparency. Original mug/newspaper artwork retains its printed lettering.
