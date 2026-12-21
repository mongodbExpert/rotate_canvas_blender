# Rotate Canvas

Rotate the view of the image in Blender's Image Editor while painting, like in a drawing program.
The image pixels are never rotated or copied. Only the display is rotated, and your strokes are
mapped back so they land under the cursor.

Developed and tested on Blender 5.3.1 (Linux).

## Install
1. Edit > Preferences > Get Extensions.
2. Open the arrow at the top right and choose **Install from Disk...**, then pick the zip.
3. Tick the extension. Restart Blender after installing or updating.

## Use
1. Open an Image Editor, create or open an image, and set the mode to **Paint**.
2. Press **N**, open the **Rotate** tab, and click **Rotated Canvas**.
3. Set the angle with the slider or the -90 / -15 / +15 / +90 buttons. **Reset** returns to 0.

Shortcuts (mouse over the image):
- Ctrl+Left / Ctrl+Right: rotate by 15 degrees
- Ctrl+Up: reset to 0
- Hold R and drag: rotate like turning paper. Hold Shift to snap to 15 degrees. Esc cancels.
- S: eyedropper, sampling the color under the cursor
- Shift+drag: smooth (blur) stroke while rotated
- Ctrl+drag: erase

At 0 degrees the extension steps aside and Blender paints normally.

## Works while rotated
Brush, Blur, Smear, Fill and Mask tools; eyedropper (S); Shift+drag smooth; Ctrl+drag erase;
undo and redo; pan and zoom; brush size matches Blender's own strokes; non-square images;
save and reopen (rotation resets).

## Known limits
- Clone does not work while the view is rotated. Selecting it shows the view unrotated.
- Annotations (blue pen lines) and the UV layout overlay are hidden while rotated. They return at 0 degrees. Nothing is deleted.
- Alt+click is ignored while rotated.
- Rotation is always around the image center, not around the cursor.
- The rotated view may look slightly rougher than Blender's own display. The painted pixels are not affected.
- Not tested: tablet pressure and tilt, symmetry painting, very large images, other operating systems and Blender versions.

## Why these limits exist
Blender extensions are Python only. Python cannot change how the Image Editor draws or how its
tools read the view, so anything Blender draws itself has to be redrawn by the extension.
