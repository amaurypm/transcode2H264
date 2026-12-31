# transcode2H264
FFmpeg wrapper for unattended video transcoding to H264 codec, in MKV containers.

## Video
Video stream is transcoded to H264 using the `libx264` encoder in 8-bit `yuv420p` for broad hardware and player compatibility.

Optionally, when transcoding HDR sources to SDR, you can enable tone mapping with `-m` / `--tonemap`. This applies FFmpeg's `zscale` and `hable` tone mapping filter chain (`zscale=t=linear:npl=100,format=gbrpf32le,zscale=p=bt709,tonemap=tonemap=hable:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p`) and tags the output stream as BT.709 (`-color_primaries bt709 -color_trc bt709 -colorspace bt709`). Note that `zscale` requires FFmpeg built with `libzimg`.

Optionally, you can resize videos to `1080p` or `720p` using `-r` / `--resolution` (defaults to `none`, keeping original dimensions). Aspect ratio is preserved and output width is kept even (`-2`) for `yuv420p` compatibility. The script probes the input height via `ffprobe` and automatically selects scaling flags based on direction:
* **Downscaling (`input_h > target_h`):** Uses `flags=lanczos` for sharp downsampling.
* **Upscaling (`input_h < target_h`):** Uses `flags=spline` for smoother interpolation with fewer ringing artifacts.
* **Same height (`input_h == target_h`):** Skips the scale filter.
* **Unknown height:** Falls back to `flags=lanczos`.

When both `--tonemap` and `--resolution` are used, the filters are chained together into a single `-vf` argument. If you encode the same source at multiple resolutions, pass distinct `-x` / `--filename-postfix` values (e.g., `_1080p_h264`, `_720p_h264`) so subsequent runs are not skipped as already existing.

## Audio
All audio streams are either transcoded to AAC, using native FFmpeg aac encoder, or copied as they are, depending on the `--audio-codec` option. Language, and other audio metadata is preserved.

Optionally, when transcoding to AAC, you can enable loudness normalization with `-n` / `--normalize-audio`. This applies FFmpeg's `loudnorm` filter (`I=-16:TP=-1.5:LRA=11`) so output videos have an equivalent and reasonable volume. If `--audio-codec` is set to `copy`, the script prints a warning message and proceeds without audio normalization.

## Subtitle
All internal subtitles are copied, preserving language and any other metadata. External subtitles are ignored.

## Progress Reporting & Terminal Colors
The script uses `tqdm` driven by FFmpeg's structured `-progress pipe:1` output to display two live, synchronized progress bars:
* **Total progress (outer bar):** Pre-scans the input queue before encoding starts, validates files, filters out skipped items, and sums the durations of the remaining videos to show overall progress in whole seconds along with the active file counter (e.g., `file 1/5`). It updates continuously while each individual file is transcoding, styled in cyan.
* **Per-file progress (inner bar):** Displays the current output filename, rounded whole-second progress, ETA, and real-time encoding speed (e.g., `1.2x`), styled in blue and clearing automatically when the file finishes.

All durations and elapsed progress values are rounded up to whole integers (`math.ceil`) so the progress bar width stays steady while running. Warnings, skip notices, command lines, and FFmpeg errors are routed through `_tqdm_write()` (`tqdm.write()`) with ANSI coloring so they do not break the progress display.

### Color Scheme & Disabling Colors
Output uses zero-dependency ANSI SGR codes with automatic TTY detection:
* **Errors (bold red / red):** Missing `ffmpeg`, non-zero exit codes, `ERROR:` messages, error lists, and non-zero error counts in the final report.
* **Warnings (yellow):** Audio normalization ignored under `copy`, invalid/ignored video files, and codec tags in skip lists.
* **Success (bold green):** `Done:` notices, `Exiting OK.`, and non-zero `transcoded OK` counts.
* **Info & banners (cyan / bold cyan):** Invoked `ffmpeg` commands, report headers, and total elapsed duration.
* **Muted / skipped (dim):** `Skipping:` notices, skipped file lists, and `=` dividers.

Color output is automatically disabled when stdout/stderr is not a TTY, when `TERM=dumb`, or when `NO_COLOR` is set in the environment.

## Skipping files
By default, if the output file exists, the video file is skipped.

User may specify video codecs to be ignored (as named by ffmpeg, i.e.: `hevc`, `h264`, and such). Files matching these codecs will not be transcoded.

Invalid files, ignored codecs, and already-existing outputs are detected during the initial pre-scan and excluded from the total progress duration.

## Installation
As a python script you can just run the `transcode2H264.py` file, or put a symbolic link in any directory of your PATH (e.g., `/usr/local/bin`).

The script needs `ffmpeg` (and `ffprobe`) installed and in your PATH to work. If `ffmpeg` cannot be found on your system, it will complain and exit. For HDR-to-SDR tone mapping (`--tonemap`), `ffmpeg` must be built with `libzimg`.

The script depends on the following Python libraries:
* `sys`
* `os`
* `time`
* `math`
* `random`
* `subprocess`
* `string`
* `argparse`
* `tqdm`

## Default use
Just do:
`transcode2H264.py video_file[s]`

### Options
```text
  -h, --help            show this help message and exit
  -p, --preset {ultrafast,superfast,veryfast,faster,fast,medium,slow,slower,veryslow}
                        x264 preset [default: slow].
  -q, --crf CRF         CRF value [default: 21]. Determines the output video quality. Smaller values gives better qualities and bigger file sizes, bigger values
                        result in less quality and smaller file sizes. Default value results in a nice quality/size ratio. CRF values should be in the range of 0 to
                        51.
  -a, --audio-codec {aac,copy}
                        Output audio codec. You may transcode all input audio streams into aac (preserving their channels), or copy the input streams as they are
                        [default: aac].
  -b, --aac_audio_bitrate_per_channel AAC_AUDIO_BITRATE_PER_CHANNEL
                        AAC audio bitrate per channel (in kb/s) [default: 96]. Ignored if audio codec not aac. Maximum audio bitrate is determined by the audio
                        stream with more channels.
  -n, --normalize-audio
                        Normalize audio loudness using FFmpeg loudnorm filter (I=-16 LUFS, TP=-1.5 dBTP, LRA=11 LU) [default: False]. Only applies when
                        --audio-codec is aac.
  -m, --tonemap         Apply HDR-to-SDR tone mapping using FFmpeg zscale and hable tonemap filters, converting output to BT.709 [default: False]. Requires FFmpeg
                        built with libzimg.
  -r, --resolution {1080p,720p,none}
                        Target output resolution height while preserving aspect ratio [default: none]. Uses lanczos when downscaling and spline when upscaling.
  -x, --filename-postfix FILENAME_POSTFIX
                        Postfix to be added to newly created H.264 video files [default: _h264].
  -t, --threads THREADS
                        Indicates the number of processor cores the script will use. 0 indicates to use as many as possible, or current libx264 library defaults
                        [default: 0]. ffmpeg may or may not respect this.
  -s, --skip-codecs SKIP_CODECS
                        Comma-separated list of video codecs to skip (e.g., hevc,h264). Files matching these codecs will not be transcoded.
  -v, --version         Show program's version number and exit.
```