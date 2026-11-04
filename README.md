# assfonts

English | [简体中文](README_zh_CN.md)

A Rust tool for ASS subtitle font indexing, matching, subsetting, and embedding, with both a command line interface and a native desktop GUI.

## Features

- **Font Indexing**: Scan font directories and build a JSON index for fast lookups
- **Smart Font Matching**: Match ASS font requests to available fonts with bold/italic support
- **Font Subsetting**: Reduce font file size by extracting only required glyphs
- **Font Embedding**: Embed subsetted fonts directly into ASS files as `[Fonts]` section
- **Multi-file Processing**: Process multiple ASS files in parallel
- **TTC/OTC Support**: Extract individual faces from TrueType/OpenType Collection fonts
- **Desktop GUI**: A native `assfonts-gui` front end for processing, font indexing, subtitle renaming, and logs — see [GUI](#gui)

## Installation

### From Source

```bash
git clone https://github.com/kotorimiku/assfonts.git
cd assfonts
cargo build --release
```

## Usage

### Build Font Index

Build a font index file for fast font lookups:

```bash
assfonts build -f /path/to/fonts -d /path/to/db
```

This creates `fonts.db` in the specified directory.

Options:
- `-f, --fontpath`: Font directories to scan (required, supports multiple paths)
- `-o, --output`: Output directory for `fonts.db` (default: current directory)

### Process ASS Files

Embed fonts into ASS files:

```bash
assfonts -i input.ass -o output_dir -f /path/to/fonts
```

Process multiple files or directories:

```bash
assfonts -i /path/to/ass/files -o output_dir -f /path/to/fonts -d /path/to/db
```

Options:
- `-i, --input`: Input ASS/SSA files or directories (required, supports multiple paths)
- `-o, --output`: Output directory (default: current directory)
- `-f, --fontpath`: Font directories to scan (optional)
- `-d, --dbpath`: Directory containing `fonts.db` (default: current directory)
- `-s, --strict`: Fail on font usage errors (default: true)
- `--allow-missing-sample`: Allow missing character samples
- `--allow-missing-fonts`: Allow missing fonts
- `--report`: Generate `run-report.json` after processing
- `--force`: Overwrite existing output files
- `--format embed|mks|mkv`: Output format (default: `embed`). `mks` muxes subtitles with their subsetted fonts into a standalone Matroska file named after the media file (one file per video, no video track; subtitles without media get their own file); `mkv` muxes media + subtitles + fonts.
- `--video <path>...`: Media files or directories for `--format mkv` (paired with subtitles by file name)
- `--muxer mkvmerge|ffmpeg`: External muxer used by mks/mkv (default: `mkvmerge`)
- `--language <spec>`: Subtitle language, e.g. `chi` (all tracks) or `.sc=chi;.tc=chi` comment mappings (built-in defaults for `.sc/.tc/.chs/.cht/...` apply first)
- `--default-track <comment>`: Subtitle filename comment (part after the media name) to mark as default
- `--track-name-style english|chinese`: Track title style for mks/mkv (default: `english`, e.g. `KTXP-TC`; `chinese`, e.g. `极影字幕社-繁体`)
- `--track-fansub-suffix <BOOL>`: Include the fansub-group suffix in track names (default: true)
- `--track-language-suffix <BOOL>`: Include the language suffix in track names (default: true)
- `--title <title>`: Override the container title (default: media file name)
- `--keep-subs` / `--keep-attachments`: Keep original subtitle tracks/attachments of the input media
- `--use-embedded-fonts <BOOL>`: Use fonts embedded in the input `[Fonts]` section as the highest-priority font source, so re-processing an embedded ASS needs no installed fonts (default: true)
- `--rename-fonts <BOOL>`: Rename subsetted fonts with a CRC suffix and rewrite ASS references to avoid same-family face ambiguity (default: true)
- `--utf8-sig`: Write output ASS files with a UTF-8 BOM
- `--char-compatible`: Keep all ASCII letters (and all digits when any digit is used) in subsetted fonts for renderer compatibility
- `--keep-temp`: Keep the intermediate subsetted font files after muxing (removed on success by default)

## Examples

### Basic Usage

```bash
# Process a single ASS file
assfonts -i video.ass -o ./out -f C:/Windows/Fonts

# Process all ASS files in a directory
assfonts -i ./subtitles -o ./output -f /usr/share/fonts

# Use pre-built font index
assfonts build -f /usr/share/fonts -d ~/.assfonts
assfonts -i video.ass -o ./out -d ~/.assfonts
```

### With Report Generation

```bash
assfonts -i video.ass -o ./out -f C:/Windows/Fonts --report
```

The report (`run-report.json`) includes:
- Missing fonts
- Glyph coverage statistics
- Font file size reduction

### Relaxed Mode

Allow missing fonts and continue processing:

```bash
assfonts -i video.ass -o ./out -f C:/Windows/Fonts --allow-missing-fonts --allow-missing-sample
```

### Mux Into MKV

Mux a video with subtitle(s) and subsetted fonts as attachments (requires `mkvmerge`):

```bash
# Subtitles named show.sc.ass / show.tc.ass pair with show.mkv by name;
# languages come from the built-in comment map (.sc/.tc/.chs/.cht -> chi)
assfonts -i show.sc.ass -i show.tc.ass -o ./out -f C:/Windows/Fonts --format mkv --video show.mkv

# Standalone subtitle-only Matroska file
assfonts -i show.sc.ass -o ./out -f C:/Windows/Fonts --format mks
```

## GUI

The repository also ships `assfonts-gui`, a native desktop front end. It is a
Cargo workspace member under [`gui/`](gui) built on
[gpui-kit](https://crates.io/crates/gpui-kit) 0.8 and links this crate as a
library, so the GUI has no business logic of its own: it drives the same
pipeline and produces the same output as the CLI. All settings are stored in a
portable `gui.toml` next to the executable; the interface itself is currently
Chinese-only.

### Build and Run

```bash
# build just the GUI
cargo build --release -p assfonts-gui

# run it
target/release/assfonts-gui.exe

# or from source
cargo run -p assfonts-gui
```

The GUI is Windows-first (windowed build with no console host and a custom,
flat title bar) and also builds on the other platforms gpui-kit supports.

### Screenshots

| Process | Fonts | Rename |
|:---:|:---:|:---:|
| [![Process page](screenshot/process.jpg)](screenshot/process.jpg) | [![Fonts page](screenshot/fonts.jpg)](screenshot/fonts.jpg) | [![Rename page](screenshot/rename.jpg)](screenshot/rename.jpg) |

### Pages

| Page | What it does |
|------|--------------|
| Process | Drop subtitle files/folders and, for `mkv`, media files; rows show the paired video, subtitles, and output. Pick the format (`ass/ssa 内嵌字体` = embed, `mks 独立字幕`, `mkv 封装视频`) and muxer, then run with live logs, progress, and cancel — or use 测试 to check fonts/glyphs only, writing no output |
| Fonts | Browses `fonts.db` by path / display name / normalized name / weight / alias with a search box and a "show first N" cap, and rebuilds the index from the `fonts.db` directory plus the index font directories |
| Rename | Drop video and subtitle folders (scanned recursively; extensions decide the type); videos and subtitle groups are paired in SubRenamer order and subtitle names are aligned to the video names in a video / subtitle / final-name table, with suffix rules, extension sets, move-or-copy mode, conflict markers, apply, and undo |
| Logs | Full processing log with colorized error lines, also saveable to a log file |
| Settings | Processing switches (strictness, missing fonts/glyphs, CRC renaming, character compatibility, embedded fonts, keep temp, keep original subtitle tracks), subtitle track naming, custom muxer/ffprobe paths, and rename behaviour (write next to the video, copy instead of move) |

Files and folders can be dragged onto the page or the individual inputs; input
decoding, embedded-font extraction, and caches behave exactly as in the CLI.
The process page header shows green/gray dots for `mkvmerge` and `ffmpeg` found
on `PATH`, and long jobs run on a background thread so the window stays
responsive.

## Acknowledgements

- [assfonts](https://github.com/wyzdwdz/assfonts) — the original C++ implementation this project ports.
- [subtitle-renamer](https://github.com/nuthx/subtitle-renamer) — the rename feature (video/subtitle pairing and file renaming used in `--format mks|mkv` grouping and the GUI Rename page) is based on and borrows from this project.
- [AddSubFontMKV_py](https://github.com/DYY-Studio/AddSubFontMKV_py) — the subsetting and muxing pipeline ([`src/embed.rs`](src/embed.rs), [`src/rename.rs`](src/rename.rs), [`src/mux/`](src/mux/)) borrows from this project: UU-encoded `[Fonts]` handling, sfnt `name` table rewriting for CRC renames, and muxing fonts as Matroska attachments.

## License

MIT License - see [LICENSE](LICENSE) for details.
