---
title: Results
parent: About the Data
nav_order: 9
permalink: /docs/about_data/results/
---

# Results
This gives you the unfiltered MapSwipe results — individual task contributions, timings, and the classification each user submitted.

## Schema

One row per submission, with the following columns:

| Name                | Type    | Description                                                                                                    |
| ------------------- | ------- | -------------------------------------------------------------------------------------------------------------- |
| project_internal_id | integer | Internal numeric ID of the project.                                                                            |
| group_internal_id   | integer | Internal numeric ID of the group containing the task.                                                          |
| task_internal_id    | integer | Internal numeric ID of the task.                                                                               |
| user_internal_id    | integer | Internal numeric ID of the user.                                                                               |
| project_id          | string  | The project identifier. Usually a ULID for new projects; legacy Firebase-style for older migrated projects.    |
| group_id            | string  | Public group identifier within the project (e.g. `g183`).                                                      |
| task_id             | string  | Public task identifier; for tile-based projects formatted as `TileZ-TileX-TileY`.                              |
| task_partition_index | integer | Index of the subtile within the task (Locate Objects only, since a task's result is a list of per-subtile values). Empty for other project types. |
| user_id             | string  | The Firebase user ID of the contributor.                                                                       |
| timestamp           | string  | When the result was recorded (ISO 8601 with timezone).                                                         |
| start_time          | string  | When the user started the task (ISO 8601 with timezone).                                                       |
| end_time            | string  | When the user finished the task (ISO 8601 with timezone).                                                      |
| app_version         | string  | MapSwipe app version that produced the result (e.g. `0.3.2`).                                                  |
| client_type         | string  | Client used to submit (e.g. `web`, `mobile`).                                                                  |
| result              | integer | The classification submitted by the user (e.g. 0 = no, 1 = yes, 2 = maybe, 3 = bad imagery for Find Features). |
| username            | string  | The display name of the contributor.                                                                           |

### Validate Footprints projects with pre-event imagery
A Validate Footprints project with [pre-event imagery](../project_types/validate_footprints.md#imagery) shows each feature over two imagery layers, but the result is still one answer per feature, with the same columns as above.

Mobile app versions before 3.1.0 do not support pre-event imagery. They show the Validate fallback image instead of the imagery, and still let contributors answer. Those answers are included in this export and in the aggregated results. To leave them out, filter the mobile app results by `app_version`: keep versions 3.1.0 and later. Versions up to 3.0.9 submit the fixed value `3.0.0 (0)-dev`, and later versions submit their own version and build number, e.g. `3.0.10 (<build number>)`. The aggregated results cannot be filtered this way, as they have no `app_version` column.

## Sample download

A 10-row preview is shipped alongside these docs for reference. **It is not the live dataset** — for the full export, see the [MapSwipe data page](https://mapswipe.org/en/data/). The live file is delivered as gzipped CSV (`.csv.gz`) — unzip before use; the sample below is already decompressed.

- `results_{project_id}.csv`, e.g. [results_2962.csv](/assets/docs/about_data/files/project_exports/results_2962.csv)
- For a Locate Objects project (`task_partition_index` populated), e.g. Locate Objects - Locate Solar Panels Freetown - Sierra Leone (1) HOT (`id` `3440`): [results_3440.csv](/assets/docs/about_data/files/project_exports/locate_objects/results_3440.csv)
