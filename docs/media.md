# Demonstration media

The author supplied three concept animations, four Gazebo screenshots and two simulator recordings, added to this repository on 2026-10-29. This page describes the content and the presentation conversions; it does not attach benchmark outcomes to unlabeled footage.

## Concept animations

| Animation | Preview | Original supplied MP4 |
| --- | --- | --- |
| Practical motivation | [Looping GIF](../assets/media/practical-motivation.gif) | [MP4](../assets/media/practical-motivation.mp4?raw=true) |
| Formation safety | [Looping GIF](../assets/media/formation-safety.gif) | [MP4](../assets/media/formation-safety.mp4?raw=true) |
| Settled arrival | [Looping GIF](../assets/media/settled-arrival.gif) | [MP4](../assets/media/settled-arrival.mp4?raw=true) |

**Practical motivation:** the animation contrasts passing through a communication hotspot with braking, settling and holding a useful formation.

**Formation safety:** local safety corrections can alter relative geometry. The illustration motivates collective adaptation and shape recovery.

**Settled arrival:** entering the goal region briefly is different from remaining near it at low speed. The manuscript's exact dwell certificate and separate size-recovery metric are documented in [method.md](method.md).

These are explanatory schematics, not measured trajectories or controlled baseline comparisons. Their source filenames end in ".gif.mp4", but the files are H.264 MP4 videos. The original MP4 bytes are retained. The GIFs preserve native image detail and playback timing, with a reduced color palette and continuous looping. All three previews use a 320 × 180 canvas: the safety and arrival diagrams retain their 320 × 160 content with 10 white pixels above and below. No diagram content is cropped or stretched; conversion does not restore missing text detail.

## Gazebo Simulation

### Three lidar overlays

[**Full-length simulation MP4 (69.6 seconds)**](../assets/media/gazebo-simulation.mp4?raw=true)

[![Gazebo simulation excerpt with colored lidar-ray overlays.](../assets/media/gazebo-preview.gif)](../assets/media/gazebo-simulation.mp4?raw=true)

The video shows three quadrotors in a wooded Gazebo scene with red, green and blue lidar-ray visualizations. The camera moves around the scene. The full recording includes views partly occluded by tree foliage.

- Full presentation video: H.264, 960 × 540, 10 fps, original 69.6-second duration and sequence.
- Inline preview: source seconds 50–60, 480 × 270, 5 fps, normal playback speed, looping.
- Original recording: 1920 × 1080, 10 fps, approximately 142 MB. It remains in the supplied local materials; the repository hosts the compressed full-length derivative.
- The source has no audio stream.

### Selected lidar overlays

[**Full-length selected-lidar simulation MP4 (101.2 seconds)**](../assets/media/gazebo-selected-lidar.mp4?raw=true)

[![Gazebo excerpt showing a selected lidar overlay around the UAV formation.](../assets/media/gazebo-selected-preview.gif)](../assets/media/gazebo-selected-lidar.mp4?raw=true)

The second recording shows individual colored lidar overlays from different viewpoints around the same type of wooded environment. The full sequence includes changes in the displayed overlay and camera position.

- Full presentation video: H.264, 960 × 540, 10 fps, original 101.2-second duration and sequence.
- Inline preview: source seconds 20–30, 480 × 270, 5 fps, normal playback speed, looping.
- Original recording: 1920 × 1080, 10 fps. It remains in the supplied local materials; the repository hosts the compressed full-length derivative.
- The source has no audio stream.

MP4 links use GitHub's raw download endpoint because GitHub's repository file viewer does not preview these videos. The GIFs play inline; download an MP4 to watch the complete recording in a video player.

The preview is an excerpt, not a separate experiment. No controller checkpoint, scene ID, goal trace or certificate log was supplied with this media. The footage illustrates the simulator setup and sensor overlays; it does not independently demonstrate the numerical success rate, a dwell certificate, or real-world flight performance. The manuscript's obstacle-record policy input should not be confused with the visible raw lidar rays.

## Screenshot gallery

| View | Image |
| --- | --- |
| Oblique view with blue sensor rays | [gazebo-lidar-view.jpg](../assets/media/gazebo-lidar-view.jpg) |
| Overhead scene context | [gazebo-overhead.jpg](../assets/media/gazebo-overhead.jpg) |
| Red, green and blue ray overlays | [gazebo-three-lidars.jpg](../assets/media/gazebo-three-lidars.jpg) |
| Three vehicles without ray overlays | [gazebo-formation.jpg](../assets/media/gazebo-formation.jpg) |

All four images are simulator screenshots. The original JPG files are copied unchanged. The README uses separate 640 × 360 thumbnails, cropped around the vehicles and sensor overlays to align the gallery. Each thumbnail links to its complete original; the exact crop bounds are recorded in the manifest.

## Source mapping

| Supplied filename | Repository presentation |
| --- | --- |
| DANCER_First_Practical_Motivation.gif.mp4 | practical-motivation.mp4 and .gif |
| DANCER_Formation_Safety_Minimal.gif.mp4 | formation-safety.mp4 and .gif |
| DANCER_Settled_Arrival_Minimal(Problem or challenge).gif.mp4 | settled-arrival.mp4 and .gif |
| simulation_lidars_three.mp4 | gazebo-simulation.mp4 and gazebo-preview.gif |
| simulation_lidar _selected.mp4 | gazebo-selected-lidar.mp4 and gazebo-selected-preview.gif |
| photo_5985599108590276207_y.jpg | gazebo-lidar-view.jpg |
| photo_5985599108590276208_y.jpg | gazebo-overhead.jpg |
| photo_5985599108590276209_y.jpg | gazebo-three-lidars.jpg |
| photo_5985599108590276210_x.jpg | gazebo-formation.jpg |

Each screenshot also has a `-thumb.jpg` presentation derivative. File hashes and conversion settings are recorded in [the media manifest](../assets/media/manifest.json). Original rights remain with the media owners.
