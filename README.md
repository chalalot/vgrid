# vgrid

Watch many videos side by side. Every video loops, and one speed control drives them all.

Made for comparing generated clips (AI video, animation takes, renders): drop in a batch, slow everything to 0.25×, step frame by frame, and see where each take breaks. Regular players open one file per window and give each its own speed.

## What it does

- Plays any number of videos at once, each on a loop
- One speed for all: 0.1× to 4×, with 0.25 / 0.5 / 1 / 2 presets
- Frame stepping for every video together
- Frames shaped for the footage: 3:4, 9:16, 1:1, 16:9 or free
- At most two rows, filled column by column; more videos scroll sideways
- Drop files on a video to replace it, anywhere else to add them
- Empty views you can fill later
- Click a video to watch it alone
- Remembers speed, frame shape, rows and sound between sessions
- Nothing leaves your machine: the page is served on 127.0.0.1 only

## Use it

**Without installing anything:** open `index.html` in a browser and drop videos on it.

**From a terminal** (Python 3.8+, no packages needed):

```sh
./vgrid                      # newest videos in the current folder
./vgrid clip1.mp4 clip2.mp4  # these files
./vgrid ~/renders -n 12      # newest 12 videos in a folder
./vgrid --ar 9:16            # start with 9:16 frames
```

Set `VGRID_DIR` to choose the folder `vgrid` opens when you give it no paths.

To run it from anywhere, link it into your path:

```sh
ln -s "$PWD/vgrid" ~/.local/bin/vgrid
```

## Shortcuts

| Key | Action |
|---|---|
| `Space` | Play or pause all |
| `[` `]` | Speed down or up by 0.1 |
| `{` `}` | Halve or double the speed |
| `Backspace` | Back to 1× |
| `,` `.` | Step one frame back or forward |
| `R` | Restart all |
| `S` | Line up all videos at the same time |
| `M` | Sound on or off |
| `L` | Always show file names |
| `O` | Add videos |
| `?` | Show shortcuts |
| `Esc` | Leave the single view |

Browsers block autoplay with sound, so videos start muted. Press `M` to hear them.

## Formats

Whatever your browser plays: MP4 (H.264/AAC) and WebM everywhere, others depending on the browser.

## Tiếng Việt

Xem nhiều video cùng lúc, tất cả lặp lại liên tục, chỉnh tốc độ chung cho mọi video. Mở `index.html` rồi kéo thả video vào, hoặc chạy `./vgrid <thư mục>`. Bấm `?` để xem phím tắt.

## License

MIT
