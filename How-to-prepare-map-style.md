Kothic-JS use [MapCSS](http://wiki.openstreetmap.org/wiki/MapCSS) for map styling. If you want to prepare JS style for your map, follow this instruction.

1. [Get](http://code.google.com/p/kothic/source/browse/#hg%2Fsrc%2Fstyles) (or create) MapCSS file. For example, you have a style file named awesome.mapcss
2. If you want to generate CSS sprite, get all images mentioned in your style to one directory. For example, you put it to `icons/`
3. Run MapCSS to JS converter `python scripts/mapcss_converter.py --mapcss awesome.mapcss --icons icons` 
  * You need https://github.com/Miroff/mapcss-parser to run the converter
4. Upload `awesome.js` and `awesome.png` to your server. 
5. Load `awesome.js` in your HTML page as JavaScript `<script src="awesome.js"></script>`
6. Load CSS sprite `awesome.png` in your Leaflet map initialization code `MapCSS.loadImages("awesome", "awesome.png");`
7. Enjoy your new style. 

