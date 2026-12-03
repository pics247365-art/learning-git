# puzzle-roxy.html

Single self-contained file, no deps. 8×8 grid (64 pieces) cut from an embedded base64 JPEG.
Tap a piece (gold outline), tap another to swap. "📷 תמונה שלי" replaces the image from the device gallery.

## Replacing Roxy's photo
`base64 -w 0 photo.jpg`, then replace the string in `const B64="..."` (line 136, ~307K chars).
Edit with a script (e.g. python/sed on that one line). Never Read or Grep-print that line.
