[All films](../README.en.md) · [中文](README.md) · [Open-source skill](https://github.com/zep1n/cinematic-renderer)

# 01　NIGHT RUN

The camera dives into a pack of open-wheel cars. As the orange car turns, the camera drops to the height of its left rear wheel. Listen for the gear change and the tires cutting through standing water. There is no score.

| [Final cut · 15 s](film.mp4) | [First pass vs. final · 7.5 s](comparison.mp4) |
| :---: | :---: |
| [![Rendering layers, a dive through traffic and a low chase](film.webp)](film.mp4) | [![First pass above, rain-soaked final shot below](comparison.webp)](comparison.mp4) |
| 1920 × 1080 · 24 fps · stereo | First pass above, final below · full speed then half speed |

## Four camera moves

| Time | Camera | Watch for |
| --- | --- | --- |
| 0–3.5 s | Wireframe, clay, paint and final lighting share one camera | Water crosses the split before the wheel fills the frame |
| 3.5–10.5 s | Bank into the turn and thread the field | The barrier accelerates past the lens |
| 10.5–13 s | Follow at wheel height | Backlit spray and broken red reflections in the puddles |
| 13–15 s | Sweep along the car and cut to the wordmark | The last change in engine pitch |

## Try the shot

> Use $cinematic-renderer for the 10.5–13 s chase. Keep the orange paint and zep1nyr lettering. Set shake to 0.7 and spray to 1.15. Render a still at 11.68 s, then a 1080p clip with the same settings. Keep engine and rain sounds without music.

C++ defines the geometry and camera paths. Metal renders the reflections, spray and lens droplets on Apple Silicon. Python synthesizes the stereo track and FFmpeg encodes the film. An AI-generated still supplied the wing graphics and some surface detail on the rear of the car. No video generation model was used. The comparison shows changes to both lighting and camera motion.

[Source and installation](https://github.com/zep1n/cinematic-renderer) · [Procedural material version](https://github.com/zep1n/cinematic-renderer/blob/main/docs/night-run.mp4)
