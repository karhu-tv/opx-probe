# opx-probe

Fast media file inspector for broadcast engineers.

Binary-only release. Source code is not published. One exception, stated so nobody has to find it: from 16 Apr to 28 Jul 2026 this repository carried one source file of the command-line front-end, committed by mistake under `.github/workflows/`. It was removed from the tree on 28 Jul 2026. It remains in the repository's history and in the “Source code” archive of the v0.1.0 release. Stated 29 Sep 2026.

## Download

**[→ Latest release](https://github.com/karhu-tv/opx-probe/releases/latest)**

| Platform | Requirements |
|----------|-------------|
| Linux x86_64 | 64-bit Linux with glibc 2.35 or later, as Ubuntu 22.04 and later have; tested on Ubuntu 24.04. FFmpeg is in the archive's `lib` folder: nothing to install |
| Windows x86_64 | Tested on Windows 11. Keep the four FFmpeg DLLs beside `opx-probe.exe` |

**Both downloads carry FFmpeg 6.1.7 since 0.2.5, 24 Dec 2026**, and carried 6.1.6 from 0.2.1, 10 Nov 2026, to 0.2.4. We build it ourselves, licensed LGPL version 2.1 or later; its source is on the release page. Each also carries the tool's licence (`LICENCE.txt`: free for any purpose, commercial included, no warranty) and the licences of the parts made by others.

**What 6.1.7 is for.** It mends memory faults in reading damaged files that 6.1.6 has, the FFmpeg in 0.2.1 to 0.2.4. We have made no file that harms this tool through one, and know of none; if you open files from people you do not know, use 0.2.5.

**Since 0.2.2, 20 Dec 2026, that FFmpeg contains no AAC or HEVC decoder.** Both formats are covered by patent licences, and this tool never needs to decode them. AAC's sample rate and channels are read from the stream's own headers, by a patch of ours that is on the release page inside both source zips.

**Before 0.2.1:** the Windows zip bundled FFmpeg 6.1.1 DLLs (gyan.dev full_build-shared), licensed GPL version 3 or later, without that licence's text or an offer of the FFmpeg source, which the licence requires; it was withdrawn on 29 Sep 2026 for this reason. The Linux archive linked the computer's own FFmpeg, which Ubuntu builds under the GPL, and neither download carried a licence for the tool or for the Rust libraries in it.

## Known issues in 0.2.0 to 0.2.5

*Known issues added 29 Sep 2026.* Each applies to 0.2.1 (10 Nov 2026), 0.2.2 (20 Dec 2026), 0.2.3 (21 Dec 2026), 0.2.4 (24 Dec 2026) and 0.2.5 (24 Dec 2026) too, but for those that say which version fixed them, and those marked “since” a version, which are not in the ones before it. These items are also listed on [karhu.tv](https://karhu.tv/tools.html#opx-probe-issues).

- **A false “will reject” line, fixed in 0.2.3, 21 Dec 2026.** Before it, the line `Rytmi v1 will reject this file` was wrong: Rytmi does not reject such a file. It printed whenever any stream starts at a non-zero time: every MPEG-TS file we tried, and the Matroska and FLV files we tried on 29 Sep 2026, including a fresh MKV encode, which `--house` also failed. **If 0.2.2 or earlier failed a file for an edit list, run it again.**
- **Several files: only the last was probed, fixed in 0.2.4, 24 Dec 2026.** Given several files, 0.2.3 and earlier probed only the last and ignored the others without a message, so `opx-probe *.mxf --house 1080i50` could print PASSED and exit 0 over files it never opened. 0.2.4 reports each, and its exit code is the worst of theirs. **If you have run 0.2.3 or earlier over several files at once, run them again.**
- **Sound that begins late in a transport stream, fixed in 0.2.4, 24 Dec 2026.** Where the first of it came after 5 MB of the file or seven seconds, 0.2.3 and earlier reported no audio stream. 0.2.4 looks up to 64 MB or a minute into such a file; sound that begins later than that is still not found. Found on 22 Dec 2026.
- **VFR.** VFR is flagged only when FFmpeg reports no frame rate at all. A variable-rate file that declares a nominal rate, such as a typical phone or screen capture or a stream whose rate changes part-way, passes preflight.
- **Truncated files.** Preflight reads the container header, not the media. A truncated file whose header survives passes: on 29 Sep 2026 the first 23 % of a faststart MP4 reported its full 10 s duration and PASSED.
- **Damaged MP4 and MOV files, since 0.2.5; added 24 Dec 2026.** Some that earlier versions refused, with exit code 2, are read as far as they go, and can pass. The only sign is FFmpeg's own warning on the error output, such as `Sample size ... is too large`.
- **Edit lists.** The start-offset check does not read MP4/MOV edit lists. A stream-copy trim that carries a real edit list passes, reports `has_edit_list: false`, and counts the frames its edit list discards.
- **HEVC outside MP4, MOV and Matroska, since 0.2.2.** In a transport stream or FLV the picture size is not read: the report says so, and `--json` gives `null` for `width` and `height`. A raw `.hevc` or `.h265` file does not open, and in an MPEG program stream the picture is not found. In MP4, MOV and Matroska all of it is read as before.
- **HE-AAC that its own headers do not announce, in 0.2.2 and 0.2.3; fixed in 0.2.4, 24 Dec 2026, but for the cases below.** Those two gave it as the plain AAC inside it: usually half the sample rate, and mono where the stereo is made from parametric data, so `--house` could fail a good file. MP4 files usually announce it. Raw `.aac` files and transport streams do not. 0.2.4 finds it in the sound itself. Where it cannot tell, it gives the lower rate and says that the true one may be twice it (`sample_rate_may_be_twice` in `--json`): more than two channels at 24 kHz or under, AAC in LATM, under eight AAC frames, a pipe, and sound that is the same from frame to frame. `--house` goes by the lower rate there and fails the file, so look for that line before you reject one. One rare way of packing it, with a data element after the extension in each frame, is still given at half its rate without a word; we know of no encoder that does it.
- **DTS in a transport stream, in 0.2.1 to 0.2.4; fixed in 0.2.5, 24 Dec 2026.** Those reported it as no audio stream, and `--house` failed the file for it. 0.2.5 names it with its sample rate. Its number of channels is not read, and the report says so; `channels` is `null` in `--json`.
- **A slideshow in a transport stream; added 24 Dec 2026.** Where a picture comes only every few seconds, the frame rate is reported as 90000 fps, the finest step of the format's clock. `--house` fails such a file in any case.
- **`--house` with no format, in 0.2.0 to 0.2.4; the texts fixed in 0.2.5, 24 Dec 2026.** `--help` and the archive's README.txt called 1080p50 its default. It has none: a bare `--house` ends with an error and exit code 2.
- **MXF sidecar.** The sidecar is found by file name only: `<name>.xml`, `<name>_shim.xml`, or a `shim.xml` in the same folder, so one `shim.xml` is reported against every MXF beside it. Any well-formed XML counts as a sidecar. AFD, subtitles and rights expiry are read from field names that are not AS-11's, and a missing subtitles field reads as false. AS-11 metadata embedded in the MXF is not read.
- **Exit code 101.** opx-probe ends in a Rust panic with exit code 101, outside the documented 0/1/2, when a file name is not valid UTF-8, and intermittently when stdout is closed early (`| head`).
- **Publisher name.** `--help` names a limited company that is not the publisher, and the archive's README.txt runs the trading name together as one word. The publisher is Bear Media Services LTD, trading as Karhu TV. The `--help` text is fixed in source; the published archive is unchanged. Fixed in 0.2.1, 10 Nov 2026.
- **Supported systems.** The README.txt inside the Linux archive says "Ubuntu 24.04+". Of Ubuntu releases, only 24.04 LTS is supported, as this page states. Since 0.2.1, 10 Nov 2026, the archive carries its own FFmpeg, and its README states what it needs.

## Usage

```
opx-probe <file>... [--json] [--house <format>]
opx-probe --version

Options:
  --json            JSON output; of several files, an array
  --house <format>  Preflight against a target format
  --version, -V     Print version and exit

Target formats (--house):
  1080p50   1080p25   1080p2997   1080p30
  1080p24   1080p2398 1080i50     1080i5994
  720p50    720p25

Preflight takes only the frame rate from the target format. Resolution and
scan type are not compared, so 1080p50 and 720p50 give the same verdict, as do
1080p25, 1080i50 and 720p25 (0.2.0).

Exit codes:
  0  Clean (preflight passed if --house given)
  1  Preflight failures
  2  Probe error
With several files, the worst of theirs
```

## Examples

```bash
# Inspect a file
opx-probe programme.mxf

# Preflight against a target format (frame rate, sample rate, start offset, VFR — not resolution or scan)
opx-probe clip.mp4 --house 1080p50

# JSON output
opx-probe clip.mp4 --json | jq .video.frame_rate_label

# A folder of files: each is reported, and the exit code is the worst of theirs
opx-probe *.mxf --house 1080i50
# The same in PowerShell, which does not fill in *.mxf itself
opx-probe (Get-ChildItem *.mxf).FullName --house 1080i50

# Scriptable preflight
opx-probe clip.mp4 --house 1080p50 && echo "OK" || echo "FAIL"
```

## Sample output

Captured 2026-09-27 with opx-probe 0.2.0 on a 10 s DNxHD bars file, quoted verbatim.
The earlier sample here was not the tool's output (it lacked the per-stream Duration
lines every report prints) and was withdrawn.

```
$ opx-probe bars_dnxhd_1080p25_10s.mxf --house 1080p25
opx-probe  bars_dnxhd_1080p25_10s.mxf
────────────────────────────────────────────────────────────────────────
Duration   0:10.000

Video
  Codec      Avid DNxHD/DNxHR  (id 99)
  Frame rate 25 fps
  Resolution 1920×1080
  Duration   0:10.000

Audio
  Codec      PCM s24le  (id 65548)
  Sample rate 48000 Hz
  Channels   1
  Duration   0:10.000

MXF
  Audio streams  1
  AS-11 sidecar  not found

────────────────────────────────────────────────────────────────────────
Preflight  ✓  PASSED
```

A note on the start-offset check: since 0.2.3 it is made on MP4 and MOV files alone,
and flags any stream in them that does not start at time zero. 0.2.2 and earlier made
it on every file and called what they found an edit list. MPEG-TS, Matroska and FLV
have none, but their streams often start later than zero, so such files tripped it.

---

[karhu.tv](https://karhu.tv) · otso@karhu.tv
