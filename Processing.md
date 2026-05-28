## Export Fixations

The primary way to export fixation data is through the HTTP endpoints exposed by the platform:

- `/experiment_data/<experiment_id>/`: completed regular video views for one experiment
- `/experiment_val_data/<experiment_id>/`: completed validation video views for one experiment

These endpoints return JSON records with fields such as:

- `participation_id`
- `participation__uuid`
- `participation__activation_code`
- `video_id`
- `video__path`
- `data_gazes`
- `data_fps`

This export path is useful when you want to retrieve raw fixation-related data programmatically, for example for custom export pipelines or remote processing.

## Additional Export via Utility Script

If you want a ready-to-use folder-based export, you can also run:

```bash
docker compose -f docker-compose.debug.yml exec web python utils/get_db_data.py
```

After execution, the `web` folder will contain:

- `all_fixations/`
- `videos_metadata.json`

## Export Structure

```text
all_fixations/
    views_exp_1/
        video_1/
            1.csv
            ...
            n.csv
        ...
        video_n/
    ...
    views_exp_n/
```

Each CSV file contains:

- `timestamp`
- `frame`
- `pitch`
- `yaw`
- `roll`

`roll` is currently unused and always zero.

## Generate Saliency Maps

Install the required dependencies:

```bash
pip install -r processing/requirements.txt
```

Then run:

```bash
python processing/process.py --views_path <path_to_experiment_fixations> --path_metadata <path_to_videos_metadata.json> --path_result <desired_output_path_for_saliency_maps>
```

## Processing Steps

The processing pipeline:

1. filters users whose fixation frequency is below 3 Hz
2. unifies fixations to 100 Hz, shifts them forward by 300 ms, and trims the first 1.5 seconds
3. filters users based on validation video views
4. generates saliency maps

## Validation Data

- validation videos are located in `web/static/val_video`
- validation saliency maps are stored in the validation maps resources used by the processing pipeline

For validation videos, frequency filtering, shifting, and trimming are not applied in the same way as for regular experiment videos.
