```
C:\Users\Quentin\AppData\Roaming\Adobe\CoreSync\plugins\livetype\r
[copy to txtjs/tools/font_export/source_fonts]
ren *.* *.otf
[go to tools/font_export/]
"C:\Program Files (x86)\FontForgeBuilds\bin\fontforge.exe" -script convert.pe ../source_fonts/*.otf (convert fonts to SVG)
mv ../source_fonts/*.svg ../svgff (move SVGs to input directory)
[go to tools/]
python font_export/main.py (process SVGs)
```

```
"C:\Program Files (x86)\FontForgeBuilds\bin\fontforge.exe" -script convert.pe source_fonts/servus-slab.otf
mv source_fonts\servus-slab.svg svgff\
[hand-edit SVG file in svgff/ (see below)]
python font_export/main.py (process SVGs)
```

Digit glyph names

- `.lf`: proportional lining
- `.tf`: tabular lining
- `.tosf`: tabular old-style
- `.numr`: au dessus du symbole de fraction
- `.dnom`: en dessous du symbole de fraction
- `.numr.lf`: au dessus du symbole de fraction / tabular lining
- `.dnom.lf`: en dessous du symbole de fraction / tabular lining
- `.sc`: small caps

How to get what we want

- Comment `<glyph glyph-name="*" unicode="*"` with name in: zero, one, two, three, etc.
- Copy `<glyph glyph-name="*.lf"`
- Rename to `<glyph glyph-name="*"` (remove `.lf`)
- Add `unicode="*"`

```
unicode="0"
unicode="1"
unicode="2"
unicode="3"
unicode="4"
unicode="5"
unicode="6"
unicode="7"
unicode="8"
unicode="9"
```

Stylistic Sets
- ss01 — Stylistic Set 01
- ss02 — Stylistic Set 02
- ss03 — Stylistic Set 03

Replace a/g/y chars:
- Comment or remove all <glyph glyph-name="a/g/y
- Comment or remove all <glyph glyph-name="a/g/y*.ss01
- Duplicate all <glyph glyph-name="a/g/y*.ss01 and rename them without ".ss01"
- Add their [unicode] attribute