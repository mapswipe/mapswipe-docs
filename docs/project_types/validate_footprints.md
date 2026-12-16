---
title: Validate Footprints
parent: Project Types
nav_order: 2
permalink: /project_types/validate_footprints/
---

# Project Type - Validate Footprints

An image with a footprint overlay. The question is whether this footprint is correctly approximating a structure on the shown image, which can be answered with *yes*, *no* or *Not sure*. Additionally, a button is shown which hides the footprint overlay.

![](/assets/project_types/project_types/images/agfvdlp4ksifmdnf0wfncz36s.png)

Validate Footprints projects have `projectType = 2`.

## Imagery
A Validate Footprints project shows its features over one or two imagery layers:

- **Post-event imagery** (the *Tile Server* in the project form, or *Post-event Tile Server* when pre-event imagery is included) is always required. It is the imagery contributors judge each feature against.
- **Pre-event imagery** (the *Pre-event Tile Server*) is optional. Turn on *Include pre-event imagery* in the project form to add it, for example after a disaster, so that contributors can tell whether a feature missing after the event was there before it.

### What contributors see
- **Without pre-event imagery**, each task shows the feature over one map, as before.
- **With pre-event imagery**, each task shows the feature twice: over the pre-event imagery, labeled *Before*, and over the post-event imagery, labeled *After*. Both panes show the same area at the same zoom, and each pane shows the credits of its own imagery. At the starting view the whole feature is inside each pane. Contributors still give one answer per feature.
- If a project has pre-event imagery turned on but one of the two layers is missing, the app shows a message that the project cannot be shown, with no map and no answer buttons.
- App versions before 3.1.0 do not support pre-event imagery and show only one map. For a project with pre-event imagery, every map of the project and of its tutorial shows a fallback image with the message "Update the app to view imagery" in place of the imagery. Contributors on such a version can still answer, and their answers are counted in the results and the aggregated exports.

> [!IMPORTANT]
> Contributors need version 3.1.0 or later of the mobile app to see pre-event imagery.

### Tutorials
A tutorial uses the imagery of the project it was created for. A project can use a tutorial only when both the project and the tutorial's source project have pre-event imagery, or both lack it. The project form shows a message naming any mismatch, and the project is refused when it is saved.

### Zoom range of each imagery layer
Each imagery layer has a **min zoom** and a **max zoom** (*Lowest imagery zoom* and *Highest imagery zoom* in the project form): the zoom levels at which the map requests tiles from its server. Above the max zoom, the map enlarges the layer's highest-resolution tiles instead of requesting new ones. Contributors can still zoom the map from `0` to `24`, whatever the layers.

The highest zoom with imagery for Esri and Bing depends on the location. Above it, the server returns a placeholder tile, and the map shows the placeholder instead of enlarging the last real tile. On 5 November 2026, Esri stopped at zoom `17` on most land, `19` in Kathmandu and `20` in New York, and Bing at `19` on most land and `20` in New York. Set the max zoom of each layer to the highest zoom that has imagery across your project area (see [Checking how far each imagery layer zooms](#checking-how-far-each-imagery-layer-zooms)).

A new layer, or a newly chosen named server, starts with the default range of that server. You can change or clear both values.

| Imagery server                     | Default min zoom | Default max zoom |
|------------------------------------|------------------|------------------|
| Bing                               | `1`              | `19`             |
| ESRI World Imagery                 | `0`              | `17`             |
| ESRI World Imagery (Clarity) Beta  | `0`              | `17`             |
| Mapbox                             | `0`              | `21`             |
| Maxar Standard                     | `0`              | `21`             |
| Maxar Premium                      | `0`              | `21`             |
| Custom                             | empty            | `19`             |

A min or max zoom below `0` or not a whole number, or a min zoom above the max zoom, is refused when the project is saved. There is no upper limit, as drone imagery can go beyond zoom `22`. Projects saved before zoom ranges were added keep their values.

When the two layers of a project with pre-event imagery have different max zooms, the pane with the lower max zoom shows enlarged tiles while the other pane still shows more detail.

A task starts at the zoom that fits its feature. For a point, or a feature smaller than 20 m, the starting view shows at least 20 m of ground around its center.

## Project
Validate Footprints can be supplied with geometries in three separate ways.
1. by specifying a HOT Tasking Manager Project ID and an object [filter](https://docs.ohsome.org/ohsome-api/v2/reference/filter.html)
2. by specifying an url to the data (e.g. an [ohsomeAPI](https://docs.ohsome.org/ohsome-api/v2/) call)
3. by uploading an aoi and an object [filter](https://docs.ohsome.org/ohsome-api/v2/reference/filter.html)

### Object source test
The *Validation Object Source* section of the project form has a test for each source type:

- **HOT Tasking Manager Project ID** (*Validate AOI*): fetches the AOI of the Tasking Manager project and counts the objects that match the ohsome filter inside it.
- **URL for geojson** (*Validate AOI*): downloads the GeoJSON and counts its objects. The project area is the convex hull of those objects.
- **AOI geometry**, for an uploaded file (*Test AOI on ohsome*): counts the objects that match the ohsome filter inside the uploaded AOI.

For a Tasking Manager project or a GeoJSON URL, the test is required: the project form cannot be saved until it has passed. A passed test stores the project area as an AOI geometry asset of the project, and processing uses that asset as the project area. The tile previews show the AOI only after the test has passed. Changing the source type, the Tasking Manager project ID, the GeoJSON URL or the ohsome filter requires a new test. Draft projects of these two source types saved before the test became required need a test too.

For an uploaded AOI, the test is optional. The uploaded file is the project area, and the tile previews show it without a test.

For every source type, the project area may not exceed `2,500` sq km, and the project must contain between 1 and 100,000 objects. Both limits are checked again during processing, so a project that was not tested can still fail there.

### Checking how far each imagery layer zooms
The tile preview of each imagery layer in the project form shows the current zoom. Zoom the preview to the layer's max zoom at a few places across the project area: if the preview shows a placeholder tile instead of imagery, lower the max zoom; if the imagery is still sharp, you can raise it.

For Esri and Bing you can also ask the server directly, from a browser, whether a tile has imagery (checked on 9 November 2026):

| Server                    | Tile with imagery                                                              | Tile without imagery                    |
|---------------------------|--------------------------------------------------------------------------------|-----------------------------------------|
| Esri, Esri Clarity        | `1` in the `tilemap` endpoint of the service (`.../MapServer/tilemap/{z}/{y}/{x}/1/1`) | `0` in the `tilemap` endpoint |
| Bing                      | the tile response carries an `X-VE-TILEMETA-CaptureDatesRange` header          | the tile response carries `x-ve-tile-info: no-tile` |

Mapbox, Maxar and custom servers can only be checked on the preview.

### Project fields
In addition to the common project fields documented in the [data model](../project_types.md), Validate Footprints projects carry the following project-type-specific fields. The tutorial of a Validate Footprints project carries the same imagery fields (`hasPreImagery`, `tileServer`, `preEventTileServer`, `postEventTileServer`).

| Parameter         | Type              | Description                                                                                                                                                                                                  |
|-------------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **hasPreImagery** | bool              | Whether the project has pre-event imagery. The apps decide which imagery to show by this flag alone. `false` for projects created before pre-event imagery was supported.                                    |
| **tileServer**    | object            | Raster tile server configuration used as the imagery background — includes a server `name`, `url`, `credits`, an optional `apiKey`, and the `minZoom` and `maxZoom` where they are saved on the layer. When `hasPreImagery` is `true`, it points to the Validate fallback image, which only app versions without pre-event imagery support show. |
| **preEventTileServer**  | object (optional) | The pre-event imagery, with the same fields as `tileServer`. Present only when `hasPreImagery` is `true`.                                                                                               |
| **postEventTileServer** | object (optional) | The post-event imagery, with the same fields as `tileServer`. Present only when `hasPreImagery` is `true`.                                                                                              |
| **inputType**     | enum (string)     | How the input geometries were supplied. One of `aoi_file`, `link`, `TMId` — corresponding to the three creation methods above.                                                                              |
| **TMId**          | string (optional) | The HOT Tasking Manager project ID, when `inputType = TMId`.                                                                                                                                                 |
| **filter**        | string (optional) | The ohsome [filter](https://docs.ohsome.org/ohsome-api/v2/reference/filter.html) expression, when applicable.                                                                                                          |
| **customOptions** | list (optional)   | Optional custom answer options shown to the contributor (each with a value, title, description, icon, iconColor, and optional sub-options) — overrides the default Yes/No/Not sure choices.                  |

Which imagery each field holds depends on `hasPreImagery`:

| `hasPreImagery` | `tileServer`            | `postEventTileServer` | `preEventTileServer` |
|-----------------|-------------------------|-----------------------|----------------------|
| `false`         | post-event imagery      | absent                | absent               |
| `true`          | Validate fallback image | post-event imagery    | pre-event imagery    |

`minZoom` and `maxZoom` are written only where they are saved on the layer. A named server's default range is not written for a layer that has none saved.

## Group
Validate Footprints groups have no project-type-specific fields beyond the [common group fields](../project_types.md#groups). Each group is identified by:

| Parameter   | Type   | Description       |
|-------------|--------|-------------------|
| **groupId** | string | ID of the group.  |

## Task

| Parameter   | Type   | Description                                                                                                   |
|-------------|--------|---------------------------------------------------------------------------------------------------------------|
| **taskId**  | string | ID of the task.                                                                                               |
| **geojson** | object | GeoJSON polygon (typically a building or other feature outline) for the user to validate against the imagery. |

## Result
Results follow the [common result shape](../project_types.md#results), with `results: dict[str, int]` keyed by `taskId`. The integer values come from each custom option's `value`.

When the project creator does not supply `customOptions`, the backend falls back to the following defaults:

| Value | Title    | Description                                                  |
|-------|----------|--------------------------------------------------------------|
| `0`   | No       | The shape doesn't match a building in the image.             |
| `1`   | Yes      | The shape does outline a building in the image.              |
| `2`   | Not Sure | You're not sure or there is cloud cover / bad imagery.       |
| `3`   | Offset   | Building outline is correct, but not aligned to the imagery. |
