---
title: 'Pedal to the Pecans'
cover title: 'Pedal to the Pecans'
description: 'Learn QGIS with three vector shapefiles. Map squirrel sightings as points, bike routes as lines, and MapPLUTO tax lots as polygons. Combine them in a map of southwest Central Park and export it as a PDF.'
learning objectives:
    - Navigate the QGIS map canvas and manage layers.
    - Recognize point, line, and polygon layers and inspect their attributes.
    - Find and download the three datasets and use the city data dictionary to interpret land-use codes.
    - Style tax lots by category, compose a print layout, and export a PDF.
installations:
    - qgis:
        description: 'Install and open the [QGIS desktop app](https://qgis.org/download/) before the workshop. The walkthrough was tested with QGIS 3.44.'
        required: true
additional readings:
    - '[QGIS training manual on symbology](https://docs.qgis.org/3.44/en/docs/training_manual/basic_map/symbology.html)'
    - '[QGIS training manual on print layouts](https://docs.qgis.org/3.44/en/docs/training_manual/map_composer/map_composer.html)'
    - '[NYC Planning land-use and zoning map](https://zola.planninglabs.nyc/)'
---
# Welcome to QGIS

In this workshop, you’ll learn to use QGIS by mapping Columbus Circle and the southwest corner of Central Park. You’ll work with **vector data**, which uses shapes to represent features on a map. Each shapefile in the workshop stores one type of geometry.

| Geometry | Workshop layer | What it shows |
| --- | --- | --- |
| Points | Central Park squirrel sightings | A dot at each recorded sighting |
| Lines | NYC bike routes | The path of each route segment |
| Polygons | MapPLUTO tax lots | The area inside each lot boundary |

You’ll set up a QGIS project, find and open the layers, and use NYC’s land-use codes to color the tax lots. Then you’ll combine all three layers in a print layout and export a PDF. No prior GIS experience is needed.

# Set up your QGIS project

<style>@import url("https://cdn.jsdelivr.net/gh/GC-DRI/DRI26@6a0fa3123320d04d45575430c6b4cd8498600a2d/styles/pedal-to-the-pecans.css");</style>

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Open QGIS and start a project</p>
    <p class="pecans-path"><kbd>Project</kbd> <span aria-hidden="true">→</span> <kbd>New</kbd></p>
    <p>Create a <strong>Pedal to the Pecans</strong> folder. Choose <strong>Project → Save As</strong> and save <code>intro-qgis.qgz</code> there.</p>
  </li>
  <li>
    <p class="pecans-step-title">Turn on both panels</p>
    <p class="pecans-path"><kbd>View</kbd> <span aria-hidden="true">→</span> <kbd>Panels</kbd></p>
    <ul class="pecans-branches">
      <li><strong>Browser</strong> to find files and basemaps</li>
      <li><strong>Layers</strong> to see, reorder, or hide layers</li>
    </ul>
  </li>
  <li>
    <p class="pecans-step-title">Add OpenStreetMap</p>
    <p class="pecans-path"><kbd>Browser</kbd> <span aria-hidden="true">→</span> <kbd>XYZ Tiles</kbd> <span aria-hidden="true">→</span> <kbd>OpenStreetMap</kbd></p>
    <p>Double-click <strong>OpenStreetMap</strong> to add streets and place names to the map.</p>
    <p>If you see a <strong>Basemaps</strong> group, expand <strong>Basemaps → XYZ / Vector Tiles → OpenStreetMap</strong>, then double-click <strong>Open Street Map</strong>. <a href="https://docs.qgis.org/3.44/en/docs/user_manual/managing_data_source/opening_data.html#using-xyz-tile-services">QGIS guide to XYZ tiles</a></p>
  </li>
  <li>
    <p class="pecans-step-title">Save the project</p>
    <p class="pecans-path"><kbd>Project</kbd> <span aria-hidden="true">→</span> <kbd>Save</kbd></p>
    <p>Keep OpenStreetMap below the data layers as you add them. If tiles are slow to load, continue with the shapefiles and turn the basemap back on later.</p>
  </li>
</ol>

![QGIS main window with the Browser panel above the Layers panel and OpenStreetMap highlighted under XYZ Tiles](/images/intro-to-qgis-2027/qgis-browser-basemap.png)

# Acquire the data

<style>@import url("https://cdn.jsdelivr.net/gh/GC-DRI/DRI26@6a0fa3123320d04d45575430c6b4cd8498600a2d/styles/pedal-to-the-pecans.css");</style>

### Download the workshop shapefiles together

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Download the workshop ZIP</p>
    <p><a href="https://raw.githubusercontent.com/GC-DRI/DRI26/f8e79b713b49e99dbaafe9c49a10a67f05406899/uploads/intro-to-qgis-2027/intro-to-qgis-2027-data.zip">Download all three workshop shapefiles</a></p>
  </li>
  <li>
    <p class="pecans-step-title">Extract the ZIP into your project folder</p>
    <p>Use a <code>data</code> subfolder. Keep each <code>.shp</code> beside its matching <code>.dbf</code>, <code>.shx</code>, <code>.prj</code>, and <code>.cpg</code> files.</p>
    <p>You’ll open <code>squirrel_sightings.shp</code>, <code>bike_routes.shp</code>, and <code>mappluto_midtown.shp</code>.</p>
  </li>
</ol>

The ZIP gives you ready-to-use layers for class. Its bike routes are current Manhattan routes near Central Park. Its MapPLUTO layer is a Midtown extract of the citywide 26v3 release. The included `data-sources.txt` records where all three layers came from.

### Open a shapefile with the Data Source Manager

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Open the Vector tab</p>
    <p class="pecans-path"><kbd>Layer</kbd> <span aria-hidden="true">→</span> <kbd>Add Layer</kbd> <span aria-hidden="true">→</span> <kbd>Add Vector Layer</kbd></p>
  </li>
  <li>
    <p class="pecans-step-title">Choose the shapefile</p>
    <p class="pecans-path"><kbd>Vector</kbd> <span aria-hidden="true">→</span> <kbd>File</kbd> <span aria-hidden="true">→</span> <kbd>Vector Dataset(s) …</kbd> <span aria-hidden="true">→</span> <kbd>Add</kbd></p>
    <p>Click <strong>…</strong>, select a <code>.shp</code> file in your <code>data</code> folder, and click <strong>Add</strong>. The exercises show which layers to open. <a href="https://docs.qgis.org/3.44/en/docs/user_manual/managing_data_source/opening_data.html#loading-a-layer-from-a-file">QGIS guide to opening vector files</a></p>
    <img src="/images/intro-to-qgis-2027/qgis-add-vector.png" alt="QGIS Data Source Manager with Vector selected, the workshop MapPLUTO shapefile in Vector Dataset(s), and the Add button highlighted" />
  </li>
</ol>

### Get the original datasets from the city

#### Squirrel sightings (points)

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Open the source dataset</p>
    <p><a href="https://data.cityofnewyork.us/Environment/2018-Central-Park-Squirrel-Census-Squirrel-Data/vfnx-vebw/about_data">2018 Central Park Squirrel Census on NYC Open Data</a></p>
  </li>
  <li>
    <p class="pecans-step-title">Download the Shapefile</p>
    <p class="pecans-path"><kbd>Export</kbd> <span aria-hidden="true">→</span> <kbd>Download file</kbd> <span aria-hidden="true">→</span> <kbd>Export format</kbd> <span aria-hidden="true">→</span> <kbd>Shapefile</kbd> <span aria-hidden="true">→</span> <kbd>Download</kbd></p>
  </li>
  <li>
    <p class="pecans-step-title">Extract the ZIP and open the point layer</p>
    <p>Open the <code>.shp</code> file in QGIS. The source table records longitude in <code>X</code> and latitude in <code>Y</code>.</p>
  </li>
</ol>

#### Bike routes (lines)

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Open the source dataset</p>
    <p><a href="https://data.cityofnewyork.us/dataset/New-York-City-Bike-Routes/mzxg-pwib/about_data">New York City Bike Routes on NYC Open Data</a></p>
  </li>
  <li>
    <p class="pecans-step-title">Download the Shapefile</p>
    <p class="pecans-path"><kbd>Export</kbd> <span aria-hidden="true">→</span> <kbd>Download file</kbd> <span aria-hidden="true">→</span> <kbd>Export format</kbd> <span aria-hidden="true">→</span> <kbd>Shapefile</kbd> <span aria-hidden="true">→</span> <kbd>Download</kbd></p>
  </li>
  <li>
    <p class="pecans-step-title">Extract the ZIP and open the route layer</p>
    <p>Open the <code>.shp</code> file in QGIS. For current routes in Manhattan, use the layer’s <strong>Filter</strong> to keep <code>status</code> = <strong>Current</strong> and <code>boro</code> = <strong>1</strong>. Zoom to Central Park.</p>
  </li>
</ol>

#### MapPLUTO (polygons)

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Find MapPLUTO on NYC Open Data</p>
    <p>Check the description and the agency that provides the data. <a href="https://data.cityofnewyork.us/City-Government/Primary-Land-Use-Tax-Lot-Output-Map-MapPLUTO-/f888-ni5f">MapPLUTO catalog entry</a></p>
  </li>
  <li>
    <p class="pecans-step-title">Find the shoreline-clipped Shapefile</p>
    <p class="pecans-path"><kbd>Most Recent Release</kbd> <span aria-hidden="true">→</span> <kbd>MapPLUTO</kbd> <span aria-hidden="true">→</span> <kbd>Shoreline Clipped (shp)</kbd> <span aria-hidden="true">→</span> <kbd>Download Files</kbd></p>
    <p><a href="https://www.nyc.gov/content/planning/pages/resources/datasets/mappluto-pluto-change">NYC Planning’s MapPLUTO releases</a></p>
  </li>
  <li>
    <p class="pecans-step-title">Extract the ZIP and open the polygon layer</p>
    <p>Open <code>MapPLUTO.shp</code> in QGIS. Zoom to Columbus Circle to follow the class example with the full citywide layer. <a href="https://s-media.nyc.gov/agencies/dcp/assets/files/zip/data-tools/bytes/mappluto/nyc_mappluto_26v3_shp.zip">Direct citywide MapPLUTO 26v3 ZIP</a></p>
  </li>
</ol>

# One park, two layers

<style>@import url("https://cdn.jsdelivr.net/gh/GC-DRI/DRI26@6a0fa3123320d04d45575430c6b4cd8498600a2d/styles/pedal-to-the-pecans.css");</style>

The **map canvas** is where QGIS draws your map. Use the mouse wheel to zoom and the **Pan Map** tool to move around.

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Add the point and line layers</p>
    <p>Drag <code>squirrel_sightings.shp</code> and <code>bike_routes.shp</code> from the extracted <code>data</code> folder onto the map.</p>
    <p>In <strong>Layers</strong>, place squirrel sightings above bike routes and keep OpenStreetMap at the bottom.</p>
  </li>
  <li>
    <p class="pecans-step-title">Zoom to the park</p>
    <p class="pecans-path"><kbd>Right-click the squirrel layer</kbd> <span aria-hidden="true">→</span> <kbd>Zoom to Layer</kbd></p>
    <p>Zoom out slightly. Toggle the layer checkboxes to compare the dots and lines on their own and together.</p>
  </li>
  <li>
    <p class="pecans-step-title">Inspect one feature from each layer</p>
    <p class="pecans-path"><kbd>Select a layer</kbd> <span aria-hidden="true">→</span> <kbd>Identify Features</kbd> <span aria-hidden="true">→</span> <kbd>Click a point or line</kbd></p>
    <p>Look for sighting ID and fur color in the squirrel layer. Look for the street or facility name in the bike-route layer.</p>
  </li>
  <li>
    <p class="pecans-step-title">Style the two layers</p>
    <p class="pecans-path"><kbd>Double-click a layer</kbd> <span aria-hidden="true">→</span> <kbd>Symbology</kbd></p>
    <p>Increase the squirrel marker <strong>Size</strong> and the bike line <strong>Width</strong>. Use different colors for points and lines, then click <strong>Apply</strong>.</p>
  </li>
</ol>

![QGIS map preview of squirrel sightings as orange points and Manhattan bike routes as blue lines](/images/intro-to-qgis-2027/points-and-lines.png)

The original [Central Park Squirrel Census](https://data.cityofnewyork.us/Environment/2018-Central-Park-Squirrel-Census-Squirrel-Data/vfnx-vebw/about_data) is a table. In the prepared point layer, its longitude (`X`) and latitude (`Y`) locate each sighting. The original [NYC DOT Bicycle Route Layer](https://data.cityofnewyork.us/dataset/New-York-City-Bike-Routes/mzxg-pwib/about_data) stores line geometry. The class shapefile contains existing routes around Central Park in Manhattan.

## Evaluation

Which two statements describe the layers you just loaded? Select all that apply.

:::quiz
- A squirrel point represents a recorded sighting.*
- A bike-route line shows the path of a route segment.*
- The stroke width you choose changes the physical width of the bike lane.
- A shapefile always stores polygons.
:::

# Explore the MapPLUTO polygons

<style>@import url("https://cdn.jsdelivr.net/gh/GC-DRI/DRI26@6a0fa3123320d04d45575430c6b4cd8498600a2d/styles/pedal-to-the-pecans.css");</style>

### Open the workshop subset

:::info
**If QGIS asks you to select a transformation:** In this example, MapPLUTO uses **New York Long Island State Plane (EPSG:2263)** and the OpenStreetMap project uses **Web Mercator (EPSG:3857)**. These are two different projected coordinate systems. Each row in the dialog offers a different way to convert between that same pair. QGIS applies the selected conversion as it draws the map so the tax lots and basemap line up.

For this source and destination, choose the highlighted **NAD83 to WGS 84 (31)** option when it is available, then click **OK**. Its area of use covers New York City, which makes it appropriate for this workshop. If QGIS shows a different pair of coordinate systems, check that the suggested transformation’s area of use includes your study area. QGIS may proceed straight to the map if a transformation is already saved. [QGIS guide to transformations](https://docs.qgis.org/3.44/en/docs/user_manual/working_with_projections/working_with_projections.html)
:::

![QGIS Select Transformation dialog showing New York Long Island State Plane as the source, Web Mercator as the destination, and NAD83 to WGS 84 (31) highlighted in the first row](/images/intro-to-qgis-2027/mappluto-transformation.png)

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Open the tax-lot layer</p>
    <p>Turn off squirrel sightings and bike routes. Drag <code>mappluto_midtown.shp</code> from the extracted <code>data</code> folder into QGIS. The extract uses the original State Plane coordinate system.</p>
  </li>
  <li>
    <p class="pecans-step-title">Zoom in toward Central Park South</p>
    <p class="pecans-path"><kbd>Right-click MapPLUTO</kbd> <span aria-hidden="true">→</span> <kbd>Zoom to Layer</kbd></p>
    <p>Keep a portion of the park and the surrounding blocks in view.</p>
  </li>
  <li>
    <p class="pecans-step-title">Look up a land-use code</p>
    <p class="pecans-path"><kbd>Right-click MapPLUTO</kbd> <span aria-hidden="true">→</span> <kbd>Open Attribute Table</kbd> <span aria-hidden="true">→</span> <kbd>LandUse</kbd></p>
    <p>Choose a code from one row and look up what it means. The <code>BBL</code> field is the tax-lot identifier. <a href="https://s-media.nyc.gov/agencies/dcp/assets/files/pdf/data-tools/bytes/pluto_datadictionary.pdf">PLUTO Data Dictionary</a></p>
  </li>
  <li>
    <p class="pecans-step-title">Close the table and save</p>
    <p class="pecans-path"><kbd>Project</kbd> <span aria-hidden="true">→</span> <kbd>Save</kbd></p>
  </li>
</ol>

### Challenge

Which geometry lets you color the entire area of a tax lot?

:::secret
A polygon. Its boundary encloses an area, so QGIS can fill it with color. A point represents a location and a line follows a path.
:::

# Color tax lots by land use

<style>@import url("https://cdn.jsdelivr.net/gh/GC-DRI/DRI26@6a0fa3123320d04d45575430c6b4cd8498600a2d/styles/pedal-to-the-pecans.css");</style>

The numbers in `LandUse` identify categories. Look up the category names in NYC Planning’s [PLUTO Data Dictionary](https://s-media.nyc.gov/agencies/dcp/assets/files/pdf/data-tools/bytes/pluto_datadictionary.pdf). The RGB values and the 40% transparency in this workshop come from the **Land Uses** section on [page 3 of NYC Planning’s Area Map Standard](https://www.nyc.gov/assets/planning/download/pdf/applicants/applicant-portal/area_map_standard.pdf#page=3).

### How RGB becomes hex

RGB gives the red, green, and blue values as decimal numbers. To write the same color in hex, convert each number to two hexadecimal digits, keep them in red-green-blue order, and add `#`. For example, the city’s Open Space category (`09`) uses RGB `153, 255, 102`. Those numbers become `99`, `FF`, and `66`, so the hex code is `#99FF66`. To see the conversion in QGIS, enter the three RGB numbers in the color dialog and read the **HTML notation** field before adjusting opacity.

### Find the Symbology controls

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Open Layer Properties</p>
    <p class="pecans-path"><kbd>Right-click MapPLUTO</kbd> <span aria-hidden="true">→</span> <kbd>Properties</kbd> <span aria-hidden="true">→</span> <kbd>Symbology</kbd></p>
    <img src="/images/intro-to-qgis-2027/qgis-layer-properties-menu.png" alt="MapPLUTO layer selected with Properties highlighted at the bottom of its right-click menu" />
  </li>
  <li>
    <p class="pecans-step-title">Classify the tax lots</p>
    <p class="pecans-path"><kbd>Categorized</kbd> <span aria-hidden="true">→</span> <kbd>Value: LandUse</kbd> <span aria-hidden="true">→</span> <kbd>Classify</kbd></p>
    <p>Change the renderer from <strong>Single Symbol</strong> to <strong>Categorized</strong>. Set <strong>Value</strong> to <code>LandUse</code>, then click <strong>Classify</strong>.</p>
    <img src="/images/intro-to-qgis-2027/land-use-symbology.png" alt="Layer Properties with Symbology selected, LandUse as the Value, and the Classify button beneath the categories" />
  </li>
</ol>

### Set the fill and opacity

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Open the fill color for open space</p>
    <p class="pecans-path"><kbd>Double-click the swatch for 09</kbd> <span aria-hidden="true">→</span> <kbd>Simple Fill</kbd> <span aria-hidden="true">→</span> <kbd>Fill color</kbd></p>
    <img src="/images/intro-to-qgis-2027/qgis-simple-fill.png" alt="QGIS Symbol Selector with Simple Fill selected and the green Fill color swatch" />
  </li>
  <li>
    <p class="pecans-step-title">Set the color and opacity</p>
    <p>Enter <strong>153, 255, 102</strong> in the RGB fields or <code>#99FF66</code> in <strong>HTML notation</strong>. Set <strong>Opacity</strong> to <strong>60%</strong>. <a href="https://docs.qgis.org/3.44/en/docs/user_manual/introduction/general_tools.html#color-selector">QGIS color selector guide</a></p>
    <img src="/images/intro-to-qgis-2027/qgis-fill-color.png" alt="Open Space fill color dialog showing RGB, HTML notation and 60% opacity" />
  </li>
  <li>
    <p class="pecans-step-title">Repeat for the categories in your subset</p>
    <p>Use the table for each fill color and <strong>Legend</strong> label. Use the final gray row for blank or other values.</p>
    <p class="pecans-path"><kbd>Apply</kbd> <span aria-hidden="true">→</span> <kbd>Check the map and labels</kbd> <span aria-hidden="true">→</span> <kbd>OK</kbd> <span aria-hidden="true">→</span> <kbd>Save project</kbd></p>
  </li>
</ol>

| LandUse | Short legend label | NYC Planning RGB | Equivalent hex |
| --- | --- | --- | --- |
| 01 | One- and two-family homes | `255, 255, 179` | `#FFFFB3` |
| 02 | Walk-up apartments | `255, 235, 138` | `#FFEB8A` |
| 03 | Elevator apartment buildings | `255, 196, 0` | `#FFC400` |
| 04 | Mixed housing and commercial | `255, 153, 102` | `#FF9966` |
| 05 | Commercial and offices | `232, 51, 51` | `#E83333` |
| 06 | Industrial and manufacturing | `171, 89, 201` | `#AB59C9` |
| 07 | Transportation and utilities | `255, 204, 255` | `#FFCCFF` |
| 08 | Public facilities and institutions | `46, 109, 255` | `#2E6DFF` |
| 09 | Open space and recreation | `153, 255, 102` | `#99FF66` |
| 10 | Parking | `170, 170, 170` | `#AAAAAA` |
| 11 | Vacant land | `46, 46, 46` | `#2E2E2E` |
| Blank or other | Unknown or other | `235, 235, 235` | `#EBEBEB` |

## Evaluation

Which renderer should you use to give each land-use category a different color?

:::quiz
- Categorized, because each code names a category.*
- Graduated, because the codes are measurements from low to high.
- Single Symbol, because every tax lot has the same land use.
:::

# Make a layout and export

<style>@import url("https://cdn.jsdelivr.net/gh/GC-DRI/DRI26@6a0fa3123320d04d45575430c6b4cd8498600a2d/styles/pedal-to-the-pecans.css");</style>

### Put all three layers in a map frame

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Show the three layers together</p>
    <p>In the main QGIS window, put <strong>Squirrel sightings</strong> above <strong>Bike routes</strong>, with <strong>Primary land use</strong> (MapPLUTO) below both. Rename the layers so those names carry over to the legend. Turn off the optional basemap for this layout.</p>
  </li>
  <li>
    <p class="pecans-step-title">Focus on Columbus Circle</p>
    <p>Zoom to the round junction just outside the southwest corner of Central Park. Show part of the park and several city blocks. Check that squirrel dots and bike-route lines show above the colored tax lots.</p>
  </li>
  <li>
    <p class="pecans-step-title">Create a print layout</p>
    <p class="pecans-path"><kbd>Project</kbd> <span aria-hidden="true">→</span> <kbd>New Print Layout</kbd></p>
    <p>Name it <strong>Southwest Central Park</strong>. Right-click the layout page, choose <strong>Page Properties</strong>, and set <strong>Letter</strong> and <strong>Landscape</strong>.</p>
    <img src="/images/intro-to-qgis-2027/qgis-new-print-layout.png" alt="QGIS Project menu with New Print Layout highlighted" />
  </li>
  <li>
    <p class="pecans-step-title">Draw a map frame</p>
    <p class="pecans-path"><kbd>Add Item</kbd> <span aria-hidden="true">→</span> <kbd>Add Map</kbd></p>
    <p>Draw the frame on the left. Leave room above for the title, to the right for the legend, and below for credits.</p>
    <p>Use <strong>Move Item Content</strong> to pan or zoom inside the frame. Use <strong>Select/Move Item</strong> to move the frame itself. <a href="https://docs.qgis.org/3.44/en/docs/user_manual/print_layout/overview_layout.html">QGIS guide to the Print Layout</a></p>
    <img src="/images/intro-to-qgis-2027/layout-map-frame.png" alt="QGIS Add Item menu highlighting Add Map, Add Label, Add Legend, Add Scale Bar, and Add North Arrow" />
  </li>
</ol>

### Add a title and legend

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Place the title above the map</p>
    <p class="pecans-path"><kbd>Add Item</kbd> <span aria-hidden="true">→</span> <kbd>Add Label</kbd></p>
    <p>Draw a box above the map. Replace the sample text in <strong>Item Properties → Main Properties</strong> with <strong>Southwest Central Park and Columbus Circle</strong>. If the title wraps, widen the box or reduce the font size.</p>
  </li>
  <li>
    <p class="pecans-step-title">Add the legend on the right</p>
    <p class="pecans-path"><kbd>Add Item</kbd> <span aria-hidden="true">→</span> <kbd>Add Legend</kbd> <span aria-hidden="true">→</span> <kbd>Item Properties</kbd></p>
    <p>Set <strong>Map</strong> to your map frame. To remove extra entries, expand <strong>Legend Items</strong>, clear <strong>Auto update</strong>, select the entry, and click <strong>−</strong>.</p>
  </li>
  <li>
    <p class="pecans-step-title">Check all three symbols</p>
    <p>Look for a dot for <strong>Squirrel sightings</strong>, a line for <strong>Bike routes</strong>, and named color swatches under <strong>Primary land use</strong>. <a href="https://docs.qgis.org/3.44/en/docs/user_manual/print_layout/layout_items/layout_legend.html">QGIS guide to legends</a></p>
    <img src="/images/intro-to-qgis-2027/layout-title-legend.png" alt="Print Layout with the title and legend on the page and the legend’s Item Properties open" />
  </li>
</ol>

### Add a north arrow, scale bar, and sources

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Add a north arrow</p>
    <p class="pecans-path"><kbd>Add Item</kbd> <span aria-hidden="true">→</span> <kbd>Add North Arrow</kbd></p>
    <p>Draw a small box below the legend. Under <strong>Item Properties → Image rotation</strong>, check that <strong>Sync with map</strong> points to your map frame. Add a small <strong>N</strong> above the arrow if it has no letter. <a href="https://docs.qgis.org/3.44/en/docs/user_manual/print_layout/layout_items/layout_image.html#the-north-arrow-item">QGIS guide to north arrows</a></p>
  </li>
  <li>
    <p class="pecans-step-title">Add a scale bar</p>
    <p class="pecans-path"><kbd>Add Item</kbd> <span aria-hidden="true">→</span> <kbd>Add Scale Bar</kbd> <span aria-hidden="true">→</span> <kbd>Item Properties</kbd></p>
    <p>Place it under the arrow, link it to your map frame, and choose <strong>Single Box</strong>.</p>
    <ul class="pecans-branches"><li><strong>Units</strong> — Feet, label <code>ft</code></li><li><strong>Segments</strong> — 0 left, 2 right</li><li><strong>Fixed width</strong> — 500 ft per segment for the example extent</li></ul>
    <p>Adjust the segment width to fit if you changed the zoom. <a href="https://docs.qgis.org/3.44/en/docs/user_manual/print_layout/layout_items/layout_scale_bar.html">QGIS guide to scale bars</a></p>
  </li>
  <li>
    <p class="pecans-step-title">Credit the sources and save</p>
    <p class="pecans-path"><kbd>Add Item</kbd> <span aria-hidden="true">→</span> <kbd>Add Label</kbd></p>
    <p>Below the map, credit <strong>NYC Planning MapPLUTO</strong> with its version from the ZIP’s source notes, the <strong>NYC DOT Bicycle Route Layer</strong>, and the <strong>2018 Central Park Squirrel Census</strong>. Credit <strong>NYC Planning’s Area Map Standard, page 3</strong> for the colors. Save your project.</p>
    <img src="/images/intro-to-qgis-2027/layout-north-arrow-scale.png" alt="Print Layout with the north arrow and scale bar beneath the legend and the scale bar’s Item Properties open" />
  </li>
</ol>

### Export and check the PDF

<ol class="pecans-route" role="list">
  <li>
    <p class="pecans-step-title">Choose a PDF filename</p>
    <p class="pecans-path"><kbd>Layout</kbd> <span aria-hidden="true">→</span> <kbd>Export as PDF</kbd></p>
    <p>Save it as <code>southwest-central-park.pdf</code> in your project folder.</p>
    <img src="/images/intro-to-qgis-2027/qgis-layout-export.png" alt="QGIS Layout menu with Export as PDF highlighted" />
  </li>
  <li>
    <p class="pecans-step-title">Export with the default settings</p>
    <p class="pecans-path"><kbd>PDF Export Options</kbd> <span aria-hidden="true">→</span> <kbd>Save</kbd></p>
    <p>Open the exported file from your project folder. <a href="https://docs.qgis.org/3.44/en/docs/user_manual/print_layout/create_output.html#export-as-pdf">QGIS guide to PDF export</a></p>
    <img src="/images/intro-to-qgis-2027/qgis-pdf-options.png" alt="PDF Export Options dialog showing the default settings and the Save button" />
  </li>
  <li>
    <p class="pecans-step-title">Check the exported map</p>
    <p>Make sure all three layers around Columbus Circle, the title, legend, north arrow, scale bar, and source credits fit on one page. Adjust the layout and export again if something is missing or clipped.</p>
  </li>
</ol>

![Finished one-page map of southwest Central Park and Columbus Circle with all three layers, a title, legend, north arrow, scale bar and sources](/images/intro-to-qgis-2027/land-use-layout.png)

[Download the finished example PDF](https://raw.githubusercontent.com/GC-DRI/DRI26/d4f9883563d962bb165e3893dc599ed7f7ca7a83/uploads/intro-to-qgis-2027/southwest-central-park-example.pdf)

### Challenge

Compare two blocks. Which primary land uses stand out? What might a lot’s primary code leave out?

:::secret
Your answer depends on the blocks you choose. You might see more commercial lots on one street and more apartment buildings on a nearby side street. A primary land-use code summarizes a tax lot, so it can leave out activities on individual floors or in individual buildings. Use the legend and identify a few lots to support your interpretation.
:::

If your map exports early, try adjusting the legend order or comparing two blocks at the same scale. Save the QGIS project so you can return to your layout later.

<div id="pecans-finish">
  <strong>Workshop complete</strong>
  <a href="https://app.dhrift.org/workshops?user=GC-DRI&amp;repo=DRI26&amp;instUser=dhri-curriculum&amp;instRepo=dhrift-site-template">Back to workshops <span aria-hidden="true">→</span></a>
</div>
