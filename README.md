<div align="center">

# Router Studio 2.1.0 — Free Online CNC Software, G-code Generator & GRBL Controller

**CNC design, CAM & GRBL control in the browser · Tarayıcıda CNC tasarım, CAM ve GRBL kontrol · CNC-Entwurf, CAM & GRBL-Steuerung im Browser**

V-carving · V-inlay · 3D carving (STL / OBJ / 3MF / photo) · DXF / SVG cutting & pockets · PCB milling from Gerber · 3D simulation · Web Serial GRBL sender

[🇬🇧 Open the app](https://fixral3d.github.io/cnc-controller/en/) · [🇹🇷 Programı aç](https://fixral3d.github.io/cnc-controller/) · [🇩🇪 App öffnen](https://fixral3d.github.io/cnc-controller/de/)

![Version](https://img.shields.io/badge/version-2.1.0-ffb020) ![Price](https://img.shields.io/badge/price-free-3ee08f) ![Carve limit](https://img.shields.io/badge/carve%20limit-none-3ee08f) ![GRBL](https://img.shields.io/badge/GRBL-1.1-7cc0ff) ![FluidNC](https://img.shields.io/badge/FluidNC-compatible-7cc0ff) ![Browser](https://img.shields.io/badge/Chrome%20%7C%20Edge-Web%20Serial-lightgrey) ![Languages](https://img.shields.io/badge/languages-EN%20%7C%20TR%20%7C%20DE-lightgrey)

</div>

---

## English

**Router Studio** is free CNC software that runs in your browser, with no carve limit and no installation. Design shapes
and text, V-carve signs and make V-inlays, carve 3D models (STL, OBJ, 3MF) and photos, cut and pocket DXF/SVG drawings or
mill PCBs from Gerber files; simulate the toolpath in 3D and stream the G-code to your GRBL machine (Arduino CNC Shield,
3018 / 3040 / 6040 routers, FluidNC) over Web Serial. A free Easel and Carbide Create alternative for hobby and small-shop CNC.

### Features

- **Design editor:** rectangles, circles, polygons, stars, hearts; multi-line text in 6 fonts; freehand drawing, point editing, offset, union / subtract / intersect, align, duplicate, undo / redo
- **V-carving:** sharp-corner lettering and logos, flat-floor clearing with a second bit, V-inlay plugs (mirrored, start depth)
- **Pockets & profiles:** on-line, outside, inside (with tabs), offset and angled raster pockets, textured pocket floors, ramped plunges, climb / conventional
- **3D carving:** STL / OBJ / 3MF and photo reliefs; flat-end roughing + ball-nose finishing (X, Y, X+Y), molds, cut the part free
- **PCB milling:** Gerber RS-274X and Excellon; multi-pass isolation routing, drilling, board outline with tabs, auto-mirrored bottom copper
- **Layout & apps:** nesting, fill the stock, tiling; box maker (finger joints), gear generator (involute), maze, honeycomb, hole grid, radial array, dog-bone corners
- **Simulation:** 2D preview and three.js 3D material-removal simulation built from the exact G-code that will be sent
- **Machine control (GRBL 1.1):** DRO, jogging, homing with per-axis direction, hard / soft limits, XY / Z zero with the paper method, Z probe, auto-level height map, frame the job, feed & spindle override, resume from line, spindle (M3 / M5) and probe card, machine profiles, park position
- **Machine station:** drag-and-drop the control cards, move them between columns, show / hide, reset layout
- **Accounts (optional):** your project, machine profiles, bit library and layout follow you to every browser you sign in on
- **Volt, the assistant:** a 3D CNC spindle robot with an LCD face — guided tour, reacts to the machine (running, alarm, done), jog its Z with the mouse wheel, long-press to watch it probe Z0

[User guide](https://fixral3d.github.io/cnc-controller/en/guide.html)

### FAQ

**Is it free?** Yes — free, with no carve limit and no watermark.
**Do I need to install anything?** No. Open the page in Chrome or Edge; G-code download works in every browser.
**Which machines does it support?** GRBL 1.1 controllers (Arduino Uno + CNC Shield V3, 3018 desktop routers and similar) over USB; GRBL-ESP32 / FluidNC compatible G-code. You can also download .nc files for Candle or UGS.
**Can it make G-code from STL, DXF, SVG, Gerber or a photo?** Yes, all of them, plus V-carving and V-inlays.
**Do my files get uploaded?** No. Design files stay on your computer; only signed-in users' settings are synced to their account.

## Türkçe

**Router Studio**, tarayıcıda çalışan, kesim sınırı olmayan ücretsiz bir CNC programıdır. Şekil ve metin tasarlayın,
V oyma ile tabela yapın ve V kakma tıpası üretin, 3D modelleri (STL, OBJ, 3MF) ve fotoğrafları oyun, DXF/SVG çizimleri
kesin ve cep açın ya da Gerber dosyalarından PCB kazıyın; işi 3D simüle edin ve G-code'u Web Serial ile GRBL makinenize
(Arduino CNC Shield, 3018 / 3040 / 6040 router, FluidNC) gönderin. Kurulum yok — dosyalarınız bilgisayarınızdan çıkmaz.

- Tasarım editörü, V oyma ve V kakma, cep ve dış / iç kesim, desenli taban, 3D ve fotoğraf rölyef oyma, PCB izolasyon
- Nesting, kutu yapıcı, dişli, labirent, petek, delik dizisi; 3D talaş simülasyonu
- GRBL kontrol: eksen başına home yönü, limitler, Z probu, auto-level, besleme / devir ayarı, satırdan devam, mil kontrolü
- Sürükle-bırak makine kartları, isteğe bağlı hesap ile her cihazda aynı ayarlar, CNC mil robotu asistan "Volt"

[Kullanım rehberi](https://fixral3d.github.io/cnc-controller/rehber.html)

## Deutsch

**Router Studio** ist kostenlose CNC-Software im Browser, ohne Fräslimit und ohne Installation. Formen und Text
entwerfen, Schilder per V-Carving fräsen und V-Inlays herstellen, 3D-Modelle (STL, OBJ, 3MF) und Fotos fräsen,
DXF/SVG-Zeichnungen schneiden und ausräumen oder Platinen aus Gerber-Dateien fräsen; den Werkzeugweg in 3D simulieren und
den G-Code per Web Serial an Ihre GRBL-Maschine (Arduino CNC Shield, 3018 / 3040 / 6040, FluidNC) senden.

- Entwurfseditor, V-Carving und V-Inlays, Taschen und Konturen, texturierte Böden, 3D- und Foto-Reliefs, Platinenfräsen
- Nesting, Kistengenerator, Zahnrad, Labyrinth, Wabenmuster, Lochraster; 3D-Simulation mit Materialabtrag
- GRBL-Steuerung: Referenzfahrt je Achse, Endschalter, Z-Taster, Auto-Level, Vorschub-/Drehzahl-Override, ab Zeile fortsetzen
- Verschiebbare Maschinenkarten, optionales Konto für dieselben Einstellungen auf jedem Gerät, Assistent „Volt“

[Anleitung](https://fixral3d.github.io/cnc-controller/de/guide.html)

---

### Keywords · Anahtar kelimeler · Schlüsselwörter

online cnc software, free cnc software, cnc design software, cnc cam software, g-code generator, gcode generator,
v-carve, v-carving software, v-carve inlay, cnc sign making, text engraving, 3d cnc carving, stl to gcode, obj to gcode,
3mf to gcode, image to gcode, photo relief carving, heightmap, pocket milling, nesting, box maker, finger joint box,
gear generator, pcb milling, pcb isolation routing, gerber to gcode, excellon drilling, dxf to gcode, svg to gcode,
grbl controller, grbl sender, web serial cnc, fluidnc, grbl-esp32, arduino cnc shield, 3018 cnc, 3040 cnc, 6040 cnc,
desktop cnc router, z probe, auto-level, homing, limit switch, easel alternative, carbide create alternative,
online cnc programı, ücretsiz cnc programı, cnc tasarım programı, g-code oluşturucu, v oyma, v kakma, tabela yapımı,
3d oyma, pcb kazıma, grbl kontrol programı, kostenlose cnc software, cnc entwurf, schilder fräsen, platinen fräsen,
gerber zu gcode, grbl steuerung

**Topics:** cnc · cnc-router · cam · gcode · gcode-generator · grbl · grbl-controller · grbl-sender · fluidnc · v-carve ·
engraving · cnc-milling · pcb-milling · gerber · excellon · dxf · svg · stl · 3d-carving · heightmap · nesting ·
web-serial · threejs · arduino-cnc-shield · 3018 · maker · woodworking · easel-alternative

<sub>Requires Chrome or Edge for machine control (Web Serial). G-code download works in every browser. · Contact: erdem.erciyas@gmail.com</sub>
