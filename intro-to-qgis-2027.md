---
title: 'Intro to QGIS 2027'
cover title: 'Intro to QGIS 2027'
description: 'Explore points, lines, and polygons in QGIS, then create a land-use map of part of Manhattan using NYC Open Data. You will finish with a PDF map you can share.'
learning objectives:
    - Navigate the QGIS map canvas and manage layers.
    - Recognize point, line, and polygon layers and inspect their attributes.
    - Find and download MapPLUTO and use the city data dictionary to interpret land-use codes.
    - Style tax lots by category, compose a print layout, and export a PDF.
estimated time:
    - 80 minutes
installations:
    - qgis:
        description: 'Install and open the [QGIS desktop app](https://qgis.org/download/) before the workshop. The walkthrough was tested with QGIS 3.44.'
        required: true
additional readings:
    - '[QGIS training manual on symbology](https://docs.qgis.org/3.44/en/docs/training_manual/basic_map/symbology.html)'
    - '[QGIS training manual on print layouts](https://docs.qgis.org/3.44/en/docs/training_manual/map_composer/map_composer.html)'
    - '[NYC Planning land-use and zoning map](https://zola.planninglabs.nyc/)'
ethical considerations:
    - 'MapPLUTO assigns one primary land-use category to each tax lot. The map simplifies mixed uses, and a blank code indicates missing information. Squirrel points record sightings during one survey. They do not measure where all squirrels live.'
---
# Start here

**What patterns can we see when we color tax lots by their primary land use?** You’ll make a map of the area around the southwest corner of Central Park, where parkland meets residential and commercial blocks.

No GIS experience is required. You’ll follow the lesson in your browser and do the mapping in the QGIS desktop app. Save work as you go so you can pick up where you left off.

| Time | Activity |
| --- | --- |
| 0–10 min | Get oriented and compare squirrel points with bike-route lines |
| 10–25 min | Find MapPLUTO on NYC Open Data and open the workshop subset |
| 25–45 min | Look up land-use codes and style tax lots by category |
| 45–70 min | Create a print layout and export a PDF |
| 70–80 min | Finish exports and interpret the map |

### Prepare your files

1. Download the [points and lines ZIP](https://raw.githubusercontent.com/GC-DRI/DRI26/07e116bc4205b9706f1164179c0f84e482c5effb/uploads/intro-to-qgis-2027/points-and-lines.zip) and the [MapPLUTO workshop ZIP](https://raw.githubusercontent.com/GC-DRI/DRI26/07e116bc4205b9706f1164179c0f84e482c5effb/uploads/intro-to-qgis-2027/mappluto-midtown.zip).
2. Extract both ZIPs into a single project folder. Keep each shapefile’s companion files in the same folder with the same base name. In QGIS, you’ll open the `.shp` file.
3. Open QGIS and save a new project in that folder as `intro-qgis.qgz` using **Project → Save As**.

# One park, two layers

The **map canvas** is where QGIS draws your map. Use the mouse wheel to zoom and the **Pan Map** tool to move around.

1. From the top menu, open **View → Panels**. Check **Browser** if it is unchecked. Look for the Browser panel, usually on the left. It lists files and connections you can add to your map.
2. Open **View → Panels** again and check **Layers** if it is unchecked. Look for the Layers panel, usually below Browser. It lists the layers in your project and lets you show, hide, and reorder them.
3. Drag `squirrel_sightings.shp` and `bike_routes.shp` from your project folder into QGIS. Drag the squirrel layer above the bike routes in the Layers panel so the points draw on top.
4. Right-click the squirrel layer and choose **Zoom to Layer**. Zoom out slightly to see the bike routes around the park. Use each layer’s checkbox to see it by itself and then see the two together.
5. Select the squirrel layer, choose **Identify Features** and click one point. Look at its sighting ID and fur color. Select the bike-route layer, click a line segment and look for its street or facility name.
6. Double-click the squirrel layer, open **Symbology**, and increase the marker **Size**. Open **Symbology** for the bike layer and increase the line **Width** slightly. Give the lines a different color from the points. Use **Apply** to see what each change does.

:::info
**Optional basemap.** In the Browser panel, expand **XYZ Tiles** and double-click **OpenStreetMap**. If your Browser has a **Basemaps** group, expand **Basemaps → XYZ / Vector Tiles → OpenStreetMap**, then double-click **Open Street Map**. In the Layers panel, drag the new basemap below your data layers.
:::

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

# Find and open MapPLUTO

### Find the source

1. Open the [NYC Open Data catalog](https://data.cityofnewyork.us/browse) and search for **MapPLUTO**. Pick [Primary Land Use Tax Lot Output – Map (MapPLUTO)](https://data.cityofnewyork.us/City-Government/Primary-Land-Use-Tax-Lot-Output-Map-MapPLUTO-/f888-ni5f). Check the description and identify the agency that supplies it.
2. Find the download options. For the official spatial releases and release notes, open [NYC Planning’s PLUTO and MapPLUTO downloads](https://www.nyc.gov/content/planning/pages/resources/datasets/mappluto-pluto-change). Under **MapPLUTO**, find the **Shoreline Clipped** download for the latest release. For a citywide project you can download that archive, extract the file geodatabase, then drag the `.gdb` folder into QGIS or expand it in the Browser panel. For the live exercise, go straight to the much smaller workshop file below.
3. Open the [PLUTO Data Dictionary](https://s-media.nyc.gov/agencies/dcp/assets/files/pdf/data-tools/bytes/pluto_datadictionary.pdf). Search within it for `LandUse`. This field describes a tax lot’s primary land-use category. Keep the dictionary open.

:::info
PLUTO is also published as a CSV attribute table. The spatial MapPLUTO release supplies parcel geometry for drawing tax-lot polygons. The workshop ZIP contains a small teaching subset with those geometries and selected attributes.
:::

### Open the workshop subset

:::info
**If QGIS asks you to select a transformation:** In this example, MapPLUTO uses **New York Long Island State Plane (EPSG:2263)** and the OpenStreetMap project uses **Web Mercator (EPSG:3857)**. These are two different projected coordinate systems. Each row in the dialog offers a different way to convert between that same pair. QGIS applies the selected conversion as it draws the map so the tax lots and basemap line up.

For this source and destination, choose the highlighted **NAD83 to WGS 84 (31)** option when it is available, then click **OK**. Its area of use covers New York City, which makes it appropriate for this workshop. If QGIS shows a different pair of coordinate systems, check that the suggested transformation’s area of use includes your study area. The prepared workshop subset uses WGS 84, so you might see a different dialog or proceed straight to the map. [QGIS guide to transformations](https://docs.qgis.org/3.44/en/docs/user_manual/working_with_projections/working_with_projections.html)
:::

![QGIS Select Transformation dialog showing New York Long Island State Plane as the source, Web Mercator as the destination, and NAD83 to WGS 84 (31) highlighted in the first row](/images/intro-to-qgis-2027/mappluto-transformation.png)

1. Turn off the squirrel and bike-route layers. Drag `mappluto_midtown.shp` from the extracted [MapPLUTO workshop ZIP](https://raw.githubusercontent.com/GC-DRI/DRI26/07e116bc4205b9706f1164179c0f84e482c5effb/uploads/intro-to-qgis-2027/mappluto-midtown.zip) into QGIS.
2. Right-click the new layer and choose **Zoom to Layer**. Zoom in toward the blocks southwest of Central Park, leaving a portion of the park in view.
3. Right-click the layer and choose **Open Attribute Table**. Find `LandUse`. Look at one row, locate its `LandUse` value in the dictionary, and say what it means. The row also has a tax-lot identifier (`BBL`).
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

1. Double-click the MapPLUTO layer and select **Symbology**.
2. Change **Single Symbol** to **Categorized**. Set **Value** to `LandUse` and click **Classify**.
3. Double-click the swatch for a category, select **Simple fill**, and open **Fill color**. Enter the three decimal values in the **RGB** fields, or paste the equivalent hex value into **HTML notation**. Try `09` for the park first. Both inputs give the same fill color at the same opacity. [QGIS color selector guide](https://docs.qgis.org/3.44/en/docs/user_manual/introduction/general_tools.html#color-selector)
4. In the fill color dialog, set **Opacity** to **60%** to match the city's 40% transparency. Repeat for the categories in your subset and edit their **Legend** labels using the table. Use the final gray row for blank or other values. Click **Apply**, check the map and labels, then click **OK** and save.

![QGIS Categorized symbology with LandUse selected and readable color labels for the tax-lot categories](/images/intro-to-qgis-2027/land-use-symbology.png)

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

1. Set the map view in QGIS to the blocks you want to show. Turn off unrelated layers. Rename the land-use layer **Primary land use** in the Layers panel.
2. Choose **Project → New Print Layout**. Name it `Midtown Land Use`. Start with a single page. A landscape page works well for a map on the left and a legend on the right.
3. Use **Add Item → Add Map** and draw a rectangle on the page. If you need to pan or zoom within that frame, select **Move Item Content**. **Select/Move Item** moves the frame itself. Leave space for a legend and source credit.
4. Use **Add Item → Add Label** for your title, such as **Land Use near Central Park South**. In **Item Properties**, set the text and size. Add another label with a source credit, such as **Source: NYC Department of City Planning, MapPLUTO. Workshop subset.** The data version is in the ZIP’s source notes.
5. Use **Add Item → Add Legend**. In the legend’s **Item Properties**, turn off **Auto update** if you need to remove entries. Keep the land-use layer and check that its categories use readable names. If time permits, add a scale bar.
6. Choose **Layout → Export as PDF** and save `midtown-land-use.pdf` in your project folder. Open the exported file. Check that your title, map, legend, and credit are visible and fit on the page.

### Preview the result

![Example QGIS print layout with a colored tax-lot map near Central Park, labeled legend, and data source](/images/intro-to-qgis-2027/land-use-layout.png)

### Challenge

Compare two blocks. Which primary land uses stand out? What might a lot’s primary code leave out?

:::secret
Your answer depends on the blocks you choose. You might see more commercial lots on one street and more apartment buildings on a nearby side street. A primary land-use code summarizes a tax lot, so it can leave out activities on individual floors or in individual buildings. Use the legend and identify a few lots to support your interpretation.
:::

If your map exports early, try adjusting the legend order or comparing two blocks at the same scale. Save the QGIS project so you can return to your layout later.
