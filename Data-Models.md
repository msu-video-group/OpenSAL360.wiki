## Overview

The core relationship chain is:

```text
Experiment -> Participation -> VideoView
          \-> Video
```

- an `Experiment` defines one study configuration
- a `Video` is a media item that can be attached to experiments
- a `Participation` represents one participant session within one experiment
- a `VideoView` stores the interaction data for one participant and one video
- `VideoViewChunkData` stores chunked raw client payloads for a participation/video pair

The platform also allows a participant to re-enter the same experiment after a time threshold, so multiple participation records may exist for the same participant UUID over time.

## Common Note

All models also have an implicit Django primary key field named `id`, even if it is not declared explicitly in the model code.

## `Video`

Represents a video asset available for experiments.

### Fields

- `id`: database identifier of the video record.
- `path`: stored filename of the video inside `web/static/experiment_video/`.
- `is_validation`: marks the video as a validation video rather than a regular experiment video.
- `fps`: frame rate of the stored video. It is detected automatically during registration or upload.
- `duration`: duration of the stored video in seconds. It is detected automatically during registration or upload.

### Derived Properties

- `url`: public static URL of the video, built from `path`.
- `name`: filename without extension.
- `is_reversed`: `true` when the filename ends with `_reversed`.

## `Experiment`

Defines the configuration of one experiment.

### Fields

- `id`: database identifier of the experiment.
- `name`: internal experiment name shown in the admin panel.
- `videos`: many-to-many relation to the videos included in the experiment.
- `num_participation_videos`: number of regular videos assigned within the experiment. In the admin workflow, this value is derived automatically from the selected videos.
- `num_validation_videos`: number of validation videos assigned within the experiment. In the admin workflow, this value is derived automatically from the selected videos.
- `num_views_by_video`: target number of participant views to collect for each video.
- `relative_background_blur_radius`: controls the blur radius of the less sharp region of the omnidirectional view.
- `relative_gaze_size_percent`: controls the relative size of the sharp or gaze-relevant region.
- `is_active`: determines whether the experiment can be selected and served to participants.
- `with_audio`: determines whether videos are played with audio enabled.
- `stars`: determines whether participants are asked to provide a post-video quality score.
- `random_start`: determines whether the initial viewing direction is randomized when a video starts.
- `field_of_view`: field of view value passed to the viewer.
- `fast_mode`: determines whether the shortened onboarding flow is used. In practice, this skips the questionnaire flow.
- `unseen_cursor`: hides the cursor during the task when supported by the selected viewing mode.
- `mode`: viewing mode used by the experiment.

### Viewing Modes

- `Standard`: the sharp region remains at the center of the view, and the camera is rotated by dragging.
- `FPV`: the sharp region remains at the center of the view, and the camera is rotated with first-person controls, similar to FPS games.
- `Dynamic`: the sharp region is located at the cursor position, and the camera is rotated with the arrow keys.
- `Edge-Hover`: the sharp region is located at the cursor position, and the camera rotates when the cursor approaches the screen boundary.

## `Participation`

Represents one participant session within one experiment.

### Fields

- `id`: database identifier of the participation.
- `experiment`: foreign key to the experiment being run.
- `verification_code`: unique completion code that can be shown to the participant after successful completion, for example for crowdsourcing-platform payment confirmation.
- `uuid`: participant identifier used to associate repeated visits with the same browser-side participant identity.
- `activation_code`: administrative marker used to indicate that payment or activation has been processed.
- `rotate_speed`: saved camera rotation speed selected during calibration.
- `login_server_timestamp`: server-side timestamp of the most recent save of this object. It is updated automatically.
- `login_user_agent`: raw browser user-agent string captured at participation creation.
- `login_ip`: participant IP address.
- `login_user_agent_parsed`: parsed browser and device metadata derived from `login_user_agent`.
- `login_client_timestamp`: client-side timestamp sent when the participation was created.
- `login_client_info`: client environment information sent at creation time, such as viewport and screen information.
- `react_info`: JSON payload with reaction-test results and related interaction data.
- `questions_info`: JSON payload with questionnaire answers and related screen-calibration information.
- `completed`: boolean flag indicating whether the platform considers the participation completed.
- `admin_mode`: boolean flag indicating whether the participation was run in admin mode.

### Notes

- `verification_code` is unique and indexed
- completion can also be reasoned about from associated `VideoView` records
- when a participant returns after a threshold, a new participation may be created instead of reusing the old one

## `VideoView`

Stores the interaction record for one participation and one video.

### Fields

- `id`: database identifier of the video-view record.
- `participation`: foreign key to the participation that produced the data.
- `video`: foreign key to the viewed video.
- `seen`: indicates whether the video was completed successfully.
- `server_timestamp`: server-side timestamp associated with the view record.
- `client_timestamp_start`: client-side timestamp marking when the viewing started.
- `client_timestamp_finish`: client-side timestamp marking when the viewing finished.
- `data_gazes`: JSON payload with recorded mouse-based gaze data and head-rotation-related interaction data.
- `data_fps`: JSON payload with rendering and playback timing information collected on the client.
- `video_score`: participant-provided subjective score, typically used when the experiment enables post-video rating.

### Derived Value

- `client_fps`: estimated client-side playback or render FPS derived from `data_fps`.

### Notes

- a single participation produces one `VideoView` per assigned video

## `VideoViewChunkData`

Stores chunked raw client payloads for a participation/video pair.

### Fields

- `id`: database identifier of the chunk record.
- `participation`: foreign key to the participation that produced the chunk.
- `video`: foreign key to the related video.
- `timestamp_server`: server-side timestamp when the chunk was received or stored.
- `timestamp_client`: client-side timestamp associated with the chunk.
- `client_data`: raw chunk payload received from the client.

### Notes

- this model is useful for lower-level inspection of streamed or chunked interaction data
- it complements `VideoView` rather than replacing it

## Export-Relevant Fields

For fixation export and saliency-map generation, the most important fields are:

- `Video.path`
- `Video.fps`
- `Video.duration`
- `Participation.uuid`
- `Participation.questions_info`
- `Participation.react_info`
- `VideoView.seen`
- `VideoView.data_gazes`
- `VideoView.data_fps`
