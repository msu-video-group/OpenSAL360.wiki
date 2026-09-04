## Export Fixations

The primary way to obtain clean, analysis-ready fixation data is through the get_db_data utility script:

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
python processing/process.py \
  --views_path <path_to_experiment_fixations> \
  --path_metadata <path_to_videos_metadata.json> \
  --path_result <desired_output_path_for_saliency_maps>
```

## Processing Steps

The processing pipeline by default:

1. Filters users whose fixation frequency is below 3 Hz
2. Unifies fixations to 100 Hz, shifts them forward by 300 ms, and trims the first 1.5 seconds
3. Filters users based on validation video views
4. Generates saliency maps

## Validation Data

- Validation videos are located in `web/static/val_video`
- Validation saliency maps are stored in the validation maps resources used by the processing pipeline

For validation videos, frequency filtering, shifting, and trimming are not applied in the same way as for regular experiment videos.
