# Drone

Turn a portrait photo into an animated night-sky drone light show using Python and Pygame.

## Features

- **Multi-stage choreography**: Drones launch from behind a glowing city skyline into a swirling vortex, form a rotating 3D sphere, and morph into the portrait with gentle camera sway and shimmer.
- **Transparent & photo-aware cutout**: Automatically uses the alpha channel on transparent PNGs (such as `Cheerful Cartoon Portrait of Bahuli.png`) or border flood-fill background removal (`--bg auto` / `ai` / `keep`).
- **Airburst fireworks & twinkling stars**: Peony, ring, and starburst fireworks burst and fade cleanly in the night sky.
- **Full-color, warm, or white modes**: Renders faithful photo colors (`--color photo`, default), warm amber (`--color warm`), or crisp white (`--color white`).
- **Live playback or MP4 export**: Watch interactively in a Pygame window (with optional background music) or render directly to video via FFmpeg.

## Installation

```bash
pip install -r requirements.txt
```

Core dependencies: `pygame`, `numpy`, `pillow` (plus `imageio-ffmpeg` for `--export` video rendering, and optional `rembg` for `--bg ai`).

## Usage

Run with the portrait image in the repository folder (`Cheerful Cartoon Portrait of Bahuli.png`):

```bash
python main.py
```

### Options

```bash
python main.py --photo "Cheerful Cartoon Portrait of Bahuli.png"
python main.py --drones 12000 --color photo
python main.py --text "BAHULI"
python main.py --export show.mp4 --duration 28 --fps 30 --size 1280x720
python main.py --help
```

### Live Window Controls

- `SPACE`: Pause / resume
- `R`: Restart animation
- `F`: Toggle fullscreen
- `S`: Save screenshot (`screenshot_XX.png`)
- `ESC`: Quit

## License

MIT License — see [LICENSE](LICENSE).
