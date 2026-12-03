GitHub Pages upload instructions

1. Extract this ZIP.
2. Upload index.html and the entire vendor folder to the root of the GitHub game repository. Keep the folder named vendor next to index.html.
3. Replace the old index.html and commit the change.

The website loads Webduino libraries from ./vendor on the same GitHub Pages site.
Button mapping: A decreases by 1, B increases by 1, A+B confirms.
The default board setting is V1. For Web:Bit V2, change const webBitVersion = "V1"; to "V2" in index.html.
