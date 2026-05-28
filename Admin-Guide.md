# Admin Guide

## Admin Workflow

The Django admin is the main workspace for researchers. A typical workflow is:

1. Upload videos.
2. Mark validation videos when needed.
3. Create an experiment and attach videos.
4. Share the experiment link with participants.
5. Monitor participations and video views.

### How to Add Videos

1. Sign in to `/admin/`.
2. Open the `Video` section.
3. Click `Add video`.
4. Upload one or more files.
5. Mark validation files when appropriate.
6. Submit the form.

### What Happens on Upload

- non-`.mp4` videos are converted to `.mp4` when `ffmpeg` is available
- filenames are normalized automatically
- FPS and duration are extracted automatically
- a corresponding `Video` record is created in the database

### Video Fields

- `path`: stored filename used by the platform
- `is_validation`: marks a video as a validation item
- `fps`: detected automatically and read-only in admin
- `duration`: detected automatically and read-only in admin

## Experiment Setup

### How to Create an Experiment

1. Open the `Experiment` section in admin.
2. Create a new experiment.
3. Select the desired videos.
4. Configure the experiment fields.
5. Save the experiment and use the preview link to verify the setup.

### Experiment Fields

- `name`: internal title shown in admin
- `videos`: videos included in the experiment
- `num_views_by_video`: target number of views per video
- `relative_background_blur_radius`: blur applied around the non-focus area
- `relative_gaze_size_percent`: size of the gaze indicator relative to the viewport
- `is_active`: enables or disables public access to the experiment
- `with_audio`: enables video audio
- `stars`: enables the post-video quality rating shown to participants
- `random_start`: starts videos from randomized viewing directions when enabled
- `field_of_view`: participant field of view setting
- `fast_mode`: skips the questionnaire and shortens the onboarding flow
- `unseen_cursor`: hides the cursor during the task
- `mode`: defines how participants navigate the omnidirectional scene

### Viewing Modes

- `Standard`: the sharp region remains at the center of the view, and the camera is rotated by dragging.
- `FPV`: the sharp region remains at the center of the view, and the camera is rotated with first-person controls, similar to FPS games.
- `Dynamic`: the sharp region is located at the cursor position, and the camera is rotated with the arrow keys.
- `Edge-Hover`: the sharp region is located at the cursor position, and the camera rotates when the cursor approaches the screen boundary.

## Participation Records

Participation records are created during actual study use. In most cases, they are used for monitoring and export rather than manual editing.

### Participation Fields

- `experiment`: linked experiment
- `verification_code`: unique completion code for obtaining payment from a crowdsourcing platform
- `uuid`: participant identifier
- `activation_code`: marker used to indicate that payment was delivered
- `rotate_speed`: rotation speed selected during calibration
- `login_server_timestamp`: server timestamp of participant activity
- `login_user_agent`: raw browser user-agent string
- `login_user_agent_parsed`: parsed browser/device metadata
- `login_ip`: participant IP address
- `login_client_timestamp`: client timestamp at login
- `login_client_info`: client metadata payload
- `react_info`: results of reaction tests
- `questions_info`: questionnaire answers
- `completed`: indicates that the participant watched all assigned videos
- `admin_mode`: whether the participation ran in admin mode

## Video View Records

`VideoView` records represent one participant's interaction with one video.

### Video View Fields

- `participation`: linked participation
- `video`: linked video
- `seen`: whether the video was completed
- `server_timestamp`: server-side time marker
- `client_timestamp_start`: client-side start time
- `client_timestamp_finish`: client-side finish time
- `data_gazes`: recorded mouse-based gaze samples
- `data_fps`: client rendering and playback timing data
- `video_score`: subjective video quality score
