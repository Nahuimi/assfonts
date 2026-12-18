# assfonts

简体中文 | [English](README.md)

一个用 Rust 编写的 ASS 字幕字体索引、匹配、子集化和嵌入工具，同时提供命令行界面和原生桌面 GUI。

## 功能特性

- **字体索引**：扫描字体目录并生成 JSON 索引文件，便于快速查询
- **智能字体匹配**：根据 ASS 字体请求匹配可用字体，支持粗体/斜体样式
- **字体子集化**：仅提取所需的字形，大幅减小字体文件体积
- **字体嵌入**：将子集化后的字体直接嵌入到 ASS 文件的 `[Fonts]` 区域
- **多文件处理**：并行处理多个 ASS 文件
- **TTC/OTC 支持**：支持从 TrueType/OpenType Collection 字体中提取单个字体面
- **桌面 GUI**：原生 `assfonts-gui` 前端，覆盖处理、字体索引、字幕重命名与日志，见 [GUI](#gui)

## 安装

### 从源码编译

```bash
git clone https://github.com/kotorimiku/assfonts.git
cd assfonts
cargo build --release
```

## 使用方法

### 构建字体索引

生成字体索引文件以便快速查询：

```bash
assfonts build -f /path/to/fonts -d /path/to/db
```

这将在指定目录中创建 `fonts.db` 文件。

参数：
- `-f, --fontpath`：要扫描的字体目录（必需，支持多个路径）
- `-o, --output`：`fonts.db` 的输出目录（默认：当前目录）

### 处理 ASS 文件

将字体嵌入到 ASS 文件中：

```bash
assfonts -i input.ass -o output_dir -f /path/to/fonts
```

处理多个文件或目录：

```bash
assfonts -i /path/to/ass/files -o output_dir -f /path/to/fonts -d /path/to/db
```

参数：
- `-i, --input`：输入 ASS/SSA 文件或目录（必需，支持多个路径）
- `-o, --output`：输出目录（默认：当前目录）
- `-f, --fontpath`：要扫描的字体目录（可选）
- `-d, --dbpath`：包含 `fonts.db` 的目录（默认：当前目录）
- `-s, --strict`：遇到字体错误时失败（默认：true）
- `--allow-missing-sample`：允许缺失字符样本
- `--allow-missing-fonts`：允许缺失字体
- `--report`：处理后生成 `run-report.json` 报告
- `--force`：覆盖已存在的输出文件
- `--format embed|mks|mkv`：输出格式（默认 `embed`）。`mks` 把字幕与其子集化字体封装成独立 Matroska 文件，按视频分组、用视频文件名命名（一个视频一个文件，不含视频轨；没配到视频的字幕各自封装）；`mkv` 将视频 + 字幕 + 字体封装为 MKV
- `--video <path>...`：`--format mkv` 的媒体文件或目录（按文件名与字幕配对）
- `--muxer mkvmerge|ffmpeg`：mks/mkv 使用的封装器（默认 `mkvmerge`）
- `--language <spec>`：字幕语言，如 `chi`（全部轨道）或 `.sc=chi;.tc=chi` 注释映射（内置 `.sc/.tc/.chs/.cht/...` 映射优先生效）
- `--default-track <comment>`：指定为默认轨的字幕注释（文件名中媒体名之后的部分）
- `--track-name-style english|chinese`：mks/mkv 轨道标题风格（默认 `english`，如 `KTXP-TC`；`chinese` 如 `极影字幕社-繁体`）
- `--track-fansub-suffix <BOOL>`：轨道名是否包含字幕组后缀（默认 true）
- `--track-language-suffix <BOOL>`：轨道名是否包含语言后缀（默认 true）
- `--title <title>`：覆盖容器标题（默认为媒体文件名）
- `--keep-subs` / `--keep-attachments`：保留输入媒体中原有的字幕轨/附件
- `--use-embedded-fonts <BOOL>`：把输入字幕 `[Fonts]` 段内嵌的字体作为最高优先级字体源，二次处理已内嵌字幕无需系统安装字体（默认 true）
- `--rename-fonts <BOOL>`：用 CRC 后缀重命名子集字体并同步改写 ASS 引用，避免同族多字面匹配歧义（默认 true）
- `--utf8-sig`：输出的 ASS 文件带 UTF-8 BOM
- `--char-compatible`：子集字体恒保留 a-z/A-Z，出现任意数字时保留全部 0-9（兼容部分渲染器）
- `--keep-temp`：封装后保留中间子集字体文件（默认成功后删除）

## 示例

### 基本用法

```bash
# 处理单个 ASS 文件
assfonts -i video.ass -o ./out -f C:/Windows/Fonts

# 处理目录中的所有 ASS 文件
assfonts -i ./subtitles -o ./output -f /usr/share/fonts

# 使用预构建的字体索引
assfonts build -f /usr/share/fonts -d ~/.assfonts
assfonts -i video.ass -o ./out -d ~/.assfonts
```

### 生成报告

```bash
assfonts -i video.ass -o ./out -f C:/Windows/Fonts --report
```

报告（`run-report.json`）包含：
- 缺失字体列表
- 字形覆盖率统计
- 字体文件体积压缩信息

### 宽松模式

允许缺失字体并继续处理：

```bash
assfonts -i video.ass -o ./out -f C:/Windows/Fonts --allow-missing-fonts --allow-missing-sample
```

### 封装为 MKV

将视频、字幕与子集化字体（作为附件）封装到 MKV（需要 `mkvmerge`）：

```bash
# 字幕 show.sc.ass / show.tc.ass 按文件名与 show.mkv 配对；
# 语言取自内置注释映射（.sc/.tc/.chs/.cht -> chi）
assfonts -i show.sc.ass -i show.tc.ass -o ./out -f C:/Windows/Fonts --format mkv --video show.mkv

# 仅字幕 + 字体的独立 Matroska 文件
assfonts -i show.sc.ass -o ./out -f C:/Windows/Fonts --format mks
```

## GUI

仓库同时提供原生桌面前端 `assfonts-gui`：它是 [`gui/`](gui) 下的 Cargo workspace 成员，基于
[gpui-kit](https://crates.io/crates/gpui-kit) 1.0 构建，以库的形式依赖本 crate，自身不含业务逻辑——
与 CLI 走同一条处理管线、输出结果一致。所有设置保存在可执行文件旁的便携 `gui.toml` 中。

### 构建与运行

```bash
# 只构建 GUI
cargo build --release -p assfonts-gui

# 运行
target/release/assfonts-gui.exe

# 或从源码运行
cargo run -p assfonts-gui
```

GUI 以 Windows 为主（无控制台的窗口化程序，自绘扁平标题栏），同时也能在 gpui-kit 支持的其他平台构建。

### 截图

| 处理 | 字体 | 重命名 |
|:---:|:---:|:---:|
| [![处理页](screenshot/process.jpg)](screenshot/process.jpg) | [![字体页](screenshot/fonts.jpg)](screenshot/fonts.jpg) | [![重命名页](screenshot/rename.jpg)](screenshot/rename.jpg) |

### 页面

| 页面 | 功能 |
|------|------|
| 处理 | 拖入字幕文件/文件夹（`mkv` 模式还可拖入媒体文件），表格逐行显示视频、字幕与产物；选择格式（`ass/ssa 内嵌字体`、`mks 独立字幕`、`mkv 封装视频`）与封装器后运行，带实时日志、进度与取消；另有「测试」只检查字体与字形，不写任何输出 |
| 字体 | 按 path / 名称 / 别名 / 字重搜索并浏览 `fonts.db`（「显示前 N 条」限制行数），在底部填写 `fonts.db` 目录与索引字体目录后重建索引 |
| 重命名 | 拖入视频与字幕文件夹（目录递归扫描，扩展名决定归属），按 SubRenamer 方式顺序配对，在「视频文件名 / 字幕文件名 / 最终文件名」三列表中把字幕名对齐到视频名；支持后缀规则、扩展名集合、移动/复制、冲突标记、应用与撤销 |
| 日志 | 完整处理日志，错误行标红，可保存为日志文件 |
| 设置 | 处理开关（严格模式、缺字体/缺字、CRC 改名、字符兼容、使用内嵌字体、保留临时目录、保留原字幕轨）、字幕轨命名、自定义封装器/ffprobe 路径，以及重命名行为（写入视频目录、复制而非移动） |

支持把文件/文件夹拖放到页面或具体输入框；输入解码、内嵌字体提取与缓存行为与 CLI 完全一致。
处理页页头以绿/灰圆点显示 `PATH` 中是否找到 `mkvmerge` / `ffmpeg`，耗时任务在后台线程执行，窗口不会卡死。

## 致谢

- [assfonts](https://github.com/wyzdwdz/assfonts) — 本项目移植自的原始 C++ 实现。
- [subtitle-renamer](https://github.com/nuthx/subtitle-renamer) — 重命名功能（用于 `--format mks|mkv` 分组与 GUI 重命名页的视频/字幕配对与文件名对齐）使用了并借鉴了该项目的做法。
- [AddSubFontMKV_py](https://github.com/DYY-Studio/AddSubFontMKV_py) — 子集化与封装管线（[`src/embed.rs`](src/embed.rs)、[`src/rename.rs`](src/rename.rs)、[`src/mux/`](src/mux/)）借鉴了该项目：`[Fonts]` 段的 UUE 编解码、按 CRC 改名时重写 sfnt `name` 表，以及把字体作为 Matroska 附件封装。

## 许可证

MIT License - 详见 [LICENSE](LICENSE)。
