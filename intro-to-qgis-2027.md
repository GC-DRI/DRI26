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

<style>@import url("https://cdn.jsdelivr.net/gh/GC-DRI/DRI26@897079f50488037b58362ffdf1f2edfd4c1c59a0/styles/pedal-to-the-pecans.css");</style>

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

### Download the workshop shapefiles together

1. [Download all three workshop shapefiles in one ZIP](https://raw.githubusercontent.com/GC-DRI/DRI26/f8e79b713b49e99dbaafe9c49a10a67f05406899/uploads/intro-to-qgis-2027/intro-to-qgis-2027-data.zip).
2. Extract the ZIP into a `data` subfolder inside your project folder. You’ll open `squirrel_sightings.shp`, `bike_routes.shp`, and `mappluto_midtown.shp` in the next exercises. Keep each `.shp` file next to its matching `.dbf`, `.shx`, `.prj`, and `.cpg` files so QGIS can read the geometry, attributes, and projection.

The ZIP gives you ready-to-use layers for class. Its bike routes are current Manhattan routes near Central Park. Its MapPLUTO layer is a Midtown extract of the citywide 26v3 release. The included `data-sources.txt` records where all three layers came from.

If you prefer to browse for a file in QGIS, choose **Layer → Add Layer → Add Vector Layer**. In the **Vector** tab, choose **File**, click **…** beside **Vector Dataset(s)**, select a `.shp` file from your `data` folder, and click **Add**. The exercises below show when to open each layer. [QGIS guide to opening vector files](https://docs.qgis.org/3.44/en/docs/user_manual/managing_data_source/opening_data.html#loading-a-layer-from-a-file)

![QGIS Data Source Manager with Vector selected, the workshop MapPLUTO shapefile in Vector Dataset(s), and the Add button highlighted](/images/intro-to-qgis-2027/qgis-add-vector.png)

### Get the original datasets from the city

**Squirrel sightings (points)**

1. Open the [2018 Central Park Squirrel Census dataset](https://data.cityofnewyork.us/Environment/2018-Central-Park-Squirrel-Census-Squirrel-Data/vfnx-vebw/about_data) on NYC Open Data.
2. Click **Export → Download file**. In **Export format**, select **Shapefile** and click **Download**.
3. Extract the ZIP and open its `.shp` file in QGIS. It contains the point locations. The source table also records longitude in `X` and latitude in `Y`.

**Bike routes (lines)**

1. Open the [New York City Bike Routes dataset](https://data.cityofnewyork.us/dataset/New-York-City-Bike-Routes/mzxg-pwib/about_data) on NYC Open Data.
2. Click **Export → Download file**. In **Export format**, select **Shapefile** and click **Download**.
3. Extract the ZIP and open its `.shp` file in QGIS. The citywide download includes current and historic routes. To focus on current routes in Manhattan, use the layer’s **Filter** to keep records where `status` is **Current** and `boro` is **1**, then zoom to Central Park.

**MapPLUTO (polygons)**

1. Search NYC Open Data for **MapPLUTO** to see the dataset description and the agency that provides it. [MapPLUTO catalog entry](https://data.cityofnewyork.us/City-Government/Primary-Land-Use-Tax-Lot-Output-Map-MapPLUTO-/f888-ni5f)
2. Open NYC Planning’s download page. Under **Most Recent Release → MapPLUTO**, find **MapPLUTO - Shoreline Clipped (shp)** and click its **Download Files** link. [NYC Planning’s MapPLUTO releases](https://www.nyc.gov/content/planning/pages/resources/datasets/mappluto-pluto-change)
3. Extract the ZIP and open `MapPLUTO.shp` in QGIS. To follow the class example with the full citywide layer, zoom to Columbus Circle. [Direct citywide MapPLUTO 26v3 ZIP](https://s-media.nyc.gov/agencies/dcp/assets/files/zip/data-tools/bytes/mappluto/nyc_mappluto_26v3_shp.zip)

# One park, two layers

The **map canvas** is where QGIS draws your map. Use the mouse wheel to zoom and the **Pan Map** tool to move around.

1. Drag `squirrel_sightings.shp` and `bike_routes.shp` from the extracted `data` folder into QGIS. In the Layers panel, place the squirrel layer above the bike routes so the points draw on top. Keep OpenStreetMap at the bottom.
2. Right-click the squirrel layer and choose **Zoom to Layer**. Zoom out slightly to see the bike routes around the park. Use each layer’s checkbox to see it by itself and then see the two together.
3. Select the squirrel layer, choose **Identify Features** and click one point. Look at its sighting ID and fur color. Select the bike-route layer, click a line segment and look for its street or facility name.
4. Double-click the squirrel layer, open **Symbology**, and increase the marker **Size**. Open **Symbology** for the bike layer and increase the line **Width** slightly. Give the lines a different color from the points. Use **Apply** to see what each change does.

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

### Open the workshop subset

:::info
**If QGIS asks you to select a transformation:** In this example, MapPLUTO uses **New York Long Island State Plane (EPSG:2263)** and the OpenStreetMap project uses **Web Mercator (EPSG:3857)**. These are two different projected coordinate systems. Each row in the dialog offers a different way to convert between that same pair. QGIS applies the selected conversion as it draws the map so the tax lots and basemap line up.

For this source and destination, choose the highlighted **NAD83 to WGS 84 (31)** option when it is available, then click **OK**. Its area of use covers New York City, which makes it appropriate for this workshop. If QGIS shows a different pair of coordinate systems, check that the suggested transformation’s area of use includes your study area. QGIS may proceed straight to the map if a transformation is already saved. [QGIS guide to transformations](https://docs.qgis.org/3.44/en/docs/user_manual/working_with_projections/working_with_projections.html)
:::

![QGIS Select Transformation dialog showing New York Long Island State Plane as the source, Web Mercator as the destination, and NAD83 to WGS 84 (31) highlighted in the first row](/images/intro-to-qgis-2027/mappluto-transformation.png)

1. Turn off the squirrel and bike-route layers. Drag `mappluto_midtown.shp` from the extracted `data` folder into QGIS. The MapPLUTO layer uses the original State Plane coordinate system.
2. Right-click the new layer and choose **Zoom to Layer**. Zoom in toward the blocks southwest of Central Park, leaving a portion of the park in view.
3. Right-click the layer and choose **Open Attribute Table**. Find `LandUse`. Look up one row’s value in the dictionary to see what it means. The row also has a tax-lot identifier (`BBL`). [PLUTO Data Dictionary](https://s-media.nyc.gov/agencies/dcp/assets/files/pdf/data-tools/bytes/pluto_datadictionary.pdf)
4. Close the table and save your QGIS project.

### Challenge

Which geometry lets you color the entire area of a tax lot?

:::secret
A polygon. Its boundary encloses an area, so QGIS can fill it with color. A point represents a location and a line follows a path.
:::

# Color tax lots by land use

The numbers in `LandUse` identify categories. Look up the category names in NYC Planning’s [PLUTO Data Dictionary](https://s-media.nyc.gov/agencies/dcp/assets/files/pdf/data-tools/bytes/pluto_datadictionary.pdf). The RGB values and the 40% transparency in this workshop come from the **Land Uses** section on [page 3 of NYC Planning’s Area Map Standard](https://www.nyc.gov/assets/planning/download/pdf/applicants/applicant-portal/area_map_standard.pdf#page=3).

### How RGB becomes hex

RGB gives the red, green, and blue values as decimal numbers. To write the same color in hex, convert each number to two hexadecimal digits, keep them in red-green-blue order, and add `#`. For example, the city’s Open Space category (`09`) uses RGB `153, 255, 102`. Those numbers become `99`, `FF`, and `66`, so the hex code is `#99FF66`. To see the conversion in QGIS, enter the three RGB numbers in the color dialog and read the **HTML notation** field before adjusting opacity.

### Find the Symbology controls

1. In the **Layers** panel, right-click the MapPLUTO layer and choose **Properties**. Choose **Symbology** in the left sidebar of the dialog.
2. Change **Single Symbol** to **Categorized**. Set **Value** to `LandUse` and click **Classify**.

![QGIS Layers panel with the MapPLUTO layer selected and Properties highlighted at the bottom of its right-click menu](/images/intro-to-qgis-2027/qgis-layer-properties-menu.png)

![QGIS Layer Properties with Symbology selected on the left, Categorized and LandUse at the top, and Classify below the list](/images/intro-to-qgis-2027/land-use-symbology.png)

### Set the fill and opacity

1. In the list of categories, double-click the swatch next to `09`. In **Symbol Selector**, select **Simple Fill** and open the **Fill color** swatch.

   ![QGIS Symbol Selector with Simple Fill selected and the green Fill color swatch below the symbol layer type](/images/intro-to-qgis-2027/qgis-simple-fill.png)

2. Enter the three decimal values in the **RGB** fields, or paste the equivalent hex value into **HTML notation**. Both inputs give the same fill color at the same opacity. Set **Opacity** to **60%** to match the city's 40% transparency. [QGIS color selector guide](https://docs.qgis.org/3.44/en/docs/user_manual/introduction/general_tools.html#color-selector)

   ![QGIS fill color dialog for Open Space showing the red, green, and blue fields, HTML notation and opacity](/images/intro-to-qgis-2027/qgis-fill-color.png)

3. Repeat for the categories in your subset and edit their **Legend** labels using the table. Use the final gray row for blank or other values. Click **Apply**, check the map and labels, then click **OK** and save.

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

### 1. Put all three layers in a map frame

1. In the main QGIS window, turn on all three data layers. Drag **Squirrel sightings** to the top, **Bike routes** under it, and **MapPLUTO** below both. Rename the layers in the **Layers** panel so these names carry over to your legend. Use **Primary land use** for MapPLUTO. If you added the optional basemap, switch it off for this example.
2. Pan and zoom to **Columbus Circle**, the round junction just outside the southwest corner of Central Park. Keep some of the park and several surrounding city blocks in view. Check that you can see the squirrel dots and bike-route lines over the colored tax lots.
3. Choose **Project → New Print Layout**. Name it **Southwest Central Park**. In the print layout window, right-click the page and choose **Page Properties**. Set the page to **Letter** and **Landscape**.

   ![QGIS main window with the Project menu open and New Print Layout highlighted](/images/intro-to-qgis-2027/qgis-new-print-layout.png)

4. Choose **Add Item → Add Map** and drag out a frame on the left. Leave room above it for the title, to the right for the legend, and below for credits. Use **Move Item Content** to pan or zoom the map inside the frame. Use **Select/Move Item** to reposition the frame itself. [QGIS guide to the Print Layout](https://docs.qgis.org/3.44/en/docs/user_manual/print_layout/overview_layout.html)

   ![QGIS Print Layout with the Add Item menu open and Add Map, Add Label, Add Legend, Add Scale Bar, and Add North Arrow highlighted](/images/intro-to-qgis-2027/layout-map-frame.png)

### 2. Add a title and legend

1. Choose **Add Item → Add Label** and draw a box above the map. In **Item Properties → Main Properties**, replace the sample text with **Southwest Central Park and Columbus Circle**. Use the font controls to make the title prominent. If the text wraps, widen the label box or reduce the font size.
2. Choose **Add Item → Add Legend** and place it to the right of the map. In **Item Properties**, check that the **Map** is your map frame. Expand **Legend Items** and clear **Auto update** if you need to remove extra entries. Select an extra entry, such as the basemap, and use the minus button to remove it.
3. Check that the legend explains all three kinds of marks. It should show a dot for **Squirrel sightings**, a line for **Bike routes**, and the named color swatches under **Primary land use**. [QGIS guide to legends](https://docs.qgis.org/3.44/en/docs/user_manual/print_layout/layout_items/layout_legend.html)

![QGIS Print Layout with the title above the map, a legend on the right, and the legend’s Item Properties open](/images/intro-to-qgis-2027/layout-title-legend.png)

### 3. Add a north arrow, scale bar, and sources

1. Choose **Add Item → Add North Arrow** and draw a small box below your legend. In **Item Properties → Image rotation**, check that **Sync with map** points to your map frame. Add a small **N** label above the arrow if your chosen symbol has no letter. [QGIS guide to north arrows](https://docs.qgis.org/3.44/en/docs/user_manual/print_layout/layout_items/layout_image.html#the-north-arrow-item)
2. Choose **Add Item → Add Scale Bar** and place it under the arrow. In **Item Properties**, link it to your map frame and choose **Single Box**. Under **Units**, choose **Feet** and use **ft** for the unit label. For the extent shown here, use **0** left segments and **2** right segments, with a **Fixed width** of **500** feet per segment. If you zoomed out or in more, adjust the segment width so the bar fits. [QGIS guide to scale bars](https://docs.qgis.org/3.44/en/docs/user_manual/print_layout/layout_items/layout_scale_bar.html)
3. Add a small label below the map that credits **NYC Planning MapPLUTO**, **NYC DOT Bicycle Route Layer**, and the **2018 Central Park Squirrel Census**. Add your MapPLUTO version from the workshop ZIP’s source notes and credit **NYC Planning’s Area Map Standard, page 3** for the colors. Save your QGIS project.

![QGIS Print Layout with the north arrow and scale bar beneath the legend and the scale bar’s Item Properties open](/images/intro-to-qgis-2027/layout-north-arrow-scale.png)

### 4. Export and check the PDF

1. In the print layout window, choose **Layout → Export as PDF**. Save it as `southwest-central-park.pdf` in your project folder.

   ![QGIS Print Layout with the Layout menu open and Export as PDF highlighted](/images/intro-to-qgis-2027/qgis-layout-export.png)

2. In **PDF Export Options**, keep the default settings and click **Save**. Open the saved PDF from your project folder. [QGIS guide to PDF export](https://docs.qgis.org/3.44/en/docs/user_manual/print_layout/create_output.html#export-as-pdf)

   ![QGIS PDF Export Options dialog with the default settings and the Save button](/images/intro-to-qgis-2027/qgis-pdf-options.png)

3. Check that the PDF shows all three layers around Columbus Circle and that the title, legend, north arrow, scale bar, and source credits fit on one page. If something is missing or clipped, adjust it in the print layout and export again.

![Finished one-page map of southwest Central Park and Columbus Circle with all three layers, a title, legend, north arrow, scale bar and sources](/images/intro-to-qgis-2027/land-use-layout.png)

[Download the finished example PDF](https://raw.githubusercontent.com/GC-DRI/DRI26/d4f9883563d962bb165e3893dc599ed7f7ca7a83/uploads/intro-to-qgis-2027/southwest-central-park-example.pdf)

### Challenge

Compare two blocks. Which primary land uses stand out? What might a lot’s primary code leave out?

:::secret
Your answer depends on the blocks you choose. You might see more commercial lots on one street and more apartment buildings on a nearby side street. A primary land-use code summarizes a tax lot, so it can leave out activities on individual floors or in individual buildings. Use the legend and identify a few lots to support your interpretation.
:::

If your map exports early, try adjusting the legend order or comparing two blocks at the same scale. Save the QGIS project so you can return to your layout later.

<style>@import url("https://cdn.jsdelivr.net/gh/GC-DRI/DRI26@897079f50488037b58362ffdf1f2edfd4c1c59a0/styles/pedal-to-the-pecans.css");</style>

<div id="pecans-finish">
  <strong>Workshop complete</strong>
  <a href="https://app.dhrift.org/workshops?user=GC-DRI&amp;repo=DRI26&amp;instUser=dhri-curriculum&amp;instRepo=dhrift-site-template">Back to workshops <span aria-hidden="true">→</span></a>
</div>
