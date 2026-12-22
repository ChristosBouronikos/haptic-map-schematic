![Haptic Map Schematic. Two views of Central Square in Larissa, Greece. The A4 diagram groups nearby buildings into hatched blocks and marks green spaces with dots.](assets/haptic-map.svg)

[Central Square, Larissa](https://www.openstreetmap.org/#map=18/39.638265/22.416059) · Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)

**Haptic Map Schematic** turns OpenStreetMap data into A4 tactile maps for blind and low-vision readers. Choose which streets, buildings and landmarks to include, then add a legend in **Greek, Greek Braille or both**.

<p align="center">
  <strong><a href="https://christosbouronikos.github.io/haptic-map-schematic/">Create a tactile map</a></strong> · <a href="#try-it-in-larissa">Try the example</a> · <a href="#ελληνικά" lang="el">Ελληνικά</a>
</p>

## Try it in Larissa

1. **Frame the square.** The app opens in Larissa, Greece. Center the dashed outline on **Κεντρική Πλατεία** (Central Square). Choose **Portrait** and set **Selection coverage** to **330 m**.
2. **Simplify the map.** Keep only **Roads**, **Buildings** and **Parks** selected. Choose **Swell paper**, turn off **Labels** and set **Preview quality** to **Export quality**. Select **Generate schematic**.
3. **Check the A4 preview.** Follow the diagonal paths across the square. If buildings run together, reduce **Building group distance**. Check the legend, then download your map.

<details>
<summary><strong>View the full A4 sheet with its Greek and Braille legend</strong></summary>

![Portrait A4 map of Central Square. Two diagonal paths cross between dotted park areas. The legend shows Πάρκα for parks, Κτίρια for buildings and Δρόμοι for roads, each with Greek Braille.](assets/larissa-a4.svg)

</details>

## Choose a format

- **SVG** keeps the map editable in a vector graphics editor.
- **PDF** puts the map on an A4 page for printing.
- **PNG** gives you an image sized for A4 at 300 dpi for a document or handout.

The downloads use the current preview, including its quality, margins, labels and legend. If you move the map, resize the selection or change feature categories, select **Generate schematic** again to fetch the new data.

For a high-contrast visual map, choose **Low vision high contrast**. For a tactile copy, check the spacing, textures and Braille on a test print with the intended reader.

## Ελληνικά

<div lang="el">

[Ανοίξτε την εφαρμογή](https://christosbouronikos.github.io/haptic-map-schematic/) και επιλέξτε την ελληνική σημαία. Ορίστε την περιοχή στον χάρτη και διαλέξτε ποια στοιχεία θα εμφανίζονται. Στη **Γλώσσα υπομνήματος** επιλέξτε **Ελληνικά και ελληνικό Braille**. Πατήστε **Δημιουργία σχεδίου** και κατεβάστε τον χάρτη σε SVG, PDF ή PNG.

</div>

<details>
<summary><strong>Development and map data</strong></summary>

The app uses React, Vite and Leaflet. From the repository root, install the dependencies and start the development server.

```bash
npm ci
npm run dev
```

Run `npm run build` to create the production site in `dist/`.

The app requests OpenStreetMap features from public Overpass servers. If a request that includes buildings fails, the app retries without them. Try a smaller area if you need building outlines.

</details>

[Report an issue](https://github.com/ChristosBouronikos/haptic-map-schematic/issues) · [HapticRoutes for 3D-printable routes](https://hapticroutes.cbouronikos.com/) · [TactileFloorplans](https://tactilefloorplans.cbouronikos.com/)

---

Created by [Christos Bouronikos](https://github.com/ChristosBouronikos).

<p align="center">
  <a href="mailto:cbouronikos@uth.gr"><img src="assets/email.svg" width="4%" height="20" align="absmiddle" alt="">&#8239;Email</a>&nbsp;
  <a href="https://www.linkedin.com/in/christosbouronikos"><img src="assets/linkedin.svg" width="4%" height="18" align="absmiddle" alt="">&#8239;LinkedIn</a>&nbsp;
  <a href="https://paypal.me/christosbouronikos"><img src="assets/paypal.svg" width="4%" height="20" align="absmiddle" alt="">&#8239;Support&#8239;my&#8239;work</a>
</p>
