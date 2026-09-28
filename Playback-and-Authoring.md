# Playback and authoring

## Opening media

Use **File → Open Video File**, **Open Location / URL**, command-line targets, or
native drag and drop. Multiple dropped media files form a deterministic queue.
Subtitle files attach to the player; timeline JSON opens as a project. External
audio can be loaded from its settings surface.

Windows drag/drop must be tested in the packaged executable, including Unicode
and spaced paths, dropped subtitles, multiple files, and a window running under
the same integrity level as Explorer. Linux testing must cover the active desktop
and display protocol. A file received by the window is not accepted until its
media/subtitle/project action succeeds or produces a real error.

Recent entries are actual history and remain visually distinct from currently
available files. Pealayer must not populate example paths, synthetic devices, or
sample media in production state.

## Subtitles and audio

Audio and subtitle selectors come from libmpv's current track list. External
tracks are never shown as loaded before libmpv accepts them. The bundled
Vazirmatn fallback supports Persian/Arabic glyph coverage; subtitle shaping also
depends on the subtitle renderer and selected subtitle font.

## Experience timeline

The docked authoring workspace contains the program monitor, effect controls,
effects library, hardware monitor, and timeline. The effect library must be
derived from compatible macros/effects advertised by PCController. A macro that
cannot be represented faithfully as a relay effect remains factual catalog
information and is not silently converted.

Edits update the same execution engine used by playback. Locked tracks reject
placement. Playback pause, seek, stop, mute, connection loss, and E-STOP must
apply the documented safe-off behavior and expose the resulting state through
Pealayer's typed application APIs.

Dynamic catalogs, hardware targeting, and complete monitor/control behavior are
active work in [Pealayer #29](https://github.com/ToghrolTP/pealayer/issues/29) and
[PR #25](https://github.com/ToghrolTP/pealayer/pull/25). Do not treat a visible
control as proof that its controller path has passed live hardware acceptance.
